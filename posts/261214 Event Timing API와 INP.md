# 261214 Event Timing API와 INP

> 한 줄 요약: 사용자 입력부터 다음 프레임 페인트까지의 전체 응답 지연을 측정하는 Event Timing API와 INP의 구조 · 실무 적용 · 한계를 정리한다. · 분야: 성능(rAF · 스케줄링 · Core Web Vitals) · Baseline: Newly available (Baseline 2025, Safari 26.2 포함) · 읽는 시간 약 8분

## 1. 왜 쓰는가

화면 응답성이 비즈니스 지표에 직접 영향을 준다는 사실은 여러 실증 사례로 확인됐다. Disney+ Hotstar는 스마트 TV와 셋톱박스(Chrome 68 등 구형 엔진 포함) 환경에서 평균 INP 675ms를 트레이 내비게이션과 초기 로드 스크립트 최적화로 272ms(61% 감소, 트레이 지연 400ms→100ms)까지 낮춘 뒤 사용자당 주간 카드 조회수가 111회에서 226회로 100% 증가했다[9]. Trendyol 역시 모바일 PLP 페이지의 963ms INP를 절반으로 줄여 검색 결과 클릭률(CTR) 1% 상승을 기록했다[8].

기존 지표였던 FID(First Input Delay)는 페이지의 첫 번째 입력에서 이벤트 핸들러가 시작되기 전까지의 대기 시간(`processingStart - startTime`)만 쟀다[1][3]. 따라서 핸들러 내부 실행 시간, 화면이 다시 그려지는 렌더링 지연, 페이지 수명 주기 후반에 발생하는 느린 상호작용을 측정하지 못했다[3].

수동으로 `performance.now()`와 `requestAnimationFrame`을 감싸는 방식도 특정 핸들러 내부만 잴 뿐 브라우저 이벤트 큐 대기 시간과 제3자 스크립트 간섭, 페인트 완료 시점까지 일관되게 포착하기 어려웠다. 이 공백을 메우기 위해 W3C Event Timing API가 도입됐고, 이를 기반으로 페이지 방문 전체 기간의 상호작용 응답성을 평가하는 INP(Interaction to Next Paint)가 2024년 3월 FID를 대체해 정식 Core Web Vital이 됐다[2][3]. 2025년 12월에는 Safari 26.2(iOS 포함)가 Event Timing API를 지원하면서 전 주요 브라우저에서 동작하는 Baseline 2025(Newly available)가 완성됐다[1][5].

## 2. 핵심 개념

![PerformanceEventTiming 시간 구간과 INP 분해](assets/261214-inp-timeline.svg)

Event Timing API의 중심 객체는 `PerformanceEventTiming`이다[1]. 이 엔트리는 입력 발생 시각(`startTime`), 핸들러 시작 시각(`processingStart`), 핸들러 종료 시각(`processingEnd`), 입력부터 다음 프레임 페인트 준비 완료까지의 총 시간(`duration`)을 노출한다[1][3].

하나의 논리적 상호작용 지연은 세 구간으로 분해된다[1][4].
- `input delay`: `processingStart - startTime`으로, 입력이 발생한 뒤 메인 스레드에서 실행 중이던 이전 태스크가 끝나고 핸들러가 시작될 때까지의 대기 시간이다[1][4].
- Processing Duration: `processingEnd - processingStart`로, 등록된 이벤트 핸들러들이 실제로 실행된 시간이다[1][4].
- `presentation delay`: 핸들러 종료(`processingEnd`) 이후 브라우저가 스타일 재계산, 레이아웃, 페인트를 거쳐 다음 프레임을 화면에 표시하기까지의 지연 시간이다[1][4]. 이 구간의 렌더링 단계 시작 시각을 파악할 때는 LoAF(Long Animation Frame) 엔트리의 `renderStart`를 교차 참조한다[4][6].

![interactionId 묶기와 INP 필터링 구조](assets/261214-interaction-grouping.svg)

