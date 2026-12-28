# 261228 HTTP 103 Early Hints

> 서버가 HTML을 생성하는 대기 시간 동안 Link 헤더를 1xx 임시 응답으로 먼저 보내 핵심 리소스의 연결과 다운로드를 앞당기는 HTTP 표준 · 분야: 네트워크 · 전송 계층 · Baseline: Limited availability · 읽는 시간 약 6분

## 1. 왜 쓰는가

동적 SSR이나 데이터베이스 조회를 거치는 웹 페이지에서는 요청이 도착한 뒤 최종 `200 OK` HTML 바이트가 생성되기까지 대기 시간인 `server think-time`이 발생한다 [1][4]. 기존 HTTP 흐름에서는 이 시간이 끝날 때까지 브라우저가 유휴 상태로 대기하며, HTML을 내려받아 파싱한 뒤에야 CSS · 폰트 · 스크립트 요청을 시작한다 [1][4].

Cloudflare와 Shopify의 Black Friday / Cyber Monday 실증 사례에서 Cloudflare 엣지가 오리진 HTML의 `Link` 프리로드 헤더를 캐싱해 `server think-time` 동안 `103`으로 즉시 반환한 결과, 지원 브라우저 기준 LCP p50이 500ms 이상 단축되었다 [9]. Cloudflare 글로벌 네트워크 10만 개 이상 고객 대상 집계에서도 데스크톱 LCP가 p50에서 약 6%, p75에서 약 16% 개선되었으며 오리진 응답 시간이 길수록 개선 폭이 커졌다 [9][11].

이전에도 비슷한 목적의 HTTP/2 `Server Push`가 있었지만, 서버가 브라우저의 캐시 보유 여부를 모른 채 자원을 강제 전송해 대역폭 낭비와 캐시 오염을 일으켰고 성공적 사용률이 1% 미만으로 떨어져 Chrome 106에서 제거되었으며 HTTP/3에서는 제외되었다 [10]. `103 Early Hints`는 리소스 요청의 최종 결정권을 브라우저에 남겨 둔 채 `server think-time`을 활용하기 위해 도입되었다 [1][10].

## 2. 핵심 개념

HTTP `103 Early Hints`는 IETF HTTPBIS 워킹그룹의 K. Oku(DeNA)가 작성한 RFC 8297(2017년 12월 Experimental 발행)에 정의된 `1xx` 정보성 상태 코드다 [1][2]. 서버가 최종 응답을 완성하기 전에 `Link header`로 `rel=preload`나 `rel=preconnect` 힌트를 실어 보내면 브라우저는 핵심 스타일시트 · 폰트 · 스크립트를 미리 내려받거나 외부 오리진과의 연결을 미리 수립한다 [1][4].

![HTTP 요청-응답 시간축 비교: 기존 200 OK vs 103 Early Hints](assets/261228-early-hints-timeline.svg)

위 시간축 비교에서 기존 방식은 `server think-time`이 끝나고 `200 OK` HTML이 도착한 뒤에만 CSS와 폰트를 요청한다 [1][4]. 반면 `103 Early Hints`는 대기 구간 초입에 `Link` 헤더를 전달해 다운로드와 서버 렌더링을 병렬로 진행하므로 최종 HTML 도착 시점에 이미 자원이 캐시에 준비되어 FCP와 LCP가 앞당겨진다 [1][4].

![Resource Timing API의 103 Early Hints 응답 시각 지표](assets/261228-ttfb-timestamps.svg)

`103`을 도입하면 관측 지표의 의미도 달라진다 [6][8]. `responseStart`는 `103` 같은 임시 응답의 첫 바이트를 포함한 가장 이른 응답 바이트 시각을 기록하므로 기존 방식대로 TTFB를 계산하면 수치가 인위적으로 낮아진다 [6][8]. 이를 구분하기 위해 W3C Resource Timing API에는 `firstInterimResponseStart`(첫 `1xx` 응답 바이트 시각, 미수신 시 `0`)와 `finalResponseHeadersStart`(`1xx`를 제외한 최종 응답 헤더 도착 시각)가 추가되었다 [5][6].

## 3. 동작 원리

