# 261221 ResizeObserver API - 브라우저 내부 동작

> 다시 보기 · 관점: 브라우저 내부 동작 · 처음 글: 261115 ResizeObserver API · 분야: 브라우저 동작(렌더링 · 이벤트 루프) · 읽는 시간 약 6분

## 1. 지난번 핵심

`ResizeObserver` API는 뷰포트 전체가 아닌 개별 DOM 및 SVG 요소의 크기 변화를 브라우저 네이티브 수준에서 관찰하며, 기존의 `window.onresize` 의존성·폴링·숨겨진 `iframe` 우회를 대체한다 [1][3]. 콜백은 WHATWG HTML 이벤트 루프의 `Update the rendering` 단계 중 Style/Layout 직후이자 Paint 직전에 실행되어 렌더링 깜빡임 없이 반응형 처리를 수행한다 [1][2]. 내부적으로는 `calculate depth for node` 기반의 트리 깊이 알고리즘으로 무한 루프를 방지하며, 쓰기 방향에 독립적인 `inlineSize`/`blockSize`와 물리 픽셀 옵션인 `device-pixel-content-box`를 지원한다 [1][4]. 이번 글에서는 기본 사용법을 되풀이하지 않고, 브라우저 렌더링 파이프라인 내부에서 알림이 수집·전달·보류되는 처리 모델과 그로 인해 실무에서 발생하는 현상을 해부한다.

## 2. 이번 관점: 브라우저 내부 동작

`ResizeObserver`의 성능 특성과 에러 동작은 모두 WHATWG HTML Living Standard의 `Update the rendering` 파이프라인 순서에서 비롯된다 [2]. 한 프레임의 렌더링 갱신 단계에서는 `requestAnimationFrame` 콜백이 먼저 실행되고, 스타일 재계산과 레이아웃이 완료된 직후에 `ResizeObserver` 알림 단계가 수행되며, 그 뒤에 `IntersectionObserver` 평가와 Paint·Composite가 이어진다 [2]. `ResizeObserver` 콜백이 레이아웃 직후이자 페인트 직전에 동기적으로 실행되기 때문에, 콜백 안에서 자식 요소의 레이아웃을 수정하면 별도의 프레임 지연 없이 같은 프레임의 페인트 결과에 즉시 반영된다 [1][2]. 반대로 루프 경고를 피하려고 콜백 내부의 DOM 변경을 `requestAnimationFrame`으로 감싸면 이미 현재 프레임의 `requestAnimationFrame` 단계가 종료된 시점이므로 갱신이 다음 프레임으로 미뤄지며 1프레임(약 16ms)의 시각적 깜빡임이나 오래된 레이아웃 노출이 발생한다 [2][12].

콜백 인자로 전달되는 `entries`(`ResizeObserverEntry[]`)는 `observe()`를 호출할 때마다 관찰 대상이 누적되는 목록이 아니다 [1]. 브라우저는 내부 개념 구조인 `ResizeObservation`에 관찰 대상별 `observedBox` 옵션과 직전 보고 크기인 `lastReportedSizes`(초기값 `(0, 0)` 또는 구현체별 `(-1, -1)`)를 저장해 두고, 현재 프레임에서 `isActive()` 판정을 거쳐 실제 박스 크기가 변했고 깊이 조건을 통과한 `activeTargets`만 스냅샷 배열로 전달한다 [1][8]. `observe()`를 처음 호출하면 초기 `lastReportedSizes`와 요소의 실제 크기가 다르기 때문에 초기 콜백이 1회 자동 발화하며, 브로드캐스트 시점에 `lastReportedSizes`가 현재 크기로 갱신되어 이후에는 실제 크기 변화가 있을 때만 `entries`에 포함된다 [1][9]. 또한 `contentBoxSize`·`borderBoxSize`·`devicePixelContentBoxSize`가 단일 객체가 아니라 배열인 이유는 다단(multi-column) 레이아웃 등에서 하나의 요소가 여러 프래그먼트로 나뉠 수 있기 때문이며, 일반 단일 박스 요소는 인덱스 `0`의 `inlineSize`와 `blockSize`를 읽는다 [1][4].

![Update the rendering 파이프라인 내 ResizeObserver 실행 위치와 깊이 기반 반복 루프](assets/261221-rendering-depth-loop.svg)

