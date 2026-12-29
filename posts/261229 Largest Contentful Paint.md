# 261229 Largest Contentful Paint

> 뷰포트 내 가장 큰 콘텐츠 요소가 렌더링된 시점을 브라우저가 자동으로 기록하는 성능 API · 분야: 관찰 · 측정(Observer · 노출 추적) · Baseline: Newly available (2025년 12월 12일 Safari 26.2 지원) · 읽는 시간 약 7분

## 1. 왜 쓰는가

`load`나 `DOMContentLoaded` 이벤트는 문서와 서브리소스의 로딩 완료 시점을 반환하지만, 지연 로딩과 비동기 이미지 렌더링이 일반화된 웹에서는 사용자가 주요 본문을 실제로 본 시점과 크게 어긋난다. First Contentful Paint(FCP) 역시 첫 번째 텍스트나 이미지 조각이 그려진 시점만 측정하므로 빈 화면 탈출 속도는 보여주어도 핵심 콘텐츠 표시 완료를 대변하지 못한다.

Largest Contentful Paint(LCP) API는 이 공백을 메우기 위해 뷰포트 안에서 가장 큰 이미지 · 비디오 또는 텍스트 블록이 렌더링된 시점을 프로그래매틱하게 기록하는 W3C 표준 인터페이스다 [2][6]. Google Core Web Vitals는 페이지 로드 시작 후 2.5초 이하를 좋음 기준으로 둔다 [2][6]. HTTP Archive Web Almanac 데이터에서 모바일 페이지의 약 73~76%(데스크톱 약 85.3%)는 이미지가 LCP 요소이며 나머지 약 24~27%가 텍스트 블록이다 [17].

실제 서비스 측정에서도 LCP 단축은 사업 지표와 직접 연결되었다. Vodafone의 50/50 A/B 테스트에서는 필드 LCP가 31% 개선되며 매출이 8%, 방문 대비 리드 전환율이 15%, 방문 대비 장바구니 전환율이 11% 증가했다 [18]. The Economic Times는 뉴스 페이지의 렌더링 차단 요소와 스크립트를 최적화해 LCP를 4.5초에서 2.5초로 줄이고 이탈률을 43% 낮추었다 [20]. 2025년 12월 12일 Safari 26.2가 Contentful Paint API를 지원하면서 Chrome 77 · Edge 79 · Firefox 122(2024년 1월)에 이어 주요 브라우저 전반에서 Baseline Newly available(Baseline 2025) 상태에 도달해, 단일 API로 전 엔진 실사용자(RUM) 데이터를 수집할 수 있게 되었다 [4][8][10][27].

## 2. 핵심 개념

LCP 측정 모델은 뷰포트 안에서 후보로 인정하는 요소 집합, 크기 계산 규칙, 제외 휴리스틱, 그리고 시간축의 4개 하위 구간으로 구성된다 [6][7]. 아래 첫 번째 도식은 뷰포트 안에서 어떤 요소가 후보로 채택되고 어떤 요소가 제외되는지 정리한 구조다.

![뷰포트 내 LCP 후보 판정과 제외 조건](assets/261229-lcp-viewport-candidates.svg)

후보로 인정되는 요소는 다섯 종류다 [6].

- `<img>` 요소(`<picture>` 내부 포함) [6]
- `<svg>` 내부의 `<image>` 요소 [6]
- `<video>` 요소(포스터 이미지 로드 시점 또는 첫 프레임 표시 시점 중 이른 쪽 기준) [6]
- CSS `url()`로 불러온 `background-image`가 있는 요소(그라데이션 제외) [6]
- 텍스트 노드나 인라인 텍스트 요소를 자식으로 둔 블록 레벨 요소 [6]

크기(`size`) 계산에서는 화면 표시 크기와 원본(intrinsic) 크기 중 더 작은 값을 사용한다 [6]. 1x1 이미지를 CSS로 크게 늘려 후보로 잡히게 하는 왜곡과, 과도하게 큰 이미지를 작게 축소한 경우의 과대 계산을 동시에 막기 위해서다 [6]. 또한 `opacity: 0`, `visibility: hidden`, `display: none`처럼 보이지 않는 요소와 뷰포트 전체(100% 너비 · 높이)를 덮는 배경성 요소는 제외된다 [6]. Chrome 112부터는 인코딩 바이트 수에 8을 곱해 표시 면적으로 나눈 픽셀당 정보량(BPP)이 0.05 bits per pixel 미만인 저엔트로피 이미지도 후보에서 제외한다 [22].

두 번째 도식은 web.dev가 제시하는 LCP 전체 시간의 4개 하위 구간과 주요 타임스탬프의 위치 관계다 [7].

![LCP 4개 하위 구간과 주요 타임스탬프](assets/261229-lcp-subparts-timeline.svg)

- TTFB(Time to First Byte): 문서 요청부터 첫 바이트 수신까지의 시간 [7]
- Resource load delay: TTFB 이후 LCP 리소스 요청 시작까지 걸린 시간(텍스트 요소는 0) [7]
- Resource load duration: LCP 리소스 다운로드 소요 시간 [7]
- Element render delay: 다운로드 완료(`loadTime`)부터 화면 페인트(`renderTime`)까지 걸린 시간 [7]

`LargestContentfulPaint` 엔트리는 `element`, `size`, `id`, `url`, `loadTime`, `renderTime` 속성을 제공한다 [1]. 여기에 `PaintTimingMixin`을 통해 렌더링 단계 종료 및 페인트 시작 시점인 `paintTime`과 실제 화면 표시 시점인 `presentationTime`(구현 · 보안 정책상 `null` 가능)이 추가되었다 [1][3][5]. 상속 속성 `startTime`은 `renderTime`이 0이 아니면 `renderTime`을, 0이면 `loadTime`을 반환하므로 MDN은 0 방지를 위해 `renderTime` 대신 `startTime` 사용을 권장한다 [1][24].

