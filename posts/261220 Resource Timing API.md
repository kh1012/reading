# 261220 Resource Timing API

> 브라우저가 로드하는 모든 하위 리소스의 네트워크 단계별 타이밍과 전송 크기를 실사용자 환경에서 계측하는 W3C 표준 · 분야: 관찰 · 측정(Observer · 노출 추적) · Baseline: Widely available (핵심 인터페이스 기준, 확장 속성은 브라우저별 상이) · 읽는 시간 약 6분

## 1. 왜 쓰는가

프로덕션 실사용자(RUM) 환경에서 페이지 로딩 지연을 줄이려면 개별 리소스가 네트워크의 어느 단계에서 시간을 소비했는지 분리 계측해야 한다. Resource Timing API(`PerformanceResourceTiming`)는 스크립트·스타일시트·이미지·폰트·`fetch`·XHR 등 페이지가 요청하는 모든 리소스의 네트워크 로딩 단계를 고해상도 타임스탬프(`DOMHighResTimeStamp`)로 노출하는 W3C 표준이다 [1][3].

이 API가 없던 시절에는 자바스크립트에서 `fetch()` 전후 시각을 `performance.now()`로 찍어도 총 소요 시간만 얻을 수 있었고, DNS 조회·TCP 연결·TLS 핸드셰이크·리다이렉트·캐시 히트 여부를 분리할 수 없었다 [3][7]. `<img>`, `<link>`, `<script>`, CSS 폰트 등의 선언적 리소스는 자바스크립트 래퍼로 가로챌 수 없어 아예 계측 대상에서 빠졌고, DevTools Network 패널은 로컬 개발 환경 전용이라 프로덕션 자동 수집에 쓰지 못했다 [3][7].

Google `web-vitals` attribution 빌드, Sentry JavaScript SDK, Datadog RUM Browser SDK, Akamai Boomerang 같은 프로덕션 관측 도구는 모두 `PerformanceResourceTiming`을 표준 근거 데이터로 삼아 LCP 지연 분해와 에셋 워터폴을 추적한다 [6][7][9][10].

## 2. 핵심 개념

`PerformanceResourceTiming`은 `PerformanceEntry`를 상속하며, 문서 메인 내비게이션을 계측하는 `PerformanceNavigationTiming`은 다시 `PerformanceResourceTiming`을 상속해 문서 생명주기 지표를 덧붙인다 [3].

![PerformanceResourceTiming 네트워크 단계별 타임스탬프 구조](assets/261220-resource-timing-phases.svg)

단일 리소스의 라이프사이클은 `startTime`을 기점으로 `redirectStart`/`redirectEnd`, `workerStart`, `fetchStart`, `domainLookupStart`/`domainLookupEnd`, `connectStart`/`secureConnectionStart`/`connectEnd`, `requestStart`, `firstInterimResponseStart`, `finalResponseHeadersStart`, `responseStart`, `responseEnd` 순으로 기록되며 `duration`은 `responseEnd - startTime`이다 [1][3]. `firstInterimResponseStart`와 `finalResponseHeadersStart`는 HTTP 103 Early Hints 같은 1xx 중간 응답과 최종 200 OK 헤더 도착 시각을 분리해 서버 사고 시간(server think-time)을 정확히 계산하게 한다 [3].

![transferSize 판별 구조와 Timing-Allow-Origin 마스킹 경계](assets/261220-tao-transfersize-matrix.svg)

크기와 전달 경로는 `encodedBodySize`, `transferSize`, `deliveryType`으로 구분한다. `encodedBodySize`는 gzip·Brotli 압축 해제 전 본문 바이트 수이며, `transferSize`는 네트워크 전송 또는 재검증 시 `encodedBodySize`에 고정 헤더 상수 300옥텟을 더한 값이다 [1][5]. 로컬 캐시 히트는 네트워크 요청이 없어 `transferSize`가 0이고, 서버 재검증(304 Not Modified)은 본문 없이 헤더 상수만 반영되어 300으로 보고된다 [5]. `deliveryType`은 일반 네트워크(`""`), 로컬 캐시(`"cache"`), Speculation Rules API 기반 내비게이션 프리페치(`"navigational-prefetch"`)를 명시한다 [1][3].

