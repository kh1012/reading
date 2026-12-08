# 261208 MutationObserver

> DOM 구조·속성·텍스트 변경을 마이크로태스크 단위로 모아 비동기 전달하는 브라우저 표준 관찰 API · 분야: 관찰 · 측정(Observer · 노출 추적) · Baseline: Widely available · 읽는 시간 약 8분

## 1. 왜 쓰는가

동적 웹 애플리케이션에서 DOM 변경을 추적해야 하는 상황은 많다. SPA 라우트 전환 뒤 뒤늦게 렌더링되는 요소에 노출 추적을 붙이거나 [12], 세션 리플레이 SDK가 화면 변경분을 수집하거나 [15], 테스트 유틸리티가 DOM 갱신 시점에 맞춰 단언문을 재실행하는 작업이 대표적이다.

`MutationObserver` 이전에는 레거시 `Mutation Events`(`DOMNodeInserted`, `DOMSubtreeModified` 등)를 사용했다 [1][6]. 그러나 `Mutation Events`는 DOM이 바뀔 때마다 콜백을 동기적으로 즉시 실행했기 때문에 브라우저의 렌더링 최적화를 막았고, 콜백 안에서 DOM을 수정할 때 재귀 충돌을 일으켰다 [1][6]. 이로 인해 2011년 W3C에서 deprecated되었고 2024년 7월 Chrome 127에서 완전히 제거되었다 [1][6]. 대안으로 `setInterval` 기반 폴링을 쓰면 변경이 없는 구간에도 CPU를 소모하고 주기 사이에 사라진 중간 변경을 놓친다. `MutationObserver`는 한 실행 블록에서 발생한 여러 DOM 변경을 큐에 모았다가 마이크로태스크 체크포인트에서 배열로 한 번에 전달해 이 문제를 해결한다 [2][5]. 2015년 7월부터 Chrome(v26 표준, v18+ 포함)·Firefox(v14+)·Safari(v7+, v6+ 포함)·Edge(v12+) 및 모바일 브라우저 전반(전 세계 약 97.5%)에서 지원되는 안정 표준이다 [1].

## 2. 핵심 개념

`MutationObserver`의 핵심 구조는 동기 변경의 누적과 마이크로태스크 단위의 일괄 전달이다 [5].

![MutationObserver 큐잉과 배치 전달 구조](assets/261208-mutation-batch-queue.svg)

![브라우저 프레임 타임라인 내 Observer 실행 시점](assets/261208-observer-frame-timeline.svg)

- `MutationRecord`: 단일 DOM 변경의 유형(`childList`, `attributes`, `characterData`), 대상 노드(`target`), 추가·제거된 노드 목록, 변경 전 값(`oldValue`)을 담는 객체다 [2][5].
- `entries`: 콜백의 첫 번째 인자(`entries` 또는 `mutationList`)로 전달되는 `MutationRecord[]` 배열이다 [5][12]. `observe()` 호출 동안 계속 커지는 누적 리스트나 sentinel 노드가 아니라, 해당 배치 주기 동안 쌓인 변경 기록의 사본이다 [5][12].
- `microtask`: 현재 스크립트 실행(Task)이 끝난 직후 비워지는 고우선순위 큐다 [5][13]. `requestAnimationFrame`과 스타일·레이아웃·페인트보다 먼저 실행된다 [13].
- `subtree`: 지정한 `target` 노드뿐 아니라 모든 하위 자손 노드까지 관찰 범위를 확장하는 옵션이다 [3].
- `attributeFilter`: 감시할 속성 이름 문자열 배열을 지정해 브라우저 네이티브 엔진 단계에서 지정 외 속성 변경을 걸러내는 옵션이다 [3].
- `takeRecords`: 대기 큐에 남아 아직 콜백에 전달되지 않은 `MutationRecord[]`를 즉시 꺼내 반환하고 큐를 비우는 메서드다 [2][4].

## 3. 동작 원리

