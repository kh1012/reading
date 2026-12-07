# 261207 Navigation API

> 단일 navigate 이벤트와 intercept()로 링크·폼·히스토리 이동을 통합 제어하는 표준 클라이언트 라우팅 API · 분야: 프레임워크 · 렌더링 전략 · Baseline: Newly available (2026년 1월) · 읽는 시간 약 7분

## 1. 왜 쓰는가

기존 History API(`history.pushState()`, `replaceState()`, `popstate`)만으로는 단일 페이지 애플리케이션(SPA)의 내비게이션 경로를 일관되게 제어하기 어렵다.[1][3] `popstate` 이벤트는 사용자가 뒤로·앞으로 가기를 누를 때만 발생하며, 코드에서 `pushState()`나 `replaceState()`를 호출할 때는 발생하지 않는다.[1][3] 이 공백 때문에 프레임워크는 `history.pushState` 메서드를 몽키 패치해야 했고, 전역 `<a>` 클릭 위임, `<form>` 제출 가로채기, 스크롤 복원, 포커스 이동, 세션 히스토리 스택 조회를 별도 코드로 구현해 엮어야 했다.[1][3]

WICG의 App History API로 출발해 WHATWG HTML Living Standard에 편입된 Navigation API(`window.navigation`)는 이 파편화를 해결하기 위해 설계되었다.[1][2][3] Interop 2025 중점 분야로 선정되어 전체 브라우저 평균 테스트 통과율 97%(프리뷰 빌드 99%)를 기록했고, 2025년 12월 Safari 26.2와 2026년 1월 Firefox 147 지원이 추가되면서 Chrome/Edge 102+와 함께 2026년 1월 Baseline Newly available에 도달했다.[4][5][8] Can I Use 기준 전 세계 지원율은 약 91.77%이며, Chrome Platform Status에서는 전체 페이지 로드의 약 0.236%에서 사용이 관측되고 Angular v21.1과 Astro에서도 연동이 진행되고 있다.[7][14][15][19]

## 2. 핵심 개념

Navigation API는 모든 같은 문서 내 이동을 단일 `navigate` 이벤트로 모으고, `event.intercept()`로 비동기 렌더링을 위임하며, 불변 `key`와 `id`를 가진 `NavigationHistoryEntry` 배열로 세션 히스토리를 표현한다.[2][3]

![Navigation API 단일 navigate 이벤트와 상태 전환 구조](assets/261207-navigation-architecture.svg)

![NavigationHistoryEntry 스택 구조와 교차 출처 격리 경계](assets/261207-history-entries-stack.svg)

- **`NavigateEvent`**: `navigate` 이벤트 리스너에 전달되는 객체다. `destination`(`url`, `key`, `id`, `index`, `sameDocument`, `getState()`), `navigationType`(`push`·`replace`·`reload`·`traverse`), `canIntercept`, `hashChange`, `downloadRequest`, `formData`, `sourceElement`, `signal` 속성을 제공한다.[2][9][10]
- **`intercept()`**: 기본 문서 전환을 취소하지 않고 URL과 히스토리 엔트리를 갱신한 뒤, `Promise`를 반환하는 `handler`가 끝날 때까지 브라우저 로딩 UI와 전환 상태(`navigation.transition`)를 유지하는 메서드다.[1][2][9]
- **`committed` / `finished`**: `navigation.navigate()`, `back()`, `forward()`, `traverseTo(key)`가 반환하는 `NavigationResult` 객체의 두 `Promise`다. `committed`는 URL과 엔트리 확정 시점에, `finished`는 `intercept()`의 `handler` 완료 시점에 이행된다.[2][11]
- **`NavigationHistoryEntry`**: `navigation.entries()`와 `currentEntry`가 반환하는 항목으로, URL이나 상태가 변경되어도 유지되는 고유하고 불변인 `id`와 `key`를 가진다.[3][11]
- **`event.signal`**: 내비게이션 수명 주기에 연결된 `AbortSignal`이다. 사용자가 브라우저 정지 버튼을 누르거나 새 내비게이션이 시작되면 자동으로 중단(abort)된다.[10][13]
- **`focusReset` / `scroll`**: `intercept()` 옵션으로 기본값은 `'after-transition'`이다. `handler` 완료 후 브라우저가 `[autofocus]` 요소나 `<body>`로 포커스를 옮기고 스크롤을 복원하며, `'manual'`을 주면 앱이 직접 제어한다.[9][20]

