# 261226 Reporting API

> 브라우저가 생성하는 보안 위반 · deprecation · intervention · 크래시 리포트를 표준 경로로 통합 수집하는 프레임워크 · 분야: FE 엔지니어링(빌드 · 테스트 · 관측) · Baseline: Newly available · 읽는 시간 약 8분

## 1. 왜 쓰는가

프론트엔드 애플리케이션에서 발생하는 모든 오류가 JS 예외로만 드러나지는 않는다. `window.onerror`나 `unhandledrejection`은 런타임 예외를 포착하지만, 브라우저가 내부적으로 수행한 개입(intervention), 곧 제거될 API 사용 경고(deprecation), 메모리 부족(OOM)이나 응답 없음(unresponsive)으로 인한 탭 크래시는 잡지 못한다 [2, 3, 17]. 페이지 안에서 직접 `fetch()`나 `navigator.sendBeacon()`으로 로그를 보내는 방식도 탭 크래시처럼 JS 실행 컨텍스트 자체가 종료되는 상황에서는 동작하지 않는다 [3, 14].

정책 위반 보고 역시 조각나 있었다. 기존 Content Security Policy(CSP) Level 2의 `report-uri` 지시자는 위반이 발생할 때마다 `application/csp-report` 형식의 개별 HTTP `POST` 요청을 즉시 보낸다 [17]. 이 방식은 트래픽이 큰 서비스에서 요청 수를 늘리고, CSP 외의 다른 보안·정책 위반 리포트로 확장되지 못하며, 현재 W3C에서 deprecated 상태다 [3, 17].

운영 현장에서 수집 노이즈를 다루기 어렵다는 점도 문제다. Report URI가 실제 운영 엔드포인트로 들어온 CSP 위반 리포트 41,208건을 분석한 사례에서는 38,940건(94.5%)이 `chrome-extension://`·`moz-extension://` 같은 브라우저 확장 프로그램에서 발생했고, 2,251건(5.5%)은 중복 전송이었다 [12]. 실제 CSP 정책에 반영해야 할 정당한 서드파티 오리진은 17건(0.04%)뿐이었다 [12].

W3C Web Performance Working Group이 정의한 Reporting API(`w3.org/TR/reporting-1`)는 이런 플랫폼 수준 신호를 애플리케이션 코드와 분리해 out-of-band로 수집·전송하고, 필요하면 페이지 내부에서도 관찰할 수 있는 단일 표준을 제공한다 [3, 5, 6]. `Reporting-Endpoints` HTTP 헤더는 2024년 9월(Chrome 96 · Edge 96 · Safari 16.4 · Firefox 130), `ReportingObserver` 인터페이스는 Firefox 149 출시일인 2026년 3월 24일(Chrome 69 · Edge 79 · Safari 16.4 · Firefox 149)에 각각 Baseline Newly available에 도달했다 [1, 2, 4, 9, 10].

## 2. 핵심 개념

Reporting API는 두 개의 실행 경로로 나뉜다. 하나는 HTTP 응답 헤더로 전송 대상 URL을 등록해 브라우저 엔진이 백그라운드에서 서버로 전송하는 `Reporting-Endpoints` 경로이고, 다른 하나는 살아 있는 페이지의 JS 코드가 리포트 배열을 비동기로 받아보는 `ReportingObserver` 경로다 [1, 2, 3].

![Reporting API의 두 수집 경로](assets/261226-reporting-api-architecture.svg)

`Reporting-Endpoints`는 IETF Structured Field Values(RFC 8941, 이후 RFC 9651로 갱신)의 Dictionary 문법을 사용한다 [2, 14]. 논리적인 엔드포인트 이름과 절대 HTTPS URL을 매핑하며, 레거시 `Report-To`(v0)와 달리 JSON 배열이나 `max_age`·failover 그룹·origin-wide 캐시를 두지 않고 현재 문서 단위(document-scoped)로만 적용된다 [2, 8]. 문서 단위로 범위를 좁혀 파싱 복잡도와 크로스 페이지 persistence를 없앴고 프라이버시 노출 표면을 줄였다 [2, 8].

![Reporting-Endpoints 문서 스코프 라우팅과 전송 보안](assets/261226-reporting-endpoints-routing.svg)

리포트 라우팅 규칙은 타입별로 다르다. `csp-violation` 같은 정책 위반은 정책 헤더의 `report-to <name>` 지시자로 대상 엔드포인트 이름을 지정한다 [3, 7]. 반면 별도 지시자가 없는 `deprecation`·`intervention`·`crash` 리포트는 `default`라는 이름의 엔드포인트로 자동 라우팅된다(Chromium에서 `crash`는 `crash-reporting` 이름이 있으면 우선 사용하고 없으면 `default`를 사용한다) [3, 7, 13].