## 3. 동작 원리

LCP는 단발성 이벤트가 아니다. 브라우저가 더 큰 후보 요소를 렌더링할 때마다 새 `LargestContentfulPaint` 엔트리를 `entries` 배열에 누적 방출한다 [1][6]. 따라서 콜백에서 `list.getEntries()`의 첫 항목이 아니라 마지막 항목(`entries[entries.length - 1]`)을 현재까지의 LCP 후보로 취급해야 한다 [1][6]. 페이지 로드 지표가 이후 상호작용으로 생성된 동적 콘텐츠에 의해 바뀌지 않도록, 브라우저는 사용자의 `keydown` · `pointerdown` · `scroll` 이벤트가 발생하는 즉시 신규 후보 탐색을 종료한다 [2][6].

아래 시퀀스 다이어그램은 초기 로딩 중 후보가 누적되고 `buffered: true` 옵션으로 과거 기록이 복원된 뒤 사용자 입력 시점에 후보가 확정되는 순서를 보여준다.

```diagram
종류: 시퀀스
[문서/DOM]
[브라우저 엔진]
[PerformanceObserver]
[RUM 수집기]
== 초기 로딩 및 후보 누적 ==
문서/DOM -> 브라우저 엔진 : 이미지 · 텍스트 페인트
브라우저 엔진 -> 브라우저 엔진 : 크기 · BPP · 가시성 검사
브라우저 엔진 --> PerformanceObserver : entries 누적 방출
RUM 수집기 -> PerformanceObserver : observe(buffered true)
PerformanceObserver --> RUM 수집기 : 버퍼된 기존 후보 전달
== 후보 확정 및 전송 ==
문서/DOM -> 브라우저 엔진 : keydown · pointerdown · scroll
브라우저 엔진 -> 브라우저 엔진 : 신규 LCP 후보 탐색 종료
RUM 수집기 -> RUM 수집기 : 마지막 엔트리 선택 · 보정
```

후보 평가 내부의 조건 분기를 흐름도로 정리하면 다음과 같다 [6][22].

```diagram
@align center
[요소 페인트]
  img · svg image · video · CSS url · 블록 텍스트
[가시성 필터] 조건
  opacity 0 · display none · 100% 배경 · 0.05 BPP 미만
[제외]
  후보 목록에 미기록
[크기 계산]
  min(표시 크기, 원본 크기)
[최대값 비교] 조건
  이전 최대 크기보다 큰가
[entries 누적]
  새 LargestContentfulPaint 추가
[입력 대기]
  keydown · pointerdown · scroll 시 탐색 종료

요소 페인트 -> 가시성 필터 : 검사
가시성 필터 -> 제외 : 해당함
가시성 필터 -> 크기 계산 : 통과
크기 계산 -> 최대값 비교 : 비교
최대값 비교 -> 제외 : 작거나 같음
최대값 비교 -> entries 누적 : 더 큼
entries 누적 -> 입력 대기 : 갱신
```

이 동작은 W3C Web Performance Working Group이 관리하는 Largest Contentful Paint 스펙과 Paint Timing 스펙(`PaintTimingMixin`)에 정의되어 있다 [2][3]. 후보 요소가 렌더링된 뒤 DOM에서 제거되더라도 이전에 가장 큰 후보였다면 알고리즘상 유효한 기록으로 유지되지만, 콜백 실행 시점에 이미 분리(detached)된 요소라면 `entry.element`는 `null`을 반환한다 [1][2].

교차 출처(cross-origin) 이미지는 `Timing-Allow-Origin`(TAO) 헤더가 없을 때 보안상 기존에 `renderTime`이 0으로 차단되어 `loadTime`으로 폴백되었고, 이로 인해 실제 페인트보다 작게 측정되는 문제가 있었다 [11][24]. Chrome 133부터는 TAO가 없어도 거칠게(coarsened) 반올림된 `renderTime`을 노출하지만, 정밀한 계측과 타 브라우저 · 구버전 호환을 위해서는 여전히 TAO 헤더 설정이 권장된다 [11][24].

## 4. 기본 사용법

실무에서 LCP를 직접 수집할 때는 `buffered: true` 옵션, `startTime` 사용, 프리렌더 `activationStart` 보정, 백그라운드 탭 제외, bfcache(`event.persisted`) 구분, 그리고 제거된 요소의 `id` 폴백을 모두 포함해야 한다 [1][6][12][24].

```js
let latestEntry = null;
let reported = false;
const isHiddenAtStart = document.visibilityState === 'hidden';

function getActivationStart() {
  const navEntry = performance.getEntriesByType('navigation')[0];
  return navEntry ? navEntry.activationStart || 0 : 0;
}

function reportLCP(reason) {
  if (reported || !latestEntry || isHiddenAtStart) return;
  reported = true;
  const rawTime = latestEntry.startTime;
  const lcpMs = Math.max(0, rawTime - getActivationStart());
  const payload = {
    reason,
    lcpMs,
    size: latestEntry.size,
    url: latestEntry.url || null,
    id: latestEntry.id || null,
    tagName: latestEntry.element ? latestEntry.element.tagName : null,
    loadTime: latestEntry.loadTime,
    renderTime: latestEntry.renderTime,
    paintTime: latestEntry.paintTime ?? null,
    presentationTime: latestEntry.presentationTime ?? null,
  };
  console.log('LCP:', payload);
}

const observer = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  if (entries.length === 0) return;
  latestEntry = entries[entries.length - 1];
});

observer.observe({ type: 'largest-contentful-paint', buffered: true });

['keydown', 'pointerdown', 'scroll'].forEach((type) => {
  addEventListener(type, (e) => {
    if (e.isTrusted) reportLCP(type);
  }, { capture: true, once: true });
});

addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') reportLCP('hidden');
});

addEventListener('pageshow', (event) => {
  if (event.persisted) {
    reported = false;
    latestEntry = null;
  }
});
```