사용자가 한 번 클릭하거나 키를 누르면 `pointerdown`·`pointerup`·`click` 또는 `keydown`·`keyup`처럼 여러 DOM 이벤트가 연쇄 발생한다[1][2]. W3C 스펙은 이를 중복 집계하지 않도록 0보다 큰 정수 `interactionId`로 묶어 각 상호작용에서 가장 큰 `duration`을 대표 지연으로 취한다[1][2]. 반면 `scroll`, `mousemove`/`hover`, `zoom` 같은 연속 입력은 `interactionId`가 0으로 남아 INP 계산에서 제외되며 `performance.eventCounts`로 전체 디스패치 횟수만 집계된다[1][2].

브라우저는 기록 오버헤드를 줄이기 위해 기본적으로 `duration`이 104ms 이상인 이벤트만 버퍼에 저장한다[2]. `durationThreshold` 옵션으로 임계값을 낮출 수 있지만 스펙상 최솟값은 16ms로 제한된다(Google의 `web-vitals` 라이브러리는 기본 40ms를 사용한다)[2][6]. 페이지 전체의 INP는 이산 상호작용 횟수(`performance.interactionCount`)가 50회 미만이면 최악 단일 상호작용을, 50회 이상이면 50건마다 최악 1건(상위 2%)을 제외한 약 98번째 백분위수(p98)를 취한다[3][6]. CrUX 기준 전체 방문의 75번째 백분위수(p75)가 200ms 이하이면 Good, 200~500ms는 Needs Improvement, 500ms 초과는 Poor로 판정한다[3].

## 3. 동작 원리

```diagram
종류: 시퀀스
[사용자 입력]
[메인 스레드]
[렌더링 파이프라인]
[PerformanceObserver]
== 입력 및 핸들러 실행 ==
사용자 입력 -> 메인 스레드 : pointerdown 또는 click 발생 (startTime 기록)
메인 스레드 -> 메인 스레드 : 대기 중인 기존 태스크 완료 (input delay)
메인 스레드 -> 메인 스레드 : 이벤트 핸들러 실행 (processingStart ~ processingEnd)
== 다음 프레임 페인트와 기록 ==
메인 스레드 -> 렌더링 파이프라인 : 스타일 · 레이아웃 · 페인트 수행 (presentation delay)
렌더링 파이프라인 --> 메인 스레드 : 다음 프레임 페인트 준비 완료 (duration 확정)
메인 스레드 -> 메인 스레드 : 8ms 단위 반올림 및 durationThreshold(기본 104ms) 비교
메인 스레드 --> PerformanceObserver : 조건 충족 엔트리를 entries 배치로 비동기 전달
```

입력이 발생하면 브라우저는 해당 이벤트의 `startTime`과 동일 사용자 행동에 속하는 `interactionId`를 부여한다[1][2]. 메인 스레드의 기존 태스크가 끝나고 이벤트 핸들러가 실행되면 `processingStart`와 `processingEnd`가 기록된다[1][3]. 이후 렌더링 파이프라인이 다음 프레임을 페인트할 준비를 마치면 `duration`이 확정된다[1][3].

이때 타이밍 기반 부채널 공격(Spectre 등)을 막기 위해 `duration`은 8ms 단위로 반올림되어 노출된다[2]. 브라우저 기본 `durationThreshold`가 104ms인 이유도 100ms를 넘는 첫 번째 8의 배수가 104ms이기 때문이다[2]. 단, 첫 번째 입력(`first-input`)은 임계값 미만이라도 예외적으로 버퍼에 남는다[2].

조건을 통과한 엔트리는 `PerformanceObserver` 콜백에 전달되는 `list.getEntries()`의 `entries` 배열로 비동기 전달된다[1][2]. `entries`는 `observe` 호출 시점마다 누적 전체가 커지는 배열이 아니라 새로 전달된 배치 목록이며, `buffered: true`로 과거 기록을 읽을 때는 최대 150개까지만 유지된다[1][2]. INP는 페이지 수명 주기 전체에서 가장 느린 축에 속하는 상호작용을 반영하므로 보통 `visibilitychange` 또는 `pagehide` 시점에 최종 점수를 확정한다.

## 4. 기본 사용법

