# 261224 Popover API - 최신 변화와 스펙 동향

> 다시 보기 · 관점: 최신 변화와 스펙 동향 · 처음 글: 261031 Popover API · 분야: DOM · 렌더링 · 읽는 시간 약 5분

## 1. 지난번 핵심

Popover API는 드롭다운 메뉴, 툴팁, 토스트, 커스텀 선택창 같은 일시적 플로팅 UI를 브라우저 네이티브 차원에서 관리하는 HTML/DOM 표준이다 [1][2]. 요소를 `body` 직하위로 이동하는 Reparenting/Portal 없이 `top layer`에 투영해 `z-index` 경쟁과 부모 `overflow: hidden` 클리핑을 제거한다 [1]. 바깥 클릭이나 Escape 키로 닫히는 `light dismiss`와 포커스 복원을 기본 제공해 전역 이벤트 리스너 부담을 줄인다 [1][2]. 이번 글에서는 2025~2026년 사이 Popover API가 단일 속성에서 선언형 오버레이 플랫폼으로 확장된 최신 스펙 변화와 실무 적용 기준을 정리한다.

## 2. 이번 관점: 최신 변화와 스펙 동향

초기 Popover API는 `auto`·`manual` 두 상태와 `top layer` 승격만 제공해 툴팁 공존, 선언형 명령 확장, 좌표 배치를 여전히 JS에 의존했다. 2025~2026년 사이 네 가지 표준 변화가 이 제약을 해소했다.

첫째, 정식 Baseline 확정과 `popover="hint"` 보조 스택 도입이다. Popover API는 2024년 4월 Firefox 125 출시 직후 Baseline 2024로 알려졌으나, iOS/iPadOS Safari에서 바깥 탭 시 `light dismiss`가 작동하지 않는 결함이 확인되었다 [2][3]. 2025년 1월 27일 Safari 18.3에서 해당 결함이 수정되며 전 엔진 공식 Baseline Newly available에 도달했다 [3]. 이어 `auto` 툴팁이 열릴 때 기존 `auto` 드롭다운 메뉴까지 닫히는 충돌을 해결하기 위해 Chrome 133에서 `popover="hint"`가 도입되고 WHATWG 명세에 편입되었다 [1][2][4]. `hint`는 별도 보조 스택을 써 다른 `hint`만 닫고 기존 `auto` 팝오버와 공존하며, Interop 2026을 통해 Firefox·WebKit으로도 확산 중이다 [1][4].

둘째, Invoker Commands API와 명령형 `source` 옵션이 추가되었다. 2025년 말 `commandfor`·`command` 속성이 Chrome/Edge 135, Firefox 144, Safari 26.2에 모두 탑재되어 Baseline Newly available에 도달했다 [5][6][7]. 기존 `popovertarget`을 일반화해 `toggle-popover`·`show-popover`·`hide-popover`뿐 아니라 `<dialog>`의 `show-modal`·`close`까지 JS 없이 호출한다 [5][6]. JS 경로에서는 `showPopover({ source })`·`togglePopover({ source })`가 Chrome 133, Firefox 147, Safari에 도입되어 포커스 순서와 `implicit anchor` 참조를 자동 연결한다 [2][8][10].

셋째, CSS Anchor Positioning 확산으로 좌표 계산이 렌더링 파이프라인 내부로 이동했다. 기존 위치 라이브러리(Floating UI 등)는 스크롤·리사이즈마다 `getBoundingClientRect()`로 레이아웃을 읽고 스타일을 다시 쓰는 과정에서 `Layout Thrashing`을 유발할 위험이 있었다 [8][9][10]. CSS Anchor Positioning(`anchor-name`, `position-anchor`, `position-area`, `position-try-fallbacks`)이 Chrome 125, 2025년 9월 Safari 26.0, 2026년 1월 Firefox 147 기본 활성화까지 확산되면서 `implicit anchor`와 결합해 JS 리스너 없이 좌표를 직접 계산할 수 있다 [9][10].

![Popover API 2025-2026 확장 구조](assets/261224-popover-spec-stack.svg)