## 3. 동작 원리

`navigate` 이벤트는 초기 문서 로드에서는 발생하지 않으며, 초기 렌더링 이후 발생하는 링크 클릭, 폼 제출, 뒤로·앞으로 가기, `navigation.navigate()`, 레거시 `history.pushState()`까지 같은 문서 내 이동 대부분에서 동기적으로 디스패치된다.[2][3] 브라우저는 이벤트 생성 시점에 출처 일치 여부 등을 검사해 `canIntercept`를 계산하고, 리스너가 `event.intercept({ handler })`를 등록하면 URL과 `currentEntry`를 갱신하며 `committed`를 이행한 뒤 비동기 `handler`를 실행한다.[2][9][11]

```diagram
종류: 시퀀스
[호출자]
[브라우저]
[navigate 리스너]
[handler]
== 1. 판정 및 이벤트 전달 ==
호출자 -> 브라우저 : 링크 클릭 또는 navigate() 호출
브라우저 -> 브라우저 : NavigateEvent 생성 및 canIntercept 판정
브라우저 -> navigate 리스너 : navigate 이벤트 동기 디스패치
navigate 리스너 -> 브라우저 : event.intercept() 호출로 handler 등록
== 2. 커밋 및 비동기 전환 ==
브라우저 -> 브라우저 : URL과 currentEntry 갱신 후 committed 이행
브라우저 -> handler : 비동기 handler() 실행
handler --> 브라우저 : DOM 갱신 후 Promise 이행
== 3. 완료 및 후처리 ==
브라우저 -> 브라우저 : scroll 및 focusReset 적용
브라우저 --> navigate 리스너 : finished 이행 및 navigatesuccess 발생
```

`handler`가 이행되면 `scroll`과 `focusReset`이 적용되고 `finished`가 이행되며 `navigatesuccess` 이벤트가 발생한다.[9][10][11] 반대로 `handler`의 `Promise`가 거부되면 `finished`가 거부되고 `navigateerror` 이벤트가 발생한다.[10][11] 또한 `updateCurrentEntry()` 호출을 포함해 현재 엔트리나 상태가 바뀔 때는 `currententrychange` 이벤트가 발생한다.[10] WHATWG 스펙과 Chrome 146+에는 URL과 `currentEntry`를 확정하기 전에 비동기 검증이나 `controller.redirect()`를 수행할 수 있는 `precommitHandler`와 `NavigationPrecommitController`가 추가되었다.[12]

## 4. 기본 사용법

아래 코드는 `URLPattern`으로 경로를 매칭하고 `event.intercept()`와 `event.signal`을 결합해 비동기 데이터 요청과 화면 갱신을 수행하는 기본 라우터다.

```js
const routes = [
  { pattern: new URLPattern({ pathname: '/' }), render: () => '<h1>홈</h1>' },
  { pattern: new URLPattern({ pathname: '/books/:id' }), render: (m) => `<h1>도서 ${m.pathname.groups.id}</h1>` },
];

function renderApp(html) {
  const app = document.getElementById('app');
  if (app) app.innerHTML = html;
}

window.navigation.addEventListener('navigate', (event) => {
  if (!event.canIntercept || event.hashChange || event.downloadRequest !== null) {
    return;
  }

  const url = new URL(event.destination.url);
  const matched = routes.find((route) => route.pattern.exec(url));
  if (!matched) return;

  event.intercept({
    focusReset: 'after-transition',
    scroll: 'after-transition',
    async handler() {
      const response = await fetch(`/api${url.pathname}`, { signal: event.signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      const result = matched.pattern.exec(url);
      renderApp(`${matched.render(result)}<p>${data.title}</p>`);
    },
  });
});

window.navigation.addEventListener('navigateerror', () => {
  renderApp('<p>페이지를 불러오지 못했습니다.</p>');
});
```