이 밖에 요청 주체 `initiatorType`(`script`, `img`, `css`, `fetch`, `xmlhttprequest`, `iframe`, `navigation` 등), 전송 프로토콜 `nextHopProtocol`, 초기 렌더링 차단 여부를 브라우저가 직접 보고하는 `renderBlockingStatus`(`"blocking"` / `"non-blocking"`), HTTP 상태 코드 `responseStatus`, MIME 타입 `contentType`이 제공된다 [1][3]. 크로스 오리진 리소스에서 상세 타이밍과 `transferSize`를 읽으려면 `Timing-Allow-Origin`(TAO) 응답 헤더가 필요하며, `responseStatus`와 `contentType`은 CORS 모드 요청 및 CORS 검증 통과까지 요구한다 [1][3][4][5].

## 3. 동작 원리

브라우저는 리소스 페치가 끝날 때마다 `PerformanceResourceTiming` 엔트리를 생성해 글로벌 버퍼에 적재한다 [1]. W3C 스펙은 기본 버퍼 크기를 최소 250개 이상으로 규정한다(과거 기본값은 150개였다) [1][7].

```diagram
종류: 시퀀스
[리소스 로더]
[글로벌 버퍼]
[보조 버퍼]
[PerformanceObserver]

== 리소스 페치 완료 및 보안 검사 ==
리소스 로더 -> 리소스 로더 : TAO · CORS 검증 후 마스킹 적용
리소스 로더 -> 글로벌 버퍼 : 엔트리 적재 (기본 250개)

== 버퍼 초과 시 보조 버퍼 처리 ==
글로벌 버퍼 -> 글로벌 버퍼 : resourcetimingbufferfull 발생
리소스 로더 -> 보조 버퍼 : 핸들러 실행 중 신규 엔트리 임시 대기
보조 버퍼 --> 글로벌 버퍼 : 비우기 · 확장 시 병합 (미조치 시 폐기)

== 비동기 콜백 전달 ==
글로벌 버퍼 --> PerformanceObserver : performance timeline task source 예약
PerformanceObserver -> PerformanceObserver : EntryList · droppedEntriesCount 전달
```

적재 직전 브라우저는 TAO와 CORS 통과 여부를 검사한다. TAO 체크를 통과하지 못한 크로스 오리진 엔트리는 opaque로 취급되어 `redirect`·`DNS`·`TCP`·`TLS`·`requestStart`·`responseStart`·`transferSize`가 0으로, `nextHopProtocol`이 빈 문자열(`""`)로 마스킹된다 [1][4][5].

버퍼가 250개 한도에 도달하면 `performance` 객체에 `resourcetimingbufferfull` 이벤트가 발생하고, 핸들러 실행 중 유입되는 신규 엔트리는 유실·경합을 막기 위해 보조 버퍼(resource timing secondary buffer)에 임시 대기한다 [1]. 핸들러 안에서 `performance.clearResourceTimings()`로 비우거나 `performance.setResourceTimingBufferSize()`로 확장하지 않으면 보조 버퍼의 초과 엔트리는 폐기된다 [1].

`PerformanceObserver`에 `{ type: 'resource', buffered: true }`를 전달하면 등록 이전 버퍼 엔트리와 이후 완료 엔트리를 `PerformanceObserverEntryList`로 묶어 받으며, 버퍼 초과로 유실된 개수는 콜백 옵션의 `droppedEntriesCount`로 확인한다 [2][3]. 콜백은 W3C Performance Timeline 스펙의 `performance timeline task source` 태스크 큐를 통해 저우선순위·유휴 시점에 비동기 실행되므로 렌더링과 사용자 입력을 직접 막지 않으며, Web Worker(`WorkerGlobalScope.performance`)에서도 동일하게 동작한다 [2][3].

## 4. 기본 사용법