핵심 구성 요소를 정리하면 다음과 같다.

- `Reporting-Endpoints`: 리포트 전송 대상 URL을 이름별로 매핑하는 v1 HTTP 응답 헤더다. HTML `<meta>` 태그로는 선언할 수 없다 [2, 14].
- `report queue`: 브라우저가 생성된 리포트를 즉시 전송하지 않고 모아 두는 내부 큐다. 엔진이 큐의 항목을 묶어 비동기 배치 전송한다 [5, 6].
- `application/reports+json`: 브라우저가 수집 서버로 `POST` 요청을 보낼 때 사용하는 미디어 타입이다. 본문은 `type`, `age`, `url`, `user_agent`, 리포트별 `body`를 담은 JSON 배열이다 [5, 6, 8].
- `ReportingObserver`: 페이지 내부 JS에서 `reports` 배열을 관찰하는 인터페이스다. `observe()`, `disconnect()`, `takeRecords()` 메서드를 제공하며 `buffered: true` 옵션으로 생성 이전 리포트까지 받을 수 있다 [1, 15].
- `410 Gone`: 수집 서버가 해당 엔드포인트로 더 이상 리포트를 받지 않겠다고 알리는 HTTP 상태 코드다. 브라우저는 이 응답을 받으면 등록된 엔드포인트를 제거하고 이후 전송을 중단한다 [5, 14].
- `strip URL`: 스펙의 URL 정제 절차(`Strip URL for use in reports`)로, 페이로드에 기록되는 URL에서 fragment(`#...`)와 username/password를 제거하고 비-HTTP(S) 스킴은 스킴만 남긴다 [5].

## 3. 동작 원리

Reporting API의 핵심 설계는 리포트 생성 시점과 전달 시점을 분리하는 asynchronous execution 구조다 [5]. 서버 전송과 JS 콜백 호출 모두 메인 스레드의 동기 흐름을 막지 않도록 브라우저가 큐를 관리한다 [5].

```diagram
종류: 시퀀스
[문서]
[브라우저 엔진]
[ReportingObserver]
[수집 서버]
== 초기 등록 ==
수집 서버 -> 문서 : Reporting-Endpoints 헤더 응답
문서 -> ReportingObserver : observe(types, buffered)
== 리포트 생성과 JS 관찰 ==
브라우저 엔진 -> 브라우저 엔진 : 리포트 생성 및 report queue 적재
브라우저 엔진 --> ReportingObserver : queue 크기 1 시 queue a task
ReportingObserver -> 문서 : 콜백 비동기 호출
문서 -> ReportingObserver : pagehide 시 takeRecords() 호출
== 외부 비동기 전송 ==
브라우저 엔진 --> 수집 서버 : POST application/reports+json
수집 서버 --> 브라우저 엔진 : 2xx 큐 제거 또는 410 등록 해제
```

W3C 스펙의 `Add report to observer` 알고리즘은 콜백 호출 시점을 명확히 규정한다 [5]. 리포트가 추가되어 특정 옵저버의 `report queue` 크기가 `1`이 되는 순간, 브라우저는 이벤트 루프에 태스크를 등록(`queue a task`)해 콜백을 비동기로 실행한다 [5]. 따라서 `ReportingObserver`는 `requestIdleCallback`처럼 유휴 시간만 기다리도록 규정된 API가 아니라, 큐가 비어 있다가 첫 리포트가 들어올 때 태스크 큐잉으로 묶어 전달하는 구조다 [5].

`buffered: true` 옵션을 주고 `observe()`를 호출하면, 옵저버가 생성되기 전에 이미 브라우저 버퍼에 기록돼 있던 과거 리포트 각각에 대해 태스크를 큐잉해 콜백으로 전달한다 [1, 5]. 페이지가 언로드되기 직전처럼 아직 비동기 태스크가 실행되지 않은 시점에는 `observer.takeRecords()`를 호출해 큐에 남아 있는 리포트를 동기적으로 배열로 꺼내고 큐를 비운다 [1, 15].

서버 전송 경로는 라우팅과 응답 코드에 따라 분기한다.

```diagram
@align center
@dir right
[위반 발생]
  런타임 경고 또는 크래시
[라우팅 확인] 조건
  report-to 지시자 존재 여부
[지정 엔드포인트]
  csp-endpoint URL 사용
[기본 엔드포인트]
  default 또는 crash-reporting
[응답 처리] 조건
  수집 서버 HTTP 상태 코드
[큐 제거]
  2xx 응답 시 전송 완료
[등록 해제]
  410 Gone 시 이후 전송 중단
```