줄별 동작은 다음과 같다.

- `latestEntry`, `reported`, `isHiddenAtStart`: 누적된 최신 후보, 중복 전송 방지 플래그, 백그라운드 탭 시작 여부를 보관한다. 백그라운드 탭에서 열린 페이지는 스로틀링으로 값이 과도하게 커지므로 제외한다 [6].
- `getActivationStart()`: Navigation Timing 엔트리에서 `activationStart`를 읽는다. Speculation Rules 등으로 프리렌더된 페이지라면 백그라운드 대기 시간을 제외하기 위해 이 값을 뺀다 [6].
- `reportLCP(reason)`: `reported` · 후보 유무 · 백그라운드 시작 여부를 확인한 뒤 `latestEntry.startTime`에서 `activationStart`를 빼 음수가 되지 않도록 `Math.max(0, ...)`로 보정한다 [6][24].
- `tagName`, `id`: 요소가 이미 DOM에서 제거되어 `latestEntry.element`가 `null`인 경우를 대비해 조건 분기하고 `latestEntry.id`를 함께 기록한다 [1][2][12].
- `paintTime`, `presentationTime`: `PaintTimingMixin` 속성을 함께 수집하되 `presentationTime`이 `null`일 수 있으므로 널 병합 연산자로 안전하게 처리한다 [1][3][5].
- `observer.observe({ type: 'largest-contentful-paint', buffered: true })`: 스크립트가 늦게 실행되어도 이미 버퍼에 쌓인 초기 후보 엔트리를 모두 전달받는다 [1][6].
- `entries[entries.length - 1]`: 더 큰 후보가 추가될 때마다 누적되므로 항상 배열 마지막 엔트리로 갱신한다 [1][6].
- `keydown` · `pointerdown` · `scroll` 리스너: `e.isTrusted`로 신뢰된 사용자 입력을 확인하고 한 번만 확정을 수행한다 [2][6][12].
- `visibilitychange` · `pageshow`: 탭이 백그라운드로 전환될 때 최종 값을 확정하고, bfcache 복원(`event.persisted === true`) 시 상태를 초기화해 초기 로딩 값과 섞이지 않게 한다 [6].

## 5. 실무 예시

### 사례 1: Google Flights — Fetch Priority로 리소스 로드 지연 단축

상황: HTTP Archive Web Almanac에 따르면 모바일 사이트의 약 35~39%는 LCP 요소가 초기 HTML 문서에서 정적으로 발견되지 않아 리소스 로드 지연이 커진다 [17]. 발견되더라도 브라우저가 다른 이미지 · 스크립트와 우선순위를 다투면 메인 히어로 이미지의 다운로드가 뒤로 밀린다 [19]. Google Flights는 메인 히어로 이미지에 `fetchpriority="high"`를 부여해 다른 리소스보다 먼저 내려받게 조정했다 [19].

코드: 아래는 페이지의 히어로 이미지에 우선순위를 지정하고 `PerformanceObserver`로 리소스 로드 지연과 전체 LCP를 검증하는 패턴이다.

```js
const heroImg = document.querySelector('#hero-banner');
if (heroImg) {
  heroImg.fetchPriority = 'high';
}

const nav = performance.getEntriesByType('navigation')[0];
const lcpObserver = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const entry = entries[entries.length - 1];
  const res = entry.url
    ? performance.getEntriesByName(entry.url)[0]
    : null;
  if (!nav || !res) return;
  const ttfb = nav.responseStart - nav.startTime;
  const loadDelay = res.startTime - nav.responseStart;
  const loadDuration = res.responseEnd - res.startTime;
  const renderDelay = entry.startTime - res.responseEnd;
  console.log({ ttfb, loadDelay, loadDuration, renderDelay, lcp: entry.startTime });
});
lcpObserver.observe({ type: 'largest-contentful-paint', buffered: true });
```

결과: Google Flights 사례에서 메인 히어로 이미지에 `fetchpriority="high"`를 적용한 결과 LCP가 2.6초에서 1.9초로 700ms 단축되었다 [19].

주의점: HTML 정적 마크업에서는 `fetchpriority="high"`를 직접 선언해야 파서가 초기 탐색 단계에서 즉시 우선순위를 올릴 수 있으며, JS로 뒤늦게 설정하면 초기 발견 지연(Resource load delay)이 이미 발생할 수 있다 [17][19]. 또한 web.dev가 경고하듯 4개 하위 구간 중 하나를 단축해도 메인 스레드가 막혀 있으면 절약한 시간이 Element render delay로 옮겨가 전체 LCP가 그대로인 착시가 생긴다 [7].

### 사례 2: The Economic Times · Vodafone · Rakuten 24 — 필드 LCP 개선과 전환율 검증

상황: 랩 환경 수치만으로는 실제 사용자 기기와 네트워크에서의 개선 효과를 확인하기 어렵다. The Economic Times는 뉴스 페이지의 렌더링 차단 요소와 스크립트를 최적화했고, Vodafone은 시각적 · 기능적으로 동일한 랜딩 페이지에 50/50 트래픽을 나누어 A/B 테스트를 진행했다 [18][20]. Rakuten 24 역시 Core Web Vitals 최적화 전후의 상관관계와 A/B 테스트로 매출 영향을 분리 측정했다 [21].

코드: 아래는 A/B 실험군 태그와 함께 필드 LCP를 수집해 페이지 이탈 시 비콘으로 전송하는 실무 패턴이다.

