# 270102 Long Animation Frames API - 성능 측정과 수치

> 다시 보기 · 관점: 성능 측정과 수치 · 처음 글: 261120 Long Animation Frames API · 분야: 성능(rAF · 스케줄링 · Core Web Vitals) · 읽는 시간 약 6분
## 1. 지난번 핵심
Long Animation Frames API(LoAF)는 50ms를 초과해 브라우저 메인 스레드를 차단(main-thread blocking)하는 애니메이션 프레임을 감지하고, `blockingDuration`으로 사용자 입력과 고우선순위 작업을 실제로 막은 시간을 ms 단위로 집계한다 [3][4]. `PerformanceObserver` 콜백이 받는 `list.getEntries()`의 `entries`는 `PerformanceLongAnimationFrameTiming` 레코드 묶음이며, `rAF`·`IntersectionObserver`·스타일 재계산·레이아웃을 포함한 렌더링 파이프라인 전 단계를 `renderStart`와 `styleAndLayoutStart` 타임스탬프로 구분한다 [3][4]. 프레임 내부에서 5ms를 초과해 실행된 각 스크립트는 `PerformanceScriptTiming` 객체로 기록되며, `invokerType`과 `invoker` 문자열을 통해 실행 진입점을 특정한다 [3][5]. 이를 통해 필드(RUM) 환경에서 Core Web Vitals 지표인 INP(Interaction to Next Paint) 지연의 원인 스크립트와 렌더링 구간을 함께 귀속할 수 있다 [3][14].

## 2. 이번 관점: 성능 측정과 수치
성능 측정과 수치 관점에서 LoAF의 위치는 명확해졌다. 2024년 3월 Chrome과 Edge 123 배포 이후, 2025년 5월 7일 `web-vitals` v5.0.0이 `onFID()`를 제거하고 LoAF 기반 요약 필드를 기본 제공했으며, 2026년 4월 28일 W3C Web Performance WG가 첫 공개 초안(FPWD, `WD-long-animation-frames-20260428`)을 발행했다 [1][2][7]. 다만 Mozilla는 `standards-positions` #929에서 긍정 입장을 밝혔으나 Firefox 미구현 상태이고, WebKit #283도 오픈 상태로 Safari 미지원이므로 현재는 Limited availability다 [2][12][13][17].

수치 모델은 세 층위로 읽는다. 첫째, 전체 렌더링 업데이트가 50ms를 넘은 프레임만 기록하고, 그 안에서 5ms를 초과해 실행된 개별 스크립트만 `PerformanceScriptTiming`으로 수집한다 [3][4]. `blockingDuration`은 단일 LoAF 안의 태스크 중 50ms를 초과한 부분(가장 긴 태스크에 포함된 최종 렌더링 시간 포함)을 합산하며, 기본 타임라인 버퍼 상한(`maxBufferSize`)은 200개다 [3][4]. 둘째, W3C `PaintTimingMixin`이 통합되면서 `paintTime`(렌더링 종료·페인트 시작 시각)과 `presentationTime`(화면 실제 표시 시각, 플랫폼 미지원 시 `null`)이 추가됐다 [6][18]. 브라우저 간 일관성은 `paintTime`이 더 높다 [6]. 셋째, `web-vitals` v5.0.0은 원시 `entries`를 직접 순회하지 않도록 `longestScript`(`entry`·`subpart`·`intersectingDuration`)와 `totalScriptDuration`, `totalStyleAndLayoutDuration`, `totalPaintDuration`, `totalUnattributedDuration`을 제공한다 [7][8].

이 구조는 기존 측정 수단의 공백을 수치로 메운다. Long Tasks API(`entryType: "longtask"`)는 50ms 이상 단일 태스크만 감지해 20ms × 3 같은 프레임 내 누적 병목을 놓치고 컨테이너 수준 정보만 제공하지만, LoAF는 프레임 단위 누적과 스크립트·함수 단위 귀속을 함께 낸다. Chrome DevTools Performance 패널 trace는 로컬 재현에서 가장 정밀한 콜스택을 보이지만 실제 사용자 기기·서드파티 태그·네트워크 변동을 반영하는 RUM을 대체하지 못한다. `web-vitals/attribution`은 LoAF 미지원 브라우저(Firefox·Safari)에서 이벤트 처리 구간·타깃 요소·부하 단계(`inputDelay`/`processingDuration`/`presentationDelay`)까지만 집계하고 스크립트 귀속을 비운다. 수동 User Timing(`performance.mark`/`performance.measure`)은 자사 핵심 함수 실행 구간은 정밀하게 재지만 브라우저의 스타일·레이아웃 비용이나 통제 밖 서드파티 병목은 잡기 어렵다.