전송 요청의 Fetch `credentials` 모드는 `"same-origin"`으로 고정된다 [5, 7]. 동일 출처 엔드포인트에는 쿠키 등 자격 증명이 포함되지만, 교차 출처 엔드포인트에는 자격 증명이 자동 생략되어 크로스 사이트 추적과 정보 노출을 막는다 [5, 7]. 전송 응답이 `2xx`이면 브라우저가 해당 리포트를 큐에서 제거하고, `410 Gone`이면 엔드포인트를 제거해 이후 전송을 중단한다 [5, 14].

`crash` 리포트만 예외적인 생명주기를 갖는다. 렌더러 프로세스가 종료된 뒤 브라우저 상위 프로세스가 대신 리포트를 전송하므로, 살아 있는 JS 실행 컨텍스트를 전제로 하는 `ReportingObserver`로는 관찰할 수 없고 `Reporting-Endpoints` 기반 서버 전송으로만 수집된다 [3].

## 4. 기본 사용법

클라이언트에서 deprecation과 intervention 리포트를 관찰하고, 페이지 종료 직전 큐에 남은 리포트를 비워 전송하는 완전한 예시 코드는 다음과 같다 [1, 15].

```js
const observer = new ReportingObserver(
  (reports, obs) => {
    for (const report of reports) {
      console.log(report.type, report.url, report.body);
    }
  },
  {
    types: ["deprecation", "intervention"],
    buffered: true,
  }
);

observer.observe();

function flushReports() {
  const pending = observer.takeRecords();
  if (pending.length > 0) {
    const payload = pending.map((report) => ({
      type: report.type,
      url: report.url,
      body: report.body,
    }));
    navigator.sendBeacon("/reports/client", JSON.stringify(payload));
  }
  observer.disconnect();
}

window.addEventListener("pagehide", flushReports);
```

각 줄의 동작은 다음과 같다.

- `new ReportingObserver((reports, obs) => { ... }, { ... })`: 리포트 배열 `reports`와 옵저버 인스턴스 `obs`를 인자로 받는 옵저버를 생성한다. 콜백은 `PerformanceObserver`나 `IntersectionObserver`와 유사한 구조로 비동기 호출된다 [1, 5].
- `for (const report of reports)`: 전달받은 각 리포트의 종류(`report.type`), 발생 문서 URL(`report.url`), 세부 정보 객체(`report.body`)를 순회한다 [1].
- `types: ["deprecation", "intervention"]`: 관찰할 리포트 타입을 제한한다. 브라우저마다 지원하는 타입이 다르므로 필요한 타입만 명시한다 [1, 4].
- `buffered: true`: 옵저버 등록 이전에 이미 발생한 리포트까지 버퍼에서 꺼내 비동기 태스크로 전달받는다 [1, 5].
- `observer.observe()`: 리포트 큐 감시를 시작한다 [1].
- `const pending = observer.takeRecords()`: 아직 콜백으로 전달되지 않고 큐에 남아 있는 리포트를 동기적으로 반환하면서 큐를 비운다 [1, 15].
- `pending.map(...)` 및 `navigator.sendBeacon(...)`: 각 리포트의 `type`, `url`, `body`만 추려 JSON 문자열로 직렬화한 뒤 페이지 종료 시점에도 전송을 시도한다.
- `observer.disconnect()`: 더 이상 리포트를 받지 않도록 관찰을 중지한다 [15].
- `window.addEventListener("pagehide", flushReports)`: 페이지 이탈 시점에 잔여 리포트를 배출하고 관찰을 정리한다.

서버 전송을 쓰려면 HTML 문서 응답의 HTTP 헤더에 `Reporting-Endpoints`를 내려야 한다 [2].

```http
Reporting-Endpoints: csp-endpoint="https://reports.example/csp", default="https://reports.example/default"
Content-Security-Policy-Report-Only: script-src 'self'; report-uri https://reports.example/legacy; report-to csp-endpoint
```

첫 줄은 논리 이름 `csp-endpoint`와 `default`를 각각 절대 HTTPS URL에 매핑한다 [2]. 둘째 줄은 정책을 즉시 차단하지 않는 Report-Only 모드로 CSP를 적용하면서, 최신 브라우저는 `report-to csp-endpoint`를 사용하고 구형 브라우저는 레거시 `report-uri`로 폴백하도록 듀얼 헤더를 구성한다 [8, 17].

## 5. 실무 예시

