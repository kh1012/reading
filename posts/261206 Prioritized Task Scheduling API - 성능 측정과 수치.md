# 261206 Prioritized Task Scheduling API - 성능 측정과 수치

> 다시 보기 · 관점: 성능 측정과 수치 · 처음 글: 261030 Prioritized Task Scheduling API · 분야: 메모리 · 성능 · 읽는 시간 약 7분

## 1. 지난번 핵심

Prioritized Task Scheduling API는 자바스크립트의 단일 메인 스레드 환경에서 50ms를 넘는 `long task`로 인한 페이지 프리징과 `INP` 악화를 해결하기 위해 설계된 웹 플랫폼 표준 스케줄링 API다 [1][6]. 기존의 `setTimeout(0)`이나 `MessageChannel` 우회법은 4ms 타이머 클램핑이나 매크로태스크 큐 맨 뒤로 밀려나는 연속 작업 지연 문제를 일으켰다 [17]. 이를 해결하는 `scheduler.postTask()`는 `user-blocking`, `user-visible`, `background` 3단계 고정 우선순위로 작업 실행 순서를 제어한다 [2][13]. 함께 제공되는 `TaskController`는 실행 전후 작업 취소와 런타임 우선순위 동적 변경을 지원한다 [1][13].

## 2. 이번 관점: 성능 측정과 수치

**채택률 증가와 엔진별 지원 격차**

`Prioritized Task Scheduling API`는 주요 엔진 지원이 넓어지며 실서비스 채택이 빠르게 증가하고 있지만, 전 엔진 공통 지원 단계인 Baseline에는 아직 도달하지 못했다 [4]. HTTP Archive Web Almanac의 JavaScript 장 조사에 따르면 Scheduler API의 모바일 페이지 채택률은 2022년 0.002%에서 2024년 0.65%로 급증했다 [14][15]. Chromium 계열은 2021년 9월 Chrome 94에서 `scheduler.postTask()`를 도입했고 2024년 Chrome 129에서 `scheduler.yield()`를 정식 탑재했다 [4][6][19]. Mozilla 역시 2025년 8월 19일 출시된 Firefox 142의 데스크톱과 Android 모두에서 `Scheduler`, `postTask()`, `yield()`, `TaskController`, `TaskSignal`, `TaskPriorityChangeEvent`를 일괄 지원하기 시작했다 [10][11]. 반면 Safari(WebKit)는 WebKit/standards-positions 이슈 #361(2024년 6월 7일 접수)과 W3C TAG 디자인 리뷰(#966, #967) 논의가 진행 중이나 네이티브 구현이 없어 Baseline 상태는 Limited availability에 머물러 있다 [4][12][13].

**양보 방식별 지연 수치와 큐 구조 차이**

동일하게 긴 작업을 쪼개더라도 양보 메커니즘에 따라 누적 지연 시간과 큐 경쟁 결과가 수치로 갈린다 [6][17]. 단일 태스크가 50ms를 넘겨 `long task`가 되면 브라우저가 사용자 입력과 프레임 렌더링을 처리하지 못해 Core Web Vital 지표인 `INP`(목표 200ms 이하)가 악화된다 [6][8]. 이를 피하려 중첩 `setTimeout(..., 0)`을 호출하면 HTML 스펙상 최소 4ms 지연 클램핑이 강제되어 루프를 50회 분할할 때 약 200ms의 순수 대기 시간이 추가되며, 백그라운드 탭에서는 1,000ms 이상 스로틀링되고 제3자 스크립트 뒤로 밀린다 [17]. `MessageChannel`의 `port2.postMessage`는 4ms 클램핑 없이 마이크로초 단위로 동작해 미지원 브라우저용 폴백으로 적합하지만 브라우저 수준의 우선순위 상속은 없다 [17].

반면 `scheduler.yield()`는 호출 시점의 태스크 우선순위와 `TaskSignal`을 상속한 `continuation`을 생성해 일반 신규 태스크보다 먼저 재개되도록 스케줄링한다 [6][13]. 최상위 일반 코드에서 호출하면 `user-visible` 기본 우선순위를 가지며, `postTask()` 내부에서 호출하면 해당 작업의 우선순위와 중단 시그널을 그대로 승계한다 [6][13]. WICG 스펙상 스케줄러는 고정 우선순위 큐 맵(Static Priority Task Queue Map)과 `TaskSignal`별 동적 우선순위 큐 맵(Dynamic Priority Task Queue Map)을 관리해, `prioritychange` 시 작업을 일일이 옮기지 않고 큐 자체의 우선순위를 바꾼다 [13].

