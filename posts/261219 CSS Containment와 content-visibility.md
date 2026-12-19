# 261219 CSS Containment와 content-visibility

> 화면 밖 DOM 하위 트리의 스타일·레이아웃·페인트 연산을 선언적으로 생략하는 CSS 최적화 표준 · 분야: 브라우저 동작(렌더링 · 이벤트 루프) · Baseline: Newly available · 읽는 시간 약 8분

## 1. 왜 쓰는가

긴 피드나 대규모 목록을 처음 불러오거나 DOM 일부를 갱신할 때 초기 렌더링과 상호작용 지연(INP)이 급증하는 원인은 브라우저가 화면 밖(off-screen) 하위 트리까지 모두 스타일 계산·레이아웃·페인트를 수행하기 때문이다 [4][7]. 웹 문서 구조상 한 노드의 크기나 스타일 변경이 문서 전체 레이아웃에 파급될 수 있으므로, 브라우저는 보수적으로 전체 트리를 계산해 메인 스레드를 길게 점유한다 [4][7].

실제 벤치마크는 이 비용의 크기를 수치로 보여준다. web.dev의 장문 페이지 테스트에서 하단 섹션에 `content-visibility: auto`를 적용하자 초기 렌더링 시간이 232ms에서 30ms로 줄어 7배 빨라졌다 [7][10]. Mastodon 인스턴스의 커스텀 이모지 19,000여 개(DOM 노드 약 40,000개)를 렌더링할 때 1초 이상 멈추던 `emoji-picker-element`에서도 격리 테스트 렌더링 작업 중앙값이 약 42ms에서 약 20ms로 절반 가까이 감소했다 [10]. CSS Containment와 `content-visibility`는 DOM 노드를 제거하지 않고도 특정 하위 트리의 영향을 외부와 격리해 불필요한 렌더링 파이프라인 단계를 건너뛰기 위해 도입되었다 [1][4].

## 2. 핵심 개념

W3C CSS Containment Module Level 2는 하위 트리의 독립성을 선언하는 `contain`과 렌더링 생략을 제어하는 `content-visibility`를 정의한다 [1][4]. `contain`은 `size`, `layout`, `paint`, `style` 네 가지 격리 축과 단축값 `content`(`layout paint`), `strict`(`size layout paint`)를 제공한다 [1][4]. 이때 `layout` 또는 `paint` 격리가 적용되면 새로운 Containing Block과 Stacking Context가 생성되어 내부 `position: absolute`뿐 아니라 `position: fixed` 자손까지 뷰포트 대신 해당 격리 요소를 기준으로 배치되고 `z-index` 범위가 컨테이너 내부로 제한된다 [1][4].

![CSS Containment 4가지 격리 축과 단축값 구조](assets/261219-containment-axes.svg)

`content-visibility`는 세 가지 값을 갖는다 [1][3]. `visible`은 기본 렌더링을 유지한다. `hidden`은 렌더링을 무조건 생략하고 접근성 트리와 페이지 내 찾기에서 제외하지만, `display: none`과 달리 직전 렌더링 상태를 보존한다 [1][3]. `auto`는 `layout`·`style`·`paint` 격리를 기본 적용한 상태에서 요소가 사용자와 무관할 때(`not relevant to the user`) `size` 격리까지 추가해 하위 트리의 스타일·레이아웃·페인트를 건너뛴다 [1][3].

![content-visibility auto의 뷰포트 기준 렌더링 생략과 크기 유지 구조](assets/261219-content-visibility-viewport.svg)

스펙에서 `relevant to the user`는 다음 네 조건 중 하나를 만족할 때 성립한다 [1][3].

1. 요소가 뷰포트와 교차하거나 브라우저가 정한 근접 마진 이내에 있는 경우(`IntersectionObserver`의 `rootMargin`과 유사한 개념이지만 마진 크기는 브라우저가 내부적으로 결정한다) [1][3].
2. 하위 트리에 포커스가 있는 경우 [1][3].
3. 텍스트 선택(selection)이 포함된 경우 [1][3].
4. 열려 있는 `<dialog>`나 전체 화면 요소처럼 top layer에 배치된 경우 [1][3].