- **1~4행**: 라우트 배열을 정의한다. `URLPattern`으로 `/`와 `/books/:id` 경로를 매칭하고 매칭 결과를 HTML 문자열로 반환한다.
- **6~9행**: `#app` 컨테이너 요소를 찾아 계산된 HTML 마크업을 반영하는 헬퍼 함수다.
- **11~14행**: `window.navigation`에 `navigate` 리스너를 등록한다. 교차 출처 등 가로챌 수 없는 이동(`!event.canIntercept`), 같은 문서 내 해시 스크롤(`event.hashChange`), 파일 다운로드(`event.downloadRequest !== null`)는 브라우저 기본 동작에 맡기고 즉시 반환한다.[2][9]
- **16~18행**: `event.destination.url`을 파싱해 등록된 라우트와 대조하고, 일치하는 라우트가 없으면 인터셉트하지 않는다.[2]
- **20~22행**: `event.intercept()`를 호출하고 전환 완료 후 브라우저가 포커스와 스크롤을 자동 처리하도록 `'after-transition'`을 지정한다.[9]
- **23~28행**: 비동기 `handler()`에서 `fetch` 옵션에 `event.signal`을 전달한다. 사용자가 연속으로 다른 링크를 클릭하면 이전 `fetch`가 자동 중단되어 구 응답이 새 화면을 덮어쓰는 경쟁 상태를 막는다.[10]
- **32~34행**: `handler`가 예외를 던져 `Promise`가 거부되면 `navigateerror` 리스너가 실행되어 오류 화면을 표시한다.[10]

## 5. 실무 예시

### 사례 1: Angular v21.1 플랫폼 네비게이션 연동

- **상황**: 기존 SPA 라우터는 `[routerLink]` 지시자가 붙은 링크만 가로채기 때문에 일반 `<a href>` 태그 클릭이나 브라우저 로딩 인디케이터, 네이티브 스크롤·포커스 복원과 어긋나는 문제가 있다.[14]
- **코드**:
```js
import { provideRouter, withExperimentalPlatformNavigation } from '@angular/router';

export const appConfig = {
  providers: [
    provideRouter(routes, withExperimentalPlatformNavigation()),
  ],
};
```
- **결과**: Angular v21.1의 `@angular/router`는 `withExperimentalPlatformNavigation()`을 통해 브라우저 네이티브 Navigation API와 직접 연동된다.[14] 일반 `<a>` 태그 내비게이션을 단일 경로로 가로채고, 네이티브 스크롤·포커스 복원과 브라우저 로딩 인디케이터를 동기화한다.[14]
- **주의점**: v21.1 기준 실험적 기능으로 제공되며, 초기 문서 로드 시에는 `navigate` 이벤트가 발생하지 않으므로 SSR이나 부트스트랩 시점의 초기 라우팅 경로를 유지해야 한다.

### 사례 2: Astro `<ClientRouter />`와 교차 문서 View Transitions + Speculation Rules

- **상황**: 다중 페이지 애플리케이션(MPA)이나 하이브리드 라우팅 환경에서는 무거운 JS 라우터 없이도 부드러운 화면 전환과 Vite HMR 스타일 주입 시 불필요한 전체 리로드를 막아야 한다.[18][19]
- **코드**:
```css
@view-transition {
  navigation: auto;
}
```
```js
window.addEventListener('pagereveal', (event) => {
  if (!event.viewTransition) return;
  const fromUrl = window.navigation.activation?.from?.url;
  if (fromUrl && new URL(fromUrl).pathname === '/books') {
    document.documentElement.dataset.transition = 'from-list';
  }
});
```
- **결과**: Astro의 `<ClientRouter />`는 `window.navigation`을 활용해 Vite HMR 스타일 주입 시 불필요한 리로드를 억제하고 히스토리 엔트리를 동기화한다.[19] 또한 MPA에서도 `<script type="speculationrules">`로 다음 문서를 prerender한 뒤 Chrome 123+, Safari 26.2+, Firefox 147+가 지원하는 `navigation.activation`을 `pagereveal`에서 검사해 출발 URL에 따라 전환 애니메이션을 분기할 수 있다.[17][18]
- **주의점**: 교차 출처에서 진입할 때는 `navigation.activation.from` 정보가 제한될 수 있고, `@view-transition`은 동일 출처 문서 간 내비게이션에만 적용된다.

### 사례 3: 무의존성 SPA의 `committed` / `finished` 상태 분리 제어