![작업 분할 방식별 메인 스레드 차단 및 양보 지연 비교](assets/261206-yield-latency-comparison.svg)

**LoAF 기반 병목 특정과 대안 간 선택 기준**

성능 수치를 개선하려면 감으로 분할하기 전에 `LoAF`(`PerformanceLongAnimationFrameTiming`) API로 차단 시간을 먼저 계측해야 한다 [16]. `LoAF`의 `blockingDuration`은 한 프레임 안에서 50ms 임계치를 초과해 메인 스레드를 차단한 누적 시간(ms)을 기록하고, `scripts` 배열은 해당 구간의 함수·URL·호출자 메타데이터를 제공한다 [16]. 병목 스크립트를 좁힌 뒤에는 대안 API의 동작 제약을 수치 기준으로 구분해야 한다. `requestIdleCallback`은 브라우저가 완전히 유휴 상태일 때만 실행돼 상호작용 연속 작업에는 예측 가능성이 떨어지고, `requestAnimationFrame`은 디스플레이 주사율에 맞춰 페인트 직전 실행을 보장하지만 백그라운드 탭에서 중단되므로 일반 연산 분산에는 맞지 않는다. 기존 보조 API인 `navigator.scheduling.isInputPending()`은 감지 가능한 입력 유형에 한계가 있고 `continuation` 우선순위 보존 모델이 없다. Web Workers와 OffscreenCanvas는 연산을 메인 스레드 밖으로 분리해 `INP`와 `LoAF` 차단 시간을 제거하지만 DOM 직접 접근이 불가하고 직렬화·메시지 전달 비용이 발생한다. 오픈소스 생태계에서도 React 실험용 `SchedulerPostTask.js`가 내부 레인을 3단계 우선순위에 매핑하며, GoogleChromeLabs의 `scheduler-polyfill`과 `main-thread-scheduling` 라이브러리, `TaskSignal.any()` 조합으로 컴포넌트 언마운트 시 대기 작업을 일괄 취소하는 패턴이 쓰인다.

## 3. 실증 사례

**1. Airbnb 검색 결과 페이지**

- **상황**: 모바일 검색 결과 페이지의 초기 렌더링과 하이드레이션 과정에서 캐러셀 이미지 프리패칭과 분석 스크립트 등 비긴급 작업이 메인 스레드를 함께 점유해 모바일 웹 평균 TBT(Total Blocking Time)가 약 16초에 달했다 [5].
- **한 일**: Chrome 팀과 협업해 `scheduler.postTask()`를 도입하고, 캐러셀 이미지 프리패칭과 분석 스크립트 같은 비긴급 작업의 우선순위를 낮춰 사용자 차단 작업이 먼저 실행되도록 분리했다 [5].
- **결과(수치)**: 모바일 웹 평균 TBT를 약 16초에서 ~6초 수준으로 약 10초 단축했다 [5].
- **출처**: Airbnb Engineering 블로그 [5]

**2. Trendyol 상품 목록 페이지(PLP)**

- **상황**: 구버전 React 환경으로 동작하는 터키 이커머스 Trendyol의 모바일 상품 목록 페이지(PLP)에서 긴 작업이 겹치며 모바일 `INP`가 약 963ms를 기록했다 [7].
- **한 일**: Chrome DevTools와 PageSpeed Insights로 병목 태스크를 분석한 뒤 `await scheduler.yield()` 기반으로 50ms 초과 긴 태스크를 분할해 양보 지점을 배치했다 [7].
- **결과(수치)**: 모바일 `INP`를 50% 감축했고 검색 결과 클릭률(CTR) +1% 상승을 관측했다 [7].
- **출처**: web.dev Trendyol 사례 연구 [7]

**3. QuintoAndar 매물 탐색 페이지**