렌더링이 생략되면 `size` 격리 때문에 요소 높이가 0px로 접혀 스크롤바 튐과 CLS가 발생한다 [3][5][7]. 이를 막기 위해 CSS Box Sizing Module Level 4의 `contain-intrinsic-size: auto <length>`를 함께 지정한다 [2][5]. 미렌더링 상태에서는 `<length>`를 임시 크기로 쓰고, 한 번 렌더링된 뒤에는 실제 크기를 `last remembered size`로 기록해 다시 화면 밖으로 나갔을 때도 높이를 유지한다 [2][5].

## 3. 동작 원리

`content-visibility: auto`의 생략 여부 판정, `last remembered size` 기록, 상태 변경 이벤트 전달은 브라우저 렌더링 루프(`Update the rendering`)와 연동되어 실행된다 [1][2].

```diagram
종류: 시퀀스
[사용자 입력]
[렌더링 엔진]
[ResizeObserver]
[애플리케이션 JS]

== 1. 초기 로드 및 화면 밖 배치 ==
렌더링 엔진 -> 렌더링 엔진 : relevant 조건 미충족 확인 후 size 격리 추가
렌더링 엔진 -> 렌더링 엔진 : Style Layout Paint 생략 및 임시 크기 적용

== 2. 뷰포트 근접 및 렌더링 재개 ==
사용자 입력 -> 렌더링 엔진 : 스크롤 이동 또는 포커스 및 Ctrl+F 탐색
렌더링 엔진 -> 렌더링 엔진 : relevant 충족 판정 및 하위 트리 렌더링 수행
렌더링 엔진 -> ResizeObserver : Update the rendering 단계에서 크기 측정
ResizeObserver --> 렌더링 엔진 : last remembered size 기록
렌더링 엔진 --> 애플리케이션 JS : contentvisibilityautostatechange 전달 (skipped false)
애플리케이션 JS -> 애플리케이션 JS : canvas 드로잉 및 애니메이션 재개

== 3. 화면 밖 이탈 ==
사용자 입력 -> 렌더링 엔진 : 뷰포트와 근접 마진 이탈
렌더링 엔진 -> 렌더링 엔진 : last remembered size 유지 및 렌더링 생략 복귀
렌더링 엔진 --> 애플리케이션 JS : contentvisibilityautostatechange 전달 (skipped true)
애플리케이션 JS -> 애플리케이션 JS : 백그라운드 폴링 및 애니메이션 일시 중지
```

스펙상 `contain-intrinsic-size: auto <length>`의 `last remembered size`는 HTML 렌더링 루프에서 `ResizeObserver` 알림을 전달하는 시점에 측정된 실제 크기로 갱신된다 [2][5]. 또한 `content-visibility: auto`로 생략된 하위 트리는 DOM, 접근성 트리, 페이지 내 찾기(`Ctrl+F`/`Cmd+F`), 탭 순서에 남아 있으므로 사용자가 검색하거나 포커스를 이동하면 브라우저가 자동으로 렌더링을 재개한다 [1][3].

렌더링 생략 상태가 바뀔 때마다 해당 요소에서 `contentvisibilityautostatechange` 이벤트가 발생하며, `ContentVisibilityAutoStateChangeEvent`의 `skipped` 불리언 속성으로 현재 생략 여부를 판별할 수 있다 [1][6]. 반대로 Chromium 내부의 display locking으로 잠긴 하위 트리 요소에 JS가 `getBoundingClientRect()`나 `offsetHeight`를 호출하면, 브라우저가 최신 기하학 값을 돌려주기 위해 동기적으로 스타일·레이아웃을 강제 계산(`forced synchronous layout`)하므로 생략 최적화가 무력화된다 [1][11].

## 4. 기본 사용법

아래 코드는 카드 목록에 `content-visibility: auto`와 `contain-intrinsic-size: auto 500px`를 선언하고, `contentvisibilityautostatechange` 이벤트로 오프스크린 위젯의 백그라운드 루프를 중단·재개하는 완전한 실행 예시다 [3][5][6].

```js
const style = document.createElement('style');
style.textContent = `
  .feed-card {
    content-visibility: auto;
    contain-intrinsic-size: auto 500px;
  }
`;
document.head.appendChild(style);

const cards = document.querySelectorAll('.feed-card');
const timers = new WeakMap();

for (const card of cards) {
  card.addEventListener('contentvisibilityautostatechange', (event) => {
    if (event.skipped) {
      clearInterval(timers.get(card));
      timers.delete(card);
    } else if (!timers.has(card)) {
      const id = setInterval(() => {
        card.dataset.lastTick = String(Date.now());
      }, 1000);
      timers.set(card, id);
    }
  });
}
```

