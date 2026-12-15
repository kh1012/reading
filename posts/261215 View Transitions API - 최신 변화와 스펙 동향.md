# 261215 View Transitions API - 최신 변화와 스펙 동향

> 다시 보기 · 관점: 최신 변화와 스펙 동향 · 처음 글: 261112 View Transitions API · 분야: DOM · 렌더링 · 읽는 시간 약 7분

## 1. 지난번 핵심

View Transitions API는 SPA의 DOM 상태 변화나 MPA 페이지 이동 시 화면 전환을 브라우저 렌더링 파이프라인 수준에서 보간하는 표준 기술이다. 수동 FLIP 계산이나 DOM 복제 없이 브라우저가 이전·신규 상태 스냅샷을 캡처해 의사 요소 트리를 구성하고, 하드웨어 가속 CSS 애니메이션으로 형태 변형과 크로스페이드를 처리한다. 2025년 10월 14일 Firefox 144 출시로 `document.startViewTransition()`, `view-transition-name`, `view-transition-class`, `:active-view-transition`을 포함한 동일 문서 전환이 Baseline Newly available에 도달했다.[1][2]

## 2. 이번 관점: 최신 변화와 스펙 동향

2025년 10월 Baseline 진입 이후 스펙과 브라우저 구현의 중심은 CSS View Transitions Module Level 2(`drafts.csswg.org/css-view-transitions-2`)로 옮겨 갔다.[7] Level 1의 `document.startViewTransition()`은 `:root` 전체를 잠가 전환 중 페이지 내 다른 클릭을 막고 동시 전환을 허용하지 않았으며, 모든 스냅샷이 평면 의사 요소 트리에 놓여 `overflow: clip`이나 `border-radius`, 3D `transform` 클리핑이 깨지는 제약이 있었다.[3][4]

브라우저 벤더는 이 제약을 단계적으로 해소하고 있다. Chrome 137은 DOM 노드 식별자에 따라 전환 이름을 자동 부여하는 `view-transition-name: match-element`를 도입해 반복적인 이름 지정 보일러플레이트를 줄였다.[2] Chrome 140은 `view-transition-group: contain`·`nearest`와 `::view-transition-group-children(...)` 의사 요소 기반의 중첩 뷰 전환 그룹을 지원해 클리핑과 3D 변형 상속 문제를 해결했고, 종료 직후 깜빡임을 막기 위해 `finished` 프라미스 콜백이 추가 프레임을 기다리지 않고 비동기로 실행되도록 타이밍을 조정했다.[2][4] 이어 2026년 Chrome 147은 `element.startViewTransition()` 기반의 요소 범위 전환(Element-Scoped View Transitions)을 정식 출시해 특정 DOM 서브트리에만 스냅샷을 한정하고, 전환 중 배경 인터랙션 유지와 다중 동시·중첩 전환, `position: fixed` 및 `[popover]` 요소와의 `z-index` 충돌 회피를 구현했다.[3] Safari도 18.0의 Level 1 지원에 이어 18.2(2024년 12월)에서 `@view-transition { navigation: auto; }` 교차 문서 전환을, 18.4에서 `view-transition-name: auto`를, 26.2에서 `document.activeViewTransition`을 추가했다.[9][13][14]

![Level 1 전역 전환과 Level 2 요소 범위·중첩 그룹 구조 비교](assets/261215-level1-vs-level2-scope.svg)

MPA에서는 프레임워크 자체 SPA 라우터로 내비게이션을 가로채는 방식 대신 `@view-transition { navigation: auto; }`와 Speculation Rules API를 결합하는 순수 웹 표준 패턴이 확산되고 있다.[12][15] 교차 문서 전환은 떠나는 문서 스냅샷 직전에 `pageswap`, 새 문서 첫 페인트 직전에 `pagereveal` 이벤트를 호출하며 `navigation.activation`으로 방향성 있는 전환 타입을 적용할 수 있다.[8][12] 여기에 `document rules`와 `eagerness`(`immediate`·`moderate`·`conservative`·`eager`)로 다음 페이지를 사전 렌더링하면 `Sec-Purpose: prefetch;prerender` 헤더와 동일 사이트 교차 출처용 `Supports-Loading-Mode` 헤더를 통해 LCP 요소가 미리 준비되고, 문서는 `document.prerendering`과 `prerenderingchange`로 부수 효과를 활성화 시점까지 지연시킨다.[12][15] 한편 프레임워크 영역에서는 React가 2025년 4월 React Labs에서 `startTransition`·`Suspense`와 연동하는 실험적 `<ViewTransition>` 컴포넌트를 공개했고, Next.js는 `experimental.viewTransition: true` 옵션으로 App Router 내비게이션 연동을 제공한다.[10][16]