### 사례 1: Sentry 브라우저 SDK의 ReportingObserver 통합

- 상황: 서비스가 런타임 JS 예외는 수집하고 있지만, 브라우저가 발생시키는 API deprecation 경고나 intervention, 크래시 신호를 기존 에러와 같은 대시보드에서 추적하려 한다 [11].
- 코드: `@sentry/browser`가 제공하는 `reportingObserverIntegration`을 초기화 옵션에 등록한다 [11].

```js
import * as Sentry from "@sentry/browser";

Sentry.init({
  dsn: "https://examplePublicKey@o0.ingest.sentry.io/0",
  integrations: [
    Sentry.reportingObserverIntegration({
      types: ["crash", "deprecation", "intervention"],
    }),
  ],
});
```

- 결과: 내부적으로 `ReportingObserver`에 연결해 지정한 리포트 타입을 일반 에러·트레이스와 함께 집계한다 [11].
- 주의점: 브라우저 엔진마다 지원하는 리포트 타입이 다르다. Firefox 149는 `csp-violation`과 `integrity-violation`을 지원하고, `crash`는 살아 있는 JS 컨텍스트에서 동작하는 `ReportingObserver`로 잡을 수 없으므로 서버 측 `Reporting-Endpoints` 설정을 병행해야 한다 [3, 4].

### 사례 2: Report URI의 CSP 위반 노이즈 41,208건 실증 분석과 듀얼 헤더

- 상황: 운영 서비스가 CSP 정책을 enforce 모드로 전환하기 전에 위반 리포트를 수집해 허용할 서드파티 오리진 목록을 확정하려 한다 [12].
- 코드: 듀얼 헤더로 전환기 호환성을 확보하면서 수집 엔드포인트에 `application/reports+json` 페이로드를 수신해 집계한다 [8, 17].

```http
Reporting-Endpoints: csp-endpoint="https://reports.example/csp"
Content-Security-Policy-Report-Only: script-src 'self'; report-uri https://reports.example/legacy; report-to csp-endpoint
```

- 결과: Report URI의 실증 분석에서 총 41,208건의 CSP 위반 중 38,940건(94.5%)은 브라우저 확장 프로그램(`chrome-extension://`, `moz-extension://` 등)이 만든 노이즈였고, 2,251건(5.5%)은 중복 전송이었다 [12]. 실제 정책 반영이 필요한 정당한 서드파티 오리진은 17건(0.04%)뿐이었다 [12].
- 주의점: 수집한 원본 로그를 그대로 알림이나 차단 규칙에 연결하면 오탐이 대부분을 차지한다. 수집 서버에 중복 제거, 확장 프로그램 스킴 필터링, 샘플링, 집계 파이프라인을 먼저 구축해야 한다 [12].

### 사례 3: Chromium 크래시 디버깅 확장 (`Document-Policy`와 `window.crashReport`)

- 상황: 결제나 체크아웃 같은 핵심 경로에서 탭이 `unresponsive`(무한 루프·장시간 동기 작업)로 멈추거나 종료되지만, 원인이 된 라우트와 JS 콜스택을 서버에서 알 수 없다 [13].
- 코드: 응답 헤더로 JS 콜스택 포함을 옵트인하고, Chromium Origin Trial API인 `window.crashReport`로 크래시 직전 진단 컨텍스트를 기록한다 [13].

```http
Reporting-Endpoints: crash-reporting="https://reports.example/crash", default="https://reports.example/default"
Document-Policy: include-js-call-stacks-in-crash-reports
```

```js
if ("crashReport" in window && window.crashReport) {
  window.crashReport.initialize(1024);
  window.crashReport.set("route", "/checkout/payment");
}
```