아래 코드는 `PerformanceObserver`로 `event` 엔트리를 구독해 `interactionId`별 최대 지연을 누적하고, 페이지가 숨겨질 때 p98 기준 INP와 세 구간 지연을 계산하는 완전한 실행 예시다[1][2][3][6].

```js
const interactionMap = new Map();

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.interactionId) continue;

    const prev = interactionMap.get(entry.interactionId);
    if (!prev || entry.duration > prev.duration) {
      interactionMap.set(entry.interactionId, {
        duration: entry.duration,
        inputDelay: entry.processingStart - entry.startTime,
        processingTime: entry.processingEnd - entry.processingStart,
        presentationDelay: entry.duration - (entry.processingEnd - entry.startTime),
        name: entry.name,
        target: entry.target,
      });
    }
  }
});

observer.observe({ type: 'event', buffered: true, durationThreshold: 40 });

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState !== 'hidden' || interactionMap.size === 0) return;

  const sorted = [...interactionMap.values()].sort((a, b) => b.duration - a.duration);
  const totalCount = performance.interactionCount || sorted.length;
  const ignoreCount = Math.floor(totalCount / 50);
  const inpEntry = sorted[Math.min(ignoreCount, sorted.length - 1)];

  console.log('INP(ms):', inpEntry.duration, inpEntry);
});
```

- 1행: `interactionId`를 키로 각 상호작용의 최악 엔트리를 저장할 `Map`을 생성한다.
- 3~5행: `PerformanceObserver` 콜백에서 `list.getEntries()`로 `entries` 배치를 순회하고, `interactionId`가 0인 비이산 입력(`scroll` 등)을 건너뛴다[1][2].
- 7~16행: 같은 `interactionId` 중 가장 큰 `duration`을 가진 엔트리를 선택해 `inputDelay`, 처리 시간, `presentationDelay`, 이벤트 이름, 대상 노드를 기록한다[1][4].
- 20행: `buffered: true`로 초기화 이전 이벤트(최대 150개)를 포함하고, `web-vitals`와 같은 40ms `durationThreshold`를 설정해 40~104ms 병목도 수집한다[2][6].
- 22~28행: `visibilitychange`에서 문서가 `hidden`이 되면 내림차순 정렬 뒤 `performance.interactionCount`를 50으로 나눈 몫만큼 최악 건을 제외해 p98 INP를 산출한다[3][6].

## 5. 실무 예시

### 사례 1: Trendyol — `scheduler.yield()`로 긴 태스크 분할
- 상황: 모바일 상품 목록 페이지(PLP)에서 클릭 후 동기 연산이 메인 스레드를 오래 점유해 INP가 약 963ms에 달했다[8].
- 코드 (`scheduler.yield()`를 활용한 태스크 분할 패턴):
```js
async function handleFilterClick(items, applyFilter) {
  updateButtonPressedState();
  if ('scheduler' in window && 'yield' in scheduler) {
    await scheduler.yield();
  }
  applyFilter(items);
}
```
  1행 비동기 클릭 핸들러 진입 뒤 2행에서 즉각적인 UI 상태만 먼저 갱신하고, 3~5행에서 `scheduler.yield()` 지원 여부를 확인해 메인 스레드 제어권을 브라우저 렌더링에 양보한 뒤 6행의 무거운 필터 연산을 실행한다[4][8].
- 결과: INP를 50% 단축했고 검색 결과 CTR 1% 상승을 달성했다[8].
- 주의점: `scheduler.yield()`를 지원하지 않는 구형 브라우저 환경에서는 기존 동기 경로로 폴백하므로 긴 작업 자체의 연산량 축소도 병행해야 한다.

### 사례 2: Fotocasa — React 상태 국소화로 리렌더 차단
- 상황: 검색 필터 열기/닫기 상태를 상위 래퍼 컴포넌트가 관리해 버튼 한 번 클릭에 페이지 전체 리렌더가 발생했다[10].
- 코드 (상태 국소화 패턴):
```jsx
function FilterButton({ label, children }) {
  const [isOpen, setIsOpen] = React.useState(false);
  return (
    <div>
      <button type="button" onClick={() => setIsOpen((v) => !v)}>{label}</button>
      {isOpen ? children : null}
    </div>
  );
}
```
  1~2행에서 열림 여부 `isOpen` 상태를 상위 검색 결과 페이지가 아닌 `FilterButton` 내부로 이동시켜, 5행 클릭 시 6행 하위 패널만 마운트되도록 범위를 제한한다.