`103 Early Hints`는 최상위 문서 내비게이션(top-level frame navigation)의 HTTP/2 · HTTP/3 연결에서만 처리된다 [4]. 서브 리소스 요청, `iframe` 내비게이션, HTTP/1.1 이하 연결, 그리고 `dns-prefetch` · `prefetch` 지시자는 무시한다 [4]. Chrome은 `rel=preload`, `rel=preconnect` 외에 ES 모듈용 `modulepreload`와 `fetchpriority`(`high` · `low` · `auto`), `as`, `crossorigin`, `integrity` 속성을 함께 처리한다 [4].

```diagram
종류: 시퀀스
[브라우저]
[CDN 엣지]
[오리진 서버]
[외부 리소스 오리진]
== 최상위 문서 내비게이션 시작 ==
브라우저 -> CDN 엣지 : GET 문서 요청 (HTTP/2 또는 HTTP/3)
CDN 엣지 -> 오리진 서버 : HTML 생성 요청 전달
== server think-time 구간 ==
CDN 엣지 --> 브라우저 : 103 Early Hints (Link 헤더 포함)
브라우저 -> 브라우저 : 캐시 확인 및 첫 103 응답 채택
브라우저 -> 외부 리소스 오리진 : rel=preconnect 연결 수립
브라우저 -> 외부 리소스 오리진 : rel=preload 핵심 리소스 요청
외부 리소스 오리진 --> 브라우저 : CSS · 폰트 선다운로드 완료
== 최종 응답 및 문서 파싱 ==
오리진 서버 --> CDN 엣지 : 200 OK 및 HTML 응답
CDN 엣지 --> 브라우저 : 200 OK 및 최종 헤더 · HTML 전송
브라우저 -> 브라우저 : 디스크 캐시에서 선로드 자원 재사용
```

브라우저는 보안 정책(CSP) 일관성 등을 위해 한 내비게이션에서 여러 `103` 응답이 도착해도 일반적으로 첫 번째 `103` 응답만 처리하며, 교차 출처 리다이렉트가 발생하면 초기에 받은 Early Hints를 폐기한다 [1][4]. 선로드된 리소스는 Chrome DevTools Network 패널에서 Initiator가 `early-hints`로 표시되고 Disk cache에서 로드되며(Disable cache 해제 필요), JavaScript에서는 `PerformanceResourceTiming.initiatorType === 'early-hints'`로 식별할 수 있다 [4].

브라우저별 지원 범위는 Limited availability 상태다 [7][13]. Chrome과 Edge는 버전 103부터 지원하며 [4], Firefox(Gecko)는 v120(2023년 말)에서 `rel=preconnect`, v123(2024년 초)에서 `rel=preload`를 추가했다(Bugzilla Bug 1407355) [7][13]. Safari(WebKit)는 Safari 17에서 `rel=preconnect`만 지원하고 `rel=preload`는 지원하지 않는다 [7][13].

## 4. 기본 사용법

Node.js의 `http.ServerResponse`는 `res.writeEarlyHints()`를 기본 제공한다 [12]. 아래는 비동기 데이터 조회 전에 `103`을 먼저 보내고, 조회가 끝나면 동일한 `Link` 헤더를 포함한 `200 OK` HTML을 응답하는 실행 가능한 서버 예시다 [12].

```js
import http from 'node:http';

async function renderPage(url) {
  await new Promise((resolve) => setTimeout(resolve, 300));
  return `<!doctype html><html><head><link rel="stylesheet" href="/styles.css"></head><body>${url}</body></html>`;
}

const server = http.createServer(async (req, res) => {
  res.writeEarlyHints({
    Link: [
      '</styles.css>; rel=preload; as=style',
      '</font.woff2>; rel=preload; as=font; crossorigin',
      '<https://cdn.example.com>; rel=preconnect',
    ],
  });

  const html = await renderPage(req.url);

  res.writeHead(200, {
    'Content-Type': 'text/html; charset=utf-8',
    Link: [
      '</styles.css>; rel=preload; as=style',
      '</font.woff2>; rel=preload; as=font; crossorigin',
    ],
  });
  res.end(html);
});

server.listen(3000);
```

- `import http from 'node:http';`: Node.js 내장 HTTP 모듈을 불러온다 [12].
- `async function renderPage(url)`: 300ms의 `server think-time`을 재현해 HTML 문자열을 반환한다.
- `res.writeEarlyHints({ Link: [...] })`: 최종 응답 전에 `103 Early Hints` 프레임으로 핵심 CSS · 폰트 `preload`와 외부 CDN `preconnect` 힌트를 전송한다 [1][12].
- `const html = await renderPage(req.url);`: 클라이언트가 `103` 자원을 받는 동안 서버는 렌더링을 진행한다 [1][4].
- `res.writeHead(200, { ... })`: Safari 같은 `rel=preload` 미지원 브라우저를 위한 최종 `200 OK` `Link` 헤더 폴백을 함께 내려준다 [7][13].
- `res.end(html);`: 완성된 HTML 본문을 전송하고 응답을 마친다.