WHATWG DOM 표준 4.3절에 따르면 `MutationObserver`는 변경 적재와 단일 마이크로태스크 예약 두 단계로 동작한다 [2][5]. 관찰 중인 트리에서 변경이 일어나면 브라우저는 `MutationRecord`를 옵저버 큐에 추가한 뒤 `queue a mutation observer microtask` 알고리즘을 실행한다 [2][5]. 이 알고리즘은 `mutation observer microtask queued` 플래그가 이미 `true`이면 새 마이크로태스크를 예약하지 않아, 반복문 안에서 노드를 수백 개 수정해도 큐가 범람하지 않는다 [2][5].

현재 스크립트 실행 스택이 끝나고 마이크로태스크 체크포인트에 도달하면 `notify mutation observers`가 플래그를 초기화하고 옵저버를 생성 순서(`creation index`) 오름차순으로 순회한다 [5]. 각 옵저버 큐의 사본(`entries`)을 콜백에 넘기고 원본 큐를 비운다 [5]. 이 콜백은 마이크로태스크 큐에서 돌므로 `requestAnimationFrame`·스타일·레이아웃·페인트 이전에 실행된다 [13]. 반면 `ResizeObserver`는 레이아웃 후·페인트 전 렌더링 단계에서, `IntersectionObserver`는 페인트 이후 태스크에서 실행된다 [13].

```diagram
종류: 시퀀스
[스크립트]
[DOM]
[옵저버 큐]
[콜백]
== 동기 Task 구간 ==
스크립트 -> DOM : 노드 추가 및 속성 변경
DOM -> 옵저버 큐 : MutationRecord 적재
옵저버 큐 -> 옵저버 큐 : microtask queued 확인 후 1회 예약
== 마이크로태스크 체크포인트 ==
옵저버 큐 --> 콜백 : creation index 순 entries 전달 후 큐 비움
콜백 -> 콜백 : 배치 변경 기록 처리
== 렌더링 단계 ==
DOM -> DOM : rAF와 레이아웃 및 페인트 진행
```

옵션 검증과 메모리 규칙도 스펙에 명시돼 있다. `observe(target, options)`를 호출할 때 `childList`, `attributes`, `characterData` 중 하나 이상이 `true`여야 하며 모두 생략하거나 `false`면 `TypeError`가 발생한다 [3]. 단 `attributeFilter`나 `attributeOldValue`를 지정하면 `attributes` 기본값은 `true`가 되고, `characterDataOldValue`를 지정하면 `characterData` 기본값은 `true`가 된다 [3]. 이미 감시 중인 같은 `target`에 `observe()`를 다시 호출하면 옵션이 병합되거나 중복 등록되지 않고 새 `options`로 교체된다 [11]. 가비지 컬렉션 규칙상 노드는 등록된 옵저버를 강참조하지만 옵저버는 타겟 노드를 약참조하므로 등록 자체만으로는 분리된 노드의 GC를 막지 않는다 [7]. 또한 감시 트리에서 하위 노드가 제거될 때 직후 변경이 누락되지 않도록 `transient registered observers`가 임시 등록되었다가 다음 알림 직후 정리된다 [7][8].

## 4. 기본 사용법

다음 코드는 목록 컨테이너의 자식 추가와 특정 속성 변경만 추려 관찰하고, 연결 해제 직전 미처리 기록을 회수하는 기본 패턴이다 [2][3][4][11].

```js
const target = document.getElementById('feed');

const observer = new MutationObserver((entries) => {
  for (const record of entries) {
    if (record.type === 'childList') {
      console.log('추가된 노드 수:', record.addedNodes.length);
    } else if (record.type === 'attributes') {
      console.log('속성 변경:', record.attributeName, '이전 값:', record.oldValue);
    }
  }
});

observer.observe(target, {
  childList: true,
  subtree: true,
  attributeFilter: ['data-state'],
  attributeOldValue: true,
});

// 관찰 중단 직전 아직 콜백에 전달되지 않은 변경 회수
const pending = observer.takeRecords();
if (pending.length > 0) {
  console.log('잔여 기록 수:', pending.length);
}
observer.disconnect();
```