- 결과: 데스크톱 실험실 INP를 440ms에서 64ms로 줄였고 핵심 전환(문의·전화 리드)이 27% 증가했다[10].
- 주의점: 외부에서 필터 열림 상태를 일괄 초기화해야 하는 요구사항이 있다면 전역 상태 대신 최소 범위 컨텍스트나 명령형 핸들로 분리해 리렌더 전파를 막아야 한다.

### 사례 3: GoogleChrome/web-vitals — LoAF 결합 귀속 분석
- 상황: Event Timing API만으로는 `presentation delay` 구간에서 어떤 스크립트가 프레임을 지연시켰는지 알 수 없다[4][6].
- 코드 (`web-vitals/attribution` 및 LoAF `renderStart` 교차 관측 예시):
```js
import { onINP } from 'web-vitals/attribution';

onINP((metric) => {
  console.log(metric.value, metric.attribution);
}, { durationThreshold: 40 });

new PerformanceObserver((list) => {
  for (const frame of list.getEntries()) {
    console.log(frame.renderStart, frame.scripts);
  }
}).observe({ type: 'long-animation-frame', buffered: true });
```
  1~5행은 `web-vitals/attribution`의 `onINP()`를 `durationThreshold` 40ms로 호출해 INP와 단계별 원인 귀속 데이터를 수집한다[6]. 7~11행은 `long-animation-frame` 엔트리에서 `renderStart`와 실행 스크립트 목록(`scripts`)을 읽어 Event Timing과 교차 대조하는 구조를 보여준다[4][6].
- 결과: 오픈소스 `web-vitals`는 실제 RUM 환경에서 `PerformanceObserver('event')`, `interactionCount`, LoAF의 `renderStart`·`scripts`를 조합해 입력·처리·렌더링 세 단계 병목을 자동 추출하는 사실상의 표준 도구로 쓰인다[4][6].
- 주의점: `onINP()`는 기본적으로 페이지 이탈 시점에 보고되므로 SPA 라우트 단위 측정이 필요하면 `{ reportSoftNavs: true }` 같은 옵션을 확인해야 한다[6][7].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| `input delay`, 핸들러 실행, `presentation delay`까지 다음 페인트 전 과정을 측정한다[1][4] | 기본 `durationThreshold`(104ms)로는 40~100ms 구간 병목이 버퍼에 남지 않는다[2][6] |
| `interactionId`로 연쇄 이벤트를 하나의 논리적 상호작용으로 묶어 중복을 막는다[1][2] | `duration`이 8ms 단위로 반올림되고 최소 임계값이 16ms여서 정밀 벤치마크에 맞지 않는다[2] |
| `durationThreshold`와 150개 버퍼 상한으로 저부하 수집이 가능하다[1][2] | 페이지 수명 주기 기반이라 최종 값이 이탈 시점(`visibilitychange`/`pagehide`)에 확정된다 |
| Safari 26.2 지원(Baseline 2025)으로 iOS 포함 전 주요 브라우저 RUM 비교가 가능하다[1][5] | 지연 원인이 특정 스크립트인지 스타일 재계산인지 단독으로 알려주지 않는다[4] |

## 7. 한계와 함정