클라이언트에서는 Resource Timing API로 `103` 수신 여부와 실제 백엔드 TTFB를 분리해 수집한다 [5][6][8].

```js
const [nav] = performance.getEntriesByType('navigation');
const interim = nav.firstInterimResponseStart;
const finalHdr = nav.finalResponseHeadersStart;
const rawTtfb = nav.responseStart - nav.requestStart;
const backendTtfb = finalHdr > 0 ? finalHdr - nav.requestStart : rawTtfb;

const hinted = performance
  .getEntriesByType('resource')
  .filter((entry) => entry.initiatorType === 'early-hints')
  .map((entry) => entry.name);

console.log({ interim, finalHdr, rawTtfb, backendTtfb, hinted });
```

- `performance.getEntriesByType('navigation')`: 현재 문서 내비게이션의 타이밍 엔트리를 가져온다 [5][6].
- `nav.firstInterimResponseStart`: 첫 `1xx` 응답 바이트 수신 시각을 읽으며 미수신 또는 교차 출처 제한 시 `0`이다 [5][6].
- `nav.finalResponseHeadersStart`: `1xx` 임시 응답을 제외한 최종 응답 헤더 도착 시각을 읽는다 [5][6].
- `rawTtfb`: 기존 `responseStart` 기반 TTFB로 `103`이 있을 때 실제보다 작게 측정된다 [6][8].
- `backendTtfb`: `finalResponseHeadersStart`를 사용해 실제 백엔드 지연 시간을 복원한다 [6][8].
- `entry.initiatorType === 'early-hints'`: `103` 힌트로 시작된 리소스 요청만 골라낸다 [4].

## 5. 실무 예시

### 사례 1: Shopify + Cloudflare (Black Friday / Cyber Monday 실증)

- 상황: 동적 커머스 페이지는 오리진 서버 렌더링 시간이 길어 HTML 도착 전 브라우저 유휴 구간이 발생했다 [9].
- 코드: CDN 엣지가 이전 응답의 `Link` 프리로드 헤더를 캐싱해 `server think-time` 동안 `103`으로 선전송하는 구조다 [9]. 아래는 애플리케이션이 보내는 헤더 구성 예시다 [1][4].

```js
const edgeLinkHeaders = [
  '</assets/app.css>; rel=preload; as=style; fetchpriority=high',
  '<https://cdn.shopify.com>; rel=preconnect',
];
```

- 결과: 지원 브라우저 기준 LCP p50이 500ms 이상 단축되었으며, Cloudflare 10만 개 이상 고객 기준 데스크톱 LCP가 p50에서 약 6%, p75에서 약 16% 개선되었다 [9][11].
- 주의점: CDN 계층 밖 개별 오리진 도입률은 여전히 낮아 HTTP Archive Web Almanac(2024 · 2025) 기준 상위 사이트 중 약 5%만 사용한다 [11].

### 사례 2: Shopify 자동 스캔 전환 (수동 테마 힌트 → 생성 HTML 자동 분석)

- 상황: 개발자가 페이지마다 `Link` 힌트를 수동 관리하기 어려워 테마별 누락과 불필요한 선로드가 발생했다 [8][11].
- 코드: 생성된 HTML에서 핵심 렌더 차단 리소스 1~3개만 추출해 `Link` 헤더 배열을 만드는 패턴이다 [8].

```js
function pickEarlyHintLinks(resources, limit = 3) {
  return resources
    .filter((item) => item.renderBlocking)
    .slice(0, limit)
    .map((item) => `<${item.href}>; rel=preload; as=${item.as}`);
}
```

- 결과: 수동 테마 힌트에서 생성 HTML 자동 분석으로 전환한 뒤 적격 페이지뷰 p75 기준 FCP가 약 76ms, LCP가 약 100ms 추가 개선되었다 [8].
- 주의점: 모바일에서 4개 이상 리소스를 과다 선로드하면 제한된 대역폭과 CPU 경합으로 오히려 LCP가 느려질 수 있어 1~3개로 제한하는 것이 권장된다 [8].