- `new MutationObserver((entries) => ...)`: 마이크로태스크 체크포인트마다 해당 주기의 `MutationRecord[]` 스냅샷 배열 `entries`를 받을 콜백을 등록한다 [5][12].
- `record.type` 분기: `childList`일 때 `addedNodes`와 `removedNodes`를 읽고, `attributes`일 때 `attributeName`과 `oldValue`를 읽는다 [2][5].
- `observer.observe(target, { ... })`: `childList`와 `subtree`로 하위 자손의 구조 변경을 감시한다 [3]. `attributeFilter: ['data-state']`를 지정해 `attributes: true`를 명시하지 않아도 속성 감시가 켜지며, 지정 외 속성 변경은 브라우저 엔진 단계에서 제외된다 [3]. `attributeOldValue: true`는 변경 전 속성 값을 `record.oldValue`에 남긴다 [3].
- `observer.takeRecords()`와 `observer.disconnect()`: `disconnect()` 전에 `takeRecords()`를 호출해 큐에 대기 중이던 마지막 변경을 누락 없이 꺼낸 뒤 관찰을 종료한다 [2][4].

## 5. 실무 예시

### 사례 1. 동적 SPA 노출 추적 (TrackImpression)

- **상황**: SPA에서 비동기 데이터 응답이나 라우트 전환 뒤 추가되는 배너·카드는 초기 마운트 시점에 `IntersectionObserver`에 등록되지 않아 노출 집계가 빠진다 [12].
- **코드**:

```js
const trackSelector = '[data-impression-id]';

const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (!entry.isIntersecting) continue;
    const id = entry.target.dataset.impressionId;
    navigator.sendBeacon('/impressions', JSON.stringify({ id }));
    io.unobserve(entry.target);
  }
}, { threshold: 0.5 });

const mo = new MutationObserver((entries) => {
  for (const record of entries) {
    for (const node of record.addedNodes) {
      if (node.nodeType !== Node.ELEMENT_NODE) continue;
      if (node.matches(trackSelector)) io.observe(node);
      node.querySelectorAll(trackSelector).forEach((el) => io.observe(el));
    }
    for (const node of record.removedNodes) {
      if (node.nodeType !== Node.ELEMENT_NODE) continue;
      if (node.matches(trackSelector)) io.unobserve(node);
    }
  }
});

mo.observe(document.getElementById('app'), { childList: true, subtree: true });
```

- **결과**: 동적 렌더링으로 나중에 붙은 노드도 `IntersectionObserver.observe()`에 자동 등록되어 `threshold`와 `isIntersecting` 기준으로 노출을 측정한다 [12].
- **주의점**: `MutationObserver` 콜백에서 매번 `document.querySelectorAll`을 실행하면 마이크로태스크 단계에서 메인 스레드를 점유하므로, `record.addedNodes`의 `Element` 노드만 좁혀 검사해야 한다 [13].

### 사례 2. 세션 리플레이 SDK (Sentry Session Replay · rrweb)

- **상황**: Sentry Session Replay와 `rrweb`은 주기적 DOM 스캔 대신 `MutationObserver`로 증분 DOM 변경을 기록한다 [15][16].
- **코드**:

```js
const MUTATION_BREADCRUMB_LIMIT = 750;
const MUTATION_LIMIT = 10000;
let accumulatedNodes = 0;

const replayObserver = new MutationObserver((entries, obs) => {
  let batchCount = 0;
  for (const record of entries) {
    batchCount += record.addedNodes.length + record.removedNodes.length + 1;
  }
  accumulatedNodes += batchCount;

  if (batchCount >= MUTATION_BREADCRUMB_LIMIT) {
    console.warn('대량 DOM 변경 경고:', batchCount);
  }
  if (accumulatedNodes > MUTATION_LIMIT) {
    obs.disconnect();
    console.error('변경 상한 초과로 리플레이 녹화 중단');
  }
});

replayObserver.observe(document.body, {
  childList: true,
  subtree: true,
  attributes: true,
  characterData: true,
});
```