- **상황**: 외부 라우터 라이브러리 없이 내비게이션 직후 주소창과 버튼 활성 상태를 즉시 바꾸되, 실제 데이터 로딩 완료 또는 실패 시점에 맞춰 후속 UI를 정리해야 하는 경우다.[2][11]
- **코드**:
```js
async function goToBook(id) {
  const result = window.navigation.navigate(`/books/${id}`);
  await result.committed;
  document.body.dataset.loading = 'true';
  try {
    await result.finished;
  } finally {
    delete document.body.dataset.loading;
  }
}
```
- **결과**: `committed`와 `finished` `Promise`가 분리되어 URL·히스토리 엔트리 확정 직후 로딩 상태를 시작하고, `intercept()`의 `handler`가 끝나거나 중단되는 시점에 정확히 로딩 표시를 해제할 수 있다.[2][11]
- **주의점**: 연속 호출로 이전 내비게이션이 취소되면 `finished`가 거부될 수 있으므로 `try/finally` 또는 `catch`로 정리해야 한다.[11]

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| 링크 클릭·폼 제출·뒤로가기·`pushState()`·`navigate()`를 단일 `navigate` 이벤트로 통합 처리한다.[2][3] | 초기 문서 로드에서는 `navigate` 이벤트가 발생하지 않아 `currentEntry` 기반 초기 렌더링 경로가 별도로 필요하다. |
| `navigation.entries()`와 불변 `key`/`id`로 스택 조회, `traverseTo(key)` 이동, `updateCurrentEntry()` 갱신이 가능하다.[3][11] | `iframe` 내부 이동은 상위 프레임으로 전파되지 않고 `entries()`도 현재 컨텍스트에 한정되어 마이크로 프론트엔드 통합이 어렵다. |
| `event.signal`(`AbortSignal`)을 기본 제공해 연속 내비게이션 시 이전 비동기 요청을 자동 취소한다.[10][13] | `canIntercept`가 `false`일 때 `intercept()`·`preventDefault()` 호출 시 `SecurityError`가 발생하며 잘못된 `preventDefault()`는 URL 상태를 어긋나게 한다. |
| 브라우저 로딩 스피너·정지 버튼 연동, `scroll`·`focusReset`, `navigatesuccess`·`navigateerror` 수명 주기 훅을 기본 제공한다.[2][9][10] | `precommitHandler`(Chrome 146+) 등 최신 확장 기능은 엔진별 시차가 있고, 레거시 `history.pushState()` 혼용 시 상태 불일치가 생길 수 있다.[12] |

## 7. 한계와 함정

- **경계 사례**: `event.downloadRequest !== null`(파일 다운로드)이나 `event.hashChange`를 검사하지 않고 모두 `intercept()`로 넘기면 파일 다운로드와 앵커 스크롤이 깨진다. 또한 `history.pushState()`와 혼용하면 `destination.getState()`와 `history.state`가 어긋날 수 있고, `iframe` 내부 내비게이션은 상위 `window.navigation`에 포착되지 않는다.
- **성능 (`main-thread blocking`)**: `intercept()`의 `handler` 내부에서 무거운 동기 DOM 재구성이나 직렬 `fetch`를 실행하면 `main-thread blocking`이 발생해 `handler` 종료까지 브라우저 전환 상태와 메인 스레드가 지연되고 INP와 체감 반응성이 나빠진다.
- **접근성**: `focusReset` 기본값 `'after-transition'`은 `handler` 완료 후 `[autofocus]` 요소나 `<body>`로 포커스를 이동시킨다.[9][20] 비동기 `handler`가 길어지면 화면 전환 직후 스크린 리더 사용자의 포커스가 비어 있거나 뒤늦게 이동하는 문제가 생기므로, 필요 시 `focusReset: 'manual'`을 지정하고 새 제목 요소로 직접 포커스를 옮겨야 한다.[20]
- **보안**: 교차 출처 내비게이션에서는 `canIntercept`가 `false`로 고정되며, 이를 무시하고 `intercept()`나 `preventDefault()`를 호출하면 `SecurityError`가 발생한다.[2]
- **개인정보**: 세션 히스토리 노출을 막기 위해 `navigation.entries()`는 현재 출처와 연속된 엔트리 구간만 반환하며, 외부 도메인이나 `iframe` 내부 방문 기록은 숨긴다.[2][20]

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| Legacy History API (`pushState` / `popstate`) | 2026년 1월 Baseline 이전 구형 브라우저까지 폴리필 없이 지원할 때 | `pushState` 몽키 패치, 전역 클릭·폼 위임, 스크롤·포커스 관리 직접 구현 비용 | `pushState` 시 이벤트 미발생, 히스토리 스택 전체 및 불변 `key` 조회 불가[1][3] |
| 프레임워크 내장 라우터 (React Router v7, TanStack Router, Angular Router) | 타입 안전한 search params, 중첩 레이아웃, 코드 스플리팅, 병렬 로더가 필요할 때 | 번들 크기 증가 및 프레임워크 종속 추상화 계층 학습 비용 | 저수준 브라우저 히스토리 제어를 위해 자체 드라이버나 Navigation API 어댑터 필요[14] |
| MPA + Cross-Document View Transitions + Speculation Rules | 클라이언트 JS 라우터 없이 표준 MPA 구조에서 화면 전환과 사전 렌더링을 구현할 때 | `@view-transition`, Speculation Rules, `pageswap`/`pagereveal` 선언 구성 비용 | 클라이언트 상태 유지형 복합 SPA 위젯 전환에는 부적합[17][18] |