### 사례 3: Node.js 애플리케이션과 NGINX 1.29.0+ 프록시 연계

- 상황: 오리진 Node.js 서버가 직접 `103`을 생성해 앞단 리버스 프록시로 HTTP/2 · HTTP/3 클라이언트에 중계해야 하는 환경이다 [12].
- 코드: Node.js 서버에서 DB 조회 전에 `res.writeEarlyHints()`를 호출하고 [12], 앞단 NGINX 1.29.0+(1.30+ 안정판 포함) 설정에 `early_hints on;` 지시자를 추가해 업스트림 `103` 응답을 그대로 전달한다 [12].

```js
async function handleProduct(req, res, fetchProduct) {
  res.writeEarlyHints({
    Link: '</product.css>; rel=preload; as=style',
  });
  const product = await fetchProduct(req.url);
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(product));
}
```

- 결과: 업스트림 처리 지연 동안 `103`이 중간 버퍼링 없이 클라이언트에 도달할 수 있게 되었다 [12].
- 주의점: 압축 미들웨어나 구형 프록시 체인이 중간에 있으면 `103` 임시 헤더가 버퍼링되거나 드롭될 수 있어 종단 간 실제 헤더 통과 여부를 검증해야 한다 [12].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| `server think-time` 동안 CSS · 폰트 · 모듈 연결과 다운로드를 병렬화해 FCP · LCP를 수십~수백 ms 단축한다 [1][4][8][9] | Safari(WebKit)는 `rel=preload`를 무시하고 `rel=preconnect`만 지원해 최종 `200` 헤더나 HTML 폴백이 필요하다 [7][13] |
| HTTP/2 `Server Push`와 달리 브라우저가 캐시를 확인하고 요청 여부를 결정해 캐시 오염이 적다 [10] | HTTP/1.1에서는 대부분 무시되며 구형 프록시 · 로드밸런서가 임시 응답을 버퍼링하거나 최종 응답으로 오인할 위험이 있다 [1][2] |
| 교차 출처(CDN · 폰트 오리진) 리소스도 지원하며 HTTP/2와 HTTP/3 모두에서 동작한다 [4][10] | `103` 첫 바이트가 `responseStart`로 기록되어 기존 TTFB 지표가 인위적으로 낮아지므로 지표 분리가 필요하다 [5][6][8] |
| H2/H3 경유 기준 미지원 브라우저가 무시하므로 점진적 향상으로 도입하기 쉽고 CDN 자동 캐싱 시 앱 코드 변경이 적다 [1][4][8][9] | 페이지별 힌트 수동 관리가 어렵고 대부분 CMS가 자동화를 기본 제공하지 않아 개별 오리진 도입률이 낮다 [11] |

## 7. 한계와 함정

```diagram
@align center
[응답 수신]
[H2/H3 여부] 조건
  HTTP/2 또는 HTTP/3 연결인가
[최상위 문서] 조건
  최상위 프레임 내비게이션인가
[첫 103 여부] 조건
  첫 103 응답이며 교차 출처 리다이렉트 전인가
[지원 지시자] 조건
  브라우저가 지원하는 rel 값인가
[힌트 적용]
  preload 또는 preconnect 실행
[힌트 무시]
  103 무시 후 최종 200 OK 대기
응답 수신 -> H2/H3 여부 : 103 도착
H2/H3 여부 -> 최상위 문서 : 예
H2/H3 여부 -> 힌트 무시 : HTTP/1.1 이하
최상위 문서 -> 첫 103 여부 : 예
최상위 문서 -> 힌트 무시 : iframe 또는 서브 리소스
첫 103 여부 -> 지원 지시자 : 예
첫 103 여부 -> 힌트 무시 : 후속 103 또는 리다이렉트
지원 지시자 -> 힌트 적용 : 예
지원 지시자 -> 힌트 무시 : Safari preload 또는 prefetch
```