`PerformanceObserver`로 리소스 타이밍을 비동기 수집하고 TAO 마스킹·캐시·304 재검증을 구분하며 버퍼 포화에 대응하는 코드다.

```js
performance.addEventListener('resourcetimingbufferfull', () => {
  performance.setResourceTimingBufferSize(500);
});

const observer = new PerformanceObserver((list, _obs, options) => {
  const dropped = options?.droppedEntriesCount ?? 0;
  if (dropped > 0) console.warn('dropped:', dropped);

  for (const e of list.getEntries()) {
    const opaque = e.transferSize === 0 && e.nextHopProtocol === '' && e.responseStart === 0;
    const state = opaque
      ? 'opaque-cross-origin'
      : e.transferSize === 0
        ? 'local-cache'
        : e.transferSize === 300
          ? 'revalidated-304'
          : 'network';

    const dns = e.domainLookupEnd - e.domainLookupStart;
    const ttfb = e.responseStart > 0 ? e.responseStart - e.requestStart : 0;
    const dl = e.responseStart > 0 ? e.responseEnd - e.responseStart : 0;

    console.log({
      name: e.name,
      initiator: e.initiatorType,
      state,
      deliveryType: e.deliveryType ?? '',
      blocking: e.renderBlockingStatus ?? 'unknown',
      status: e.responseStatus ?? 0,
      dns: Math.round(dns),
      ttfb: Math.round(ttfb),
      dl: Math.round(dl),
      duration: Math.round(e.duration),
    });
  }
});

observer.observe({ type: 'resource', buffered: true });
```

- **1~3줄**: 글로벌 버퍼(기본 250개) 포화 시 `resourcetimingbufferfull`을 받아 용량을 500으로 늘려 보조 버퍼 엔트리 폐기를 막는다 [1].
- **5~7줄**: `PerformanceObserver` 콜백에서 `PerformanceObserverEntryList`(`list`)와 유실 건수 `options?.droppedEntriesCount`를 확인한다 [2][3].
- **9~17줄**: `list.getEntries()`를 순회하며 TAO 미충족 크로스 오리진(`transferSize === 0`, `nextHopProtocol === ''`, `responseStart === 0`)을 먼저 분리한 뒤 로컬 캐시(`0`), 304 재검증(`300`), 일반 네트워크를 판별한다 [1][4][5].
- **19~21줄**: DNS 시간과 `responseStart > 0` 조건 하의 TTFB·다운로드 시간을 계산한다 [1][3].
- **23~34줄**: `initiatorType`·`duration`과 함께 브라우저 지원 편차가 있는 `deliveryType`·`renderBlockingStatus`·`responseStatus`를 `??`로 방어해 기록한다 [3].
- **38줄**: `buffered: true`로 옵저버를 등록해 초기 로딩 리소스까지 누락 없이 수신한다 [2][3].

## 5. 실무 예시

### 1. Google `web-vitals` attribution — 이미지 LCP 4구간 분해
**상황**: 이미지 기반 LCP가 느릴 때 총 LCP 값만으로는 서버 지연, 리소스 발견 지연, 다운로드, 렌더링 중 병목 구간을 구분할 수 없다 [6]. `web-vitals/attribution`은 내부적으로 `PerformanceResourceTiming`을 사용해 LCP를 4구간으로 분해한다 [6].

```js
import { onLCP } from 'web-vitals/attribution';

onLCP(({ value, attribution }) => {
  navigator.sendBeacon('/rum/lcp', JSON.stringify({
    lcp: value,
    ttfb: attribution.timeToFirstByte,
    loadDelay: attribution.resourceLoadDelay,
    loadDuration: attribution.resourceLoadDuration,
    renderDelay: attribution.elementRenderDelay,
  }));
});
```

**결과**: `timeToFirstByte`, `resourceLoadDelay`, `resourceLoadDuration`, `elementRenderDelay` 4단계로 분해해 리소스 발견 지연과 순수 다운로드 시간을 분리 계측한다 [6].
**주의점**: 크로스 오리진 CDN 이미지에 `Timing-Allow-Origin` 헤더가 없으면 세부 타임스탬프가 0으로 마스킹되어 `resourceLoadDelay`·`resourceLoadDuration` 정확도가 떨어진다 [1][4][6].