넷째, Interest Invokers(`interestfor`·`interest-delay`) 논의가 진행 중이다. 마우스 호버·키보드 포커스·터치 롱프레스로 `popover="hint"`를 여는 스펙으로 Chrome 142에 선행 출시되었으며, `position-area: bottom`과 `position-try-fallbacks: flip-block`을 조합해 JS 없는 호버카드를 구성할 수 있다 [11]. 다만 모바일 롱프레스의 OS 컨텍스트 메뉴 충돌과 키보드 탭 탐색 시 팝업 과다 노출 문제로 Mozilla(중립)와 WebKit(신중·우려) 간 표준 합의가 이어지고 있다 [11].

## 3. 실증 사례

**Tokopedia PDP 이미지 라이트박스**
- 상황: 인도네시아 이커머스 기업 Tokopedia는 상품 상세 페이지(PDP) 이미지 갤러리 모달을 `ReactDOM.createPortal()`과 커스텀 바깥 클릭 리스너로 유지하고 있었다 [12].
- 한 일: 네이티브 `popover` 속성에 `@starting-style`과 `transition-behavior: allow-discrete`를 결합한 구조로 전환했다 [12].
- 결과: React 컴포넌트 코드 줄 수를 최대 70% 줄였고 팝오버 콘텐츠 코드 스플리팅을 단순화했다 [12].
- 출처: Chrome for Developers 사례 [12].