```js
function sendLcpBeacon(variant) {
  let last = null;
  let sent = false;
  const observer = new PerformanceObserver((list) => {
    const entries = list.getEntries();
    if (entries.length) last = entries[entries.length - 1];
  });
  observer.observe({ type: 'largest-contentful-paint', buffered: true });

  const flush = () => {
    if (sent || !last || document.visibilityState === 'hidden') return;
    sent = true;
    const nav = performance.getEntriesByType('navigation')[0];
    const activation = nav ? nav.activationStart || 0 : 0;
    const body = JSON.stringify({
      variant,
      lcp: Math.max(0, last.startTime - activation),
      url: last.url,
      id: last.id,
      size: last.size,
    });
    navigator.sendBeacon('/metrics/lcp', body);
  };

  addEventListener('pagehide', flush, { once: true });
  addEventListener('pointerdown', (e) => {
    if (e.isTrusted) flush();
  }, { capture: true, once: true });
}

sendLcpBeacon('variant-b');
```

결과: The Economic Times는 LCP를 4.5초에서 2.5초로 줄이며(보고된 LCP 지표 80% 개선) 이탈률을 43% 낮추었다 [20]. Vodafone은 필드 LCP 31% 개선과 함께 매출 +8%, 방문 대비 리드 전환율 +15%, 방문 대비 장바구니 전환율 +11%를 기록했다 [18]. Rakuten 24는 최적화 상관관계에서 전환율 최대 61.13%, 방문자당 매출 26.09% 상승을 확인했고, A/B 테스트에서는 방문자당 매출 +53.37%, 전환율 +33.13%를 달성했다 [21].

주의점: 교차 출처 이미지 CDN 응답에 `Timing-Allow-Origin` 헤더가 빠지면 구버전 브라우저나 비 Chromium 엔진에서 `renderTime`이 0으로 떨어져 실험군 비교 값이 왜곡된다 [11][24]. 또한 `visibilitychange` · `pagehide` 조건 없이 전송하면 사용자가 페이지를 떠나기 전 발생한 후속 후보를 놓치거나 백그라운드 탭 수치가 평균을 오염시킨다 [6].

### 사례 3: GoogleChrome/web-vitals v5.x — 4구간 자동 분해와 엣지 케이스 표준화

상황: 서비스마다 프리렌더, bfcache, 늦은 리스너 부착, 가시성 전환, 비신뢰(합성) 이벤트, 제거된 요소 `id` 폴백을 직접 구현하면 엔진별 차이가 누적된다 [12]. 오픈소스 `GoogleChrome/web-vitals`는 이 보정을 표준화하고 `web-vitals/attribution` 빌드로 4개 하위 지표를 자동 계산한다 [12][13].

코드: 아래는 `web-vitals/attribution`의 `onLCP()`로 최종 값과 4개 하위 구간을 함께 수집하는 예시 패턴이다.

```js
import { onLCP } from 'web-vitals/attribution';

onLCP((metric) => {
  const { value, attribution } = metric;
  const report = {
    value,
    target: attribution.target,
    url: attribution.url,
    timeToFirstByte: attribution.timeToFirstByte,
    resourceLoadDelay: attribution.resourceLoadDelay,
    resourceLoadDuration: attribution.resourceLoadDuration,
    elementRenderDelay: attribution.elementRenderDelay,
  };
  navigator.sendBeacon('/metrics/lcp-attribution', JSON.stringify(report));
});
```

결과: `web-vitals`는 2025년 5월 7일 v5.0.0에서 FID를 제거하고 Baseline Widely available 기준을 정리했으며, v5.0.1(2025년 5월) 프리렌더 수정, v5.1.0(2025년 7월) `isTrusted=true` 사용자 이벤트 기반 LCP 확정, v5.2.0(2026년 3월) 늦은 부착 · 가시성 변경 수정 및 제거된 요소에 대한 `LargestContentfulPaint.id` 폴백을 반영했다 [12].

주의점: `attribution` 빌드는 내부적으로 Resource Timing과 Navigation Timing을 조합해 4개 구간을 계산하므로, 교차 출처 리소스의 정밀한 `loadTime` · `renderTime`을 얻으려면 여전히 서버 측 `Timing-Allow-Origin` 헤더가 필요하다 [11][13][24]. 또한 기본 `onLCP()` 역시 표준 `largest-contentful-paint` 엔트리에 기반하므로 SPA 라우트 전환은 별도 API 없이는 잡히지 않는다 [14][15].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| DOM에 별도 마킹을 추가하지 않아도 브라우저가 뷰포트 내 가장 큰 핵심 콘텐츠를 자동으로 선택해 측정한다 [6]. | 후보 엔트리가 여러 번 발생하고 사용자 입력 시점에 확정되므로, 첫 엔트리만 기록하거나 `buffered: true`를 누락하면 실제 LCP와 다른 값을 수집한다 [1][6]. |
| 2025년 12월 Safari 26.2 지원으로 Baseline Newly available가 되어 Chrome · Edge · Firefox · Safari 전 엔진의 RUM 데이터를 단일 API로 수집할 수 있다 [4][8][10]. | 교차 출처 이미지에 `Timing-Allow-Origin` 헤더가 없으면 정밀한 `renderTime`을 얻지 못하고 과거에는 0 → `loadTime` 폴백으로 과소 측정되는 문제가 있었다 [11][24]. |
| `load` · `DOMContentLoaded`나 첫 픽셀만 보는 FCP와 달리 주요 콘텐츠 표시 시점과 맞아 전환율 · 매출 · 이탈률과 높은 상관관계를 보인다 [18][20][21]. | 초기 하드 내비게이션만 측정하므로 SPA의 클라이언트 측 라우트 전환(소프트 내비게이션)은 기본 `largest-contentful-paint` 엔트리에 잡히지 않는다 [14][15]. |
| `element` · `url` · `id` · `size` · `loadTime` · `renderTime`으로 4개 하위 구간 중 병목 위치를 바로 식별할 수 있다 [1][7]. | 최종 후보 요소가 DOM에서 제거되면 `entry.element`가 `null`이 되어 선택자나 태그 추적이 끊길 수 있다 [1][2]. |
| `buffered: true` 덕분에 측정 스크립트를 지연 로드해도 초기 후보 엔트리를 손실 없이 복원할 수 있다 [1][6]. | 4개 하위 구간 중 하나만 줄여도 절약한 시간이 다른 구간(예: Element render delay)으로 이동해 전체 LCP가 그대로인 착시가 생긴다 [7]. |