- **결과**: Sentry 공개 벤치마크에서 네이티브 `MutationObserver` 콜백 자체의 실행 비용은 p95/p99 기준 `0.1ms~2ms`로 작다 [15]. 그러나 콜백 내부에서 대량 DOM을 순회·직렬화하면 상호작용량에 따라 TBT가 약 `100ms~373ms` 증가하거나 수 초간 메인 스레드가 멈출 수 있다 [15]. 이를 막기 위해 Sentry는 `mutationBreadcrumbLimit`(기본 750노드 경고)과 `mutationLimit`(기본 10,000노드 초과 시 녹화 중단) 상한을 둔다 [15][16].
- **주의점**: 대규모 리스트 교체나 외부 스크립트가 한꺼번에 노드를 바꿀 때 직렬화 비용이 급증하므로 노드 수 상한 제어와 불필요한 속성 필터링이 필요하다 [15][16].

### 사례 3. 테스트 유틸리티와 에디터 보조 감시

- **상황**: `@testing-library/dom`의 `waitFor`는 고정 인터벌 폴링에만 의존하지 않고 `document.body` 변경 시 검증 콜백을 즉시 재실행해 대기 지연을 줄인다. 반면 `CodeMirror v6`, `ProseMirror`, `Lexical` 같은 에디터는 핵심 타이핑 입력을 `beforeinput`/`input`으로 처리하고, `MutationObserver`는 브라우저 확장 프로그램이나 비밀번호 관리자가 편집 DOM을 외부에서 수정하는 경우만 감지하는 보조 수단으로 쓴다.
- **코드**:

```js
function waitForDomCondition(checkFn, timeoutMs = 1000) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      observer.disconnect();
      reject(new Error('조건 미충족 타임아웃'));
    }, timeoutMs);

    const runCheck = () => {
      try {
        const result = checkFn();
        clearTimeout(timer);
        observer.disconnect();
        resolve(result);
      } catch {}
    };

    const observer = new MutationObserver(runCheck);
    observer.observe(document.body, { childList: true, subtree: true, attributes: true });
    runCheck();
  });
}
```

- **결과**: 고정 폴링 주기를 끝까지 기다리지 않고 DOM 갱신 직후 마이크로태스크 시점에 검증을 다시 실행해 테스트 대기 시간을 단축한다.
- **주의점**: 리치 텍스트 에디터에서 타이핑 입력 자체를 `MutationObserver`로 처리하면 마이크로태스크 지연과 브라우저 편차가 생기므로 주력 입력 파이프라인은 `beforeinput`/`input` 이벤트를 사용해야 한다.

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| 동기 블록 내 다수 DOM 변경을 `MutationRecord[]` 1회 배치로 전달해 반복 실행과 레이아웃 스래싱을 줄인다 [5] | 콜백이 마이크로태스크로 실행되어 무거운 순회(`querySelectorAll`)·직렬화·레이아웃 읽기 시 TBT와 INP를 악화시킨다 [13][15] |
| `attributeFilter` 지정 시 JS 콜백 이전 브라우저 네이티브 C++ 엔진 단계에서 불필요한 속성 알림을 거른다 [3] | `document.body` 같은 넓은 범위에 `subtree: true`를 걸고 `attributeFilter`를 빼면 레코드가 대량 발생해 CPU·메모리 부담이 커진다 [3][15] |
| `takeRecords()`로 `disconnect()` 직전 잔여 변경을 누락 없이 회수하거나 자체 변경 기록을 폐기할 수 있다 [2][4] | 캡슐화된 Shadow DOM 경계를 넘지 못하므로 각 `ShadowRoot`에 별도로 `observe()`를 호출해야 한다 [8] |
| 2015년 7월부터 주요 브라우저 전반(약 97.5%)이 지원하는 Baseline Widely available API여서 폴리필이 필요 없다 [1] | 사용자가 `input`·`textarea`에 입력할 때 바뀌는 `.value` DOM 프로퍼티는 감지하지 못하고 HTML 속성 변경만 감지한다 |

## 7. 한계와 함정