필드 기준선은 모바일 응답성의 격차를 드러낸다. HTTP Archive의 2025 Web Almanac Performance 챕터(CrUX 필드 데이터)에서 데스크톱 INP 양호(`p75 <= 200ms`) 비율은 97%(개선 필요 2%, 나쁨 1% 미만)였으나, 모바일은 양호 77%, 개선 필요 21%(200~500ms), 나쁨 3%(500ms 초과)로 남아 있다 [9]. HTTP Archive는 2024년부터 LoAF 분석을 도입했고 2025년에도 모바일 CMS와 누적 스크립트 복잡도 진단에 활용 범위를 넓혔다 [9].

![2025 Web Almanac INP 분포와 실증 사례 전후 수치 비교](assets/270102-inp-metrics-comparison.svg)

## 3. 실증 사례
**Shopify 엔지니어링 — Poptin 앱 INP 최적화**
- 상황: 수천 개 스토어에서 동작하는 Poptin 앱이 동기식 네트워크 요청과 초기화 작업으로 메인 스레드를 점유해 높은 INP와 블로킹 프레임을 유발했다.
- 한 일: 동기식 네트워크 요청을 비동기 콜백 체인으로 바꾸고 초기화를 후속 태스크로 미뤘으며, LoAF 기반 필드 귀속 데이터로 변화 전후를 확인했다.
- 결과(수치): 최장 스크립트 태스크가 약 900ms에서 약 75ms로 91% 감소했고, 수천 개 스토어의 `p75` INP가 280ms에서 120ms로 57% 개선됐다. LoAF 필드 귀속 데이터에서 앱 유발 블로킹 프레임이 사실상 사라졌다.
- 출처: [10]

**PerfPlanet (2026년 12월) — React `startTransition` 측정 실험**
- 상황: Tejas Kumar는 CPU 바운드 리스트 업데이트와 대량 DOM 노드 변경 구간에서 프레임워크 스케줄링이 INP를 어느 범위까지 줄이는지 측정했다.
- 한 일: 두 시나리오에 React `startTransition`을 적용하고 INP 수치를 비교했다.
- 결과(수치): CPU 바운드 리스트 업데이트는 INP가 784ms에서 24ms로 크게 줄었으나, 대량 DOM 노드 변경 구간은 커밋 이후 브라우저가 수행하는 스타일·레이아웃·페인트를 중단할 수 없어 520ms에서 408ms로 소폭만 감소했다.
- 출처: [11]

**RUMvision — 레이아웃 스래싱 교체와 입력 지연 분리**
- 상황: `getBoundingClientRect()` 기반 레이아웃 스래싱과 상호작용 타깃(`interactionTarget`)이 아닌 입력 지연(`inputDelay`) 구간을 점유한 서드파티 스크립트가 응답성을 떨어뜨렸다.
- 한 일: `getBoundingClientRect()` 기반 레이아웃 스래싱을 `IntersectionObserver`로 교체하고, LoAF로 `inputDelay` 구간을 점유한 서드파티 스크립트를 분리해 식별했다.
- 결과(수치): 약 29% 수준의 지표 개선 효과를 보고했다.
- 출처: [16]

## 4. 코드로 확인하기
아래 코드는 번들러나 import map으로 `web-vitals` v5.0.0+가 연결된 환경에서 LoAF 원시 `entries`와 INP 귀속 합계를 함께 수집한다 [3][4][7][8].