- DOM 제거와 Shadow DOM: 측정 시점에 대상 노드가 문서에서 분리됐거나 Shadow DOM 내부에 있으면 `PerformanceEventTiming.target`은 `null`을 반환한다[1]. 웹 컴포넌트 기반 디자인 시스템에서는 접근성 초점 대상이나 실패한 컨트롤을 `target`만으로 역추적하기 어렵다.
- 비이산 입력과 DOM 변경 무관성: `scroll`, `mousemove`/`hover`, `zoom`은 `interactionId`가 0이라 INP에 잡히지 않는다[1][2]. 반대로 UI를 전혀 바꾸지 않는 핸들러라도 동기 작업이 메인 스레드를 점유해 다음 페인트를 늦추면 그대로 높은 INP로 측정된다.
- 버퍼 상한(150개)과 늦은 구독: 초기화 스크립트 뒤늦게 `PerformanceObserver`를 등록하면 `buffered: true`를 써도 과거 느린 이벤트는 최대 150개까지만 유지된다[1][2].
- 보안 및 교차 출처 격리: Spectre 등 타이밍 기반 부채널 공격을 막기 위해 `duration`은 8ms 단위로 반올림된다[2]. 또한 XS-Leaks 방지를 위해 교차 출처 `iframe` 내부 상호작용의 `target`과 상세 타이밍은 부모 프레임의 `PerformanceObserver`에 노출되지 않는다[1][2].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| Event Timing API (INP) | 실사용자 상호작용 응답성(RUM) 전반 측정 | 낮음 (104ms 기본 필터, 150개 상한)[1][2] | 원인 스크립트 미식별, 8ms 반올림[2][4] |
| FID (`first-input`) | 레거시 첫 입력 대기 시간 비교(2024년 3월 대체)[2][3] | 매우 낮음 (첫 1건)[2] | 처리·렌더링 지연과 이후 상호작용 누락[3] |
| Long Tasks API (`longtask`) | 50ms 이상 메인 스레드 점유 태스크 탐지 | 낮음 | 특정 클릭·키 입력과 연결 및 원인 스크립트 식별 어려움 |
| LoAF (`long-animation-frame`) | 50ms 이상 프레임의 `renderStart`·`scripts` 원인 분석 | 중간 (Event Timing과 병행)[4] | 단독으로는 `interactionId` 기반 사용자 행동 단위 집계 불가 |
| 수동 `performance.now()` + rAF | 단일 함수 내부 실행 구간 프로파일링 | 개발자 래핑 코드 필요 | 큐 대기(`input delay`)·제3자 스크립트 간섭 포착 불가 |

이것을 고르지 않는 경우: 16.6ms(60Hz) 프레임 내부의 미세 연산 시간을 잴 때는 8ms 반올림과 16ms 최소 `durationThreshold` 때문에 적합하지 않다[2]. 또한 스크롤·마우스 이동 같은 연속 입력 성능이나 교차 출처 `iframe` 내부 상호작용, 지연의 정확한 스크립트 출처 단독 파악에는 Event Timing API 대신 LoAF나 전용 프로파일러를 써야 한다[1][4].

## 9. 대비와 새로운 시도

2025년 12월 Safari 26.2(iOS Safari 26.2 포함)가 `PerformanceEventTiming`, `interactionId`, `performance.eventCounts`, `performance.interactionCount`를 일괄 도입하면서 모바일 웹 RUM의 큰 공백이 해소됐다[1][5]. 이제 데스크톱과 iOS 모바일 웹 전반에서 동일한 표준 API로 응답성을 비교할 수 있다[1][5].

SPA 환경에서는 클라이언트 라우트 전환 뒤의 상호작용이 초기 페이지 로드와 섞이는 문제가 남아 있었다. 이를 풀기 위해 Chrome 151에서 `soft navigation`(`soft-navigation`, `interaction-contentful-paint`) API가 도입됐고, CrUX에도 `experimental_interaction_to_next_paint_with_softnavs` 실험 지표가 추가됐다[7]. `web-vitals` 역시 `{ reportSoftNavs: true }` 옵션으로 라우트별 INP 귀속을 세분화하고 있으며, 실무에서는 Event Timing과 LoAF(`renderStart`·`scripts`), `scheduler.yield()`를 결합한 진단·완화 워크플로우가 표준으로 자리 잡고 있다[4][6][7].

## 10. 다른 사람에게 설명하기