- **자기 변경 무한 루프와 마이크로태스크 기아**: 콜백 안에서 감시 대상 DOM을 수정하면 새 `MutationRecord`가 쌓이고 다음 마이크로태스크가 계속 예약되어, 이벤트 루프가 렌더링·입력 처리로 넘어가지 못한 채 탭이 정지한다. 수정 전 `disconnect()` 호출, 처리 완료 마킹, 또는 DOM 수정 직후 `takeRecords()`로 자체 변경 기록을 비워 루프를 끊어야 한다 [2][4].
- **메모리 누수 조건**: 스펙상 옵저버가 타겟 노드를 약참조해 등록 자체만으로는 분리된 노드의 GC를 막지 않는다 [7]. 그러나 옵저버 인스턴스나 콜백 클로저가 전역·장수 스코프에 남고 DOM 참조를 붙잡은 상태에서 `disconnect()`를 호출하지 않으면 분리된 트리가 회수되지 못할 수 있다 [7].
- **Shadow DOM 미관통과 접근성**: 라이트 DOM에 `subtree: true`를 설정해도 `ShadowRoot` 내부 변경은 보고되지 않는다 [8]. 웹 컴포넌트 내부의 동적 영역이나 상태 변화를 추적하려면 각 `ShadowRoot`마다 별도 옵저버를 붙여야 한다 [8].
- **보안·개인정보와 입력 한계**: 사용자가 폼 입력 요소에 타이핑할 때 바뀌는 것은 HTML 속성이 아니라 JS 프로퍼티(`.value`)이므로 `MutationObserver`로 키 입력이나 비밀번호 입력을 직접 가로챌 수 없다. 반대로 세션 리플레이처럼 화면 DOM 텍스트와 속성을 직렬화할 때는 렌더링된 개인정보가 전송되지 않도록 마스킹과 노드 상한(`mutationLimit`)을 함께 적용해야 한다 [15][16].
- **외부 스크립트 충돌**: 브라우저 확장 프로그램, 번역기, 광고 스크립트가 프레임워크 가상 DOM과 겹쳐 대량 노드를 변경하면 직렬화 비용이 급증할 수 있다 [15].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| `MutationObserver` | DOM 구조(`childList`), HTML 속성, 텍스트 노드 변경 감시 [3] | 콜백 자체 `0.1ms~2ms`(p95/p99), 순회·직렬화 시 TBT `100ms~373ms` 증가 가능 [15] | Shadow DOM 미관통 [8], `.value` 프로퍼티 미감지, 마이크로태스크 블로킹 위험 [13] |
| `IntersectionObserver` | 뷰포트·루트 기준 가시성과 노출(`isIntersecting`, `threshold`) 측정 [12] | 페인트 이후 태스크에서 실행되어 렌더링 차단 적음 [13] | 동적으로 추가된 노드 자동 감지 불가(`MutationObserver` 연동 필요) [12] |
| `ResizeObserver` | 요소 박스 크기 변화 감시 [13] | 레이아웃 후·페인트 전 렌더링 단계에서 실행 [13] | DOM 노드 추가·제거·속성 변경은 관측 불가 |
| `beforeinput` / `input` · `EventTarget.when()` | 에디터 핵심 타이핑, `.value` 입력 상태, 선언적 이벤트 스트림 [14] | 이벤트 발생 시점 실행(`when()`은 Chrome 135 출시) [14] | 비동기 렌더링이나 외부 스크립트에 의한 DOM 변경 감지는 불가 |
| 레거시 `Mutation Events` | 사용 불가(폐기) [1][6] | 변경마다 동기 발화로 렌더링 최적화 차단·재귀 충돌 [1][6] | 2011년 deprecated, 2024년 7월 Chrome 127에서 최종 제거 [1][6] |

요소의 가시 비율(`threshold`, `isIntersecting`)만 측정할 때는 `IntersectionObserver`를, 크기 변화만 추적할 때는 `ResizeObserver`를 고른다 [12][13]. 리치 텍스트·코드 에디터의 핵심 입력 파이프라인과 폼 `.value` 입력 추적에는 `beforeinput`/`input`/`change`를 쓰며, `MutationObserver`를 선택하지 않는다.

## 9. 대비와 새로운 시도