- **상황**: 긴 메인 스레드 태스크와 불필요한 서드파티 픽셀 스크립트로 인해 전체 페이지 중 양호한 `INP`(200ms 이하) 비율이 42%, 불량 비율이 32% 수준에 머물러 있었다 [8].
- **한 일**: 비동기 태스크 분할·양보 패턴을 적용해 메인 스레드를 반환하고 불필요한 서드파티 픽셀을 제거했다 [8].
- **결과(수치)**: `INP`를 80% 줄였고 양호한 `INP`(200ms 이하) 페이지 비율을 42%에서 78%로 끌어올렸으며(불량 비율 32% → 6.9%), 전년 대비 전환율 +36%를 기록했다 [8]. (유사하게 긴 클라이언트 스크립트를 분할 양보한 redBus 역시 `INP` 지연 72% 개선과 예약·매출 전환 +7%를 달성했다 [9].)
- **출처**: web.dev QuintoAndar 사례 연구 [8]

## 4. 코드로 확인하기

다음 코드는 `LoAF`의 `blockingDuration`을 관찰하면서 50ms 시간 예산을 초과할 때만 `scheduler.yield()`(미지원 환경은 `MessageChannel`)로 양보하고, `TaskController`로 우선순위와 취소를 제어하는 완전한 실행 예시입니다 [6][13][16][17].

```js
if (PerformanceObserver.supportedEntryTypes?.includes('long-animation-frame')) {
  const observer = new PerformanceObserver((list) => {
    const entries = list.getEntries();
    for (const entry of entries) {
      if (entry.blockingDuration > 0) {
        console.log('blockingDuration(ms):', entry.blockingDuration, 'scripts:', entry.scripts.length);
      }
    }
  });
  observer.observe({ type: 'long-animation-frame', buffered: true });
}

function yieldToMain() {
  if (globalThis.scheduler && typeof globalThis.scheduler.yield === 'function') {
    return globalThis.scheduler.yield();
  }
  return new Promise((resolve) => {
    const channel = new MessageChannel();
    channel.port1.onmessage = () => resolve();
    channel.port2.postMessage(null);
  });
}

async function runChunkedWork(totalCount, budgetMs = 50) {
  const startedAt = performance.now();
  let sliceStart = startedAt;
  let sum = 0;
  for (let i = 0; i < totalCount; i += 1) {
    sum += Math.sqrt(i + 1);
    if (i % 1000 === 0 && performance.now() - sliceStart >= budgetMs) {
      await yieldToMain();
      sliceStart = performance.now();
    }
  }
  console.log('Elapsed(ms):', Math.round(performance.now() - startedAt), 'sum:', Math.round(sum));
}

const controller = typeof TaskController === 'function' ? new TaskController({ priority: 'user-visible' }) : null;
const ignoreAbort = (err) => {
  if (err?.name !== 'AbortError') throw err;
};
if (controller && globalThis.scheduler?.postTask) {
  globalThis.scheduler.postTask(() => runChunkedWork(5000000, 50), { signal: controller.signal }).catch(ignoreAbort);
} else {
  runChunkedWork(5000000, 50).catch(ignoreAbort);
}
```

- **1~11행**: 브라우저가 `long-animation-frame` 타입을 지원하면 `PerformanceObserver`를 등록하고, `list.getEntries()`로 받은 `entries`를 순회하며 50ms 초과 차단 시간인 `blockingDuration`과 원인 `scripts` 개수를 출력한다 [16].
- **13~22행**: `yieldToMain()`은 `scheduler.yield()`가 있으면 우선순위 상속이 가능한 네이티브 양보를 호출하고, Safari처럼 미지원 브라우저에서는 4ms 클램핑이 없는 `MessageChannel` 매크로태스크로 폴백한다 [4][6][17].
- **24~27행**: 전체 소요 시간 측정용 `startedAt`, 현재 청크 시작 시각 `sliceStart`, 연산 누적 변수 `sum`을 초기화한다.
- **28~34행**: 500만 회 연산을 수행하되 매 반복이 아닌 1,000회마다 `performance.now() - sliceStart >= budgetMs`를 검사해 50ms 예산이 찼을 때만 `await yieldToMain()`을 호출하고 `sliceStart`를 갱신한다.
- **35행**: 루프 종료 뒤 전체 경과 시간(ms)과 누적 결과를 출력해 양보 오버헤드가 과도하지 않은지 확인한다.
- **37~45행**: `TaskController`로 `user-visible` 우선순위와 `signal`을 생성한 뒤 `scheduler.postTask()`로 작업을 등록하고, 양보 중 `abort()`로 `AbortError`가 발생했을 때만 무시하도록 예외를 처리한다 [13].