- 결과: Chromium에서 `unresponsive` 크래시가 발생하면 `CrashReportBody.stack`에 JS 콜스택이 포함되고, 메모리에 저장한 `route` 컨텍스트가 함께 `crash-reporting` 엔드포인트로 전송된다 [13].
- 주의점: `window.crashReport`(`CrashReportContext`)는 Chrome 140~145 구간 Origin Trial로 진행된 Chromium 중심 확장이므로 반드시 기능 존재 여부를 검사하고, 개인정보가 아닌 경량 진단 키-값만 기록해야 한다 [13].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| 보안(CSP · Integrity · COOP/COEP), API 수명주기(deprecation), 브라우저 개입(intervention), 렌더러 크래시를 `Reporting-Endpoints`와 `application/reports+json` 단일 파이프라인으로 통합 관측할 수 있다 [3, 5, 6]. | 전송이 best-effort 비동기 배치 방식이라 즉시성이 떨어지고, 브라우저 종료나 네트워크 상태에 따라 일부 리포트가 유실될 수 있어 100% 보장되는 감사 로그나 실시간 CI 검증에는 적합하지 않다 [5, 7]. |
| 브라우저 엔진이 큐잉·배칭·out-of-band 전송을 담당하므로 메인 스레드 부담과 네트워크 경합이 작고, JS 실행 컨텍스트가 종료된 탭 크래시도 서버로 전달된다 [3, 5]. | 두 API 자체는 Baseline에 진입했지만 세부 리포트 타입 지원이 엔진마다 다르다. Firefox 149는 `csp-violation`·`integrity-violation`을 지원하고, `crash`와 `window.crashReport`는 Chromium 중심이다 [1, 4, 13]. |
| RFC 8941/9651 Structured Fields Dictionary를 채택해 레거시 `Report-To`의 복잡한 JSON 중첩·캐시·만료 상태를 제거했고, 문서 단위 스코프로 프라이버시를 개선했다 [2, 8, 14]. | Network Error Logging(NEL)은 아직 Reporting API v1(`Reporting-Endpoints`)을 지원하지 않아 NEL을 쓰는 서비스는 레거시 `Report-To` 헤더를 병행 유지해야 한다 [8]. |
| 서버가 `410 Gone`을 반환하면 브라우저가 해당 엔드포인트 등록을 표준 방식으로 해제하고 이후 전송을 중단한다 [5, 14]. | 브라우저 확장 프로그램·광고 차단기·중복 이벤트가 대량 노이즈를 만들므로, 수집 서버에 중복 제거·필터링·샘플링·집계 파이프라인이 필수다 [12]. |
| `ReportingObserver`가 `buffered: true`와 `takeRecords()`를 제공해 `PerformanceObserver`·`IntersectionObserver`와 일관된 구조로 Sentry 등 SDK와 통합된다 [1, 11, 15]. | `Reporting-Endpoints`는 HTML `<meta>` 태그로 설정할 수 없고 HTTP 응답 헤더로만 선언할 수 있다 [2]. |

## 7. 한계와 함정

- 경계 사례(호환성·생명주기): `Reporting-Endpoints`는 HTTP 응답 헤더로만 설정 가능하며 정적 HTML `<meta>` 태그로는 동작하지 않는다 [2]. 잘못된 형식의 URL이나 비보안 `http://` URL을 지정하면 오류 없이 리포트가 드롭된다 [2, 5]. 또한 `crash` 리포트는 JS 실행 컨텍스트가 죽은 뒤 발생하므로 `ReportingObserver`로는 관찰할 수 없다 [3].
- 성능·대역폭: 레거시 `report-uri`와 달리 배칭되지만, 대규모 트래픽 사이트에서 모든 CSP 위반을 샘플링 없이 수집하면 백엔드 저장 비용과 노이즈가 급증한다 [12, 17].
- 접근성·UX: 리포트 수집 자체는 UI에 직접 개입하지 않지만, `Content-Security-Policy`를 검증 없이 바로 enforce 모드로 배포하면 서드파티 위젯·결제 스크립트가 차단될 수 있으므로 `Content-Security-Policy-Report-Only` 단계를 먼저 거쳐야 한다 [17].
- 보안: 공개 수집 엔드포인트는 공격자·봇·확장 프로그램의 대량 전송(DoS 및 로그 폭증)에 노출될 수 있다 [12]. rate limiting, 페이로드 스키마 검증, 폐기 시점에 `410 Gone`을 반환하는 자동 중단 설계가 필요하다 [5, 14].
- 개인정보: 브라우저는 교차 출처 전송에서 자격 증명을 제외(`credentials: "same-origin"`)하고 `strip URL` 절차로 fragment(`#...`)와 username/password를 제거한다 [5, 7]. 그러나 URL 경로(path)나 쿼리 파라미터에 민감 토큰을 담는 서비스는 그대로 전송될 수 있으므로 별도 필터링이 필요하다 [5].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| Reporting API v1 (`Reporting-Endpoints` + `ReportingObserver`) | CSP·Integrity 위반, deprecation, intervention, 크래시를 통합 수집할 때 | 낮음(브라우저가 배칭·전송 수행) | best-effort 전송이라 유실 가능, 엔진별 지원 리포트 타입 차이, NEL 미지원 [3, 4, 8] |
| 레거시 `report-uri` (CSP Level 2) | 구형 브라우저의 CSP 위반 리포트 폴백이 필요할 때 | 높음(위반마다 개별 POST 요청) | W3C deprecated, 다른 정책 리포트로 확장 불가 [17] |
| 레거시 `Report-To` (Reporting API v0) | Network Error Logging(NEL) 수집을 유지해야 할 때 | 중간(JSON 중첩·`max_age` 캐시 관리) | 신규 구현 비권장, v1으로 대체 진행 중 [2, 8] |
| `securitypolicyviolation` 이벤트 + `sendBeacon()` / `fetch({ keepalive: true })` / `fetchLater()` | 페이지 안에서 위반 이벤트를 가공해 커스텀 페이로드로 즉시 보낼 때 | 중간(직접 리스너·전송 코드 작성) | JS 실행 컨텍스트가 죽는 탭 크래시 포착 불가, 보일러플레이트 증가 [3] |
| `window.onerror` / `unhandledrejection` | 애플리케이션 JS 런타임 예외를 잡을 때 | 낮음 | 브라우저 개입, deprecation, 탭 크래시, 보안 정책 위반 포착 불가 [3] |