- 1~8행: `<style>` 요소를 생성해 `.feed-card`에 `content-visibility: auto`와 `contain-intrinsic-size: auto 500px`를 적용한다. 최초 렌더링 전에는 500px를 임시 높이로 사용하고, 한 번 그려진 뒤에는 `last remembered size`로 자동 대체한다 [3][5].
- 10~11행: 모든 카드 요소를 조회하고, 각 카드의 타이머 ID를 메모리 누수 없이 연결하기 위해 `WeakMap`을 만든다.
- 13~14행: 카드마다 `contentvisibilityautostatechange` 리스너를 등록한다. 브라우저가 렌더링 생략 상태를 전환할 때 `event.skipped` 값을 전달한다 [6].
- 15~17행: `event.skipped`가 `true`이면 카드가 화면 밖으로 나가 렌더링이 생략된 상태이므로 타이머를 정리해 메인 스레드 연산을 멈춘다 [6].
- 18~23행: `event.skipped`가 `false`이고 실행 중인 타이머가 없을 때만 폴링 작업을 시작하거나 재개한다 [6].

## 5. 실무 예시

### 사례 1: web.dev 장문 문서의 초기 렌더링 단축

- **상황**: 여러 개의 긴 섹션으로 구성된 문서에서 화면 아래쪽 섹션까지 초기 로드 시 일괄 레이아웃·페인트되며 메인 스레드가 길게 차단되었다 [7].
- **코드**: 초기 뷰포트에 보이지 않는 하단 섹션 컨테이너에 렌더링 생략과 추정 높이를 함께 부여한다 [7].

```js
const sections = document.querySelectorAll('article > section');
sections.forEach((section, index) => {
  if (index >= 2) {
    section.style.contentVisibility = 'auto';
    section.style.containIntrinsicSize = 'auto 1000px';
  }
});
```

- 1~2행: 문서 내 모든 섹션을 순회한다.
- 3~6행: 초기 화면에 노출되는 상단 2개 섹션(`index < 2`)은 제외하고, 하단 섹션에만 `content-visibility: auto`와 임시 높이 `auto 1000px`를 설정한다 [7].
- **결과**: web.dev 공식 벤치마크에서 초기 렌더링 비용이 232ms에서 30ms로 줄어 약 7배의 성능 향상을 기록했다 [7][10].
- **주의점**: 초기 뷰포트(above-the-fold) 영역에 적용하면 바로 그려야 할 요소에 격리 평가 비용만 추가되어 LCP에 불리하며, `contain-intrinsic-size`를 생략하면 스크롤 시 높이가 0px에서 급변해 CLS가 발생한다 [5][7].

### 사례 2: Nolan Lawson의 `emoji-picker-element` 대규모 DOM 완화

- **상황**: 2024년 9월 분석에서 Mastodon/Fediverse 인스턴스의 커스텀 이모지 19,000여 개(DOM 노드 약 40,000개)를 렌더링할 때 브라우저가 1초 이상 멈추는 병목이 발생했다 [10]. 가상화로 노드를 제거하면 ARIA 구조 유지가 복잡해지는 제약이 있었다 [10].
- **코드**: 이모지 카테고리 그룹 단위에 렌더링 생략을 적용해 ARIA 트리를 유지하면서 오프스크린 그룹의 페인트·레이아웃을 건너뛴다 [10].

```js
const groupStyle = document.createElement('style');
groupStyle.textContent = `
  .emoji-group {
    content-visibility: auto;
    contain-intrinsic-size: auto 320px;
  }
`;
document.head.appendChild(groupStyle);
```

- 1~8행: 개별 버튼이 아니라 카테고리 그룹 컨테이너(`.emoji-group`)에 규칙을 적용해 그룹 단위로 스타일·레이아웃 계산을 생략한다 [10].
- **결과**: ARIA 구조를 유지한 채 격리 테스트 기준 렌더링 작업 중앙값을 약 42ms에서 약 20ms로 절반 가까이 줄였다 [10].
- **주의점**: 수만 개 규모에서는 DOM 노드 약 40,000개 자체와 메모리가 그대로 남아 완전한 리스트 가상화 대비 한계가 확인되었다 [10].

### 사례 3: DebugBear 블로그 카드 목록 최적화

- **상황**: 긴 블로그 카드 목록에서 상단 카드가 먼저 그려져야 하는데 하단 카드 렌더링이 초기 활동을 지연시켰다 [11].
- **코드**: `:nth-child(n + 10)` 선택자로 상단 9개 카드를 제외하고 10번째 카드부터만 `content-visibility: auto`를 적용한다 [11].

