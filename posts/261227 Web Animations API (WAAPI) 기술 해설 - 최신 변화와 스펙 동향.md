# 261227 Web Animations API (WAAPI) 기술 해설 - 최신 변화와 스펙 동향

> 다시 보기 · 관점: 최신 변화와 스펙 동향 · 처음 글: 261117 Web Animations API (WAAPI) 기술 해설 · 분야: DOM · 렌더링 · 읽는 시간 약 6분
## 1. 지난번 핵심
처음 글은 Web Animations API(WAAPI)의 동작 원리, 장단점, 실무 활용 방안을 정리했다. WAAPI는 CSS 애니메이션의 명령형 JavaScript 인터페이스를 제공하며, JS 런타임 0 KB의 네이티브 API로 브라우저의 컴포지터 최적화를 기본으로 사용한다 [1]. `transform`과 `opacity`처럼 컴포지터 전용 속성을 애니메이션하면 메인 스레드가 작업으로 점유된 상태에서도 60fps 또는 120fps 프레임을 유지할 수 있다. 이번 글에서는 2020년 코어 스펙 확정 이후 2025~2026년에 진행된 Level 2 확장, 연관 스펙, 브라우저 구현 변화를 다룬다 [1] [2] [4] [7].

## 2. 이번 관점: 최신 변화와 스펙 동향
2025~2026년 WAAPI의 핵심 변화는 개별 요소 제어 API에서 웹 플랫폼의 공통 애니메이션 데이터 모델로 역할이 확장된 점이다 [2] [6] [17]. HTML Living Standard의 이벤트 루프 렌더링 단계는 매 프레임 `requestAnimationFrame` 콜백, 스타일 계산, 레이아웃 직전에 update animations and send events 단계를 실행하며, 실제 알고리즘은 Web Animations 스펙이 정의한다 [15]. CSS Animations, CSS Transitions, View Transitions API, Scroll-driven Animations가 모두 같은 WAAPI 데이터 모델 위에서 동작하므로 개발자는 `document.getAnimations()` 하나로 현재 활성 애니메이션을 일관되게 조회하고 제어할 수 있다 [17].

첫 번째 큰 변화는 스크롤 연동 타임라인의 전 브라우저 기본 지원 달성이다. Level 1 코어가 Chrome, Edge, Firefox, Safari에서 2020년 3~7월경 지원을 마쳐 Baseline Widely available에 오른 뒤 [1], Level 2의 핵심인 `ScrollTimeline`과 `ViewTimeline`은 Mozilla가 2026년 10월 27일 출시한 Firefox 159에서 기본 활성화하면서 Baseline 2026(Newly available)에 진입했다 [2] [3] [4] [5]. 이전에는 스크롤 오프셋이나 요소 진입 진행률을 계산하려고 JS `scroll` 리스너와 `IntersectionObserver`를 메인 스레드에서 실행해야 했으나, 이제는 `new ScrollTimeline({ source: document.documentElement, axis: 'block' })` 또는 `new ViewTimeline({ subject: el })`을 `el.animate(keyframes, { timeline })`에 전달해 컴포지터에서 처리할 수 있다 [2] [3].

두 번째 변화는 진행률 조회와 선언형 트리거의 추가다. 기존에는 반복 횟수나 타임라인 유형에 따라 `currentTime`과 `effect.getComputedTiming()`으로 진행률을 직접 계산해야 했다 [8] [9]. Level 2의 읽기 전용 속성 `Animation.overallProgress`는 시간 기반 타임라인과 스크롤 기반 타임라인을 구분하지 않고 전체 진행률을 0~1 사이 숫자로 반환하며, 2025년 초 Chromium 133과 Firefox 142+에 구현되었다 [8] [9]. 또한 W3C Animation Triggers 스펙 기반의 `animation-trigger`, `timeline-trigger`, `trigger-scope` 및 JS `AnimationTrigger` 인터페이스는 Chrome 145/146에서 도입되었다 [10] [19]. 스크롤 진행률에 프레임을 직접 묶는 스크롤 연동 애니메이션과 달리, 스크롤 임계값 통과 시 시간 기반 애니메이션을 재생, 역재생, 리셋하므로 `IntersectionObserver`를 대체하는 선언형 구조다 [10] [19].