Navigation API만 단독으로 고르지 않는 경우는 크게 세 가지다. 첫째, React Router v7이나 TanStack Router가 제공하는 타입 안전 파라미터 검증, 중첩 레이아웃, 코드 스플리팅, 병렬 데이터 로더 같은 고수준 앱 아키텍처가 즉시 필요한 경우다. 둘째, 클라이언트 사이드 JS 라우팅 자체를 제거하고 MPA + Speculation Rules + 교차 문서 View Transitions로 구성할 수 있는 콘텐츠 중심 서비스다.[18] 셋째, `iframe` 기반 마이크로 프론트엔드처럼 여러 browsing context에 걸친 통합 히스토리 제어가 필요한 경우다.

## 9. 대비와 새로운 시도

2026년 1월 Baseline Newly available 달성 이후 표준과 브라우저 생태계는 커밋 이전 제어, 문서 간 전환, 성능 측정으로 확장되고 있다.[7][12][16]

- **`precommitHandler`와 `NavigationPrecommitController`**: WHATWG HTML Standard와 Chrome 146+에 도입된 확장 훅으로, URL을 주소창에 커밋하고 `currentEntry`를 바꾸기 전에 비동기 권한 확인이나 라우트 설정 조회를 실행한다.[12] 조건에 따라 `controller.redirect()`로 커밋 전 리다이렉트하거나 `controller.addHandler()`로 후속 작업을 등록한다.[12]
- **`NavigationActivation`과 교차 문서 View Transitions**: Chrome 123+, Safari 26.2+, Firefox 147+가 지원하는 `navigation.activation`과 `pageswap`·`pagereveal` 이벤트, Speculation Rules API를 결합하면 MPA에서도 prerender된 문서 간 전환을 제어할 수 있다.[17][18]
- **Safari 26.3 `AbortSignal` 보강**: Safari 26.2의 초기 지원에 이어 26.3에서 `event.signal` 연동이 보강되면서 주요 엔진 간 세부 동작 일치가 마무리되었다.[4][13]
- **Soft Navigations API 연동**: Chrome과 CrUX에서 실험 중인 `PerformanceObserver('soft-navigation')`는 Navigation API 등으로 발생하는 SPA의 소프트 내비게이션을 감지해 후속 뷰의 LCP·INP·CLS 측정 공백을 메우는 기반이 되고 있다.[16]

## 10. 다른 사람에게 설명하기

Navigation API(`window.navigation`)는 링크 클릭, 폼 제출, 뒤로가기, 프로그래밍 이동을 단일 `navigate` 이벤트와 `event.intercept()`로 통합해 기존 History API의 몽키 패치와 보일러플레이트를 없애는 표준 API다.[1][2][3] `committed`·`finished` 프로미스, `AbortSignal`(`event.signal`), 불변 `key`/`id` 기반 `entries()`, `scroll`·`focusReset` 제어까지 브라우저 플랫폼 차원에서 제공한다.[2][3][9][10][11] 2026년 1월 Safari 26.2와 Firefox 147 지원 합류로 Baseline Newly available(지원율 약 91.77%)에 도달했으며, Angular v21.1과 Astro 등 실무 프레임워크의 저수준 라우팅 기반으로 채택되고 있다.[4][5][7][14][19]

1. `navigation.navigate()`가 반환하는 `committed`와 `finished` 프로미스는 각각 어느 시점에 이행되며, `intercept()`의 `handler`가 실패하면 어느 쪽이 거부되는가?
2. `navigate` 리스너에서 `event.canIntercept`, `event.hashChange`, `event.downloadRequest`를 먼저 검사하지 않으면 어떤 오류가 발생하는가?
3. `focusReset` 기본값 `'after-transition'` 대신 `'manual'`을 선택해야 하는 비동기 전환 조건은 무엇인가?

## 핵심 낱말