Reporting API를 고르지 않는 경우는 명확하다. 첫째, 100% 무손실 감사 로그나 실시간 CI 검증 판정이 필요하다면 best-effort 비동기 배치 전송 특성이 맞지 않는다 [5]. 둘째, NEL 수집만 목적이라면 v1(`Reporting-Endpoints`)이 아직 NEL을 지원하지 않으므로 `Report-To`를 사용해야 한다 [8]. 셋째, 정적 호스팅 환경이라 HTTP 응답 헤더를 제어할 수 없다면 `Reporting-Endpoints`를 선언할 수 없다 [2]. 전환기에는 `Reporting-Endpoints`·`report-to`와 레거시 `report-uri`를 함께 선언하는 듀얼 헤더 전략으로 구형 브라우저 호환성을 유지한다 [8, 17].

## 9. 대비와 새로운 시도

현재 Reporting API 주변에서는 정책 리포트 확장과 크래시 진단 정밀화가 활발히 진행 중이다.

- `window.crashReport` (`CrashReportContext`): Chrome 140~145 구간 Origin Trial로 진행된 확장이다. `initialize(byteLimit)`와 `set(key, value)`로 SPA 라우트나 트랜잭션 ID 같은 경량 진단 컨텍스트를 메모리에 유지하다가, 크래시 발생 시 `crash` 리포트에 자동 첨부한다 [13].
- `Document-Policy: include-js-call-stacks-in-crash-reports`: 탭이 `unresponsive` 상태로 멈추거나 종료됐을 때 `CrashReportBody.stack`에 JS 콜스택을 포함시켜 원인 함수를 추적하게 해 주는 옵트인 정책 헤더다 [13].
- `Integrity-Policy` · `Integrity-Policy-Report-Only`: Subresource Integrity(SRI) 누락·위반을 `integrity-violation` 리포트로 보고하는 확장으로, Firefox 149(2026-03-24)가 `ReportingObserver`와 함께 지원을 시작했다 [4].
- 표준화 동향: W3C `w3c/reporting`에서 Permissions Policy·COOP/COEP·Document Policy 위반 리포트가 계속 통합되고 있다 [6, 16]. Mozilla standards-positions는 Reporting API 전반과 COOP/COEP·Permissions Policy·Crash Reporting에 긍정적 입장을 취하고 있으며, WebKit은 Safari 16.4+에서 기본 인프라를 구현한 뒤 개별 리포트 타입과 확장을 프라이버시·핑거프린팅 위험과 실용성 기준으로 검토하고 있다 [16, 18].

## 10. 다른 사람에게 설명하기

- Reporting API는 JS 예외로 잡히지 않는 CSP·Integrity 위반, deprecation, intervention, 탭 크래시 신호를 브라우저가 표준 형식으로 모아 서버(`Reporting-Endpoints`)와 클라이언트(`ReportingObserver`)에 전달하는 관측 프레임워크다.
- `Reporting-Endpoints`는 2024년 9월, `ReportingObserver`는 2026년 3월 24일 Baseline에 진입해 실무 도입 기반이 갖춰졌지만, 크래시는 JS가 종료된 뒤 발생해 서버 경로로만 수집된다.
- best-effort 비동기 배치 전송, 엔진별 리포트 타입 차이, 확장 프로그램 유래 노이즈(Report URI 사례: 41,208건 중 38,940건), NEL의 `Report-To` 예외를 고려해 필터링·폴백을 함께 설계해야 한다.