세 번째 변화는 스펙 작업과 컴포지터 최적화의 확장이다. W3C Web Animations Module Level 2 Working Draft는 계층적 타이밍 모델(`GroupEffect`, `SequenceEffect`), 비단조 및 진행률 기반 타임라인 통합, 반복 시 값 누적 규칙(`iterationComposite`)의 엣지 케이스 정리를 이어가고 있다 [7]. 브라우저 간 호환성 협의체 Interop 2025는 View Transition API를 중점 항목으로 두었고, Interop 2026은 스크롤 연동 애니메이션(`animation-timeline`, `scroll-timeline`, `view-timeline`)과 크로스 도큐먼트 View Transitions를 핵심 집중 영역으로 채택했다 [6]. View Transitions API는 전환 시 `::view-transition-group()`, `::view-transition-old()`, `::view-transition-new()` 의사 요소 트리에 WAAPI/CSS 애니메이션을 생성하므로 `transition.ready` 이후 `effect.pseudoElement` 필터링으로 네이티브 전환의 키프레임과 타이밍을 바꿀 수 있다 [17]. 동시에 Chromium은 `transform`과 `opacity` 외에도 `background-color`(`CompositeBGColorAnimation`)의 컴포지터 가속을 확장하고 있으며, `filter`와 `clip-path` 역시 조건부 컴포지터 경로로 이전하는 작업을 진행 중이다 [18]. 합성 모드인 `KeyframeEffect.composite`는 `replace`, `add`, `accumulate` 세 값을 제공하며 Baseline Widely available 상태다 [20].

![WAAPI 공통 데이터 모델과 2025-2026년 확장 계층](assets/261227-waapi-level2-layers.svg)

## 3. 실증 사례
- **Tokopedia(이커머스 플랫폼)**: 상황 — 스크롤 연동 애니메이션을 JS 스크롤 리스너로 처리하면서 메인 스레드 CPU 부하가 커졌다 [11]. 한 일 — JS 스크롤 리스너 기반 구현을 선언형 스크롤 연동 애니메이션으로 교체했다 [11]. 결과 — 코드 라인 수가 최대 80% 줄었고, 스크롤 중 평균 CPU 사용량이 50%에서 2%로 낮아졌다 [11]. 출처 — Chrome for Developers 사례 연구 [11].
- **Motion(구 Framer Motion, 오픈소스 라이브러리)**: 상황 — 물리 스프링과 커스텀 이징을 표현할 때 매 프레임 메인 스레드 `requestAnimationFrame` 루프만 쓰면 부하와 번들 크기 부담이 발생한다 [12] [13]. 한 일 — WAAPI와 `requestAnimationFrame`을 상황에 따라 혼용하는 하이브리드 엔진을 채택하고, 물리 스프링과 커스텀 이징을 CSS/WAAPI의 `linear()` 이징 문자열로 자동 컴파일해 컴포지터 스레드에서 실행하게 했다 [12]. 결과 — WAAPI 전용 경량 진입점 `useAnimate` mini 번들은 약 3.3 KB, React 환경 `LazyMotion` 초기 번들은 약 5 KB 수준으로 유지된다 [13]. 출처 — Motion 공식 문서 [12] [13].
- **Mozilla Firefox 159 및 Interop 2026(오픈소스 브라우저 · 표준 협의체)**: 상황 — Firefox는 Firefox 111부터 스크롤 연동 애니메이션을 `layout.css.scroll-driven-animations.enabled` 플래그 뒤에 비활성화 상태로 두었다 [4] [5]. 한 일 — Interop 2026 집중 영역 채택을 거쳐 2026년 10월 27일 출시한 Firefox 159에서 해당 기능을 기본 활성화했다 [4] [6]. 결과 — `ScrollTimeline`과 `ViewTimeline`의 전 브라우저 지원이 완료되어 Baseline 2026(Newly available)에 진입했다 [2] [3] [4] [5]. 출처 — Mozilla 릴리스 노트, InfoQ, web.dev [4] [5] [6].

## 4. 코드로 확인하기
아래 코드는 `ViewTimeline` 연결, `overallProgress` 조회, `linear()` 폴백 및 `commitStyles()` 정리, View Transitions 의사 요소 타이밍 조정을 한 파일에서 확인하는 예시입니다.