## 5. 실무에서 걸리는 곳

**경계 사례**

- **과도한 양보 오버헤드**: 루프의 1~2개 항목마다 `await scheduler.yield()`를 호출하면 컨텍스트 스위칭과 태스크 재큐잉 비용이 누적되어 전체 완료 시간이 크게 늘어난다. 배치 단위(`i % 50 === 0` 등)나 50ms 경과 시간 기준으로 양보 횟수를 제한해야 한다.
- **`continuation` 기아 위험**: `scheduler.yield()` 이후 재개되는 `continuation`은 일반 신규 태스크보다 높은 우선순위를 갖는다 [6][13]. 양보 직후 또 무거운 동기 연산을 연속 실행하면 대기 중인 다른 작업이 지연된다.
- **마이크로태스크 오용**: `Promise.then`이나 `queueMicrotask`로 작업을 쪼개면 현재 태스크 종료 직후 큐가 빌 때까지 연속 실행되므로 메인 스레드를 브라우저에 돌려주지 못해 `LoAF`와 `INP`가 악화된다.
- **페인트 시점 보장 불가**: `scheduler.yield()`는 태스크 큐에 양보할 뿐 디스플레이 주사율에 동기화되지 않으므로, 로딩 UI 등 시각적 변경이 다음 청크보다 먼저 화면에 그려져야 한다면 `requestAnimationFrame`과 구분해야 한다 [18].
- **교차 브라우저 편차와 `AbortError`**: Safari 미지원으로 `MessageChannel`이나 `setTimeout(0)` 폴백을 타면 네이티브 우선순위 상속이 사라져 서드파티 스크립트와 일반 큐에서 경쟁하며, 브라우저별 `INP`·`LoAF` 개선 폭이 달라진다 [4][12][17]. 또한 `await scheduler.yield()` 대기 중 연결된 `TaskSignal` 또는 `AbortSignal`이 중단되면 반환 Promise가 `AbortError`로 거부되므로 호출부에서 이를 처리해야 한다 [13].

**측정 방법과 디버깅 순서**

1. Chrome DevTools, PageSpeed Insights, 그리고 `PerformanceLongAnimationFrameTiming`의 `blockingDuration` 및 `scripts` 배열로 50ms를 넘는 `long task`와 원인 스크립트 URL·호출자를 특정한다 [7][16].
2. 병목 구간에 `Promise.then`·`queueMicrotask` 연속 체인이나 중첩 `setTimeout(0)` 4ms 클램핑으로 인한 누적 대기(~200ms 이상)가 숨어 있지 않은지 확인한다 [17].
3. 비긴급 프리패칭·분석·초기화는 `scheduler.postTask()`의 `background` 등으로 분리하고 [5], 단일 긴 루프에는 배치/50ms 예산 단위로 `await scheduler.yield()`(`MessageChannel` 폴백 포함)를 적용한다 [6][17].
4. 적용 후 `LoAF`의 `blockingDuration` 감소치, `INP` 200ms 이하 비율 변화, 총 작업 완료 시간 증가 여부, 그리고 Safari 폴백 환경에서의 수치 편차를 비교해 검증한다 [4][8][16][17].

## 6. 다른 사람에게 설명하기

Prioritized Task Scheduling API는 50ms를 넘는 `long task`를 분할할 때 `setTimeout(0)`의 4ms 중첩 클램핑과 큐 후순위 밀림을 피하고 우선순위를 유지한 채 `INP`와 `TBT`를 낮추는 표준 API다 [5][6][17]. Airbnb(모바일 TBT 약 16초 → ~6초), Trendyol(모바일 `INP` 50% 감축), QuintoAndar(`INP` 80% 감소 및 Good 비율 42% → 78%) 등 실서비스에서 정량적 개선이 검증되었으며 Chrome 129와 Firefox 142에서 지원되지만 Safari 미지원으로 Baseline은 Limited availability다 [4][5][7][8][10]. 실무에서는 `LoAF`의 `blockingDuration`으로 50ms 초과 원인을 먼저 측정한 뒤 배치/시간 예산 기준으로 `scheduler.yield()`와 `MessageChannel` 폴백을 조합하고 과도한 양보 오버헤드와 마이크로태스크 오용을 피해야 한다 [16][17].