- 경계 사례(이중 요청): `103` `Link: rel=preload`의 `crossorigin` 같은 속성이 실제 `<link>` 또는 `@font-face` 요청의 캐시 키나 fetch 모드와 어긋나면 같은 자원을 두 번 내려받는 이중 요청이 발생한다 [1][4].
- 성능 함정(모바일 경합): Shopify RUM 분석에 따르면 모바일에서 4개 이상의 리소스를 `103`으로 선로드하면 대역폭과 CPU가 포화되어 오히려 LCP가 느려질 수 있으므로 렌더 차단 CSS · 폰트 등 핵심 1~3개로 제한해야 한다 [8].
- 접근성: `103 Early Hints`는 HTTP 응답 단계의 리소스 선로드 메커니즘으로 DOM 구조나 시맨틱 · 포커스 순서를 변경하지 않으며, 이번 조사 범위에서도 별도의 접근성 이슈는 보고되지 않았다.
- 보안 · 개인정보: RFC 8297 Section 4는 HTTP/1.1 클라이언트나 프록시가 `1xx` 응답을 최종 응답으로 오인하면 동일 영속 연결의 후속 응답 프레이밍이 어긋나 보안 문제가 생길 수 있다고 경고한다 [2]. 또한 최종 인증 · 라우팅 · CSP 결정 전에 헤더가 먼저 전송되므로 사용자 식별자나 민감한 동적 쿼리 파라미터를 `103` `Link` URL에 넣지 말아야 하며, 중간 프록시가 `Content-Security-Policy` 헤더만 제거하고 `Link`는 통과시키는 위험도 점검해야 한다 [1][2].
- 관측 · 인프라 함정: 교차 출처 리소스는 `Timing-Allow-Origin` 헤더가 없으면 `firstInterimResponseStart`가 `0`으로 마스킹되고, DevTools에서 `Disable cache`가 켜져 있으면 Early Hints 디스크 캐시 적중을 확인할 수 없다 [4][5]. Caddy 같은 리버스 프록시 체인의 압축 미들웨어나 구형 프록시가 `103`을 버퍼링하거나 드롭할 수 있어 종단 간 검증이 필요하다 [12].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| HTML `<link rel="preload">` / `<link rel="preconnect">` | 모든 브라우저(Safari 포함)에서 안정적 힌트가 필요할 때 | HTML 마크업 수정으로 낮음 | `server think-time`이 끝나고 HTML 바이트가 도착 · 파싱된 뒤에야 요청 시작 [1][4][13] |
| 최종 `200 OK` 응답의 `Link` 헤더 | HTML 파싱 전에 힌트를 주고 싶지만 `103` 인프라가 없을 때 | 응답 헤더 추가만으로 낮음 | 최종 응답 완성까지의 대기 시간을 전혀 활용하지 못함 [1][4] |
| HTTP/2 `Server Push` | 현재 신규 도입하지 않음 | 대역폭 낭비 · 캐시 오염 비용 큼 | 브라우저 캐시 무시 · 동일 출처 제약, Chrome 106 제거 및 HTTP/3 제외 [10] |
| Speculation Rules API (`prefetch` / `prerender`) | 다음 페이지로 이동하기 *전*에 문서 자체를 미리 준비할 때 | 추가 문서 요청 · 메모리 비용 | 현재 내비게이션의 캐시 미스 기반 `server think-time`은 줄이지 못함(상호 보완) [14] |
| Out-of-Order HTML Streaming | HTML 응답이 시작된 *뒤* 느린 구간을 플레이스홀더로 채울 때 | 서버 · 클라이언트 조립 구조 변경 | HTML 도착 *전* 대기 시간은 줄이지 못함(역할 시점 상이) [14] |

`103 Early Hints`를 고르지 않는 경우는 다음과 같다. 정적 HTML이나 CDN 캐시 적중으로 `server think-time`이 거의 없는 페이지에서는 대기 시간 단축 여지가 작다 [1][4]. HTTP/1.1만 사용하거나 구형 프록시를 통제할 수 없으면 무시되거나 연결 상태 불일치 위험이 있다 [1][2]. Safari 비율이 절대다수인 서비스에서는 `rel=preload` 효과를 기대할 수 없으므로 `rel=preconnect` 외에 HTML이나 최종 `200` 헤더 최적화를 우선한다 [7][13].

## 9. 대비와 새로운 시도

표준화 측면에서는 RFC 8297을 Experimental에서 Proposed Standard로 승격하는 절차(`status-change-early-hints-to-proposed-standard`)가 IESG에서 진행 중이다 [2][3]. 관측 측면에서는 W3C Resource Timing API의 `firstInterimResponseStart`와 `finalResponseHeadersStart`가 도입되며 `103`으로 인한 TTFB 왜곡 문제가 정리되고 있다 [5][6].