## 7. 한계와 함정

- 보안 · 개인정보(사이드 채널 방지): 교차 출처 이미지는 `Timing-Allow-Origin`이 없으면 정밀한 `renderTime` 노출이 제한된다 [11][24]. Chrome 133+는 거칠게 반올림된 값을 제공하지만 정밀 타이밍 기반 정보 유출을 막기 위한 제한이 남아 있으며, `PaintTimingMixin.presentationTime` 역시 브라우저 · 플랫폼 정책에 따라 `null`을 반환할 수 있다 [5][11].
- 교차 출처 iframe 경계: 보안 격리 때문에 교차 출처 iframe 내부 콘텐츠는 호스트 페이지의 LCP 계산에서 완전히 제외된다.
- Shadow DOM 경계: Shadow DOM 내부 요소를 성능 옵저버가 어떻게 탐색하고 추상화할지는 구현 복잡도와 캡슐화 경계로 인해 W3C 저장소에서도 계속 논의되는 제약 영역이다.
- 벡터 SVG 제외: 단독 `<svg>` 벡터 도형이나 경로는 일반적으로 LCP 후보에 포함되지 않고 `<svg>` 내부의 `<image>`만 후보로 인정된다 [6].
- 브라우저 휴리스틱 차이: Chrome 112+의 0.05 BPP 저엔트로피 필터, `min(표시 크기, 원본 크기)` 계산, `opacity: 0` 제외 등은 구현체별 휴리스틱이므로 엔진이나 버전에 따라 미세한 후보 차이가 생길 수 있다 [6][22].
- 수명주기 경계 사례: 백그라운드 탭으로 열린 페이지는 CPU/렌더링 스로틀링으로 값이 과도하게 커지고, bfcache 복원은 기존 성능 타임라인이 재발생하지 않으며, 프리렌더 페이지는 `activationStart` 차감 없이는 대기 시간이 그대로 합산된다 [6].
- 접근성 관점의 한계: LCP는 뷰포트 내 시각적 페인트 크기와 시점을 기준으로 동작하므로 `opacity: 0` · `display: none` 같은 시각적 은닉 상태는 걸러내지만, 접근성 트리 노출이나 보조기기 인지 시점을 직접 측정하지는 않는다 [6].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| First Contentful Paint (FCP) | 빈 화면에서 첫 텍스트 · 이미지 · 비어 있지 않은 SVG가 나오는 시점을 진단할 때 | 낮음(`PerformanceObserver` 기본 지원) | 첫 조각만 보므로 주요 본문이 언제 보였는지는 반영하지 못한다. |
| Speed Index | Lighthouse · WebPageTest 등 랩 환경에서 시각적 완성 진행 속도를 비교할 때 | 높음(뷰포트 영상 프레임 비교 필요) | 브라우저 API로 필드(RUM)에서 직접 수집하기 어렵다. |
| Element Timing API (`PerformanceElementTiming`) [23] | 캐러셀 배너 · 로고 · 주요 CTA 이미지 등 지정한 특정 핵심 요소의 `renderTime`과 크기를 측정할 때 [23] | 중간(HTML에 `elementtiming` 속성 수동 부여 필요) [23] | 자동 탐색이 아니라 마킹한 요소만 계측한다 [23]. |
| `load` · `DOMContentLoaded` | 문서 파싱 또는 모든 서브리소스 다운로드 완료 이벤트 시점이 필요할 때 | 매우 낮음(전역 이벤트 리스너) | 지연 로딩 · JS 렌더링 · 비동기 이미지가 많은 페이지에서 체감 표시 시점과 크게 어긋난다. |
| Container Timing API (`containertiming`) [16] | 페이지 전체가 아니라 위젯 · 컴포넌트 등 특정 DOM 하위 영역의 최초/후속 페인트를 측정할 때 [16] | 중간(실험적 속성 및 Origin Trial 단계) [16] | 표준화 진행 중이며 브라우저 지원 범위가 제한적이다 [16]. |
| Soft Navigations · `interaction-contentful-paint` [14][15] | SPA의 클라이언트 측 라우트 전환 이후 비동기 fetch를 거쳐 그려지는 콘텐츠 페인트를 추적할 때 [14][15] | 중간(상호작용 · 경로 귀속 추적) [14][15] | Chrome 147 Origin Trial 및 Chrome 151 무렵 롤아웃 진행 중으로 전 브라우저 기본 지원 단계가 아니다 [14][26]. |

LCP API를 고르지 않는 경우는 명확하다. 페이지 전체가 아니라 특정 버튼 · 로고 · 배너 하나를 확정적으로 추적해야 하면 `Element Timing API`가 적합하고 [23], 장기 실행 SPA에서 초기 로드 이후의 라우트 전환 성능을 봐야 하면 `soft-navigation`과 `interaction-contentful-paint`를 검토해야 한다 [14][15]. 위젯이나 구역 단위의 페인트 완료 시점이 필요하다면 `Container Timing API`가 대상이다 [16].

## 9. 대비와 새로운 시도

2025년 말 Safari 26.2 합류는 LCP API가 단일 브라우저 생태계를 벗어나 전 엔진 RUM 표준으로 자리 잡았음을 보여준다 [4][8][10]. Safari 26.2는 API 지원과 함께 Web Inspector의 Timelines 탭 Layout and Rendering 타임라인 및 이벤트 목록에도 LCP 엔트리를 추가해 디버깅 경로를 통일했다 [8][9].