```js
const listStyle = document.createElement('style');
listStyle.textContent = `
  .blog-post:nth-child(n + 10) {
    content-visibility: auto;
    contain-intrinsic-size: auto 600px;
  }
`;
document.head.appendChild(listStyle);
```

- 1~8행: 초기 뷰포트에 들어오는 상위 9개 항목은 즉시 렌더링하고, 10번째 이후 카드만 렌더링 생략과 `auto 600px` 플레이스홀더를 적용한다 [11].
- **결과**: Chrome DevTools 측정 기준 렌더링 활동 시간이 약 50% 감소했다 [11].
- **주의점**: 카드 내부 요소의 높이를 스크롤 이벤트에서 `offsetHeight`로 읽는 스크립트가 있으면 강제 동기 레이아웃이 발동해 최적화 효과가 사라진다 [11].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| CSS 두 줄(`content-visibility: auto`, `contain-intrinsic-size`)만으로 초기 스타일·레이아웃·페인트 비용을 수 배 줄여 INP와 LCP를 개선한다 [3][7]. | DOM 노드와 JS 프레임워크 컴포넌트 상태는 메모리에 그대로 상주하므로 수만 개 이상 초대형 리스트의 메모리·GC 병목은 해결하지 못한다 [10]. |
| 모든 노드가 DOM에 남아 있어 `Ctrl+F` 페이지 내 찾기, 텍스트 선택, 기본 탭 탐색, 폼 입력 상태가 별도 구현 없이 유지된다 [1][3]. | `contain-intrinsic-size`를 누락하거나 실제 높이와 추정치 오차가 크면 스크롤바 튐과 CLS가 발생한다 [5][7]. |
| `contain-intrinsic-size: auto`가 `last remembered size`를 자동 기록해 가변 높이 카드에서도 스크롤 튐을 줄인다 [2][5]. | `layout`·`paint` 격리가 새 Containing Block과 Stacking Context를 만들어 내부 `position: fixed` 기준과 `z-index`·클리핑 동작이 달라진다 [1][4]. |
| `contentvisibilityautostatechange` 이벤트로 오프스크린 `<canvas>`·애니메이션·폴링을 동기화해 CPU 소모를 줄인다 [6]. | 초기 뷰포트(above-the-fold) 요소에 적용하면 격리 평가 비용만 더해져 초기 렌더링과 LCP에 불리할 수 있다 [7][11]. |
| 점진적 향상으로 안전하게 도입할 수 있어 미지원 브라우저에서는 일반 렌더링으로 폴백된다 [3]. | 구형 Safari 18.0~18.2에서 `display: contents`/`none` 예외(18.1 수정)와 SVG 텍스트 미표시(18.3 수정) 같은 초기 구현 이슈가 있었다 [8]. |

## 7. 한계와 함정