한 프레임 안에서 무한 리사이즈 루프를 막는 핵심은 트리 깊이 기반 반복 알고리즘이다 [1]. 브라우저는 `depth = 0`에서 시작해 `gather active observations at depth`와 `broadcast active observations`를 반복한다 [1]. 이때 `calculate depth for node`로 계산한 flattened DOM 트리 깊이(`targetDepth`)가 현재 `depth`보다 깊은 요소만 `activeTargets`에 넣고, 현재 `depth`와 같거나 얕은 요소는 `skippedTargets`로 보류한다 [1]. `broadcast active observations`는 이번 패스에서 알림을 보낸 대상 중 가장 얕은 깊이(shallowest target depth)를 다음 반복의 기준 `depth`로 반환하고, 브라우저가 스타일 재계산과 레이아웃을 다시 수행한 뒤 새 `depth`보다 더 깊은 요소의 변화만 추가 전달한다 [1]. 반복 종료 후에도 `skippedTargets`가 남아 있으면 브라우저는 현재 프레임의 루프를 중단하고 남은 알림을 다음 프레임으로 이월하며, `window`에 `ResizeObserver loop completed with undelivered notifications`(구 메시지 `ResizeObserver loop limit exceeded`) `error` 이벤트를 발행한다 [1][6]. 이 이벤트는 일반 동기 예외와 달리 콘솔 크래시 없이 `window` `error` 리스너로 전달되므로, UI가 정상 동작하더라도 Sentry나 Datadog 같은 에러 수집기와 개발 서버 오버레이에 수집된다 [6].

실제 렌더링 엔진에서는 이 단계가 레이아웃 최적화 기능과도 맞물린다. Chromium Blink 엔진에서는 `LocalFrameView::NotifyResizeObservers()`와 컨텍스트별 `ResizeObserverController`가 `GatherObservations`·`DeliverObservations`·깊이 제한을 조율하며, `content-visibility: auto` 서브트리의 가시성 상태를 일반 리사이즈 관찰보다 먼저 동기 intersection 패스로 확정한다 [6]. CSS Sizing Level 4의 `contain-intrinsic-size: auto`가 유지하는 `last remembered size` 역시 요소가 화면에 렌더링되어 있을 때 `ResizeObserver` 평가 시점과 맞물린 레이아웃 생명주기에서 기록되므로, 요소가 화면 밖 스킵 상태가 되어도 0×0 붕괴와 스크롤바 튐을 방지한다 [6][14].