```js
import { onINP } from 'web-vitals/attribution';

if (PerformanceObserver.supportedEntryTypes?.includes('long-animation-frame')) {
  const obs = new PerformanceObserver((list) => {
    if (document.visibilityState !== 'visible') return;
    for (const e of list.getEntries()) {
      if (e.blockingDuration <= 0) continue;
      const scripts = e.scripts.map((s) => ({
        url: s.sourceURL,
        invokerType: s.invokerType,
        invoker: s.invoker,
        fn: s.sourceFunctionName,
        opaque: s.sourceFunctionName === '' && s.sourceCharPosition === -1,
        forcedLayout: s.forcedStyleAndLayoutDuration,
        windowAttribution: s.windowAttribution,
      }));
      console.log(e.duration, e.blockingDuration, e.firstUIEventTimestamp, e.renderStart, e.styleAndLayoutStart, e.paintTime, e.presentationTime, scripts);
    }
  });
  obs.observe({ type: 'long-animation-frame', buffered: true });
}

onINP(({ value, attribution }) => {
  const s = attribution.longestScript;
  if (s) console.log({ value, subpart: s.subpart, intersecting: s.intersectingDuration, invokerType: s.entry.invokerType, fn: s.entry.sourceFunctionName, forcedLayout: s.entry.forcedStyleAndLayoutDuration });
  console.log({ script: attribution.totalScriptDuration, styleAndLayout: attribution.totalStyleAndLayoutDuration, paint: attribution.totalPaintDuration, unattributed: attribution.totalUnattributedDuration });
});
```

- 1줄: `web-vitals/attribution`에서 v5의 `onINP`를 가져온다 [7][8].
- 3줄: LoAF 미지원 브라우저(Firefox·Safari)를 걸러내기 위한 feature detection이다 [2].
- 4~5줄: 관찰자를 만들고, 백그라운드 탭 복귀 같은 오탐을 줄이기 위해 `visible` 상태만 통과시킨다.
- 6~7줄: `list.getEntries()`의 `entries`를 순회하며 `blockingDuration`이 0보다 큰 프레임만 남긴다 [4].
- 8~16줄: `scripts`의 각 `PerformanceScriptTiming`에서 `sourceURL`, `invokerType`, `invoker`, `sourceFunctionName`, `opaque` 여부(`""`·`-1`), `forcedStyleAndLayoutDuration`, `windowAttribution`을 추출한다 [3][5].
- 17줄: 전체 길이, 차단 시간, 첫 UI 이벤트 시각, 렌더링·스타일/레이아웃 시작 시각, `paintTime`, `presentationTime`(미지원 시 `null`)과 스크립트 요약을 함께 기록한다 [4][6].
- 20줄: `buffered: true`로 기본 200개 버퍼에 쌓인 초기 로드 엔트리 유실을 막는다 [4].
- 23~27줄: `onINP` 콜백에서 `longestScript`의 `subpart`·`intersectingDuration`·`invokerType`·`forcedStyleAndLayoutDuration`과 4개 구간 누적 시간을 출력한다 [7][8].

## 5. 실무에서 걸리는 곳
**경계 사례**
- 브라우저 편향(sample bias): Chromium 전용(Chrome/Edge 123+)이므로 Firefox·Safari 사용자의 INP 병목은 LoAF로 수집되지 않는다 [2][12][13][17]. 전체 트래픽 기준으로 비율을 해석할 때 브라우저별 분리를 유지해야 한다.
- `opaque script`: 교차 출처 스크립트에 `crossorigin="anonymous"`와 서버의 `Access-Control-Allow-Origin` 헤더가 함께 없으면 `sourceURL`이 제한되거나 빈 문자열로 보고되고 `sourceFunctionName`은 `""`, `sourceCharPosition`은 `-1`로 가려진다 [3][15]. 헤더 없이 `crossorigin="anonymous"`만 추가하면 스크립트 실행 자체가 차단된다.
- 미귀속 시간: 5ms 이하 짧은 스크립트 다수의 누적 비용이나 일부 오프-메인스레드 작업은 스크립트 목록에 잡히지 않아 `totalUnattributedDuration`으로 남는다 [8].
- 오탐과 버퍼 상한: 50ms 초과 프레임 중 백그라운드 탭 복귀나 초기 부트스트랩 구간이 섞이며, 초기에 `buffered: true`로 구독하지 않으면 200개 `maxBufferSize` 상한 탓에 초반 엔트리가 유실된다 [4].
- 직렬화 오버헤드와 집계 범위: `toJSON()` 전체를 필터링·샘플링 없이 전송하면 측정 코드 자체가 메인 스레드 부하를 키운다. 또한 웹 전체 서드파티 스크립트 점유율 같은 단일 글로벌 수치는 HTTP Archive Web Almanac 2024·2025 공개 요약에서 별도 집계하지 않으므로 자사 RUM 또는 CrUX·HTTP Archive BigQuery 커스텀 쿼리로 오리진 단위 산정이 필요하다.