- **성능(강제 동기 레이아웃)**: 렌더링이 생략된 하위 트리 내부 요소에서 초기화나 스크롤 핸들러가 `getBoundingClientRect()`, `offsetHeight`, `offsetWidth`를 조회하면 브라우저가 잠금을 해제하고 동기적으로 스타일·레이아웃을 강제 계산한다 [1][11]. 이로 인해 Long Animation Frames(LoAF)의 `styleAndLayoutStart` 구간과 INP가 오히려 악화된다 [11].
- **접근성(랜드마크 동기화)**: `content-visibility: auto`로 화면 밖 컨테이너가 생략될 때 스크린 리더의 `<main>`, `<nav>`, `role="region"` 같은 랜드마크나 헤딩 빠른 탐색 목록이 비동기적으로 어긋날 수 있다. 핵심 내비게이션과 주요 랜드마크 컨테이너보다는 반복 카드·댓글 목록 같은 균질한 블록에 적용해야 한다. 또한 `content-visibility: hidden`은 접근성 트리와 페이지 내 찾기에서 완전히 제외된다 [1][3].
- **경계 사례(해시 앵커와 메모리·데이터 유지)**: 아직 렌더링되지 않은 요소들의 높이가 추정치에 의존하므로 해시 앵커(`#section-id`)로 점프할 때 스크롤 위치가 미세하게 어긋날 수 있다. 또한 렌더링만 건너뛸 뿐 DOM 노드·이벤트 리스너·컴포넌트 인스턴스는 메모리에 유지되므로, 1만~10만 건 규모에서는 가상화를 병행하거나 대체해야 하며, 민감한 UI 데이터를 감추는 접근 제어 용도로는 쓸 수 없다 [1][10].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| JS 리스트 가상화(`TanStack Virtual`, `react-window`) | 수천~수만 건 이상으로 DOM 노드 수와 메모리가 병목일 때 | 높음(가상 스크롤러 통합 및 상태 관리 구현) | 뷰포트 안팎 10~30개만 마운트해 `Ctrl+F`, 네이티브 Tab 탐색, 접근성 트리, 로컬 상태를 직접 보완해야 함 |
| `display: none` | 요소를 레이아웃과 접근성 트리에서 완전히 제거해야 할 때 | 낮음(CSS 1줄) | 재표시 시 렌더링 상태를 처음부터 다시 구성함(자주 전환하는 탭 캐시에는 `content-visibility: hidden`이 유리) |
| `visibility: hidden` | 레이아웃 공간을 유지한 채 시각적 출력만 감출 때 | 낮음(CSS 1줄) | 초기 스타일·레이아웃 계산 비용을 전혀 줄이지 못함 |
| `IntersectionObserver` 수동 지연 마운트 | `rootMargin`과 `intersectionRatio`를 정밀 제어하거나 노출 추적(TrackImpression)·네트워크 요청 자체를 지연할 때 | 중간(옵저버 등록·해제 및 마운트 상태 관리) | 단순 렌더링 스킵 목적이라면 선언적 `content-visibility: auto`보다 코드량과 유지보수 비용이 큼 |

**`content-visibility: auto`를 고르지 않는 경우**: 항목이 수천~수만 개 이상이라 DOM 노드 수와 메모리 점유·GC 지연 자체가 병목이면 JS 리스트 가상화를 선택한다. 초기 뷰포트에 즉시 그려야 하는 상단 영역, 네트워크 요청이나 컴포넌트 마운트 자체를 지연해야 하는 경우, 내부에서 뷰포트 기준 `position: fixed`가 필요한 컨테이너, 주요 랜드마크 컨테이너에도 적용하지 않는다 [1][4][10].

## 9. 대비와 새로운 시도

브라우저 지원은 Chrome 85(2020년 8월), Firefox 125(2024년 4월 16일, bug 1874874로 기본 활성화), Safari 18.0(2024년 9월, 이후 18.1과 18.3에서 예외·SVG 텍스트 버그 수정)을 거쳐 Safari 26(2025년 9월 15일)과 함께 Baseline Newly available에 안착했다 [3][8][9][12]. 기반 속성 `contain`과 `contain-intrinsic-size`는 Widely available 상태다 [4][5][12].

- **`HTML hidden="until-found"`와 `beforematch` 이벤트**: 아코디언처럼 평소 접힌 영역에 `content-visibility` 기반 렌더링 스킵을 적용하되, `Ctrl+F`나 URL 텍스트 프래그먼트 탐색 시 자동으로 펼치는 표준 확장이다. Chrome 102+와 Firefox 148+에서 지원되나 Safari 지원은 아직 제한적이며, 스크린 리더 검색 시 `beforematch`가 일관되게 발동하지 않는 한계가 있어 `aria-expanded` 동기화와 폴백이 필요하다.
- **단일 축 크기 격리와 컨테이너 쿼리 재편**: CSS Containment Level 3에서 출발한 `contain: inline-size`와 컨테이너 쿼리(`container-type`, `@container`)는 W3C CSSWG 모듈 재편을 거쳐 CSS Containment Level 2 및 CSS Conditional Rules 등으로 통합·재배치되어 주요 브라우저 프로덕션 환경에서 널리 쓰이고 있다.
- **Chromium 런타임 진단**: 생략된 하위 트리에서 JS가 레이아웃 정보를 강제로 읽어 최적화를 깨뜨리는 지점을 탐지하기 위해 `WarnOnContentVisibilityRenderAccessEnabled` 같은 엔진 차원의 경고 플래그와 DevTools 프로파일링 연계가 발전하고 있다.

## 10. 다른 사람에게 설명하기