```js
const card = document.querySelector('.card');
const bar = document.querySelector('.progress-bar');
const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

function attachScrollMotion() {
  if (!('ViewTimeline' in window) || reduced) return null;
  const timeline = new ViewTimeline({ subject: card });
  return card.animate(
    [
      { opacity: 0.4, transform: 'translateY(24px)' },
      { opacity: 1, transform: 'translateY(0)' },
    ],
    { timeline, composite: 'replace' }
  );
}

const scrollAnim = attachScrollMotion();

function syncProgress() {
  if (!scrollAnim || !('overallProgress' in scrollAnim)) return;
  const progress = scrollAnim.overallProgress ?? 0;
  bar.style.transform = `scaleX(${progress})`;
}

document.addEventListener('scroll', syncProgress, { passive: true });

async function playOnceAndCommit(target) {
  const easing = reduced ? 'ease-out' : 'linear(0, 0.35, 1.08, 0.98, 1)';
  const anim = target.animate(
    [{ transform: 'scale(0.96)' }, { transform: 'scale(1)' }],
    { duration: 300, easing, fill: 'forwards' }
  );
  await anim.finished;
  anim.commitStyles();
  anim.cancel();
}

function tuneViewTransition(transition) {
  transition.ready.then(() => {
    const groupAnim = document
      .getAnimations()
      .find((a) => a.effect?.pseudoElement === '::view-transition-group(box)');
    if (groupAnim) {
      groupAnim.effect.updateTiming({ duration: 280 });
    }
  });
}
```

줄별 동작 설명:
- 1~3행: 애니메이션 대상 `.card`, 진행률 막대 `.progress-bar`, `prefers-reduced-motion: reduce` 여부를 조회한다 [16].
- 5~15행: `ViewTimeline` 지원 여부와 모션 축소 설정을 검사한 뒤, `card`의 가시성 진행률을 타임라인으로 생성해 `card.animate()`에 넘긴다 [3]. `composite: 'replace'`는 기존 값을 대체하는 기본 합성 모드를 명시한다 [20].
- 17~25행: 수동 스크롤 이벤트(`passive: true`) 안에서 `overallProgress`가 지원되는 경우 0~1 진행률을 읽어 `.progress-bar`의 `scaleX`에 반영한다 [8] [9]. 요소 자체의 투명도·이동 애니메이션은 `ViewTimeline`이 컴포지터에서 처리한다 [3].
- 27~35행: 모션 축소 설정 시 `ease-out`, 일반 환경에서는 오버슈트가 포함된 `linear()` 이징을 사용한다 [16]. `fill: 'forwards'`로 실행한 뒤 `anim.finished` 완료 시점에 `commitStyles()`로 최종 스타일을 인라인에 기록하고 `cancel()`로 활성 스택에서 제거한다 [14].
- 37~46행: View Transitions의 `transition.ready`가 이행된 뒤 `document.getAnimations()`에서 `::view-transition-group(box)` 의사 요소 애니메이션을 찾아 재생 시간을 280ms로 수정한다 [17].

## 5. 실무에서 걸리는 곳
- **경계 사례 — `fill: 'forwards'` 누적과 스타일 우선순위**: `fill: 'forwards'`가 적용된 애니메이션은 시각적으로 종료된 뒤에도 인라인 스타일보다 높은 우선순위를 점유하며 활성 상태로 남는다 [14]. `persist()`까지 호출해 참조를 유지한 채 수천 번 생성하면 활성 애니메이션 스택이 누적되므로, 최종 상태 유지가 필요할 때는 `finished` 이후 `commitStyles()`와 `cancel()`을 짝지어 정리한다 [14].
- **경계 사례 — 페인트 유발 속성 혼용**: 컴포지터 가속은 모든 속성에 적용되지 않는다. `transform`과 `box-shadow`처럼 페인트를 유발하는 속성을 함께 애니메이션하면 GPU 레이어 전환 비용으로 120fps 환경에서 프레임이 떨어질 수 있다. `background-color`, `filter`, `clip-path`도 조건부 컴포지터 경로로 이전 중이므로 속성별 동작 차이를 확인해야 한다 [18].
- **경계 사례 — 접근성, 보안, 호환성**: `linear()` 기반 스프링과 바운스는 미지원 브라우저용 폴백 이징(`ease-out` 등)을 앞에 선언하고 `@media (prefers-reduced-motion: reduce)`에서 과도한 오버슈트와 바운스를 제거해야 한다 [16]. 크로스 도큐먼트 View Transitions는 페이지 전체 래스터 스냅샷을 캡처해 WAAPI로 합성하므로 WebKit 등 브라우저 엔진은 메모리와 보안 제약을 엄격히 검토해 왔다. 또한 `ScrollTimeline`과 `ViewTimeline`은 Baseline 2026이지만 구형 브라우저 폴백이 필요하고, `overallProgress`(Chromium 133, Firefox 142+)와 `AnimationTrigger`(Chrome 145/146), `GroupEffect`(Working Draft)는 지원 시차가 있다 [7] [8] [9] [10] [19].
- **측정 방법**: 스크롤 연동 애니메이션 전환 전후에는 Tokopedia 사례처럼 스크롤 중 평균 CPU 사용량과 코드 라인 수 변화를 비교한다 [11]. 런타임 비용은 경량 WAAPI 전용 진입점(예: `useAnimate` mini 약 3.3 KB)과 `LazyMotion`(약 5 KB) 수준의 번들 크기로 추적하고 [13], 메모리 누적 여부는 `document.getAnimations()`의 반환 길이로 확인한다 [14] [17].
- **디버깅 순서**: 첫째, 이벤트 루프의 update animations and send events 단계가 `requestAnimationFrame`, 스타일 계산, 레이아웃 직전에 실행됨을 기준으로 갱신 타이밍을 확인한다 [15]. 둘째, `document.getAnimations()`에서 종료 후에도 정리되지 않은 `fill: 'forwards'` 항목, `effect.pseudoElement` 매칭 여부, `composite` 모드(`replace`, `add`, `accumulate`)를 점검한다 [14] [17] [20]. 셋째, 타임라인 지원 분기, `overallProgress` 반환값(0~1), `linear()` 폴백 및 `prefers-reduced-motion` 적용 상태를 확인한다 [2] [3] [8] [9] [16]. 넷째, `transform`과 `opacity` 외에 페인트를 유발하는 속성이 섞였는지 점검한다 [18].