- `NavigateEvent` — navigate 이벤트 리스너에 전달되며 목적지·취소 신호·제출 폼 등 내비게이션 문맥을 담는 객체
- `intercept()` — 기본 문서 전환을 막지 않고 URL·히스토리 갱신 후 비동기 handler로 SPA 뷰 전환을 위임하는 메서드
- `committed / finished` — URL·엔트리 확정 시점(committed)과 handler 비동기 작업 완료 시점(finished)을 각각 알리는 Promise 쌍
- `NavigationHistoryEntry` — 불변 key와 id를 가지며 동일 출처 내 세션 히스토리의 개별 상태를 표현하는 항목
- `event.signal` — 새 내비게이션이나 중단 동작 시 자동 abort 되어 진행 중인 fetch 등을 취소시키는 AbortSignal
- `focusReset` — 전환 완료 후 브라우저가 자동으로 포커스를 초기화할지('after-transition') 수동 관리할지('manual') 정하는 옵션
- `precommitHandler` — URL 커밋과 currentEntry 갱신 전에 비동기 리다이렉트·검증을 실행할 수 있게 해 주는 인터셉트 훅
- `main-thread blocking` — handler 내부의 무거운 동기 DOM 작업이 메인 스레드를 점유해 전환 상태와 INP를 지연시키는 현상 (다시)

## 참고 자료