- **세 문장 요약**: `contain`과 `content-visibility: auto`는 DOM 노드를 유지한 채 화면 밖 하위 트리의 스타일·레이아웃·페인트 연산을 건너뛰어 초기 렌더링과 INP를 개선하는 CSS 표준이다. 렌더링 생략 시 높이가 0px로 접히는 CLS를 막기 위해 `contain-intrinsic-size: auto <length>`로 임시 크기와 직전 렌더링 크기(`last remembered size`)를 함께 지정하고, `contentvisibilityautostatechange`로 오프스크린 JS 작업을 제어한다. 다만 DOM 메모리는 그대로 유지되고 `getBoundingClientRect()` 조회가 강제 동기 레이아웃을 유발하므로, 수십~수백 개 카드에는 `content-visibility: auto`를, 수만 개 이상 초대형 리스트에는 JS 가상화를 선택해야 한다.
- **스스로 확인할 질문**:
  1. `content-visibility: auto`를 적용한 목록에서 `contain-intrinsic-size: auto 500px`의 `auto` 키워드를 빼고 `500px`만 쓰면 스크롤 복귀 시 어떤 동작 차이가 생기는가?
  2. 렌더링이 생략된 하위 트리 내부 요소에 스크롤 리스너가 `offsetHeight`를 호출하면 렌더링 파이프라인과 LoAF 지표에 어떤 일이 일어나는가?
  3. 30,000개 항목을 가진 테이블에서 `content-visibility: auto`만으로 해결되지 않는 병목은 무엇이며, JS 리스트 가상화로 전환할 때 추가로 구현해야 하는 기능은 무엇인가?

## 핵심 낱말

- `CSS Containment` — 특정 DOM 하위 트리의 크기·레이아웃·페인트·스타일 영향을 외부 문서와 격리하는 CSS 최적화 메커니즘
- `content-visibility` — 요소가 사용자와 무관할 때 하위 트리의 스타일·레이아웃·페인트 렌더링을 건너뛰게 하는 CSS 속성
- `contain-intrinsic-size` — 크기 격리·렌더링 생략 시 요소가 0px로 접히지 않도록 임시 크기와 기억 크기를 지정해 CLS를 막는 CSS 속성
- `last remembered size` — `contain-intrinsic-size: auto`가 `ResizeObserver` 전달 시점에 기록해 두었다가 오프스크린 복귀 시 재사용하는 직전 렌더링 크기
- `relevant to the user` — 뷰포트 근접·포커스·선택·top layer 포함 여부로 `content-visibility: auto`의 렌더링 생략 해제 시점을 정하는 스펙 기준
- `contentvisibilityautostatechange` — `content-visibility: auto` 요소의 렌더링 생략(`skipped`) 상태 전환 시 발생해 백그라운드 JS 작업을 제어하는 이벤트
- `rootMargin` — `IntersectionObserver`에서 교차 판정 기준 뷰포트 경계를 확장하거나 축소하는 여백 설정 (다시)
- `styleAndLayoutStart` — Long Animation Frames(LoAF)에서 스타일 계산과 레이아웃 재계산이 시작되는 시점으로, 강제 동기 레이아웃 발생 시 이 구간이 길어진다 (다시)

## 참고 자료

1. [W3C — CSS Containment Module Level 2](https://www.w3.org/TR/css-contain-2/)
2. [W3C — CSS Box Sizing Module Level 4](https://www.w3.org/TR/css-sizing-4/)
3. [MDN Web Docs — content-visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility)
4. [MDN Web Docs — contain](https://developer.mozilla.org/en-US/docs/Web/CSS/contain)
5. [MDN Web Docs — contain-intrinsic-size](https://developer.mozilla.org/en-US/docs/Web/CSS/contain-intrinsic-size)
6. [MDN Web Docs — Element: contentvisibilityautostatechange event](https://developer.mozilla.org/en-US/docs/Web/API/Element/contentvisibilityautostatechange_event)
7. [web.dev — content-visibility: the new CSS property that boosts your rendering performance](https://web.dev/articles/content-visibility)
8. [WebKit Blog — WebKit Features in Safari 18.0](https://webkit.org/blog/15865/webkit-features-in-safari-18-0/)
9. [MDN Web Docs — Firefox 125 for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/125)
10. [Nolan Lawson — Improving rendering performance with CSS content-visibility](https://nolanlawson.com/2024/09/18/improving-rendering-performance-with-css-content-visibility/)
11. [DebugBear — Using content-visibility to Improve Rendering Performance](https://www.debugbear.com/blog/content-visibility-css-property)
12. [webstatus.dev — Web Platform Dashboard (content-visibility)](https://webstatus.dev/)

조사: 2026-12-19

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