**측정 방법**
`blockingDuration` 임계값 필터링, 세션 샘플링, `visibilityState === 'visible'` 조건을 기본으로 적용한다. DebugBear·SpeedCurve·RUMvision·Sentry·Datadog 같은 주요 RUM 도구는 LoAF 엔트리를 수집해 INP 세부 구간(Input Delay / Processing Duration / Presentation Delay), 스크립트별 블로킹 시간, 세션 리플레이·배포 단위 회귀를 연결하고 있다 [14][15][16]. `presentationTime`은 플랫폼에 따라 `null`이 되므로 교차 비교 기준선으로는 `paintTime`을 우선 사용한다 [6].

**디버깅 순서**
1. `web-vitals` v5 `onINP`의 `longestScript.subpart`와 구간 합계로 `input-delay` / `processing-duration` / `presentation-delay` 중 병목 구간을 고른다 [7][8].
2. `windowAttribution`(`self`, `descendant`, `ancestor`, `same-page`, `other`)으로 자사 문서와 iframe 내 서드파티 위젯 책임을 분리한다.
3. `invokerType`(`user-callback`, `event-listener`, `resolve-promise`, `reject-promise`, `classic-script`, `module-script`)과 `invoker` 문자열로 진입점을 특정하고 `opaque script` 여부를 점검한다 [5][15].
4. `forcedStyleAndLayoutDuration`, `renderStart`, `styleAndLayoutStart`, `paintTime`을 비교해 순수 JS 연산 문제(비동기 분할·`startTransition` 대상)와 대량 DOM·레이아웃 스래싱 문제(`IntersectionObserver` 교체·DOM 변경량 축소 대상)를 가른다 [10][11][16].
5. 로컬 재현 환경에서는 Chrome DevTools Performance 패널 trace로 콜스택을 확인하고, 필요 시 자사 핵심 함수에 `performance.mark`·`performance.measure`를 보강한다.

## 6. 다른 사람에게 설명하기
Long Animation Frames API는 50ms 초과 프레임과 5ms 초과 스크립트, `blockingDuration`, `renderStart`·`styleAndLayoutStart`·`paintTime`을 한 레코드로 묶어 INP 지연을 필드에서 정량 분해한다 [3][4][6]. `web-vitals` v5의 `longestScript`·구간 합계와 실증 사례가 보여주듯 JS 실행 비용과 커밋 이후 스타일·레이아웃 비용은 최적화 수단이 다르므로, 먼저 수치로 어느 구간이 병목인지 가려야 한다 [7][10][11]. 실서비스에서는 Chromium 전용 지원 범위, `opaque script`의 CORS 제약, 200개 버퍼 상한, `totalUnattributedDuration`을 전제로 샘플링·필터링 파이프라인을 설계해야 한다 [2][4][8][15].

스스로 확인할 질문:
1. 우리 서비스에서 `totalUnattributedDuration`이 클 때와 `forcedStyleAndLayoutDuration`이 클 때 각각 어떤 원인을 먼저 의심해야 하는가?
2. 서드파티 CDN이 `Access-Control-Allow-Origin` 헤더를 내려주지 않을 때 `<script crossorigin="anonymous">`를 붙이면 어떤 일이 생기는가?
3. React `startTransition`이 CPU 바운드 리스트 업데이트와 대량 DOM 노드 변경에서 서로 다른 INP 개선 폭을 보인 이유는 무엇인가?

## 핵심 낱말
- `invokerType` — 스크립트를 실행시킨 웹 플랫폼 진입점 종류(user-callback, event-listener, resolve-promise, reject-promise, classic-script, module-script). (다시)
- `blockingDuration` — 단일 LoAF 안에서 50ms를 초과해 사용자 입력 처리를 실제로 막은 누적 시간(ms).
- `forcedStyleAndLayoutDuration` — 스크립트 실행 중 동기적으로 강제된 스타일·레이아웃 재계산(리플로우) 소요 시간(ms).
- `firstUIEventTimestamp` — 해당 프레임에서 처리된 첫 UI 이벤트(클릭·키 입력 등)의 발생 시각.
- `longestScript` — web-vitals v5가 INP 구간과 겹친 5ms 초과 스크립트 중 가장 오래 걸린 항목을 요약한 객체.
- `PaintTimingMixin` — LoAF 등 렌더링 엔트리에 paintTime·presentationTime 타임스탬프를 주입하는 W3C 믹스인.
- `windowAttribution` — 문제 스크립트가 실행된 문서와 현재 문서의 관계(self, descendant, ancestor, same-page, other).
- `opaque script` — CORS 헤더·crossorigin 없이 로드돼 함수명과 문자 위치가 가려진 교차 출처 스크립트.