표준과 브라우저 구현의 최근 흐름도 내부 동작과 직결된다. `ResizeObserver` 핵심 API는 2020년 7월부터 모든 주요 브라우저에서 지원되지만, 브라우저 내부 서브픽셀 스내핑이 반영된 정수 물리 픽셀을 반환하는 `device-pixel-content-box`는 Chrome 84+·Firefox 108+만 지원하고 Safari는 아직 미지원이다 [4][5][7]. 2026년 초 WebKit Bug 219005(PR #60534)로 구현이 추진되며 상호운용성 격차 해소가 진행 중이다 [7]. W3C CSSWG에서는 빈번한 알림을 네이티브 수준에서 제어하는 `ResizeObserverInit`의 `delay` 옵션(#12473) [10], `observe()` 시 초기 콜백을 선택적으로 건너뛰는 옵션(#12608) [9], 이미 관찰 중인 요소에 `observe()`를 재호출할 때 스펙과 실제 브라우저의 `mLastReportedSize` 처리 불일치를 정리하는 이슈(#12902) [8]가 논의되고 있다.

## 3. 실증 사례

### 1) TanStack Virtual (`useVirtualizer`)
- **상황**: 동적 높이 가상화 리스트는 각 항목의 실제 높이를 `ResizeObserver` 콜백에서 즉시 측정해 스크롤 오프셋을 갱신한다 [12]. 그러나 빠른 스크롤, 동적 높이 변화, 브라우저 확장의 DOM 주입이 겹치면 동일 깊이 재레이아웃으로 루프 경고가 반복 발생한다 [12].
- **한 일**: `ResizeObserver` 콜백 처리를 `requestAnimationFrame`으로 넘기는 `useAnimationFrameWithResizeObserver` 옵션을 도입하되, 기본값은 비활성화로 유지했다 [12].
- **결과**: 옵션을 켜면 루프 경고 노이즈를 줄일 수 있지만, `Update the rendering` 순서상 `requestAnimationFrame` 단계가 이미 지난 뒤 예약되므로 DOM 갱신이 다음 프레임으로 밀려 1프레임(약 16ms) 지연과 깜빡임이 발생한다 [2][12]. 공식 문서는 이 트레이드오프 때문에 기본 비활성화를 권장한다 [12].
- **출처**: TanStack Virtual 공식 문서 [12], WHATWG HTML Living Standard [2].

### 2) Floating UI (`autoUpdate`)
- **상황**: 툴팁이나 팝오버를 배치하는 `autoUpdate`의 `elementResize` 옵션은 `referenceEl`과 `floatingEl`을 함께 `ResizeObserver`로 관찰해 크기가 바뀌면 위치를 즉시 재계산한다 [13]. 이때 플로팅 요소의 위치 보정이 자기 자신의 줄바꿈이나 크기 변화를 유발하면 동일 깊이 루프로 이어진다 [13].
- **한 일**: 크기 변화 관찰은 `ResizeObserver`에, 화면 위치 이동 감지는 `IntersectionObserver`에 분담시켰다 [13]. 또한 `referenceEl` 크기가 바뀔 때 `requestAnimationFrame` 타이밍에 맞춰 `floatingEl` 관찰을 잠시 해제했다가 재등록하는 가드를 구현했다 [13].
- **결과**: 동일 깊이 연쇄 리사이즈 루프를 차단하면서 기준 요소와 플로팅 요소의 동기화 안정성을 유지했다 [13].
- **출처**: Floating UI 공식 문서 [13].

### 3) HiDPI `<canvas>`·WebGL/WebGPU 렌더링 (web.dev)
- **상황**: 고해상도 디스플레이에서 `contentBoxSize * window.devicePixelRatio`로 계산한 캔버스 버퍼 크기는 브라우저 내부의 서브픽셀 스내핑 결과와 1물리 픽셀 오차가 생겨 모아레(moiré) 현상을 유발할 수 있다 [5].
- **한 일**: `observe(canvas, { box: 'device-pixel-content-box' })`로 브라우저가 스내핑을 마친 정수 물리 픽셀 크기를 직접 받아 `canvas.width`·`canvas.height`에 1:1 매핑하고, Safari 미지원 구간은 `entry.devicePixelContentBoxSize` 존재 여부로 분기해 `contentBoxSize * devicePixelRatio` 폴백을 유지했다 [4][5][7].
- **결과**: Chrome 84+와 Firefox 108+ 환경에서 서브픽셀 오차 없이 1:1 픽셀 매핑을 달성하고 모아레 현상을 제거했다 [4][5].
- **출처**: web.dev [5], MDN Web Docs [4], WebKit Bugzilla #219005 [7].

## 4. 코드로 확인하기

아래 예시는 수백 개 이상의 요소에서도 내부 추적 구조 중복을 줄이는 단일 공유(싱글턴) `ResizeObserver` 패턴 [11], `device-pixel-content-box` 지원 여부에 따른 물리 픽셀 폴백 [4][5], 그리고 `skippedTargets` 잔존 시 발생하는 `window` `error` 이벤트 감지 [1][6]를 한 번에 확인하는 코드다.

```js
const handlers = new WeakMap();
const sharedObserver = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const onResize = handlers.get(entry.target);
    if (onResize) onResize(entry);
  }
});

function observeCanvas(canvas, draw) {
  handlers.set(canvas, (entry) => {
    const dpBox = entry.devicePixelContentBoxSize?.[0];
    const cssBox = entry.contentBoxSize[0];
    const dpr = window.devicePixelRatio || 1;
    const width = dpBox ? dpBox.inlineSize : Math.round(cssBox.inlineSize * dpr);
    const height = dpBox ? dpBox.blockSize : Math.round(cssBox.blockSize * dpr);
    if (canvas.width !== width || canvas.height !== height) {
      canvas.width = width;
      canvas.height = height;
      draw(width, height);
    }
  });
  try {
    sharedObserver.observe(canvas, { box: 'device-pixel-content-box' });
  } catch {
    sharedObserver.observe(canvas, { box: 'content-box' });
  }
  return () => {
    sharedObserver.unobserve(canvas);
    handlers.delete(canvas);
  };
}

window.addEventListener('error', (event) => {
  if (event.message?.includes('ResizeObserver loop')) {
    console.warn('skippedTargets deferred to next frame:', event.message);
  }
});
```

- **1줄**: 요소별 콜백을 `WeakMap`에 보관해 DOM 노드가 문서에서 제거될 때 가비지 컬렉션을 방해하지 않게 한다 [1][3].
- **2~7줄**: 단일 `ResizeObserver` 인스턴스를 공유한다 [11]. 콜백의 `entries`는 현재 프레임에서 `lastReportedSizes` 대비 크기가 변하고 깊이 조건을 통과한 `activeTargets` 스냅샷이므로 순회하며 대상별 핸들러로 라우팅한다 [1].
- **9~15줄**: 강제 동기 레이아웃을 유발하는 `getBoundingClientRect()` 대신 `entry`의 배열 인덱스 `0` 값을 읽는다 [1][4]. `devicePixelContentBoxSize`가 있으면 브라우저 서브픽셀 스내핑이 반영된 정수 물리 픽셀을 그대로 쓰고, Safari 등 미지원 환경에서는 `contentBoxSize`에 `devicePixelRatio`를 곱해 반올림한다 [4][5][7].
- **16~20줄**: 실제 버퍼 크기가 변했을 때만 `canvas.width`·`canvas.height`를 갱신하고 `draw`를 동기 실행해 같은 프레임의 페인트에 즉시 반영한다 [1][2].
- **22~26줄**: `device-pixel-content-box` 옵션이 예외를 던지는 미지원 브라우저에서는 `content-box`로 폴백해 관찰을 등록한다 [4][5]. 최초 `observe()` 호출 시 초기 콜백이 1회 자동 발화한다 [1][9].
- **27~30줄**: 정리 함수에서 `unobserve()`와 `handlers.delete()`를 함께 호출해 콜백 클로저가 DOM 트리나 외부 상태를 붙잡는 메모리 누수를 막는다 [1][3].
- **33~37줄**: 동일 깊이 이하의 재레이아웃으로 `skippedTargets`가 남아 다음 프레임으로 이월될 때 브라우저가 발행하는 `window` `error` 이벤트를 포착한다 [1][6].

## 5. 실무에서 걸리는 곳

### 경계 사례
- **비치환 인라인 요소와 `transform`**: `<span>`·`<b>` 같은 비치환 인라인 요소는 단일 사각 레이아웃 박스가 없어 콜백이 발화하지 않으므로 `block`·`inline-block`으로 바꾸거나 블록 래퍼를 관찰해야 한다 [1][3]. CSS `transform`(`scale`·`translate` 등)은 컴포지터 단계의 시각 변환이지 레이아웃 박스 변경이 아니므로 감지되지 않는다 [1][3].
- **`display: none`과 SVG**: 요소가 `display: none`으로 바뀌어 레이아웃 트리에서 제거되면 크기가 `(0, 0)`으로 변하며 알림이 발화한다 [1][3]. SVG 요소는 일반 CSS 박스 모델 대신 바운딩 박스 기준으로 크기가 보고된다 [1][3].
- **스펙과 구현체의 `observe()` 재호출 괴리**: 스펙은 이미 관찰 중인 요소에 `observe()`를 다시 호출하면 내부적으로 `unobserve()` 후 초기 알림을 재발화하도록 규정하지만, Blink·Gecko·WebKit 실제 구현체는 `mLastReportedSize`를 유지해 재발화하지 않는다(CSSWG #12902) [8].
- **외부 요인과 라이브러리 연쇄 리사이즈**: Monaco Editor(`automaticLayout: true`)나 Radix UI(`@radix-ui/react-use-size`)·Chart.js·Recharts처럼 마운트 직후 크기를 측정해 레이아웃 상태를 갱신하는 구조에서는 동일 깊이 재레이아웃이 겹쳐 루프 경고가 발생하기 쉽다 [6]. 앱 코드에 문제가 없어도 Grammarly·비밀번호 관리자·번역기 같은 브라우저 확장이 DOM을 주입·변경하면서 루프 경고를 유발할 수 있다.
- **인스턴스 난립과 메모리 누수**: 수백~수천 개 요소마다 개별 `ResizeObserver`를 생성하면 엔진 내부 추적 구조와 알림 큐가 중복되어 CPU·메모리 오버헤드가 커진다 [11]. 관찰 대상 DOM 노드 자체는 약한 참조로 다뤄지지만, 옵저버가 살아 있는 상태에서 콜백 클로저가 큰 상태나 DOM 트리를 참조하고 `disconnect()`/`unobserve()`를 누락하면 SPA에서 메모리 누수가 발생한다 [1][3].
- **대안 선택 기준**: 크기 변화에 따라 스타일·레이아웃만 바꾼다면 JavaScript 개입과 루프 위험이 없는 CSS Container Queries(`@container`)를 우선 사용하고, `ResizeObserver`는 overflow 메뉴 노드 이동·캔버스 리드로우·가상화 높이 측정처럼 JS 상태나 동작이 필요할 때만 쓴다.

### 측정 방법
- **레이아웃 스래싱 계측**: 콜백이 레이아웃 직후·페인트 직전에 동기 실행되므로 콜백 안에서 `getBoundingClientRect` 등으로 레이아웃을 읽고 바로 DOM을 쓰면 레이아웃 스래싱이 발생한다. 1,000개 이상 대량 요소 관찰 시 프레임당 15~50ms 이상 메인 스레드를 점유해 프레임 드롭을 유발할 수 있으므로, 브라우저 Performance 트레이스에서 `Update the rendering` 구간의 `ResizeObserver` 콜백 실행 시간과 강제 재레이아웃 반복 횟수를 측정한다 [2].
- **루프 경고 빈도 추적**: `window` `error` 이벤트에서 `ResizeObserver loop completed with undelivered notifications` 발생 빈도와 발생 화면을 기록해 `skippedTargets` 역류가 일어나는 컴포넌트를 식별한다 [1][6].

### 디버깅 순서
1. **깊이 역류 점검**: 관찰 대상의 `targetDepth`와 콜백이 수정하는 요소의 DOM 깊이를 비교해, 자기 자신이나 조상 요소의 크기를 바꾸는 역방향 갱신이 있는지 확인한다 [1].
2. **동기 레이아웃 읽기 제거**: 콜백 내부의 `getBoundingClientRect`·`offsetWidth` 호출을 제거하고 `entry.contentBoxSize`·`entry.borderBoxSize` 값으로 교체한다 [1][4].
3. **레이아웃 경계 분리**: 부모 컨테이너에 명시적 CSS 크기 제약을 부여해 자식의 변화가 부모로 전파되지 않게 차단하고, 차트 리사이즈처럼 연속 변화가 잦은 경우 디바운스를 적용한다. 관성적인 `requestAnimationFrame` 래핑은 1프레임(약 16ms) 깜빡임을 유발하므로 마지막 수단으로만 검토한다 [2][12].
4. **외부 확장 분리 검증**: 브라우저 확장을 비활성화한 환경에서도 동일한 루프 경고가 재현되는지 확인해 앱 코드 원인과 확장 DOM 주입 원인을 구분한다.

## 6. 다른 사람에게 설명하기

`ResizeObserver` 콜백은 HTML 이벤트 루프의 `Update the rendering` 단계에서 `requestAnimationFrame`과 스타일·레이아웃 이후, 페인트 직전에 동기 실행되므로 자식 레이아웃 변경을 같은 프레임에 깜빡임 없이 반영할 수 있다 [1][2]. 브라우저는 각 대상의 `lastReportedSizes`를 비교해 실제 크기가 변한 요소만 추린 뒤, `calculate depth for node`로 계산한 DOM 깊이가 이전보다 깊은 대상만 한 프레임 내에서 반복 전달하고 같거나 얕은 대상은 `skippedTargets`로 보류해 무한 루프를 막는다 [1]. `skippedTargets`가 남아 다음 프레임으로 이월될 때 발행되는 `window` `error` 이벤트를 `requestAnimationFrame`으로 덮어 회피하면 1프레임(약 16ms) 지연이 생기므로, 단일 공유 인스턴스·깊이 단방향 설계·CSS Container Queries 분담으로 구조적으로 해결해야 한다 [1][2][11][12].

1. `ResizeObserver` 콜백 내부의 DOM 수정을 `requestAnimationFrame`으로 감쌌을 때 1프레임(약 16ms) 깜빡임이 발생하는 이유를 `Update the rendering` 단계 순서로 설명할 수 있는가?
2. `ResizeObserver loop completed with undelivered notifications` 경고가 발생하는 정확한 조건을 `targetDepth`, `activeTargets`, `skippedTargets`의 관계로 설명할 수 있는가?
3. 수백 개 이상의 요소나 HiDPI `<canvas>`를 관찰할 때 개별 옵저버 생성이나 `getBoundingClientRect()` 대신 단일 공유 인스턴스와 `device-pixel-content-box` 폴백 패턴을 써야 하는 이유는 무엇인가?

## 핵심 낱말

- `Update the rendering` — HTML 이벤트 루프에서 `requestAnimationFrame`, 스타일·레이아웃, `ResizeObserver`, `IntersectionObserver`, 페인트를 정해진 순서로 실행하는 렌더링 갱신 단계 (다시)
- `requestAnimationFrame` — `Update the rendering` 단계에서 스타일·레이아웃과 `ResizeObserver` 실행보다 먼저 호출되는 다음 프레임 예약 콜백 API (다시)
- `ResizeObservation` — `ResizeObserver`가 개별 관찰 대상 요소의 `observedBox` 옵션과 직전 보고 크기를 추적하기 위해 유지하는 내부 관찰 레코드
- `lastReportedSizes` — `ResizeObservation`이 직전에 콜백으로 전달했던 박스 크기를 저장해 현재 크기와의 변화 여부를 판정하는 내부 슬롯
- `calculate depth for node` — 요소의 flattened DOM 트리 루트로부터의 중첩 깊이를 계산해 한 프레임 내 리사이즈 알림 전달 순서를 제어하는 스펙 알고리즘
- `skippedTargets` — 현재 깊이보다 얕거나 같은 깊이의 크기 변화라 현재 프레임 전달에서 보류된 대상 목록으로, 남아 있으면 루프 에러 이벤트를 유발한다
- `device-pixel-content-box` — 브라우저 서브픽셀 스내핑이 반영된 물리 디바이스 픽셀(정수) 기준의 콘텐츠 박스 크기를 관찰하는 박스 옵션
- `last remembered size` — `content-visibility: auto`와 `contain-intrinsic-size: auto` 조합에서 요소가 화면 밖으로 나가기 전 `ResizeObserver` 평가 시점에 기록해 두는 실제 렌더 크기

## 참고 자료

1. [W3C CSSWG — Resize Observer Specification](https://drafts.csswg.org/resize-observer/)
2. [WHATWG — HTML Living Standard: Update the rendering](https://html.spec.whatwg.org/multipage/webappapis.html#update-the-rendering)
3. [MDN Web Docs — ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)
4. [MDN Web Docs — ResizeObserverEntry: devicePixelContentBoxSize property](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/devicePixelContentBoxSize)
5. [web.dev — Pixel-perfect rendering with device-pixel-content-box](https://web.dev/articles/device-pixel-content-box)
6. [Chromium Source (Blink) — LocalFrameView::NotifyResizeObservers](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/core/frame/local_frame_view.cc)
7. [WebKit Bugzilla #219005 — Implement ResizeObserver's devicePixelContentBox](https://bugs.webkit.org/show_bug.cgi?id=219005)
8. [W3C CSSWG #12902 — [resize-observer] In shipping browsers, observe() doesn't call unobserve()](https://github.com/w3c/csswg-drafts/issues/12902)
9. [W3C CSSWG #12608 — [resize-observer] Add option to skip firing on observe](https://github.com/w3c/csswg-drafts/issues/12608)
10. [W3C CSSWG #12473 — [resize-observer] Add ResizeObserverInit delay?](https://github.com/w3c/csswg-drafts/issues/12473)
11. [WICG/resize-observer #59 — one vs multiple ResizeObserver(s) performance](https://github.com/WICG/resize-observer/issues/59)
12. [TanStack Virtual Docs — Virtualizer API (useAnimationFrameWithResizeObserver)](https://tanstack.com/virtual/latest/docs/api/virtualizer)
13. [Floating UI Docs — autoUpdate](https://floating-ui.com/docs/autoUpdate)
14. [W3C CSSWG — CSS Sizing Module Level 4 (contain-intrinsic-size & last remembered size)](https://drafts.csswg.org/css-sizing-4/)

조사: 2026-12-21

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