## 3. 실증 사례

**1. redBus**
- 상황: 커스텀 전환 애니메이션 코드의 유지보수 부담이 컸다.[5]
- 한 일: View Transitions API 적용과 INP 최적화를 함께 수행했다.[5]
- 결과: 커스텀 애니메이션 유지보수 비용이 줄었고 매출(sales)이 7% 증가했다.[5]
- 출처: Chrome for Developers 사례 연구 [5]

**2. Tokopedia · Policybazaar · CyberAgent**
- 상황: 각각 상품 썸네일 전환(Tokopedia), 투자 상품 안내 팁 전환(Policybazaar), 블로그 목록·본문 히어로 이미지 전환(CyberAgent)에서 DOM 중첩 보일러플레이트와 수동 상태 관리 JS/CSS, 데스크톱 화면의 과도한 모션 강도가 문제였다.[5]
- 한 일: 썸네일과 안내 팁 전환에 `startViewTransition` 기반 네이티브 전환을 적용하고, 히어로 이미지 전환에는 미디어 쿼리를 추가해 데스크톱 모션 강도를 낮췄다.[5]
- 결과: Tokopedia는 DOM 중첩 보일러플레이트를, Policybazaar는 수동 상태 관리 JS/CSS를 제거했으며, CyberAgent는 참여도 개선 효과를 확인했다.[5]
- 출처: Chrome for Developers 사례 연구 [5]

**3. CoreWebVitals.io · DebugBear의 MPA 성능 벤치마크**
- 상황: MPA 전역에 `@view-transition { navigation: auto; }`를 켰을 때 기기·네트워크 조건별 LCP 영향을 검증해야 했다.[6][11]
- 한 일: 모바일 재방문(repeat mobile pageviews) RUM 데이터와 CPU 스로틀링 유무별 실험 데이터를 비교 측정했다.[6][11]
- 결과: 고사양·무스로틀링 환경에서는 LCP 차이가 약 5ms로 미미했으나, 모바일 재방문 전체 기준으로는 스냅샷·스타일 재계산 비용으로 LCP가 약 70ms 늘어났고 저사양 CPU일수록 지연 폭이 커졌다.[6]
- 출처: CoreWebVitals.io [6], DebugBear [11]

## 4. 코드로 확인하기

```js
const motionQuery = window.matchMedia('(prefers-reduced-motion: no-preference)');
async function runScopedTransition(container, updateDom) {
  if (!motionQuery.matches) return updateDom();
  const start = typeof container?.startViewTransition === 'function'
    ? () => container.startViewTransition(updateDom)
    : typeof document.startViewTransition === 'function'
      ? () => document.startViewTransition(updateDom)
      : null;
  if (!start) return updateDom();
  try {
    await start().ready;
  } catch (error) {
    if (error.name !== 'InvalidStateError') console.error(error);
  }
}
window.addEventListener('pagereveal', async (event) => {
  if (!event.viewTransition || !navigation.activation) return;
  try { await event.viewTransition.ready; } catch (error) {
    if (error.name !== 'InvalidStateError') console.error(error);
  }
});
function runAfterActivation(onActivate) {
  if (document.prerendering) document.addEventListener('prerenderingchange', onActivate, { once: true });
  else onActivate();
}
```