### 2. Akamai Boomerang & `resourcetiming-compression.js` — 비콘 페이로드 압축
**상황**: HTTP Archive 기준 웹 페이지당 평균 약 103개 리소스가 로드되며, 엔트리 하나를 `JSON.stringify`로 직렬화하면 약 500B로 페이지당 약 45KB(TCP 초기 슬로우 스타트 윈도우 15KB의 3배)에 달한다 [7]. Akamai Boomerang과 Nic Jansma의 `resourcetiming-compression.js`는 도메인 트라이(trie)와 `startTime` 기준 Base36 상대 오프셋으로 이를 압축한다 [7].

```js
function compress(entries) {
  const trie = {};
  for (const e of entries) {
    const origin = new URL(e.name).origin;
    const path = e.name.slice(origin.length);
    const s = Math.round(e.startTime);
    const rel = (t) => (t > 0 ? Math.max(0, Math.round(t) - s).toString(36) : '');
    (trie[origin] ??= {})[path] = [
      e.initiatorType, s.toString(36), rel(e.responseStart), rel(e.responseEnd), e.transferSize.toString(36),
    ].join(',');
  }
  return trie;
}

navigator.sendBeacon('/rum/res', JSON.stringify(compress(performance.getEntriesByType('resource'))));
performance.clearResourceTimings();
```

**결과**: 원시 JSON 약 45KB를 원본 대비 약 15%(85% 절감) 수준으로 줄여 프로덕션 RUM 비콘에 실어 보낸다 [7].
**주의점**: 전송 직후 `clearResourceTimings()`로 버퍼를 비워 중복 수집과 250개 초과 유실을 막아야 하며, 진단에 필요한 `deliveryType`·`renderBlockingStatus` 등 확장 필드가 누락되지 않게 스키마에 포함해야 한다 [1][3][7].

### 3. Sentry & Datadog RUM Browser SDK — 에셋 스팬 연계와 수집 전 필터링
**상황**: Sentry JavaScript SDK(`BrowserTracing`)는 Resource Timing API로 `resource.script`·`resource.css` 스팬을 자동 생성하고 `enableHTTPTimings`로 `fetch`/XHR 세부 구간을 붙이며 `beforeSendSpan`으로 필터링한다 [9]. Datadog RUM Browser SDK는 `DATADOG_RUM.init()`의 `beforeSend(event, context)`에서 원본 `PerformanceResourceTiming` 객체를 직접 참조해 지표를 보강하거나 제외한다 [10].

```js
DATADOG_RUM.init({
  applicationId: 'app-id',
  clientToken: 'client-token',
  beforeSend: (event, context) => {
    const entry = context.performanceEntry;
    if (event.type === 'resource' && entry) {
      if (entry.initiatorType === 'beacon') return false;
      event.context = { ...event.context, blocking: entry.renderBlockingStatus ?? 'unknown' };
    }
    return true;
  },
});
```