**Radix UI(이슈 #2941) & Floating UI 하이브리드**
- 상황: 헤드리스 UI 생태계에서 Portal·`z-index`·외부 클릭 감지를 Popover API로 이전할 때, 우클릭 커서나 텍스트 선택 같은 가상 요소(virtual element) 배치와 정밀 화살표 보정의 한계가 확인되었다 [13].
- 한 일: `top layer` 승격·`light dismiss`·Escape 닫기는 네이티브에 위임하고, 가상 요소 앵커링과 `arrow()`·`shift()`·`flip()` 계산만 Floating UI에 남기는 분리 구조를 검토·적용하고 있다 [13].
- 결과: `z-index` 충돌을 제거하면서 정밀 배치 구간에서는 Floating UI(~8~30KB gzip)의 유연성을 유지하는 하이브리드 패턴이 정리되었다 [13].
- 출처: GitHub `radix-ui/primitives` 이슈 #2941 [13].

**Invoker Commands 폴리필과 디자인 시스템(GitHub Primer · Keith Cirkel)**
- 상황: 대형 디자인 시스템이 팝오버·`<dialog>` 제어에 반복적인 JS 리스너를 작성해야 했고 Safari 26.2 이전 과도기 대응이 필요했다 [5][6][7].
- 한 일: 스펙 주도자 Keith Cirkel이 `invokers-polyfill`을 제공했고, GitHub Primer 등 디자인 시스템이 JS 보일러플레이트를 선언형 프리미티브로 치환하는 흐름을 추진했다 [5][6].
- 결과: 2025년 말 Chrome/Edge 135, Firefox 144, Safari 26.2 전 엔진 Baseline 달성으로 하이드레이션 전에도 HTML만으로 팝오버와 `<dialog>`를 제어할 수 있게 되었다 [5][6][7].
- 출처: Chrome for Developers [5], MDN [6], WebKit Blog [7].

## 4. 코드로 확인하기

`togglePopover({ source })`로 `implicit anchor`를 연결하고, 누락되는 `aria-expanded`를 `toggle` 이벤트로 보강하며 `popover="hint"`와 `auto` 메뉴가 공존하는 예시 [1][4][8]:

```js
const btn = document.querySelector('#menu-btn');
const menu = document.querySelector('#action-menu');
const tipTrigger = document.querySelector('#tip-trigger');
const tip = document.querySelector('#hint-tip');

menu.addEventListener('toggle', (e) => {
  btn.setAttribute('aria-expanded', String(e.newState === 'open'));
});
btn.addEventListener('click', () => menu.togglePopover({ source: btn }));

tipTrigger.addEventListener('pointerenter', () => {
  if (tip.popover === 'hint') tip.showPopover({ source: tipTrigger });
});
tipTrigger.addEventListener('pointerleave', () => tip.hidePopover());
```

- 1~4행: 메뉴 버튼, `popover="auto"` 메뉴, 툴팁 트리거, `popover="hint"` 툴팁 요소를 조회한다.
- 6~8행: `toggle` 이벤트의 `e.newState`를 읽어 `showPopover({ source })`가 자동 부여하지 않는 `aria-expanded`를 버튼에 직접 반영한다 [8].
- 9행: 클릭 시 `togglePopover({ source: btn })`를 호출해 포커스 순서와 CSS Anchor Positioning용 `implicit anchor`를 연결한다 [2][8][10].
- 11~13행: 포인터 진입 시 `hint` 지원 여부를 확인하고 별도 보조 스택에 툴팁을 열어 기존 `auto` 메뉴와 공존시킨다 [1][4].
- 14행: 포인터 이탈 시 `hidePopover()`로 툴팁을 닫는다.

## 5. 실무에서 걸리는 곳

**경계 사례**
- ARIA·모달 구분: `popover`는 `role="menu"`·`role="tooltip"`·`role="dialog"`나 화살표 키 로빙 탭인덱스를 자동 부여하지 않으며, `showPopover({ source })`는 `aria-expanded`·`aria-details`를 자동 연결하지 않는다 [1][8]. 배경을 `inert` 처리하고 포커스를 가두는 모달은 `<dialog>`(`command="show-modal"`)가 적합하다 [5][6].
- Shadow DOM 경계: `popovertarget`·`commandfor`는 네이티브 버튼으로 제한되고 문자열 ID 참조가 Shadow DOM 경계를 넘지 못한다 [1][6]. `Reference Target`(`shadowRoot.referenceTarget`) 표준화 전까지는 `popoverTargetElement`·`commandForElement` 프로퍼티를 써야 하며, 포커스 위임 시 읽기 순서가 어긋날 수 있다 [1][6].
- 상태 불일치(desync)·CSS 한계: React 제어 상태(`isOpen`)와 브라우저의 `light dismiss`가 어긋나기 쉬워 `beforetoggle`·`toggle` 어댑터가 필요하다. CSS Anchor Positioning은 물리적 DOM 요소만 앵커로 쓸 수 있어 가상 요소 배치에 한계가 있고, `@position-try` 폴백 시 화살표 회전에는 `Anchored Container Queries`(`container-type: anchored`)가 필요하다. 진입·퇴장 전환에는 `@starting-style`, `transition-behavior: allow-discrete`, `overlay` 속성을 함께 지정해야 한다 [12].

**측정 방법**
- 성능·번들 비교: JS 위치 라이브러리에서 네이티브 Popover API + CSS Anchor Positioning으로 전환할 때 스크롤·리사이즈 중 `getBoundingClientRect()` 기반 `Layout Thrashing` 발생 여부, JS 번들 변화(Floating UI ~8~30KB gzip), 컴포넌트 코드 줄 수 변화를 측정한다 [8][9][10][12].
- 호환성 점검: Safari 18.3 이전 iOS `light dismiss` 결함과 `popover="hint"`·`commandfor`·`interestfor`의 엔진별 지원 범위를 분리 확인한다 [3][4][5][11].

**디버깅 순서**
1. 툴팁이 메뉴를 닫으면 툴팁이 `auto`로 선언되어 있는지 확인하고 `popover="hint"` 분기를 점검한다 [1][4].
2. 트리거가 동작하지 않거나 앵커가 어긋나면 Shadow DOM 경계, 버튼 요소 제약, `{ source }` 전달 여부를 확인한다 [1][6][8].
3. 상태·접근성 어긋남은 `beforetoggle`·`toggle` 리스너에서 `isOpen`과 `aria-expanded`·`role` 동기화를 검증한다 [8].
4. 가상 요소 앵커링이나 복잡한 `arrow()`·`shift()` 보정은 Floating UI 하이브리드 경로로 분리한다 [13].

## 6. 다른 사람에게 설명하기

Popover API는 2025년 Safari 18.3 수정으로 공식 Baseline에 도달한 뒤, `popover="hint"` 보조 스택과 `commandfor` 선언형 명령, CSS Anchor Positioning 결합으로 JS 없는 오버레이 플랫폼으로 확장되었다 [3][4][5][9][10]. 이 구조는 `getBoundingClientRect()` 기반 `Layout Thrashing`을 차단하고, Tokopedia 사례처럼 React 컴포넌트 코드를 최대 70%까지 줄였다 [8][10][12]. 다만 ARIA 역할·키보드 탐색, Shadow DOM 경계, 가상 요소 배치, `interestfor` 합의는 남아 있어 실무에서는 네이티브 프리미티브와 `<dialog>`·Floating UI를 역할에 따라 조합해야 한다 [1][6][11][13].

- `popover="hint"`가 열려 있는 `popover="auto"` 메뉴를 닫지 않고 공존하는 구조적 메커니즘은 무엇인가?
- `commandfor`와 `showPopover({ source })`는 `implicit anchor` 및 ARIA 관계 자동 부여에서 어떤 차이가 있는가?
- CSS Anchor Positioning이 전 엔진에 도입된 뒤에도 Radix UI 생태계가 Floating UI 하이브리드 방식을 검토하는 조건은 무엇인가?

## 핵심 낱말

- `top layer` — 문서 일반 흐름과 `z-index` 쌓임 맥락을 벗어나 페이지 최상단에 그려지는 브라우저 전용 렌더링 계층
- `light dismiss` — 팝오버 바깥을 클릭·탭하거나 Escape 키를 눌렀을 때 브라우저가 자동으로 팝오버를 닫아 주는 기본 동작
- `popover="hint"` — 툴팁·프리뷰용 보조 팝오버 상태로, 다른 `hint`만 닫고 기존 `popover="auto"` 메뉴와 공존하는 속성값
- `commandfor` — `<button>`에서 대상 ID를 지정해 `command` 속성과 함께 팝오버·다이얼로그를 JS 없이 제어하는 Invoker Commands 속성
- `implicit anchor` — `popovertarget`·`commandfor`·`showPopover({ source })`로 연결된 트리거가 별도 `anchor-name` 없이 CSS Anchor Positioning 기준점이 되는 참조 관계
- `Layout Thrashing` — JS가 `getBoundingClientRect()` 같은 레이아웃 읽기와 스타일 쓰기를 번갈아 실행해 강제 동기 레이아웃이 반복되며 프레임이 떨어지는 현상 (다시)
- `interestfor` — 호버·키보드 포커스·롱프레스 신호로 툴팁·호버카드 팝오버를 선언형으로 여는 Interest Invokers 속성

## 참고 자료

1. [MDN Web Docs — Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
2. [WHATWG HTML Living Standard — The popover attribute](https://html.spec.whatwg.org/multipage/popover.html#the-popover-attribute)
3. [web.dev — The Popover API is now Baseline Newly available](https://web.dev/blog/popover-baseline)
4. [Chrome for Developers — Popover=hint](https://developer.chrome.com/blog/popover-hint)
5. [Chrome for Developers — Introducing command and commandfor](https://developer.chrome.com/blog/command-and-commandfor)
6. [MDN Web Docs — Invoker Commands API](https://developer.mozilla.org/en-US/docs/Web/API/Invoker_Commands_API)
7. [WebKit Blog — WebKit Features for Safari 26.2](https://webkit.org/blog/17260/webkit-features-for-safari-26-2/)
8. [MDN Web Docs — HTMLElement: showPopover() method](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/showPopover)
9. [WebKit Blog — WebKit Features in Safari 26.0](https://webkit.org/blog/16875/webkit-features-in-safari-26-0/)
10. [MDN Web Docs — Firefox 147 for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/147)
11. [Open UI — Interest Invokers (Explainer)](https://open-ui.org/components/interest-invokers.explainer/)
12. [Chrome for Developers — How Tokopedia uses the Popover API and @starting-style](https://developer.chrome.com/blog/css-ui-ecommerce-popover)
13. [GitHub (radix-ui/primitives) — Issue #2941: Move components to popover API](https://github.com/radix-ui/primitives/issues/2941)

조사: 2026-12-24

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