- 1행: `prefers-reduced-motion: no-preference` 미디어 쿼리 객체로 사용자의 모션 허용 여부를 확인한다.
- 2행: 특정 DOM 컨테이너와 상태 갱신 콜백을 받아 범위 전환을 실행하는 `runScopedTransition`을 선언한다.
- 3행: 모션 축소가 설정되어 있으면 전환 없이 `updateDom()`만 즉시 실행하고 반환한다.
- 4~8행: Chrome 147 이상의 `container.startViewTransition`을 우선 선택하고, 미지원 시 Baseline인 `document.startViewTransition`으로 폴백하며 둘 다 없으면 `null`을 둔다.[1][3]
- 9행: API 미지원 브라우저에서는 상태 갱신 콜백만 실행해 기능을 유지한다.
- 10~14행: 전환을 시작한 뒤 의사 요소 트리 생성 완료 시점인 `ready` 프라미스를 대기하고, 타임아웃 등으로 전환이 건너뛰어질 때 발생하는 `InvalidStateError` 외의 오류만 로깅한다.[8][12]
- 15~20행: 교차 문서 전환에서 새 문서 첫 페인트 직전의 `pagereveal`을 구독해 `event.viewTransition`과 `navigation.activation`을 확인하고 `InvalidStateError`를 방어한다.[8][12]
- 21~24행: `document.prerendering`이 참이면 `prerenderingchange` 시점까지 애널리틱스 등 부수 효과를 지연하고, 일반 탐색이면 즉시 호출한다.[12][15]

## 5. 실무에서 걸리는 곳

- **경계 사례**: Firefox 144 초기 구현에는 `view transition types`가 빠졌고, `element.startViewTransition()`·`view-transition-scope`·중첩 그룹은 아직 Limited availability이며 Firefox 162(2026년 12월) 등에서 `@view-transition` 확대가 진행 중이다.[1][3][7] 교차 문서 전환은 새 문서의 `blocking="render"`나 `<link rel="expect">` 대기가 TTFB·네트워크 지연을 포함해 약 4초를 넘기면 취소되며 `viewTransition.ready`가 `InvalidStateError`로 거부된다.[8][12] 또한 React `<ViewTransition>`과 Next.js `experimental.viewTransition`은 실험 단계여서 API가 바뀔 수 있다.[10][16]
- **측정 방법**: 모바일 재방문 RUM 데이터와 저사양 CPU 스로틀링 환경에서 `@view-transition { navigation: auto; }` 활성화 전후 LCP 변화를 분리 측정하고, `min-width`·기기 조건과 `@media (prefers-reduced-motion: no-preference)` 가드 적용 효과를 검증한다.[6] 사전 렌더링 연동 시에는 `Sec-Purpose: prefetch;prerender` 헤더와 `document.prerendering` 지연 여부를 함께 추적한다.[12][15]
- **디버깅 순서**: 1) Chrome 137+ DevTools Styles 패널에서 `::view-transition` 의사 요소를 직접 검사·편집해 스냅샷 영역을 확인한다.[2] 2) 클리핑이나 3D 변형이 깨지면 `view-transition-group: contain`·`nearest`와 `::view-transition-group-children(...)` 계층을 점검한다.[2][4] 3) 전환이 생략될 때는 TTFB와 `<link rel="expect">` 대기의 4초 초과 및 `InvalidStateError` 발생 여부를 확인한다.[8][12]

## 6. 다른 사람에게 설명하기

2025년 10월 Firefox 144 출시로 동일 문서 View Transitions가 Baseline Newly available에 도달한 뒤, 2026년 현재 표준의 초점은 Chrome 140의 중첩 뷰 전환 그룹과 Chrome 147의 `element.startViewTransition()` 요소 범위 전환 등 Level 2 기능으로 이동했다.[1][2][3][4] 다중 페이지 앱에서는 `@view-transition { navigation: auto; }`, `pageswap`/`pagereveal`, 그리고 Speculation Rules의 `document rules`·`eagerness`·사전 렌더링(`document.prerendering`)을 결합해 프레임워크 라우터 없이도 전환 지연을 줄이는 구조가 자리 잡고 있다.[8][12][15] 다만 모바일 재방문 기준 LCP 약 70ms 증가 경향과 교차 문서 전환의 약 4초 타임아웃, 엔진별 Level 2 지원 시차가 존재하므로 기능 탐지와 모션 가드, RUM 검증이 필수다.[3][6][8][12]