스스로 확인할 질문:
1. `crash` 리포트를 `ReportingObserver`로 관찰할 수 없는 이유는 무엇이며, 대신 어떤 HTTP 헤더와 엔드포인트 이름을 사용해야 하는가?
2. `ReportingObserver`가 `requestIdleCallback`과 다르게 콜백을 이벤트 루프에 스케줄링하는 시점은 언제이며, 페이지 언로드 직전에는 어떤 메서드로 큐를 비우는가?
3. `Reporting-Endpoints`를 설정한 서비스에서 레거시 `Report-To`와 `report-uri`를 바로 제거하지 못하는 상황은 각각 무엇인가?

## 핵심 낱말

- `Reporting-Endpoints` — 리포트 전송 대상 URL을 이름별로 매핑하는 RFC 8941/9651 Dictionary 기반 HTTP 응답 헤더(v1, document-scoped).
- `ReportingObserver` — 페이지 내부 JS에서 deprecation·intervention·정책 위반 리포트 배열(`reports`)을 비동기로 관찰하는 브라우저 인터페이스.
- `report queue` — 브라우저가 생성된 리포트를 즉시 보내지 않고 모아 두었다가 비동기로 배출·전송하기 위해 유지하는 내부 큐.
- `buffered` — `ReportingObserver` 옵션으로, 옵저버 등록 이전에 이미 발생한 과거 리포트까지 함께 받아볼지 결정하는 불리언 값.
- `takeRecords()` — `ReportingObserver` 인스턴스의 큐에 남아 있는 리포트를 즉시 배열로 반환하고 큐를 비우는 동기 메서드.
- `application/reports+json` — Reporting API가 `POST` 요청 본문으로 리포트 배열을 전송할 때 사용하는 표준 미디어 타입.
- `410 Gone` — 수집 엔드포인트가 더 이상 리포트를 받지 않겠다고 브라우저에 알릴 때 반환하는 HTTP 상태 코드(해당 엔드포인트 제거·전송 중단).
- `asynchronous execution` — 메인 스레드를 막지 않고 큐잉·태스크 등록·out-of-band 전송으로 작업을 분리해 실행하는 방식. (다시)

## 참고 자료