- 스스로 확인할 질문 1: 중첩 `setTimeout(..., 0)`으로 루프를 50회 분할할 때 추가되는 순수 대기 시간은 몇 ms이며, `MessageChannel` 폴백과 `scheduler.yield()`는 큐 우선순위 측면에서 어떤 차이가 있는가?
- 스스로 확인할 질문 2: `LoAF`(`PerformanceLongAnimationFrameTiming`)의 어떤 두 속성을 확인하면 50ms 초과 차단 시간과 원인 스크립트를 함께 특정할 수 있는가?
- 스스로 확인할 질문 3: `scheduler.yield()`를 루프의 매 1~2회 반복마다 호출하거나 양보 후 다시 무거운 연산을 실행하면 각각 어떤 성능 부작용이 발생하는가?

## 핵심 낱말

- `scheduler.yield()` — long task를 분할할 때 async 함수 실행을 일시 중단하고 우선순위를 유지한 채 후속 실행을 예약하는 메서드
- `scheduler.postTask()` — user-blocking·user-visible·background 우선순위와 지연, 취소 시그널을 지정해 작업을 등록하는 메서드
- `INP` — 사용자 입력 시작부터 다음 프레임 페인트 완료까지 지연 시간을 측정해 200ms 이하를 목표로 하는 Core Web Vital 지표
- `long task` — 메인 스레드를 50ms 이상 연속 점유해 입력 처리와 프레임 렌더링을 막는 단일 태스크
- `blockingDuration` — LoAF(PerformanceLongAnimationFrameTiming) 엔트리에서 50ms 임계치를 넘어 메인 스레드를 차단한 누적 시간(ms)
- `continuation` — scheduler.yield() 호출 뒤 기존 태스크의 우선순위와 AbortSignal을 상속해 재개되는 후속 작업 단위
- `TaskController` — AbortController를 확장해 작업 취소뿐 아니라 setPriority()로 실행 전후 우선순위를 동적 변경하는 컨트롤러
- `entries` — PerformanceObserver의 getEntries() 등으로 수집한 성능 측정 항목(LoAF 엔트리 등) 배열 (다시)

## 참고 자료