- Level 1의 `document.startViewTransition()`과 비교할 때, `view-transition-group`과 `element.startViewTransition()`은 각각 어떤 구조적 제약을 해결하는가?
- MPA에서 `@view-transition { navigation: auto; }` 단독 적용 시 나타나는 LCP 지연 원인과 이를 Speculation Rules로 보완할 때 필요한 서버·클라이언트 처리는 무엇인가?
- 교차 문서 전환에서 `viewTransition.ready`가 `InvalidStateError`로 거부되는 조건과 DevTools 기반 디버깅 순서는 무엇인가?

## 핵심 낱말

- `element.startViewTransition()` — 특정 DOM 서브트리에만 전환 스냅샷과 의사 요소 트리를 한정해 동시·중첩 전환과 배경 인터랙션을 허용하는 Level 2 메서드.[3]
- `view-transition-group` — `contain`·`nearest` 값으로 전환 그룹을 계층화해 `overflow: clip`과 3D 변형 상속을 유지하는 CSS 속성.[2][4]
- `view-transition-name: match-element` — 수동 고유 ID 없이 DOM 노드 식별자에 따라 전환 이름을 자동 생성하는 속성 값.[2]
- `pageswap / pagereveal` — 교차 문서 전환에서 떠나는 페이지 스냅샷 직전(`pageswap`)과 새 페이지 첫 페인트 직전(`pagereveal`)에 호출되는 이벤트.[8][12]
- `blocking="render"` — 새 문서의 핵심 스타일이나 `<link rel="expect">` 요소가 파싱될 때까지 페인트를 대기시켜 전환 깨짐을 막는 속성(약 4초 타임아웃).[8][12]
- `document.prerendering` — Speculation Rules로 백그라운드 사전 렌더링된 페이지가 아직 사용자에게 노출되지 않았음을 나타내는 불리언 속성. (다시)[12][15]
- `eagerness` — Speculation Rules의 `document rules` 등에서 `immediate`·`moderate`·`conservative`·`eager`로 사전 탐색·렌더링 시점을 제어하는 설정. (다시)[12][15]
- `Supports-Loading-Mode` — 동일 사이트 교차 출처 사전 렌더링을 허용하기 위해 서버 응답에 포함하는 HTTP 헤더. (다시)[12][15]

## 참고 자료

1. [Same-document view transitions have become Baseline Newly available - web.dev](https://web.dev/blog/same-document-view-transitions-baseline-newly-available)
2. [What's new in view transitions (2025 update) | Blog - Chrome for Developers](https://developer.chrome.com/blog/view-transitions)
3. [Run concurrent and nested view transitions with element-scoped view transitions - Chrome for Developers](https://developer.chrome.com/docs/css-ui/element-scoped-view-transitions)
4. [Prevent clipping issues (and more) in view transitions by using nested view transition groups - Chrome for Developers](https://developer.chrome.com/docs/css-ui/nested-view-transition-groups)
5. [View transitions case studies | Blog - Chrome for Developers](https://developer.chrome.com/blog/view-transitions-case-studies)
6. [The Impact of CSS View Transitions on Web Performance - corewebvitals.io](https://www.corewebvitals.io/blog/the-impact-of-css-view-transitions-on-web-performance)
7. [CSS View Transitions Module Level 2 (Editor's Draft)](https://drafts.csswg.org/css-view-transitions-2/)
8. [View Transition API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
9. [WebKit Features in Safari 18.2](https://webkit.org/blog/16301/webkit-features-in-safari-18-2/)
10. [React Labs: View Transitions, Activity, and more - react.dev](https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more)
11. [View Transition API: Single Page Apps Without a Framework - DebugBear](https://www.debugbear.com/blog/view-transitions-api)
12. [Smooth transitions with the View Transition API - Chrome for Developers](https://developer.chrome.com/docs/web-platform/view-transitions)
13. [WebKit Features in Safari 18.4 - webkit.org](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/)
14. [WebKit Features in Safari 26.2 - webkit.org](https://webkit.org/blog/17615/webkit-features-in-safari-26-2/)
15. [Prerender pages in Chrome for instant page navigations - Chrome for Developers](https://developer.chrome.com/docs/web-platform/prerender-pages)
16. [ViewTransition - Next.js / React Documentation](https://nextjs.org/docs/app/api-reference/config/next-config-js/viewTransition)
조사: 2026-12-15

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