`Node.prototype.moveBefore()`는 노드를 DOM에서 제거했다가 다시 삽입할 때 iframe·포커스·애니메이션 상태가 초기화되는 문제를 해결하는 원자적 이동 메서드다 [9][10]. 상태를 보존한 채 DOM 트리를 재배치해 INP를 줄일 수 있으며, Chrome 133(2025년 초)과 Firefox 144(2025년 말)에 반영되었으나 Safari(WebKit Bug #281223)는 아직 미지원이라 Baseline에 도달하지 못했다 [9][10]. `MutationObserver`는 기존 코드와의 호환성을 유지하기 위해 `moveBefore()` 호출도 제거와 추가 2건의 `childList` 기록으로 보고한다 [9][10].

WICG/WHATWG DOM에서 표준화된 네이티브 `Observable` API와 `EventTarget.prototype.when()`은 Chrome 135(2025년 초)에 출시되었다 [14]. `AbortController`와 결합해 비동기 이벤트 스트림을 선언적으로 합성하는 데 초점을 맞추며, DOM 트리 변경을 마이크로태스크 배치로 기록하는 `MutationObserver`를 대체하지 않고 역할을 나눈다 [14].

## 10. 다른 사람에게 설명하기

`MutationObserver`는 과거 렌더링을 막고 재귀 충돌을 일으키던 동기식 `Mutation Events`를 대체해, DOM 구조·속성·텍스트 변경을 마이크로태스크 단위로 모아 한 번에 비동기 전달하는 브라우저 표준 API다 [1][5][6]. 콜백은 `requestAnimationFrame`과 스타일·레이아웃·페인트 이전에 실행되므로, `attributeFilter`와 노드 수 제한 없이 콜백 안에서 무거운 DOM 순회나 직렬화를 수행하면 TBT와 INP가 크게 악화된다 [3][13][15]. 따라서 동적 SPA 노출 추적의 `IntersectionObserver` 등록 보조나 상한이 제어된 세션 리플레이·테스트 유틸리티에 활용하되, 가시성·크기·사용자 타이핑은 전용 API(`IntersectionObserver`, `ResizeObserver`, `beforeinput`/`input`)에 맡기는 것이 원칙이다 [12][13][15].

- Q. `MutationObserver` 콜백의 `entries` 배열은 `observe()`를 부른 뒤 계속 쌓이는 누적 리스트인가, 아니면 한 배치 주기의 스냅샷인가?
- Q. `MutationObserver` 콜백 내부에서 감시 대상 DOM을 바로 수정하면 왜 탭이 멈추며, `takeRecords()`로 어떻게 방지할 수 있는가?
- Q. 동적 SPA 노출 추적에서 `MutationObserver`와 `IntersectionObserver`는 브라우저 프레임 타임라인의 어느 시점에 각각 실행되며 왜 역할을 나누는가?

## 핵심 낱말

- `MutationRecord` — 단일 DOM 변경의 유형, 대상 노드, 추가·제거 노드, 이전 값 등을 담는 스냅샷 객체
- `entries` — 한 마이크로태스크 배치 주기 동안 발생한 `MutationRecord`를 모아 콜백에 전달하는 배열
- `microtask` — 현재 작업(Task) 직후, `requestAnimationFrame`과 스타일·레이아웃·페인트 전에 실행되는 고우선순위 큐
- `subtree` — 지정한 `target` 노드뿐 아니라 모든 하위 자손 노드까지 관찰 범위를 확장하는 옵션
- `attributeFilter` — 지정한 속성 이름만 브라우저 네이티브 엔진 단계에서 걸러 관찰하도록 제한하는 배열 옵션
- `takeRecords` — 콜백 대기 큐에 남아 있는 `MutationRecord`를 즉시 배열로 꺼내 반환하고 큐를 비우는 메서드
- `threshold` — `IntersectionObserver`에서 교차 콜백을 실행할 대상 요소의 가시 비율 기준값 (다시)
- `isIntersecting` — `IntersectionObserverEntry`에서 대상 요소가 루트 영역과 현재 교차하고 있는지 나타내는 불리언 값 (다시)

## 참고 자료

1. [MDN Web Docs — MutationObserver 및 Baseline 상태 (Widely available)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG12xczEpB4jRMKbgBp9gyh_TdPWRtG-kDsbFOxfQcaNMzu3CNcI1r48XaOY1J2-CvGqpkzPG1QskHkyWTZ2raDg_L07fLxjqj2YJ7BtE9lGzgqPBzR12APlbx8UPW2feJgjYZTObRNM3yi3X20agWOH-T5RakrYw==)
2. [MDN Web Docs — MutationObserver.takeRecords() 및 disconnect()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH9_vtETTTTkesXbjcvwVpB5Hn3pvy99GxPVK-KLfQUzdR94EH1jW_qQNmRsf4C9yzz_9uNIgZSDgchFs8WF8ZfQDbbb8G20A_QMPjlSRUpB5exujgqtLjQZBj-4UEPydcBbhru85Vats2hSzUOCWUbFZf2rE1ov1CSwal-Nu7Xuvg2)
3. [MDN Web Docs — MutationObserver.observe() 옵션 및 TypeError 규칙](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFbq9NyT_ewBTADjDjA2xko6CyDJ0xlfV96MFeo46mCFJwzl8TncF9CFHyJCRRADsg0t_hppGrUE3qhqpHDz96nvt0OaOZwtUKBf_O2BzzdqkVx59U7gDuqoPmiuNN-5LoU46JHs0LeffGZbUwFGoYOSx5-InJS_s2hT10y)
4. [MDN Web Docs — MutationObserver.takeRecords() 폐기 및 동기 플러시 활용](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEXM1wqjcmYbGjQl1uRe71pR3BxAlLdwXFS3wExhWo_MqREykvPRrEKrS1MKGGOpMDxSB-LtlED_K18deFVZDju8BiM_GIXCxvKEQEbRd258GRukqPmegrEAT1i5b-N5cSjOho8WX_5loCELXETyiVn1i8TmQ==)
5. [WHATWG DOM Living Standard — 4.3 Mutation observers (microtask 큐잉·알림 알고리즘)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEU0r5eu7jMVk_o81Xaog8Qgce9rBITRGsWZf0jxJAWRsKrOkb6SOOgTVsZSZdULJiJNYwNmoFZSOEcUALqbhcAVQeFZMvHg8Z8Qf6tLT-StlkN)
6. [Chrome for Developers — Chrome 127 레거시 Mutation Events 제거 안내](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH_nnQkXTziViJOA6mdkvoC626rI0n9sWe1J-2sbECxhNOgTrPbT7on3QBLl3Kdhle4Qaa8AhXyj5TOJkw9B3qmdT3kuBtuhTwCkC3ZxkP3QYMSuhK2SbOWL_icUsKJZ9mf875RhXmFf78m-QPshf5npYfp)
7. [WHATWG DOM Living Standard — MutationObserver 가비지 컬렉션(강참조/약참조) 및 transient observers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG5gF39HdX8IUt2hRkd3BG3GoTEP7fcU42DX77eTwOiywPysQRaz7GeXKgVB2PNWoFf9C4tRWTigUKnR58TKE3UpGG_ZiJmYAmm94YX2QwpUDfR4aeHZ4eykKkcWek-vohGAhQdSRJ0uL_sUSWiUenk1Ic9Vji9YHpFuhRafXyVQw3JCzbFIlMk8Yz9yGq6WlU4UDMIco-n3RG6TOSWPV-tJKeRCbfUOjvZlHDa5on0W7cD)
8. [WHATWG DOM Living Standard — Transient registered observers 및 Shadow DOM 경계](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF6h19WxcMd96wBWfaowaxnDrPehYBJlTkTLmLCbfdulaVgoayjh6525-uiFTAqBPlqV92ej6wuNJdSZ1XCZb18jby3GEIMXSR-YGD7yAyhIKA=)
9. [web.dev — moveBefore() 브라우저 지원 현황 (Chrome 133, Firefox 144, Safari 미지원)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF49ETzt4R7c5ImEg3ZS42ezCnE9fc7rZIjrhyybMuO9-Zdk0nEHlM13CziePLDrqK_iq1c2BmzmYPNqGJVPW2w5PzdXi1ESprfSePAvVmtd9zpLLGtYnWqxSx3_fvFFg==)
10. [MDN / WPT — moveBefore() 시 MutationObserver 기록 동작 및 Safari WebKit Bug #281223](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFH1VEE-2j4fN7K0w2n0UtKqbvJ1k6SN1FTsAlSO3GfGf5g6JJVgGyPFtGxMbYghXCPb6sLMuVmj0KPbpqWh_ozkhCElz1GcvDtE8DfcdiMMq9hu5-90jS3WdJ4SIiyonYaRIuWRSQ2BGU-36IUYOCGED61YcmOcYI=)
11. [WHATWG DOM — 동일 target에 observe() 재호출 시 옵션 교체 규칙](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHcia8jRr1Oe1UaSEvD0rTOqBWAM4wwG2TudduxA8_WAJTU3jcfYgjdb2s73uiZ9r6fKwQ6JznYizwEiJ5KM4tdlME1zpsPqOhvWJ5CNtyZQoL6D9HqCuJXWVdtuZokQic5HTyGGlGlXqVsA4go_fD1Ox_7I_St0otdOyH2SOebqcCPm9pZZnsHXERQ9TutLUSTi61XKpuzzTil5Zw=)
12. [IntersectionObserver vs MutationObserver 배치(entries) 및 동적 SPA 노출 추적 패턴](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG42UQDd7wfwU76GbdlwT2GdaoJXKdpuaVKfqvngnpgrNOuafHeBZ38lSCFJ9p2Z11oX_SqEUxPBQWxGORm1sG2HkoHH1oEPkSyDt3PgcKEluia-17Re3DNkBf1aidCoxHbpkYVUNgvIqcI9RnrOiNpDcCPcbDDA23BaGVO616ZqT_7NnpJ65O_-1c0hCi0v70rOA7gVVjkVYU54K4D_vxYDSrh)
13. [렌더링 파이프라인 타이밍 비교 — MutationObserver(microtask) vs ResizeObserver vs IntersectionObserver vs rAF](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHtQqxPEplXF6uSnfJXjXdikRieFR8-Yc3Zp3l3Sv_gT-34eTfs_0fMPgwX9XABmhmdf4f4k40xOOarhz8hjro5GNvaeDPDBDaEJF8533dkH-hUKEPc2HV8kJWU1_muhPKcrVir-20rUiSJ1dkKGgy4xBpIX7WMJ7QIOywI_v9qENwy5WveBgCpXgsvXYghtkYexQWXkQdbegE683rxR-kpHbU=)
14. [Chrome Platform Status — Native Observable API & EventTarget.when() (Chrome 135)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG6cdFQTQbrMfNhrhb4hr62OajJJFkqejMCOdc_ZXR1A96ivAGd98wjPU46V31fEsCcxmrbEkcUL2poHZ7mpzUd8J5fx2BW7YRZN7C0IhwmOQSSpoB0C_-v9sPiVpw-ekI0jRsuu8OQ)
15. [Sentry Documentation — Session Replay 웹 오버헤드 벤치마크 및 mutationLimit (10,000노드)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFy2ONkrjRqXnx5mp_1opcABBIaaodfEF-1StrDSDx43-YRCssRuNpz_J4arZadwtk7Kv1858oQV_RH450Mtep23L7xgX1kghEK6VaDGFRtXL6aUisHsF78uBpSZP_g-W7Q8DSa_G0xiBehle2zA-PvbVBitZ4ojwjwmAvPcQ==)
16. [Sentry Session Replay — mutationBreadcrumbLimit (750) 및 mutationLimit (10000) 설정 레퍼런스](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFXdkOgFcegVNmHUJOWCBDk2U6UXr7Sy-AlCYETalhO9BM7HVymhuIlQEy1Vne-p0LyraJOd4qPTOd3KyJlSkV-_mJ5qN2O5q6h-9bbHlYj3CI0dWL_1q_I0JCW05Laei5zDO94W2AaK5JUEvc-SlqhYzN87vTsoM8ZhDO42EosNmHcxJvueEgCZriuJ0E=)
조사: 2026-12-08

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