스펙과 엔진 수준에서는 측정 정확도를 높이는 세 가지 확장이 병행되고 있다. 첫째, W3C Paint Timing 스펙의 `PaintTimingMixin`은 렌더링 종료 시점(`paintTime`)과 실제 픽셀 화면 표시 시점(`presentationTime`)을 분리해 제공한다 [3][5]. 둘째, Chrome 133은 `Timing-Allow-Origin` 헤더가 누락된 교차 출처 이미지에도 0 대신 약간의 반올림을 적용한 거친(coarsened) `renderTime`을 반환해 과소 측정 격차를 줄였다 [11]. 셋째, 오픈소스 `GoogleChrome/web-vitals` v5.x는 `isTrusted=true` 확정과 제거된 요소 `id` 폴백까지 라이브러리 표준으로 흡수했다 [12].

초기 하드 내비게이션의 한계를 넘는 후속 작업도 활발하다. WICG Soft Navigations는 사용자 상호작용으로 시작된 동일 문서 URL 변경과 시각적 페인트를 `interactionId` · `navigationId`로 묶어 `soft-navigation` 및 `interaction-contentful-paint` 엔트리(`getLargestInteractionContentfulPaint()`)로 노출하고 있다 [14][15]. Chrome 147 Origin Trial을 거쳐 Chrome 151 무렵 네이티브 지원과 실험적 CrUX 소프트 내비게이션 지표 도입이 진행 중이다 [25][26]. 또한 Bloomberg와 Igalia가 참여한 WICG Container Timing API(`containertiming` 속성 · `entryType: 'container'`)는 Chrome 145 실험 플래그를 거쳐 Chrome 148 Origin Trial로 개별 컴포넌트 · 컨테이너 영역의 페인트 시점 측정을 시험하고 있다 [16].

## 10. 다른 사람에게 설명하기

- Largest Contentful Paint(LCP) API는 뷰포트에서 가장 큰 이미지 · 비디오 · 텍스트 블록이 그려진 시점을 브라우저가 자동으로 후보 엔트리에 누적 기록하는 W3C 표준 성능 API로, 2025년 12월 Safari 26.2 지원 이후 모든 주요 브라우저에서 사용할 수 있다 [2][4][6][8].
- 실무 수집에서는 `buffered: true`로 초기 엔트리를 복원하고, 마지막 엔트리의 `startTime`을 쓰며, 프리렌더 `activationStart` 차감 · 백그라운드 탭 제외 · bfcache 초기화 · `element` null 대비 `id` 폴백을 함께 처리해야 정확한 필드 값을 얻는다 [1][6][12][24].
- 초기 하드 내비게이션만 측정하고 사용자 입력 시 멈추므로, 병목 개선에는 4개 하위 구간(TTFB · Resource load delay · Resource load duration · Element render delay) 분해가 필요하며 SPA 전환이나 영역별 계측은 Soft Navigations와 Container Timing API 같은 후속 제안으로 확장되고 있다 [2][7][14][16].

스스로 확인할 질문:
1. `PerformanceObserver` 콜백에서 `buffered: true`를 생략하거나 `entries[0]`만 기록하면 어떤 조건에서 실제 LCP와 다른 값이 수집되는가?
2. 교차 출처 이미지에 `Timing-Allow-Origin` 헤더가 없을 때 기존 동작과 Chrome 133 이후 동작은 어떻게 다르며, 그래도 헤더 설정이 권장되는 이유는 무엇인가?
3. Resource load delay를 줄였는데 전체 LCP가 그대로라면 4개 하위 구간 중 어떤 구간을 먼저 확인해야 하는가?

## 핵심 낱말

- `entries` — PerformanceObserver 콜백의 `list.getEntries()`가 돌려주는 성능 기록 배열로, LCP에서는 더 큰 요소가 그려질 때마다 후보가 누적된다.
- `buffered: true` — 옵저버를 등록하기 전에 이미 버퍼에 쌓여 있는 과거 성능 엔트리를 함께 받아오는 `observe()` 옵션.
- `renderTime` — LCP 요소가 실제로 렌더링된 시점(보안 제약 시 0 또는 거친 값). `startTime`은 `renderTime`이 있으면 이를, 없으면 `loadTime`을 돌려준다.
- `Timing-Allow-Origin` — 교차 출처 리소스의 정밀한 타이밍 정보(`renderTime` 등)를 호출 페이지에 허용하는 HTTP 응답 헤더.
- `Element render delay` — LCP 리소스 다운로드 완료(`loadTime`) 이후 메인 스레드 블로킹이나 렌더링 지연 등으로 실제 화면 페인트까지 걸린 구간.
- `activationStart` — 프리렌더된 페이지가 실제로 사용자에게 활성화된 시점으로, 프리렌더 페이지의 LCP 계산 시 이 값을 빼서 보정한다.
- `PaintTimingMixin` — Paint Timing 스펙의 공통 믹스인으로 `paintTime`(페인트 시작)과 `presentationTime`(화면 실제 표시, `null` 가능)을 제공한다.
- `interaction-contentful-paint` — SPA 소프트 내비게이션처럼 사용자 상호작용이 비동기 작업 끝에 일으킨 콘텐츠 페인트를 `interactionId`와 묶어 추적하는 후속 엔트리.

## 참고 자료