1. [Scheduler - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler)
2. [Scheduler: postTask() method - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask)
3. [Scheduler: yield() method - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield)
4. [Scheduler API | Can I use](https://caniuse.com/?search=scheduler)
5. [Building a Faster Web Experience with the postTask Scheduler | Airbnb Engineering](https://medium.com/airbnb-engineering/building-a-faster-web-experience-with-the-posttask-scheduler-276b83454e91)
6. [Optimize long tasks / scheduler.yield() | Chrome for Developers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFvlNdVoJe4UQV5bij4b5tE2Y5BqzltuKRC-_8O1Wji245R4QPm4w08vOoT47ql8HSwPIe-D1y8bdy-FEHswD29OozQnJhgKliCc1jXivVO0D-uDvxeXYm9pIT9EyLtUmX0G8mzNj5n2zfJhA==)
7. [Trendyol INP Case Study | web.dev](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHkLJi-71ISP2zlvoO53MNkTUMHWupbqGFj4nG99KcPA77rPCvQxR_GoHGd0Zl0q76G45V1f-nLCgJgy5PO04ePF90iom3r7Vt7WefCh_WzojDidD4lsGPC6xXGlpHi)
8. [QuintoAndar INP Case Study | web.dev](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEyE7tcbyIh78MEIAoHw6GsbUa_ttzB2VpPkH5j1Ex4AP8dh5dQdFN5MzFosPf8FWwPJzu-60_Lv8tw0tIEdkgh-KV_x95ojsid0iXpka5dB4PY0ewk9ZBlTODM4DwhBbcV3w==)
9. [redBus INP Case Study | web.dev](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE28k0DKl6L-B8EGriVZj-6JCY2LdnJlwhgcmPhCWyA16i5ryUZdiVc_0B-UF1oyaJyhFBZ9NoQ_twAt9f7JchzI0SrXLJEwF9RFaEaUnh-THO1AjslEjVRTikCF7s=)
10. [Firefox 142 Release Notes | Mozilla](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFhKayY2gxVY260CPjVjkWpokCvNSmkHGIecsyrt0gnY_dxK5kJjNEPX06tW733vG4WqjPbokV6oCzbvmzCTcwHaKB56qkqRA1cS5F2dRfpVjH42xqjSAvsbYUxOV1uhE6PQvklGEHy39__-k6oiElLKRgRxiw88giOlXo=)
11. [Firefox 142 for developers | MDN / Mozilla](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQErf_VAQAYDwnHcY87kDt30p7fYZKQdgTkWMbA0yMWGyDkmAc8lCJFXH6fC2QeVe4_1dvDYo-kWc5wt3zhGawmUE2SGGqVi3dsP3KFB5254qvNtCu1LLo7X-rkNNrbPzjmrg9Uqy5S00OcmmmZ1MSJXa6zv6lGRdqgTJmQ=)
12. [WebKit/standards-positions Issue #361: Prioritized Task Scheduling | GitHub](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGOFG2FCuBIvR_My-t5Brq-KcNFstrTA8cG3aw2rax7JWi9PKWRoo9MVpR3cl7zG2nyDl2a4r2NGIlEEKfZF7oxunLdqzXg2AXUfqooQP9Qca7Orj__EVIR4A89IGySw2c2_WtIsJu29qjcbtjZzg==)
13. [Prioritized Task Scheduling Specification | WICG](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG2LUD6ezV_EVe9WBhyc80WXNQiF1qEaE_TCKrTCyd2OuG84a1NHgiFr0ymqtZmspSgH-l3iHzDHSnJ-cGZfnr_wFSSc93Xvx3XM8kuVjwrHGvWMaBTsCaCA6Qv4Q==)
14. [Web Almanac 2024: JavaScript | HTTP Archive](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEQ_Oc3dmDYHvOTRYK-rcFg1eFLniLwgk1zBpLv5uLiSA5bWafnMKFawsMQ7bwXwCrBBA8JxQ9-ieGAlt9JkB4DscWS0jvcimf2E5iLgDeCgD_-V9lUR41PFIhXhzelwk04GVkX5Bd18Q==)
15. [Web Almanac 2022: JavaScript | HTTP Archive](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHO2tyDC7EdJD-MrvK1H5O02jeIPBbAc0emju7A0LVJlDrGInCbFLH20GyJAKqbWtzBsjyVD7M4W3kBXZJGwl_ymKlJ10EvRM1nyZ9i3AC_xCgtEcUkxIOzpFlFt6_k-NnJypiSQRtbyA==)
16. [PerformanceLongAnimationFrameTiming (LoAF) | MDN](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHk6pmdi_pzAIl1Vrihk01V_kL6pS6qYb3sUMnZvJ3-Nn5F7W8UHolnG_5kp62YB6-soP6Eq4r8C5KrL1zY1GAWK5NfcRb40jCcQxTBqWef1NITIaiAdUaMrsMHTzK0Ofdb9lm59EP_VeqZW-Rj6uL8zQurNhkUytT4E4SpMOEUS3Yqd_hg7eC53K9CSre8vQPb)
17. [setTimeout 4ms clamp vs MessageChannel | Macarthur.me](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGodsHm1-Igiz0yu-on1-7k0jGPXYbjMkMkXtEUR7BOW9W8vmmjz897kacLC5rTc7LZlVmIJKM2ft936lIaqNWwT1f5HFIPeaBP2OAXOLTZkDe88LOoJo3ZGiSA)
18. [scheduler.yield() and Rendering/Paint Timing | PerfPlanet](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHmHKcGa06UxDMxJ_D7Lyd1gf6ePYQ-fl1tamB1WtYtMAQWaFajpLPcw7aYNDruKTnriiPNYQxCIqCp89Fx1XeSaotDK2W5O-NH1eyWBiZHDo8i8R-kJ9XgdbKqnkzhqeljFoMPCxraPTPcHqJGAqepWIRiPrdzBL9l10Q17GkdbZxTlRq7Y2CTSpoT9bPp7K4YURK_yrdpgt_joMR9wwRokWMp57Zc75qfc=)
19. [Scheduler.yield() Feature Entry | Chrome Platform Status](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEY7Cekvxh-IZNtphpL2WhyabNQpwDNzdTbbk1xWKE7fxpuCVnaHARDhED1BmXpU7__i3rCH9fvH8WzyKBFdeOzOaM2itHYSWTOsA79GiV_aybPKqH-_lhSn9y9aX5O4w==)

조사: 2026-12-06

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