1. [MDN Web Docs — ReportingObserver](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHKh_KmH_gx3ItYJJ9IMe4n_NH11nCSDl3-sLNLl_-D251ZK7S7jcBG0hQ2ymNzt28vklgqDR5zyjdEpfjLpBExpIgB_Z5yJ0ps2AIyUoA_no8K8pKEQEEuAet7i1aHLGP2JMLkTLEAPvWPxUjaC_eweSi34vcXx1o=)
2. [MDN Web Docs — Reporting-Endpoints HTTP header](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHXc21hEU3iorfndtxEyw7VnYdNo9cBqqwANlBupKbrBckbBdaZtjqxGedcOaPAFNSKJ6jAHWF4Xzbfe5ipwcEdydnRf33Fc16e2OPRxmR-SDeS6CmsNQND_8xsE7sil9dWZSAl1bD1T2YWRF3vjfb0RGMWoASYYIg2CNVBKfbdIfamT-eBv65gXk8ge_o=)
3. [MDN Web Docs — Reporting API overview](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFo8CGa5FmcftMWv1URg6cJ1iVKBdbrlamnaHw8msH5pEvnmI9Cee3VWdAEyBA5VXaDwTWXOjYG1pFLkShUk4rfqYVyfQf0nZqFn0K7h50fPQ53NH6xBTAVXXM748e0FoHuyTvYi3uNSY4He2FOVZ_d8TAwJQ=="")
4. [MDN Web Docs — Firefox 149 release notes for developers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFbsqMMiQoaf1fjuMuUUbpVV-E5qe5XswHR45qOfxQfysfoMmBpBk4P1sfOfALOBUWE9Chxl3dvhgLNhXKXIRjNNXZujAxEi5PvARNsWRhJHbh4KRpPo7p_Fw5TCuhx9hfBI-UhvK0AL1K-ZaYWuY3PbFrHVAsEml6a5nc=)
5. [W3C — Reporting API Working Draft (reporting-1)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEvh5M50k2dWCj1IwZeXCEQkChmJ35reWYMcV1mhy1puhIYoDKdEEP0heYr-ZgPu8PTxQO7PjlLiG52xt8lc2d4m3hAsToyXJ17D9-T7lLHqqRgvOFEozRt)
6. [W3C — w3c/reporting Living Standard / Editor's Draft](https://w3c.github.io/reporting/)
7. [Chrome for Developers — Monitor your web application with the Reporting API](https://developer.chrome.com/docs/capabilities/web-apis/reporting-api)
8. [Chrome for Developers — Migrate to Reporting API v1](https://developer.chrome.com/articles/reporting-api-migration)
9. [Can I use — ReportingObserver](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFQ-RAaBOdQ8N3qkd_vPCvnS7dZ9OZNZ1W76asXNJw30UqXtlkORppFB9omiybLVmfDtGhhr_EkV6SiNycDcLPl3a3o88hXni-kBzRvBPyKbJEJdGxE5Q==)
10. [Can I use — Reporting-Endpoints](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFH85Dz78ZEceu--dcK-EmeTpq48w5QcM_zPi4hIv5hAdNPXaoeRUfQOjOJWY2i3WalD6uixmX9D49rlc0S2kOnuCypcrDhk9u-InzstPawBkPCdYc8gfRa0UeCqHVOGy0OzD8U_arETHejMwLBTQ==)
11. [Sentry Docs — ReportingObserver Integration](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGr7vQ0T3fI98_nMZkRT08ejm9bX4dnyWHwECAa4eEVbJMAVjzOQ5qsMdQV3VjZM5gUWvPyF61Zxt3pbJNXCBZD250UJBCJdIptquN0uvITaZFXbz-VH81ShxdfHb-r05ezVM9aZGt0I1PAm_MjssDu32KSjY50PO6LXDY14fVY8OzTCMMStJQsyc_G-FrdoQ==)
12. [Report URI — CSP Violation Noise Breakdown (41,208 reports)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHP3UR5Mo4CUpgPNbY60Gu8T8rZjKevTPztAmIrFyjs6HYiU5t6ueX4qoJ-wwp3VixDM-PB8g8crvJJcUiTIx26vupTh1a2xt0kDxm5dWuXf59XrzD5RB7yjMgVhlxxf0X5CdzBDeQlT0utUw==)
13. [CentralCSP — Crash Reporting, window.crashReport, and Document-Policy](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHuqkHlRFM3O0gQQ1dMbajoSJGRVKcjginR6tg8DR06IoVI8bDtkIk0dozCftoPxSsA5aTa-Ravs9ays2K9gTuGW4hiFa0HVL96evNnAlpUy-AUkIFWC3TJe08yLOuqudzWybe03hJkOsbo)
14. [http.dev — Reporting-Endpoints (RFC 8941/9651 Structured Fields & 410 Gone)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGEudNBteQTE8M3438AmUK427H5hW4GTWKxZwGXJWV-CfevmQ8Vx1oPLRp5a4oQr8T_KfZ9tOQOOtZibFtC5LoJ4u8odRKb-BXv-VR25EIYKY4NYvDbwsE0BQ==)
15. [MDN Web Docs — ReportingObserver.disconnect() & takeRecords()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF9rR6RPxb9jwB9-TRHB6njokQ9tk5r8_lYK0eNVF-t_JsiO85JNXEJMKGnECrT3r93RzbGnFz6mK-N0A6-uo8HUhlJkJHqppBBcKq_KKkkFAkySyrNrq4u15TH1bbuteIzorIy5CITCakw97LjQjfgo_UU-hVuLiV2c3mj8UdcJi-4EQ==)
16. [Mozilla Standards Positions — Reporting API & Crash Reporting](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGjVtmLSPcVj1gEUiypMxF29mCU1a2wVEQUx0T3tBD2BkcaUL10wWCa97DIM_u_j-yM53-ZhyrluZngH44jfxk_3sDBnLQuQAW8_u7nSX7UR_fnLur3hi-EfyWpHV2iczR8H4_2IqUmIPUBqrXHzS2CBMDiLeFiH3O0iW_ug==)
17. [MDN Web Docs — CSP report-to & report-uri directives](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFZmCtEP-dWLmHqB6A9A1UhGzsMvv7QMisHHTBPiv5n_DpCuJP4k0X9TdWgHun86p0VBZjNjCif3oC59BhNs39ssB5AsQYCOmoUlF7hspFF77qCn8iTxFxX0CG9i1FYPzUrTKSfkToDiWF0Onc4108oY2FvUwDoKlUKtkahiMJ8EO68TEZYjbmlRW_rEpkpuGvQGQLmR29u_wwiYw==)
18. [WebKit Standards Positions — Reporting API / Deprecation & Intervention](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEs1ZRojrPLISG7CXluYEqqfvKNxznw0PKupyFwuB_uZGxB7gXP8yWRaAoNvvqhblneWYSjO-JpzmhL-cXxmu9vviYpeSEBLoee7zA4W-nVupWmrpAI2qgVqMqaSGT80Nrf32C0JkKTN6H-XjrB)

조사: 2026-12-26

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