## 6. 다른 사람에게 설명하기
2020년 Baseline에 오른 WAAPI 코어는 2025~2026년에 `ScrollTimeline`, `ViewTimeline`(Baseline 2026), View Transitions 의사 요소 애니메이션, `Animation.overallProgress`, `AnimationTrigger`의 공통 데이터 모델로 확장되었다 [1] [2] [4] [8] [10] [17]. 실무에서는 Tokopedia 사례(코드 최대 80% 감소, 스크롤 CPU 50%→2%)와 Motion의 `linear()` 하이브리드 컴파일(mini 약 3.3 KB)처럼 컴포지터 오프로딩과 선언형 제어를 결합하는 방식이 검증되고 있다 [11] [12] [13]. 도입 시에는 `commitStyles()`와 `cancel()`로 `fill: 'forwards'` 잔류를 정리하고, `prefers-reduced-motion` 대응과 브라우저별 스펙 지원 시차 폴백을 함께 설계해야 한다 [7] [8] [14] [16].

- Q. `ScrollTimeline` / `ViewTimeline`과 `AnimationTrigger`(`animation-trigger`)는 스크롤과 시간을 각각 어떻게 연결하나?
- Q. `fill: 'forwards'` 애니메이션을 `finished` 시점에 그대로 두지 않고 `commitStyles()` 뒤 `cancel()`을 호출해야 하는 이유는 무엇인가?
- Q. `Animation.overallProgress`는 기존 `currentTime`과 `effect.getComputedTiming()` 계산 방식과 비교해 어떤 문제를 줄여 주는가?

## 핵심 낱말
- `ScrollTimeline` — 스크롤 컨테이너의 오프셋 진행률을 애니메이션 타임라인으로 바꾸는 WAAPI Level 2 인터페이스(Baseline 2026)
- `ViewTimeline` — 요소가 스크롤포트에 진입·통과·이탈하는 가시성 진행률을 타임라인으로 노출하는 인터페이스(Baseline 2026)
- `overallProgress` — 타임라인 유형·반복 횟수와 무관하게 전체 애니메이션 진행률을 0~1로 반환하는 읽기 전용 속성
- `AnimationTrigger` — 스크롤 임계값 등 트리거 조건에서 시간 기반 애니메이션을 재생·역재생·정지시키는 선언형/JS 트리거 인터페이스
- `commitStyles()` — 종료된 애니메이션의 현재 계산 스타일을 인라인 스타일로 고정해 `fill: 'forwards'` 누수를 막는 메서드
- `linear()` — 여러 좌표 구간을 선형 보간해 CSS/WAAPI에서도 오버슈트·물리 스프링 이징을 표현하는 함수
- `GroupEffect` — 여러 `AnimationEffect`를 계층적으로 묶어 단일 타임라인으로 제어하는 Web Animations Level 2 제안 인터페이스