Event Timing API는 사용자 입력 시작부터 핸들러 실행과 렌더링을 거쳐 다음 프레임이 화면에 그려지기까지의 전체 시간을 측정하는 브라우저 표준이다. `interactionId`로 연쇄 이벤트를 하나의 사용자 행동으로 묶어 페이지 수명 주기 전체의 p98 응답성을 산출한 지표가 FID를 대체한 INP다. Safari 26.2 지원으로 Baseline 2025에 도달했으며, 실무에서는 LoAF의 `renderStart`로 원인을 찾고 `scheduler.yield()`나 상태 국소화로 지연을 줄인다.

- `durationThreshold` 기본값이 100ms가 아니라 104ms인 이유와, 16ms 이하 지연을 이 API로 측정할 수 없는 구조적 원인은 무엇인가?
- `pointerdown`·`pointerup`·`click`이 한 번의 클릭에서 모두 발생할 때 INP는 세 이벤트의 지연을 어떻게 처리하는가?
- Event Timing API만 수집할 때와 LoAF API의 `renderStart`·`scripts`를 함께 수집할 때 진단할 수 있는 병목 범위는 어떻게 다른가?

## 핵심 낱말

- `PerformanceEventTiming` — 개별 사용자 입력의 시작·핸들러 시작/종료·다음 페인트까지의 총 지연을 담는 Event Timing API의 핵심 `PerformanceEntry` 인터페이스
- `interactionId` — 클릭(`pointerdown`/`pointerup`/`click`)이나 키 입력(`keydown`/`keyup`)처럼 한 번의 사용자 행동에서 파생된 여러 이벤트를 하나로 묶는 정수 식별자
- `durationThreshold` — `PerformanceObserver`가 이벤트 엔트리를 기록·전달하기 위한 최소 지연 시간 임계값(브라우저 기본 104ms, 최소 설정 16ms, `web-vitals` 기본 40ms)
- `input delay` — 사용자 입력 발생(`startTime`)부터 메인 스레드가 비어 이벤트 핸들러 실행이 시작(`processingStart`)되기까지의 대기 시간
- `presentation delay` — 이벤트 핸들러 종료(`processingEnd`) 이후 스타일 재계산·레이아웃·페인트로 다음 프레임이 화면에 표시되기까지의 지연 시간
- `renderStart` — LoAF(Long Animation Frame) 엔트리에서 애니메이션 프레임의 스타일·레이아웃 등 렌더링 단계가 시작된 시각으로, INP 지연 원인 분리에 쓰임 (다시)
- `entries` — `PerformanceObserver` 콜백에서 `list.getEntries()`로 꺼내는 측정 기록 목록(과거 버퍼는 최대 150개까지 보관되며 `observe` 호출마다 누적 객체가 커지는 것이 아니라 새 배치 단위로 전달됨)
- `soft navigation` — SPA에서 전체 문서 새로고침 없이 사용자 상호작용·URL 변경·DOM 갱신으로 라우트가 전환되는 내비게이션(Chrome 151 및 CrUX에서 INP 세분화 지원)

## 참고 자료

1. [MDN Web Docs — PerformanceEventTiming](https://developer.mozilla.org/docs/Web/API/PerformanceEventTiming)
2. [W3C — Event Timing API Specification](https://www.w3.org/TR/event-timing/)
3. [web.dev — Interaction to Next Paint (INP)](https://web.dev/articles/inp)
4. [web.dev — Optimize Interaction to Next Paint](https://web.dev/optimize-inp/)
5. [WebKit Blog — WebKit Features for Safari 26.2](https://webkit.org/blog/17640/webkit-features-for-safari-26-2/)
6. [GitHub — GoogleChrome/web-vitals](https://github.com/GoogleChrome/web-vitals)
7. [Chrome for Developers — Soft Navigations](https://developer.chrome.com/docs/web-platform/soft-navigations)
8. [web.dev Case Study — Trendyol INP](https://web.dev/case-studies/trendyol-inp)
9. [web.dev Case Study — Disney+ Hotstar INP](https://web.dev/case-studies/disney-hotstar-inp)
10. [web.dev Case Study — Fotocasa CWV & INP](https://web.dev/case-studies/fotocasa-cwv)

조사: 2026-12-14

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