**결과**: 정적 에셋과 API 요청에 네트워크 세부 타이밍을 자동 결합하면서 불필요한 요청은 전송 전 차단해 수집 비용을 줄인다 [9][10].
**주의점**: `beforeSend`나 `beforeSendSpan`에서 `renderBlockingStatus`·`responseStatus`·`contentType`을 읽을 때는 브라우저 지원 편차에 대비한 방어적 폴백이 필요하다 [3][9][10].

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| 추가 네트워크 요청 없이 브라우저가 수집한 DNS·TCP·TLS·TTFB·다운로드·전송 크기·`nextHopProtocol`을 RUM에서 전수 계측한다 [1][3]. | 글로벌 버퍼 기본 크기가 250개로 제한되어 SPA 소프트 내비게이션이나 에셋이 많은 페이지에서 엔트리가 유실될 수 있다 [1][7]. |
| `<img>`, `<link>`, `<script>`, CSS 등 JS 래퍼로 잡지 못하는 선언적 에셋까지 `initiatorType`·`renderBlockingStatus`와 함께 추적한다 [3][7]. | 크로스 오리진 CDN·서드파티에 TAO·CORS 헤더가 없으면 세부 타임스탬프·`transferSize`·`nextHopProtocol`·`responseStatus`가 0이나 `""`로 가려진다 [1][3][4]. |
| `PerformanceObserver`와 `performance timeline task source`로 렌더링·입력을 막지 않는 비동기 수집을 제공하며 Web Worker에서도 동작한다 [2][3]. | 페이지당 평균 약 103개 리소스 원시 JSON이 약 45KB에 달해 압축·필터링·샘플링 없이 비콘 전송하면 네트워크·서버 부담이 크다 [7]. |
| `deliveryType`·`responseStatus`·`firstInterimResponseStart`·`Server-Timing` 결합으로 캐시·실패·Early Hints·프리페치를 통합 진단한다 [1][3]. | `renderBlockingStatus`·`responseStatus`·`contentType`·`workerRouterEvaluationStart` 등 최신 확장 속성은 브라우저별 지원 시점이 다르다 [3]. |

## 7. 한계와 함정

- **경계 사례**: 크로스 오리진 리소스에 TAO 헤더가 없어도 `transferSize`가 0으로 반환되므로, `transferSize === 0`만으로 캐시 히트율을 계산하면 외부 CDN·서드파티 다운로드가 로컬 캐시 히트로 오분류된다 [4][5]. SPA에서는 소프트 내비게이션 시 250개 기본 버퍼가 자동 초기화되지 않아 비우기나 확장이 필요하다 [1][7]. Service Worker가 `fetch`를 가로채 `respondWith`로 합성 응답이나 커스텀 캐시 전략을 수행하면 `transferSize`가 일반 HTTP 캐시와 다르게 동작하므로 `Server-Timing`이나 정적 라우팅 지표를 함께 봐야 한다 [1][5]. 크로스 오리진 `<iframe>`은 TAO가 없으면 fallback 엔트리로 제한되며 내부 하위 리소스는 부모 타임라인에 노출되지 않는다 [1][3].
- **성능**: 페이지당 평균 약 103개 리소스(원시 JSON 약 45KB, TCP 초기 슬로우 스타트 윈도우 15KB의 3배)를 가공 없이 비콘 전송하면 네트워크 경합이 커지므로 압축·샘플링·필터링이 필요하다 [7].
- **접근성**: 비동기 관찰 API이므로 DOM이나 포커스 트리에 직접 개입하지 않으며, `renderBlockingStatus`로 초기 렌더링 차단 리소스를 제거해 콘텐츠 도달 대기 시간을 단축하는 데 활용된다 [3].
- **보안 · 개인정보**: 실제 HTTP 헤더 크기 대신 300옥텟 고정 상수를 더하는 이유는 정확한 헤더 길이 노출로 `HttpOnly` 쿠키나 인증 토큰의 유무·길이를 추론하는 사이드채널 공격을 막기 위해서다 [1][5]. HTTP Archive Web Almanac 조사에서 웹의 TAO 헤더 중 약 80~82.5%가 와일드카드(`*`)를 쓰지만, 개인화·인증 엔드포인트에 무분별하게 열면 DNS 캐시·HSTS·응답 크기 차이를 이용한 방문 기록 추론 위험이 커져 허용 오리진을 명시하는 방향이 권장된다 [4][8]. 브라우저는 Spectre/Meltdown 완화를 위해 타임스탬프 정밀도를 축소하거나 지터를 추가하므로 짧은 로컬 캐시 조회나 서브밀리초 구간은 0ms로 반올림될 수 있다 [1][3]. `responseStatus`·`contentType`은 CORS 통과가 필요하며 `serverTiming`은 HTTPS 보안 컨텍스트에서만 노출된다 [3].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| `Resource Timing API` | 프로덕션 RUM에서 모든 하위 리소스 네트워크·크기·캐시 계측 | 낮음 (비동기 수집, 전송 시 압축 권장) | 250개 버퍼 제한, TAO·CORS 미충족 시 마스킹 [1][4][7] |
| `PerformanceNavigationTiming` | 현재 문서 메인 내비게이션 1건의 네트워크·문서 생명주기 계측 | 매우 낮음 (문서당 1건) | 개별 하위 리소스 미포함 [3] |
| `Server-Timing API` | DB 쿼리·백엔드 처리·CDN 캐시 등 서버 내부 구간 전달 | 낮음 (HTTP 헤더 추가) | 서버 헤더 설정 필요, HTTPS 전용 [3] |
| `fetch()`/XHR 수동 래핑 + `performance.now()` | JS API 호출의 총 소요 시간 단순 계측 | 낮음 (래퍼 코드 추가) | DNS·TCP·TLS·캐시 분리 불가, 선언적 리소스 불가 [3][7] |
| DevTools Network 패널 / HAR | 로컬 개발·디버깅에서 실제 헤더 크기와 워터폴 정밀 검증 | 수동 분석 비용 | 프로덕션 RUM 자동 수집 불가 |
| `web-vitals` (attribution) | 코어 웹 바이탈 집계 및 이미지 LCP 4단계 분해 | 낮음 (경량 라이브러리) | 전체 리소스 워터폴 전수 수집 용도 아님 [6] |