1. [MDN Web Docs — LargestContentfulPaint](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEvj0EXJHLXag4i2OBUJ5jee_TBPNFKsFAPlTMQ8An_YG96fpbslgIbJD9GnLFaXX8cGvHaunnTj4kkuIdO3LBRoIG_XzHwpyRaLP1ik3QQ0BIGE2d98hFh2jhnsW0fOaT7xDsYzK3nbIghyDOMcUKQhdicdOByn94zKf6Ctg==)
2. [W3C — Largest Contentful Paint Specification](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFP6H3H9v_04Zj17sP_NROt0rB9MkXpKpKxygTvJSOY1_Dtd2MPcCuKLezPTmqMO0RHDJwuhBCQggzxXUYsCopgRVpMANamn9I6Pf4JjMtne-4kPdPM7yTxDNSuROT5l-lmSTiL)
3. [W3C — Paint Timing Specification (PaintTimingMixin)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGi1-n7teNzhN5uvxNudAO01QQ3HUDv25pgB4IZPub61lh-f8Ve8ety9HcZuAMZWGDxnSuJHAcI8AeEpGBg9CryMJ1JeI-x-nzvAOA2PUngwGk13cjM02YT)
4. [MDN Web Docs — LargestContentfulPaint Browser Compatibility & Baseline 2025](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGFZoWv__An9LYKG95SvgFvwsSlsTs1_5rzWCY1EBEnEN131ldUuD6ad90SK4IRRWy_h233-wNipYdi9s1iJ61BJ_z2ShXpn15SV7iN5b8piXwhfY9R4tpVSbIztI9GSGHkKT8khBRRCM3O_60aoJKFePwbn1Dn7Q4Dobz)
5. [MDN Web Docs — PaintTimingMixin.presentationTime](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE4ULfTmLQzS3-yfZ00eaxiH9IQTTobdCvYSXBotnjBR_eYL3Xp7H1KJ0J9Re2kPILj0pvRblHHAF6Nd2IyJqkoCthDbggK8F8vu5QXJLCmqK9s7biA_cLxIxej41Jp0zQX7rP4t5HaChZ4zWKPf65_spoiOIym1RXH8LbnMq5CP6seh30Ylj8M217XVH8=)
6. [web.dev — Largest Contentful Paint (LCP)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEcU4z6CI3ngURofdjZpgWBP9KDqIUW4VUEu2AF_hqVgIJhMdK3L499GIDRse2jYuAFi0MAd0TLhfotRRRyIaunvWYBk7ETkpJ06Hw2pJnmhrdR)
7. [web.dev — Optimize Largest Contentful Paint](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE4Bo_p7ajQ8f5RWM7ifGZ-wbmnTb3zM38NnpF4HcHyC_9bUVr80TZT1mdg6NlHMvYb4XoM70V-KnVb2hn9ol9ZB76k5Yo4d_JnOTbTtpHdqCftNGsE6GQ61tTu)
8. [Apple Developer — Safari 26.2 Release Notes](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHRT-z31fHXL7bDNHSHF1bO-YGKYaCqF883nDupBoX-DS1VOWOnev40f_WqT30WXWyWW4ZHc2vR6EIHn58Ylh9QQs7MXQgY_1eHvxV-sl3pci5Rol3E_Thst20uPpBBFtLOsHKW9qFYE0qQlDe2UX92_Zk1b93e-lIoMDfTMIkUiP2Kep5oDl5NVbWwDbE=)
9. [WebKit Blog — Web Inspector Updates in Safari 26.2 (LCP Timeline)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHs3t2b4Yqb5RfSqXQF7A5Wna6Mzqz1uAi4DR8SuvNwqkfAzksXASzXFsW8ksIQwkUQPqKPRj_KZmmFt8htaf-Y01hfqvblhzSqPArgCax_DS6KIj052l2gJ67w9tthnU-C8Z-JMe-F82HvKZcYSg9Dcvp3)
10. [web.dev — LCP and INP Newly Available (Baseline 2025)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE_JaHGL-j-yk23P4fVDdjRNvzWNl_cOPclP6yo6vJJVUiEOpyolMaYYr_9_YskeVn0ezAUhQ_PQZAqJuh-1aDfsLYixek1Ux_uInW7trs-e-zXiSHduaUHDVndPY7S)
11. [Chromium — Coarsened renderTime without Timing-Allow-Origin (Chrome 133)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFK128MCInAjAsWMnkTG5_MKVaRjswpJTul2K4rLEAhTTrPAc0Gov_uZf6PoQqVc8l-zObAFZ7OIGmV-Y3T1uz36VD-1SNoGVN3a8HH5PDW1LDiC-UPO6_fcExs_JBLUyLJDLqTu7WB69WvVD6K8Y4LMU6ocuTpQ9lPCAtdR3htiXsCHmdoP-eDXC4tk8h93Q==)
12. [GitHub — GoogleChrome/web-vitals Releases (v5.0.0–v5.2.0)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFmvHqroVrvZdtBhO_83E9LXXJNyGU6b2kv9Jnxuk1gOMis85ilM2iZh9xDhazLm_NpR-OJyVBMS3kPFf4xqN9OtcRBPb8QvP_2BsHxGOmhqfv9ERolve_hiik0jqzX1-4Tc796ZLBk-ZrTGHCirQ5jc0fJQwGkFw==)
13. [GitHub — GoogleChrome/web-vitals README (onLCP Attribution)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHJ_12fhuhxo4slL2iETkmKyb-BRuAo87gphdXHt3NOqa6xkfU4vvLlG-kO79My3X5rF4CPt-QOdclmLeekjz2_prwo4JQ7x2Ecrb5UUxsu5IDFmMwnmUCoOf9nuIZ_hLI=)
14. [Chrome for Developers — Interaction Contentful Paint & Soft Navigations](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG5CKElBqm-RreAqumbDS1vgq8TBAXdSc55LE6nbqqN5Wluuc7iANhEYWq2oLbkVQoY-lKoKy5wlB4OxOMgL9N4F3n5ndLbHMgNdd65CmIaGAdyid_AkF4d8r8CjgjsLcQwOoUKajzVo5sfkwm290_B5J12ehGTSWqRtik3WxrBDGgeCWxXShdOHiscjhkoF1qzXOUx0=)
15. [GitHub — WICG/soft-navigations](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGqXB1yHhYTNl8BugQGPFMrzTe9fvG530BlLUSTNth1u8tTeG7Z-qyv-AkeA5AE3eVEfe4IJxgY4z6H96HtiX8Y309rO-qMqd12GBAcJS3zNilWimLQjLXCBeNMzSIR)
16. [Chrome for Developers — Container Timing API Origin Trial](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFsExQpKF78APuMkUnJD4H6MYuuS5H7qvT4DbNPw1ObI_TRP6ukjev4e5UjhnmIixoRZPh5AtBCaj2R_agb4yIaT0wdXuB7Ca-upe2vssLc0zPp-qr9lA8mLtBYD0PAIWkaVgG-Hch4Dg8Pu5nHk9Z5FGWcN3g=)
17. [HTTP Archive — Web Almanac (Performance Chapter)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFj2eeDwB6UemhLEtMwh2C3M4GUV8I5M3jBs2w2C6Ydjj1-bxJ2lWxXXwq6ngLUnxGAtV-KMknUJfEQbHMkd3JB3l6o8kBqDSRSwhQvZFsZ59c1KjlyGTXXFxXvOlS_5pzrrB_pSkdQNH4=)
18. [web.dev — Vodafone Case Study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFi4td5a8hrjOrnyOIfEj5r2uxZadg1KHVelzVfJXDQLbvtPRqKrEAc2unONGCqOx6NXCzcBzHjC6uz6WmU60k2ctzWf2gkKc2xxTYMAnAuUaTNcmwHeXAHI6Br)
19. [web.dev — Optimize Resource Loading with the Fetch Priority API (Google Flights)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFggDBaXhSsXdMmWsZC11umSNdLXqlCKPQDyFSoz_rKPZhlcB00-MD16hP-vvWjsNmHeo9H-9I_NYXTfVtk9Vc6UW2cREdseDBCDyA5rBRWtMzUVmaDYzseSCDqriE=)
20. [web.dev — The Economic Times Case Study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFrd2eUXfj7lrqCx2G9rK68jHi1jjRXppkuvNU08YK2a-ppBdHYvmidUm_jIgohwT6nSLSUKZMw6cEhsT3k58i39438ZjdQuQ80qXy7qTWBckgXGPyKRdEdtmMVU4lnuIknxH1JqQ==)
21. [web.dev — Rakuten 24 Case Study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFftWUMKipTbuF8ukDK8Ybq4YJ3FA35lr6mXbiuokQSydIIQsLLXb8HeDXYKjfmzU8lVUDf1TNCnbEmBVotvrokwQnlpu2qYE-Q5Tu8NnSdNC51TtZS_wW1AA4=)
22. [Chromium — Ignore Low-Entropy Images in LCP (0.05 BPP, Chrome 112)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFiTOJDawpeh2MyQ12S9yivMc54uKKuNfZ8SQ14HCa9oCeD2M65b0H73azQqXOlwHhagWbXfxC17lhI3XrT7zkbH0nwao5xm91wNTSJThOhkLsTzFwwWUPfuQqnyXbpM4cUhej5qykb3tlrG8ssjUw5e6ac5nPfxqvRH8JjrrjwrPJcu--6-M5hMlwg_vOYUhVdq-GWKeOg)
23. [MDN Web Docs — Element Timing API (PerformanceElementTiming)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEqvUWycYezdFvsKu-yDVJlkQRwQeFWplBZO8VMFvAad01ZJE-1ut5Ncq5N39vcQZfdzUBCzRQ4-e3s4W0BaTeBpQtA2MsgZ4gonRLt7BIRr2hqoPQs9t-skFCVCx8K9qNKvJLpoZS7qKYzURLvBrZM6yiLcUuRgPtQ8HQbQr)
24. [MDN Web Docs — LargestContentfulPaint.renderTime & startTime](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHzEZ5I1glC581oZd-pY_WYv7QqwlOkfA2IPXsYXKHnBtMMAK44WVCgIEJvAYNXGzOE5ExesW2zGaG2J6-5fBpXynoNy7e-O3EtxzFzqw63TYal0j3P0Tj3sdopcScGSKWjEucoRS5sB5CrO02j0kJgPmNGmedy6RtyITo4Q1oZRoa14rVgKNGpA)
25. [Search Engine Journal — Experimental Soft Navigation Metrics in CrUX](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHa2iRd6p5YD-v4Tj8cMFbOBB9ljN_q16_4U6qRAxKbXdelYTXLWfP2hhbtsuKqrGhI_-jv7RMmdrmAoHnU3KgoeoK1HFb8FwsJi28ZyxYJElGH3MHLEKJn0Q0p2h57TkiC2uitYwnS7DpWiMHnSW3Pc4tGABFu2r6GruJPY-R1rofMSiEZLOAouiqzIiYxBu1e)
26. [Chrome for Developers — Soft Navigation Origin Trial (Chrome 147)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG9uOwbcF8CrRmwektq7SzKLYODF22sqtIHq50ZFiEtOd1yJENuz3OXmIMeV4TjlrDRlia482NiDBgIXeiXJrxPzQTTumyyMQ5DIgS2lVtkgmwxQG3GRHZBOa925KaWHH127jiInbtSQSJYMvxZPr-VrdBau8iC_h_FcPg=)
27. [Mozilla — Firefox 122 Release Notes](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHal27c5CCWoaotWvdJ-pTDagqa-TdFlrKSWJWSknqZVg2O8ecK1wu_6cHfqC9Vw4CXqFl-Z2bb0amqrx6zmaaPuEE3WB9oZunNIEkCI0PzJQIDXvCJ2UoWLqpqiK7ShnoEINuGLJAmadU=)

조사: 2026-12-29

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