1. [MDN Web Docs — Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API)
2. [WHATWG HTML Living Standard — Navigation and session history APIs](https://html.spec.whatwg.org/multipage/nav-history-apis.html)
3. [Chrome for Developers — Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api)
4. [WebKit Blog — Safari 26.2 Release & Navigation API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFHhuRcZRldAGDVa-qAmJibeUDWt1dfMz35wGTb60kvfyxlS2oECCkOnuwgJkOQud54rbu4nFImlew5ygytcqjCkk7H4pmPSp-FdAda9vLL6uBm1jlPgN6MvR_zcRykq0Skp02rzDJ8MSNvCitMbq1DzVZf)
5. [Firefox 147 Release Notes / MDN — Navigation API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGvyhva-Y5AAZD75h3fdk2jVKNLR3cKw82u8s9uEVVF-ceENUrJGu3nR3ljEvAOfQ1SoIqux9BNddYEOI5dgBYVUZdd6TZULJohy_m_3E2mzr-QeijqHyl4PwpFaLjWK-O_d9tRGY4SB1TO-fptC-dFmKIyvXxvettpnA==)
6. [Can I Use — Navigation API Support Table](https://caniuse.com/mdn-api_navigation)
7. [Can I Use — Navigation API Baseline 2026 & Coverage (91.77%)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFV_VQOCaHFC-Io0HjhYd9e1GDo6IllJ29yMLgeqKcD7lIkuIHFs_VlapgzV59D1uHMu7tPUtuQKRl4HFBH-jzannHRo18uaBGtymDZ16Geozn0rllVwm7SKWZDbg==)
8. [WebKit Blog — Interop 2025 Wrap-up](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEs4-ysJvXGKUxVl5fDwVeoMifrT-KpDQGbPylVUe7GKepsa7-f2Sy8fPRtsjYtM4gPYaSH4MAEnBKQCsrI9xJnzWYBodsXFpE-H6S3K15X37NAfLiEYHKepfIU8Jsw-DmL_RQfMW41zQ==)
9. [MDN Web Docs — NavigateEvent.intercept() (scroll, focusReset)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGCpdwkjQ_iX8_EyEJ-uDG0Bz3elvaE5o9rOiIqqDSUA_vIdbI9eMqqqWDo4bk3GzRPzwRu-rakfzU4J7cWDDJFm9yF5krwpNzPp0wBBL3OxItVAQ_Q-HaZdDW073v4aWSqy_x76oEgzNa96_EwyvoDuTeXKyuHd9Fs6zqY4Q==)
10. [MDN Web Docs — NavigateEvent.sourceElement & Lifecycle Events](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGIEXLlpk9yIsqKCVap7N8azO9q_CD5SYbWneUJmj-vGlZFIWKRWTauQDnCKD83dIdOPiWP0ENDmw9L8u-wHNqrDL6yZnFJKRhV6A6o81EolW6rrtzNfRFJupAnaNKfRf5ABEqWftSqZBtdQ8Ngk6Ot9SKG2w==)
11. [MDN Web Docs — Navigation.navigate() (committed & finished)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFBnJFJQ-ZDTEicYoWEzg5hKo1uGgPAaY7qNF3O9vWb2bMIB0SMcPG_Mj4whGNnVfO0iqHN1ENx_P8Ggog9gS9v6hBZvY0nR8hKTG-7rS-XxyZV3jjYzSthkDuVOehP2iVWaGHsGtyfD9xRAue-Ukbw5Qg50Nuw)
12. [WHATWG / MDN — precommitHandler & NavigationPrecommitController (Chrome 146+)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHBZ8rAlWFEd2D9XpvMO2aBvYGpJvZTf4-R9VFar1c6-yiHdJPGUF1Du7WK-s5djbQmzqVoTYfVRMezYFWCkWk6H1S-CWGqkjA8YzrEENwRZlAIA9pZNo6FYSBB6QzZoDG6pIAfYYhggD_ZvjNXoOSI6eBxYJXtipNTwN1ZvKzN9faGjVE=)
13. [WebKit Blog — Safari 26.3 AbortSignal Support for Navigation API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFw0xeYOPaFNjEIU7mvUeVkjPQe02u8GOJMu_dW_llmZ5OqF8nijtyoxr3QuI2dgiPzcvzf9LIyLpNLIByWJTH_2TJRIcUxq9HG38LP_Erq3izSg-8EkAkttJxwk4xM6U5N4ZCMq61rp1BvWW9_ctvMl4zd)
14. [Angular Docs — withExperimentalPlatformNavigation (v21.1)](https://angular.dev/api/router/withExperimentalPlatformNavigation)
15. [Chrome Platform Status — Navigation API Usage (~0.236%)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEFhzdUJ7WRgrsArG_qCenO2UZy61lpcpheFdB2-5sel8e_zOFsjavuHMnu82w6WkjB0gDApGlbMCgU97otmyPVURDJ8eKGGCv6Cf4_y8_FQTTkbgDdjmIaELAiIr-Shg3VN2qicYc9N5nfuUghjt9O7dktAv6XQbjZTZTQAn6T4v0=)
16. [Chrome for Developers — Soft Navigations API & Core Web Vitals](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEjFrJV4bF6X3EK4fb1ngp9Wj-5GBDzdB8p6zi6MO1jv1c3BkEaZnzy5IaEXWYCVfO2kgxmUvBwKun_Im2U1shs_SMpYQkdu8wFMFe5Xi0A3U04diHoZbsDA6q1RHwno53Hy2xZk6LNLY9WQ-ktr-GCmryi5DU=)
17. [MDN Web Docs — NavigationActivation (pagereveal & cross-document transitions)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEnNLO5837zw9QYBrgnT3VDszBKqs8BqxIDrTrBSveH38GZoUPGYpiO-f42aXL_YgZz_6zwQIPkGA0A2KW60DrRC9mlS5hYhJ3IbsFz4LvalS-3BEcu-mOXXWAc0UJ1tMv-u83gh4vaIjzgMcOoGhohHw0NKsrhyb0G-Q==)
18. [web.dev — Cross-document View Transitions & Speculation Rules](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHxb-Tc1iwn5J0662y0G5J2Wquh4pVWUujRn-yehrc05HdFenw4_tbAcV7G7sLV7YWC-7o4uuetgOharHixWQ9KMrKZ6hC7lG-NYWnwhgnda1ZvI1FYYOWTRwRLoeRomRu5wHci3042ddKtEPfi9RLMYIeEK5pcJIVgVZ5W-iExLRputQ==)
19. [Astro GitHub — ClientRouter & window.navigation Integration](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHQt2u2XYMDQN45-Vlnb_tuQ6-JhrujYDHlk0X3wtmVZlfhfwbtT-gSdPVzWITyBC2AcFaNO5cbF7yPu6wwqVL7gzVTxyFHsPhrkigT5C1T6KilzT9Nikqltg3ZuosKSJxcKStirQ==)
20. [Chrome for Developers — NavigateEvent.intercept() Accessibility (focusReset)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEHOsH8HF8chAUxJd_tFe7UZyPfRe7mHh3yCAD7av-dWIDUM1wRWQ-36UXVIW3BTTb2M56TuCmBZJEZs-GooZbdOC2Syjj4qer_rvD3B3zRzi9O9AN7_69uF7xIxUaIMQ7B2aOwPz5iEDnddmXp7Pelsqck)

조사: 2026-12-07

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