## 참고 자료
1. [W3C — Long Animation Frames API (FPWD, 2026-04-28)](https://www.w3.org/TR/2026/WD-long-animation-frames-20260428/)
2. [MDN — Long Animation Frames API (Browser Compatibility & Baseline)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGl1kDalJjCrf8ocPVAS_fz2XaOblxxcha-EE96yjjIhP_AWndyfVHoPMYAWtpfs131jR3jCalODbO6huXZXz7Syx_foYrtcnqcLA-bs92UFU_nKKtm5CDeMphk962e1Wgspr2x9SWCJX-ufAC3Kskvxqp0Rpw0Pg_Yd3wFN-SPgeRAabko4S_YFBdQNsfHilNXvlF-BrD5lZkKQau5BA==)
3. [Chrome for Developers — Long Animation Frames API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGb5dvLxzTXRlExQJml54-h0Yct5XT_gTrxkjmpPtJzdP_oufqawtI6CYKk-8fQQLQl1UE8HzS43SO4YPZQfHZaqc3d3BObeLBtpXdkP_wXuJ8WBeVltfrdws4wVsGNZGk1tkgJ57g6VY6r19E8qHTUkuBNDgDFZw28Og==)
4. [MDN — PerformanceLongAnimationFrameTiming](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGJXu8eppJH3GpObjNCbGpX79G_9NCyiAdNieK9d1XnPmrj0XBQrPqbm4-LfpILdc57FBkipb8oRlR8mAIW7piAhcR_axHXwO8ssiS_6qRazN4776gCdHfziZkgiJdlJ1BDZbzkdB57dKc-S_Rg6ROLK54UdrsBGOxSvbvukzu1-O-Opug-9XJcTFk=)
5. [MDN — PerformanceScriptTiming.invokerType](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHKfCAkKytySR77DMNBa7OnON2vUYEBf4ZPMtfAoPdjwL28i9i578NdA3z2hI5kgxo7IvRs91Zpmumu8Ae1pTTsEgv3sAsAeNzqSieEm5KZw6j-zmf4SJ2BVhBTpm3WHW4sz_SlIlcdlMVHKSqJjNDbgSlAbwgaedW5cedZrO1FAcr42z0DSv8BJw==)
6. [MDN — paintTime & presentationTime (PaintTimingMixin)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEwR7eA0cYtplvq0bjLC6H2Jg8xp6ykQ-MnydPj50WglzN0MFmYAEiQkp_S-qhd7Q8hsmWSN4Q3Q7pcwSdx9WxHKXTB00b-BjnRExCxP_ubF1BBnfo0IHHdd9HvZFiORnfmnydBImAGpcHhKtyW0uu6K_hmP-5MHuM33sxs_dklZR4J1eE2FQyet8xPLr2JFGxXANzFM8OrrwHS8g==)
7. [GitHub — GoogleChrome/web-vitals v5.0.0 Release (2025-05-07)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFhUvZFKHur2YHgOcFCq7LS0qC2TOZ-VrnmASzjvgnoVRcEcDe-l_UMs7_ghvPOeGbfkf8deIy7WnBdt2UKgUTlj3wnWkczFHf6SYMnxilOfWgY9gPSKEAULmQB2DTAn2Hf2lFU_8w81kr0dGC_vaGKeeS1UuyZQw==)
8. [npm — web-vitals (INPAttribution / longestScript / totalUnattributedDuration)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEH3anRzvWLd5IOLPtR-WwHY8zkucccu03WZ5rhakvURHENIKpSdo-EEXdLm3hRxGOQ8tV4mQ91yanGZCfZHGlijTBKOKVeWVsZpuX6w4ynjMByjGm2X-Sdb7cWW6w=)
9. [HTTP Archive — 2025 Web Almanac: Performance (INP)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHplh3iMOEPKodfDv6vq1F8pZNAQgG0nnnumi7k6wYX3qgt8FBPOQmv-V4NRuMBLFPRZ3qe7pAmWPtzBaJTFlyX9JAQ3zYKxZ1bmkrtjsJ8IvZ_BA6NSP6fX46hgntv5XGfdapp1UvmokE=)
10. [Shopify Engineering — Poptin App INP Case Study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHAWdE1dOWr2GkTmX2GiN-qKFSq-CAiLoWAi-ydOs8jz0DtjL0NhYHKeNZc3usxa8eukSZzCPZUG2rHz5G4oVnwqPRMFO3f1hKU3u_eiuceONzhIYvP5Txt42CMm9iraVhiXytCUoFO5n6BsbCWdDkJhSis-Nfo617p-fILGjCKykqMHiaDyIXOlK5-EAIeMfcyIa8lKTP2ujQVIdcXzXvdrNNoYmVTxVeqVC50br4R_m0=)
11. [PerfPlanet (Web Performance Calendar) — What startTransition can and can't do for INP (Dec 2026)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHy1Nk_miYQMpNT_ugkHWM7--x6QfWHeUQnQT5gI7rX50wtL_rJQ-g1QZ4jG3ulwTWfv3pFANsIZzgTG3Q__yulpDfyag6SamsEw4Pguy7oOp_A3HgY_A==)
12. [GitHub — mozilla/standards-positions #929 (Long Animation Frame)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHESANar-cXDRYGtNldAwKJtCU6T0qyOWI4JyvPzmVZ-Nl9oP7qjSQ4znEEYD-kKUsqDuYJsdXVNWct2mS49H1lvfTB5FBI-b8pghXpqJFt5liSlI6Ta1BGL7msmmIZa7Syw9j-IXmzoVZnCqCo2YE=)
13. [GitHub — WebKit/standards-positions #283 (Long Animation Frames)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGNsgCCESozsUaolNK87nqCns7XqIrhlE8WFz82tAwt70L7rxcvR1TrLm2A7Jg_8gRQoJWX2oR1q1LWBPoL7sKUP6I_fGu93RyHMwDrDFG-CQZGV_J3ZX8ecPoj4jl196dAYOCdQAhzfCzR1EoP)
14. [SpeedCurve — The Definitive Guide to Long Animation Frames (LoAF)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHWIpZDd95U01bsZdDkt_KIlapMJhHuzFsyheJQkwVT1LeO4NIuKmEgtF2kSt715743lM5Nfio9fStfK-u7QEQfLV-TrCdrHFCMaOJTLvhE6DTGs7ly30ggDkzQrkAu5i0vEk089oZFvlkJ7Iz7SSZviRu62ecz)
15. [DebugBear — LoAF & INP Debugging (Empty Script URL Pitfall)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFCpieOQlY-5pe0z88-lVesnbdYBIqURuzSofkcqtcpG5s6zR95FCA0po6ZJZMNcdQ7-_H1Lcqpx-0N0h_X36Z4IOU-JQHeBBX7KQkOygxc6UjbDlxTWsU79ZtqfXOHzQ2SaUdY5kj3vAv20m8F169ZA==)
16. [RUMvision — Real-World INP & LoAF Third-Party Analysis](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGa4Y3_AcazQtfR636HqfiGK7wbw4ps4BkcTIWeO-JCOu_puQLRQ384LCr7NHmPzNsjCwVASu4OEGjshXE8M1UEWHYcliJyHfy_5cFYbGX_E0D16yt6FBtB-qZQQbeBFAcAQi-JPsJlpO5TVU88w4N6-9sZmEOZi5hvxJPqKyC8KcPDoxPqlHJDo4s=)
17. [Can I use — Long Animation Frames API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQED0K8_k5H5w7S8isN-8jJvgJmfX0qnsNK-9helmq5EMiA1XaQHTLrTZAKVNy26-Qy8X3Eu7O1IXNqsxj5dWYb4eBP0mzXJ4YA4ZiMX_yjhNh4CyDmYgtZjg0j136eO9N1u1Q==)
18. [W3C Editor's Draft — Long Animation Frames API](https://w3c.github.io/long-animation-frames/)
조사: 2027-01-02
## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