**이것을 고르지 않는 경우**: 서버 내부 DB 쿼리나 CDN 처리 지연이 목적이면 `PerformanceResourceTiming.serverTiming`으로 결합되는 `Server-Timing API`가 필수다 [3]. 로컬에서 300옥텟 고정 상수가 아닌 실제 응답 헤더 크기를 검증할 때는 DevTools Network 패널과 HAR을 쓴다 [1][5]. 문서 메인 내비게이션의 `domContentLoadedEventStart`·`activationStart` 지표가 필요하면 `PerformanceNavigationTiming`을, 코어 웹 바이탈 어트리뷰션만 필요하면 `web-vitals` attribution 빌드를 선택한다 [3][6].

## 9. 대비와 새로운 시도

- **Service Worker Static Routing API 타이밍**: `workerRouterEvaluationStart`, `workerCacheLookupStart`, `workerMatchedRouterSource`, `workerFinalRouterSource` 속성이 W3C Resource Timing에 추가되어 서비스 워커 정적 라우팅 규칙 평가와 캐시 조회 성능을 RUM으로 측정할 수 있게 발전 중이다 [1][3].
- **HTTP 103 Early Hints 정밀 계측**: `firstInterimResponseStart`(Baseline 2026 Newly available)와 `finalResponseHeadersStart`가 도입되어 1xx 중간 응답과 최종 200 OK 응답 헤더 사이의 서버 처리 대기 시간을 구분 계측한다 [3].
- **진단 메타데이터 확장 및 크로스 브라우저 정렬**: 일반 네트워크·로컬 캐시·Speculation Rules API 기반 `"navigational-prefetch"`를 구분하는 `deliveryType`(Baseline 2026 Newly available)과 `renderBlockingStatus`, `responseStatus`, `contentType`이 Chrome·Firefox를 중심으로 확산되었고 Safari(WebKit)와의 구현 격차를 줄이는 작업이 진행 중이다 [1][3].
- **Soft Navigations 연계 (`navigationId`)**: `PerformanceEntry`에 `navigationId`를 도입해 SPA의 소프트 내비게이션마다 어떤 리소스 페치와 페인트가 속하는지 분리 추적하는 표준화가 W3C Web Performance WG에서 진행 중이다 [2].

## 10. 다른 사람에게 설명하기