서버 · 프록시 생태계도 확대되고 있다. NGINX 1.29.0+(1.30+ 포함)이 네이티브 `early_hints` 지시자로 업스트림 `103` 중계를 지원하기 시작했고 [12], Shopify처럼 개발자가 `Link` 헤더를 수동 관리하는 대신 서버나 엣지가 생성된 HTML의 렌더 차단 자원을 자동 스캔해 `103`을 생성하는 자동화 패턴이 확산되고 있다 [8]. 남은 과제는 Safari(WebKit)의 `103` `rel=preload` 지원 여부와 캐시 오류 처리에 대한 브라우저 간 일관성 정비다 [7][13].

## 10. 다른 사람에게 설명하기

HTTP `103 Early Hints`는 서버가 DB 조회나 SSR로 최종 HTML을 만드는 `server think-time` 동안 `Link` 헤더를 `1xx` 임시 응답으로 먼저 보내, 브라우저가 핵심 CSS · 폰트의 다운로드와 외부 오리진 연결을 병렬로 시작하게 하는 표준이다. HTTP/2 `Server Push`와 달리 브라우저가 캐시 여부를 확인해 요청하므로 낭비가 적고 HTTP/2 · HTTP/3 및 교차 출처를 지원하지만, Safari는 `rel=preload`를 지원하지 않고 모바일에서 4개 이상 과다 선로드 시 오히려 느려질 수 있다. 도입 시에는 `responseStart` 기반 TTFB 왜곡을 피하기 위해 `firstInterimResponseStart`와 `finalResponseHeadersStart`를 분리해 측정하고, HTTP/1.1 프록시 호환성과 CSP · 민감 URL 노출 여부를 함께 점검해야 한다.

스스로 확인할 질문:
1. `103 Early Hints`를 도입했을 때 기존 `responseStart - requestStart` 기반 TTFB 수치가 낮아지는 이유와 이를 보정할 두 API 속성은 무엇인가?
2. `103 Early Hints`가 HTTP/2 `Server Push`와 비교해 캐시 오염과 교차 출처 제약 측면에서 어떤 차이를 갖는가?
3. 모바일 환경에서 `103`으로 선로드하는 리소스 개수를 1~3개로 제한해야 하는 이유와, `crossorigin` 속성 불일치 시 발생하는 문제는 무엇인가?

## 핵심 낱말

- `server think-time` — 서버가 DB 조회 · 템플릿 렌더링 등으로 최종 HTML을 만들기까지 걸리는 대기 시간
- `Link header` — 최종 응답 전에 `rel=preload` · `rel=preconnect` 힌트를 실어 보내는 HTTP 헤더
- `firstInterimResponseStart` — Resource Timing API에서 `103` 같은 첫 `1xx` 임시 응답의 첫 바이트 수신 시각
- `finalResponseHeadersStart` — `1xx` 임시 응답을 제외하고 `200 OK` 같은 최종 응답 헤더가 도착한 실제 시각
- `initiatorType` — 리소스 요청을 시작한 주체(`103`으로 선로드되면 `'early-hints'`)
- `modulepreload` — ES 모듈을 미리 내려받아 파싱 · 컴파일까지 당겨 놓는 `Link` 지시자
- `fetchpriority` — `103` `Link` 헤더에도 실어 리소스 내려받기 우선순위를 지정하는 속성
- `Server Push` — 캐시 상태를 모른 채 밀어 넣다 HTTP/3에서 제외되고 Chrome 106에서 제거된 HTTP/2 기능

## 참고 자료