## 참고 자료
1. [MDN Web Docs — Web Animations API (Core Baseline)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEFkh57ppzunxpQpXkLHuMOygI_92ilFwkLzeSgSTkqAj1YcDGEaD_R0KHbpqhxvHEFtvTaO3qOs3MhIEr9tVdI94rrDgr7lL30do6Wb5naEdksie6t_qyqFsufH0HmtYx-DpY-SCSnP9U3uZv9c5pA)
2. [MDN Web Docs — ScrollTimeline](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHznzlW5Tyb8EiK-mri8LnZ7N4tg1jcemomW1N8awN3rXh_tIi603HOoN1m6pqbouYCnPaOvMCvmvCr15QsuwUYfEGKqMJ_pcgEwO-z3faX0f-F35Mrv8s_pCvPqyqgjTp79F72nrbfqEDo1RfKmNJPBPhg==)
3. [MDN Web Docs — ViewTimeline](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG2bnfbqT5ShNt-PzDEHs4CCjIkaai6VyoQ-MkU1m2LNrayHM7Hpht1734Zh3wKanSTCG1cVpdJlGBrrO1rhd45AsbQnsT4R_c1wYhLOLEISMw7vrdbLdGi7ZVr_ybfHOCfZBhdo7PNU9FAG1Ms2d_jJw=)
4. [Mozilla — Firefox 159 Release Notes (2026-10-27)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEae4LFyqQ1iOJJZwhcgwEwskU_Mxe8-Il0WJv82yK1DuPnSM5ek0257ziQesTfS_Zgfx-1k2fcldBbY3iCPdySaQFE_f4e5_IrjzwhmmGyvSDAnZO5v0PI4LyMyaJhqSonBAZpsM4a_6_IY8m3H3jwKw6j_sQo_QXZLA==)
5. [InfoQ — Firefox 159 Scroll-Driven Animations Baseline](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGU5SrW1HnH2Db0buNkzTO-dOhBUMstUu8dj-D_8LI38OTR8KExkbELKYGQ12SklFNp5RbXW7lwc-3fc06DC2lHDDKpelHvV9sXU47B5y3Lxk2ohO1CjyGmz7q4zZjTBjkrRD4LwocPcMgRxAuhzd6M9hAGcnG)
6. [web.dev — Interop 2026](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGWRIrx6laCgrbgrImPO0aiA0xEW1doQnWXP_gAXtS6pT4oljHzqa5aNnvj850NwPNg5lWdw9gZj2CblnFT2r6giUUu1_weH8uuSdMcM9FzYQKbdbnQQ==)
7. [W3C — Web Animations Module Level 2 Working Draft](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGxYizgxfjTYrO45a-cnByqDjhK1O3Y_EnibaifTWm-GV5n9AE0DD8LqAqBEYvwcwxWbF-ZBcYwGri18xhSx_y47ZNG_GwZoptxQIjP8odmpcN4FErdAS6wbMCYkKg=)
8. [Chrome Platform Status — Animation.overallProgress](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEZLeuVX-G2fp5IChdPoPHWMYkQJQmbUy5Se_VQFKw94b7VEFpl93pqLNK8q8t7ah74wVQnfx2tuli98CaRiT2FuOCis5jG4QegUETRaaQ_XV-HznA5QEh9NvRakeBM_N6sGyKlPWu9)
9. [MDN Web Docs — Animation.overallProgress](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQExNAV-9uzSx7tYOv_H3IraKSJvMiPaso4rrZfwDnR-QLdFIs6DrOOb5_mo0u8W7MpAsqQObdMjc80pAXSHuaYSTi1n1fVLxt6Nj-sA95SDiTdIJDzB2FPCHgZETd9nTL6RBYP08XL_sTRjNgtGxoBS_wqmNG3GQ1KSGUiCghuf1g==)
10. [Chrome for Developers — Scroll-triggered animations (Chrome 145/146)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH5RUna6qQRYWL25jf2ZoGfWfqRu3dczGmICld8wr3tVYkzk4VDnjefMvsNdr_Y2sQoZsEyUSGnhW8BQmwr32xgMI0WXm4XCvLyqeaCpu_mgmis35Rma6BGhOWO1ht-PPmGLLyLSJ2KK84MvHvKIx8MGWFf)
11. [Chrome for Developers — Scroll-driven animations Case Studies (Tokopedia)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFmRVGUre6SoCQhtrcu8NoXAhbJx2Kg-nw1VD3DBGOJ6VhCpOXeFWAsdogp565Y5shXA3qEuMYfkAHyQF6iOk8g3Bf8BPeMH3Jw6K9Ec5ms7mi785uD7S6M97YPLkjVyBR8HVPSRQ6vJuzKlFk=)
12. [Motion.dev — Hybrid Engine & WAAPI / linear()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGaMa_mmXE40FH8_g5YpPrNH5RJqt530JyUXzvJ-EVJhA9Hg61B7EkuSZlS5W6cgEAP-Fuqvt9nfHBG9Ltae2U0M727nC7MlOSNuY5b_eC4r63FXLd8jRZTvKv3smhWGPznNLhhR_iwuBAnz-jkufiEVwIuUgUgeA==)
13. [Motion.dev — Bundle Size (useAnimate mini & LazyMotion)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFuJlWsuMdGIWY-UM1cEKr7F67VUOLQ3foCQxHGKnyejJqCq5hsCWrqJvkEWjLz59fFStwYu4dQDcuT2Zz5ZnPlsNHpiXK5Wqz9YLWdLiLLdK0velyiXjzLauW6tfaIrX_Xpgv52A==)
14. [MDN Web Docs — Animation.commitStyles() & Auto-removal](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHXDWEAtJjlaML3-m7NrBwul-jT6zbiyn32XzLHp_emgRcQ_YuteT6yApSozq-zOcsy-x7BUvfW2V7eOLFbThafazhzdmIOZ0D20lx-X3qfxLxW-99KzEdiuRqGGDBm5BE-Lg1Me0xBeJHpXHArbfLF7VOQHzVLTSYlzst1U9HZql7cLDIZuADfCJgThUYuSoqKhc1N3A==)
15. [WHATWG HTML Living Standard — Event Loop (update animations and send events)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFuhuPPmfRfl6VbaSIDBw8LjCFkZipgAdPIZP_KHlU1WGTZF7pmBJ7eqtYV9BnXLLMOFLvaxrt4JFp4nIllEX6qJZfQebHmpw_V42oBAx-bGqZkSyoiL3M7INCzm-fa2aHYLdg7e-B82dzpfVg=)
16. [Chrome for Developers — CSS linear() easing & Accessibility](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE-dcEEuxMFyOjPqV0SDapAiawlgpK-HH5QDvBedtesNY9b2t8kOxm2SqNWrzcexmfJVma4h1IdQ31OuNVi1lAbw58wKPVccvpiDHlvi_nktyhH0vVpr2Z4gi6kjcmsE1hAb0HJpdHJj24Y4gZjIjjwL1QRG7nNwXNvROtEwoBOACoerWCNqDyZuOYbjESC350fMk0=)
17. [Chrome for Developers — View Transitions & document.getAnimations()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGxiW1U8PaywkE97WJau8WsH6RnbDVSkcB3j32WbDf49-OPx8-prU6dbvKOv6xmLqIfFc4w-foOUxeg8YFC_tsLKoOrMqDOm82wh3VUAA8mO17wWjR6c6y24mjgqEQWtMu4Qf1LAGNJtSnIJI6fA8ebTA9SIgYU9QBrzHK4CNYVzI7y)
18. [Chromium Issue Tracker — CompositeBGColorAnimation](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFa8_RTlsRnWJWWIFF388NyeU9Ls4Q36Hfk3EyUW8C71UFSyMYWGtJq10p7-z8mctQFq9IuhK-BLC_FxMv0Y7iLgAg-j-yqkJZZ6-WUPDP2DXGIlL-1wkQ8HYlyCVk4mLPhbA==)
19. [W3C — Animation Triggers Specification](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGbzdYzomURZh21RXZdS26qdFJsgWFLze4kmX4zPi8J6ciN6aSgA9b6u7EHTtfR_VKzYd2OQbYDyeq_3-ibotENDG6uTgewA9DkeYLiGviy_vmL2cnU5JIsLJsoMnGduBPw)
20. [MDN Web Docs — KeyframeEffect.composite](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFYPw-jwF-qjZNR7hK4lXikd_frC4DCJaiFqaVQPLxdlMkon1U-9WlFj4bJfm63eDeVGvs_V1xjH5cH6o55ltWI577ZNmp5wVzoAmq1PX47oNi0dH9vLF30jzD6dZOuPirYEa5DLedcgwqueakYsNNG2TQOwiNuU9M8rYXaaUEG)
조사: 2026-12-27

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