Resource Timing API는 페이지가 로드하는 선언적 에셋과 API 요청의 DNS·TCP·TLS·응답·전송 크기 데이터를 브라우저가 추가 요청 없이 고해상도 타임스탬프로 제공하는 W3C 실사용자 계측 표준이다 [1][3]. 수집은 `PerformanceObserver`를 통해 `performance timeline task source`에서 비동기 처리되며, `web-vitals`·Sentry·Datadog·Akamai Boomerang 같은 도구가 LCP 분해와 리소스 워터폴 진단의 근거 데이터로 사용한다 [2][6][7][9][10]. 실무에서는 250개 기본 버퍼 포화 관리, `Timing-Allow-Origin` 미설정 시 `transferSize === 0` 오판 방지, 비콘 페이로드 압축(원본 대비 약 15% 수준)이 핵심 운영 포인트다 [1][4][5][7].

- 크로스 오리진 CDN 리소스에서 `transferSize === 0`이 관찰될 때 로컬 캐시 히트와 TAO 미설정 응답을 어떻게 구분할 것인가?
- SPA에서 장시간 체류 시 리소스 타이밍 유실을 막기 위해 `resourcetimingbufferfull`과 `droppedEntriesCount`를 어떻게 조합할 것인가?
- 실제 HTTP 헤더 크기 대신 300옥텟 고정 상수를 쓰고 개인화 API에 `Timing-Allow-Origin: *`를 피해야 하는 보안 근거는 무엇인가?

## 핵심 낱말

- `Timing-Allow-Origin` — 크로스 오리진 리소스의 상세 네트워크 타이밍과 전송 크기 공개를 허용하는 HTTP 응답 헤더.
- `transferSize` — 압축된 본문 크기(`encodedBodySize`)에 고정 헤더 상수 300옥텟을 더한 총 전송 크기 지표(로컬 캐시 히트나 TAO 미충족 시 0).
- `initiatorType` — 리소스 요청을 유발한 웹 플랫폼 주체(`script`, `img`, `css`, `fetch`, `xmlhttprequest`, `iframe`, `navigation` 등)를 나타내는 속성.
- `renderBlockingStatus` — 리소스가 초기 페이지 렌더링을 차단했는지(`"blocking"` 또는 `"non-blocking"`) 브라우저가 직접 보고하는 속성.
- `deliveryType` — 리소스가 일반 네트워크(`""`), 로컬 캐시(`"cache"`), 내비게이션 프리페치(`"navigational-prefetch"`) 중 어떤 경로로 전달됐는지 나타내는 속성.
- `resourcetimingbufferfull` — 글로벌 리소스 타이밍 버퍼(기본 250개)가 가득 찼을 때 `performance` 객체에서 발생해 비우기나 용량 확장 시점을 알리는 이벤트.
- `performance timeline task source` — `PerformanceObserver` 콜백을 렌더링과 사용자 입력을 막지 않는 저우선순위·유휴 시점에 실행하도록 스펙이 정의한 이벤트 루프 태스크 소스. (다시)
- `droppedEntriesCount` — 리소스 버퍼 초과 등으로 관찰되지 못하고 유실된 엔트리 개수를 `PerformanceObserver` 콜백 옵션으로 전달하는 속성. (다시)

## 참고 자료

1. [W3C Resource Timing Specification](https://www.w3.org/TR/resource-timing/)
2. [W3C Performance Timeline Specification](https://www.w3.org/TR/performance-timeline/)
3. [MDN Web Docs: PerformanceResourceTiming](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming)
4. [MDN Web Docs: Timing-Allow-Origin HTTP Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Timing-Allow-Origin)
5. [MDN Web Docs: PerformanceResourceTiming.transferSize](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize)
6. [web.dev: Optimize Largest Contentful Paint (LCP)](https://web.dev/articles/optimize-lcp)
7. [Nic Jansma: ResourceTiming in Practice](https://nicj.net/resourcetiming-in-practice/)
8. [HTTP Archive Web Almanac](https://almanac.httparchive.org/)
9. [Sentry JavaScript SDK Docs: Performance Monitoring & Resource Spans](https://docs.sentry.io/platforms/javascript/tracing/)
10. [Datadog RUM Browser SDK Docs: Modify RUM Data and Context](https://docs.datadoghq.com/real_user_monitoring/browser/modifying_data_and_context/)

조사: 2026-12-20

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