1. [103 Early Hints - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103)
2. [RFC 8297: An HTTP Status Code for Indicating Hints | RFC Editor](https://www.rfc-editor.org/info/rfc8297)
3. [status-change-early-hints-to-proposed-standard | IETF Datatracker](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFyB3ZULs58TP4rH5PK5Y1tJg_aF3xyfisPz8r1kk-Wz6s777IErzvqjtq8ADYfsQXrn6tCcqrcLxJVBi4oW9dAjutFijehFO0Qd62LNc0swewRTgbSbVFmvSKBrv8zIn9mNZ2vLVs72D_QweY4-gTpiergBIznUMC0S0O3ztIupUU2cs_byg==)
4. [Faster page loads using server think-time with Early Hints | Chrome for Developers](https://developer.chrome.com/docs/web-platform/early-hints)
5. [PerformanceResourceTiming: firstInterimResponseStart property | MDN](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHpzBNjRbcZ_aELS2NgT2yJG_7sub8PEcu-HpNL6P9qU_XoqrwBl36tu-TJG7xEz4w9MpMu9v3ea9iwdpf5RVFUpmLL7bzuGbzlXAdjBovj66VuLbuhwFD1tIv-pzamSjpDYzaeAUsZmE8LBDxgIyyAGue479ydmFdK3G7zMUvoWNJf-KoZGekSeGbEKTSEw07_US5FdORBgH68)
6. [responseStart / finalResponseHeadersStart / firstInterimResponseStart | Chrome Platform Status](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFzxqItGTD_XqIfq9Co4FkbvZK83Zmc4MYAmVF_5PQtm_MjIFgcntSvyXhNA2lZsM6QBxpmqKBjbr4Mhr2IpbiWc8EInxTp_KdastvRxx6UuFTKlPPei8Y8EfCwqM8nLU3CFn-wvyrX)
7. [Bug 1407355 - [meta] 103 Early Hints | Mozilla Bugzilla](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFgZucWLSNsi-DmttC6uI9Gjbk7-R6uF6-65QQH9Zh8JC5TYEkjD7aujMZz5cO_mVzw2W9dBK4ifX9hE-v3o6aI8uTnmAbW9f7tyynF4dDMn-_z1a_JPVq9wIiXkZtF_qHv70RInecPyGbc)
8. [Performance @ Shopify — Automatic Early Hints & Early Hints Benchmarks](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGSsQa7IZVx1xYA8PfEaK7TgO_CSCH4k52QdJFo1FK6CjWGZ52HiWy6h6rPGB9bEZuJ00BlzBDwOkPLjhgB3wEyfzMGQ7JsxLEc6gJbsApaC8SMFyAbHEcT7UfH1iioohljKs-0XCAiAX4wpu0eotwHIJrByb3YLLOwPcxiF9R4qGdW6bpWy3EMG_W7kIEWuXU26fMknA==)
9. [Cloudflare Blog — Early Hints & Shopify BFCM Benchmark](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHRvl5NsPtTQG4SM-jc1Lx2GekkCNSFq5YzoL9VC1qZWVtynttQFNflVFDl8t5DWMBax-LjRRScqc-UGe3hSY0AAO-NF_0sMWH4k6trPcNiawiTBHpqCAaomfYWlnr5ctLuJ10knJw8w=)
10. [Removing HTTP/2 Server Push from Chrome (Chrome 106) | Chrome for Developers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFR6h1XSYsqQJiG2QbRZqjuYlws-sR1eo5niuzxdQiUOmqt1EDjomBlBpqV33PVW4kELQrZh-s4lc-FcC0pl_qyMF0zzQ1rf5xXEUKf5rmfG-R6Y2C8YHko-ASke7XXoEUUz43H-Q==)
11. [HTTP Archive Web Almanac (2024/2025) & CoreWebVitals.io — Early Hints Adoption](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFzUbABiz9_z6GyOXJGaVet59yqj5SgrEkD8UumutQB3whFa_mLMYM58y6V609AKaFUNEdIM4z0S42NY8AADsCOouQOf1n-PzmZpp7fhtLPFa0vnQCkyIX2baWZ2aux5xQ=)
12. [NGINX 1.29.0+ early_hints & Node.js response.writeEarlyHints() Docs](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEx4uVG-r43HwH9KsDioYY4XbfeRgjvYAJM1_JKIPC_Lxoczx4tJGpulxlqzbbW06Mgl3f9Aqep4Eoi5dj6H35PeuL72LAqBQXGW84CKfrAtL8=)
13. [HTTP status code: 103: rel=preload | Can I use](https://caniuse.com/?search=103)
14. [Out-of-Order HTML Streaming & Speculation Rules Comparison | Chrome for Developers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHl-92OVmY_b3gVoM8X9OCbITTue1hAGV0E3VbwBEWyoWZpJyHMouXlqTtgptWfphMPLafDSELFcNAwU3RXDzddzVgDStfgbBNP4Zi_Z7AAUpy5fAxl_ZKwtgZqd01aH5UUeXPvln1d_gGQHPRZPYY4jTgFyGUgEZ8R_1iAGokZGaFvqK2btbL8YxCw0Xcjnp2Qf7n9-UonQJAG)
조사: 2026-12-28

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
