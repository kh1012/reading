# 261222 HTTP/3와 QUIC

> UDP 기반 QUIC 전송 계층 위에서 TCP Head-of-Line blocking과 2-RTT 핸드셰이크 지연을 해소하는 차세대 HTTP 프로토콜 · 분야: 네트워크 · 전송 계층 · Baseline: Newly available · 읽는 시간 약 6분

## 1. 왜 쓰는가

Meta는 오픈소스 QUIC 구현체 `mvfst`로 전체 인터넷 트래픽의 75% 이상을 HTTP/3로 전환해 연결 수립 시간과 미디어 리버퍼링을 줄였고, Uber는 셀룰러 앱 트래픽의 테일 지연을 10~30% 단축했다 [13][14]. 현재 전체 웹사이트의 약 41~42%(상위 사이트 약 46%)가 HTTP/3를 지원하며, Cloudflare 모바일 HTML 요청의 약 49.9%가 HTTP/3로 전송된다 [15][16].

HTTP/2가 도입된 뒤에도 전송 계층인 TCP에는 세 가지 구조적 병목이 남았다. 첫째, HTTP/2는 단일 TCP 연결 위에서 여러 요청을 다중화하지만 TCP가 전역 바이트 순서를 강제하므로 패킷 하나가 손실되면 무관한 다른 스트림까지 모두 멈추는 TCP Head-of-Line(HoL) blocking이 발생한다 [1][8]. 둘째, TCP 3-way 핸드셰이크와 TLS 1.3 핸드셰이크가 순차 분리되어 초기 연결에 최소 2-RTT가 든다 [1][11]. 셋째, 연결이 IP·포트 4-tuple에 묶여 Wi-Fi에서 셀룰러로 전환하면 세션이 끊긴다 [1][11]. HTTP/3와 QUIC은 전송 계층을 UDP 위로 옮겨 이 세 병목을 동시에 제거하려고 표준화됐다 [1][2].

## 2. 핵심 개념

QUIC(RFC 9000, 2021년 5월)은 UDP 위에서 동작하는 멀티플렉싱·보안 전송 프로토콜이고, HTTP/3(RFC 9114, 2022년 6월)은 기존 HTTP 메서드·상태 코드·헤더·캐싱 의미론을 유지한 채 프레이밍과 스트림 제어를 QUIC 스트림에 매핑한 애플리케이션 프로토콜이다 [1][2][8].

![HTTP/2 TCP 단일 스트림과 HTTP/3 QUIC 독립 스트림의 패킷 손실 영향 비교](assets/261222-http2-vs-http3-stack.svg)

- **독립 스트림과 HoL blocking 해소**: QUIC은 전송 계층에서 스트림별로 흐름 제어와 손실 복구를 독립 수행하므로 한 스트림의 패킷이 유실돼도 다른 스트림은 지연 없이 전달된다 [1][2].
- **통합 핸드셰이크(1-RTT / 0-RTT)**: TLS 1.3을 전송 계층에 통합해 초기 연결을 1-RTT로 줄이며, 재방문 시 이전 세션의 PSK로 첫 패킷부터 요청을 싣는 0-RTT를 지원한다 [1][12].
- **QPACK(RFC 9204)**: HTTP/2의 HPACK은 TCP 전역 순서에 의존해 QUIC에서 헤더 디코딩 차단을 유발한다. QPACK은 전용 단방향 Encoder/Decoder 스트림으로 동적 테이블을 동기화하고 `SETTINGS_QPACK_BLOCKED_STREAMS`로 차단 스트림 수를 제한한다 [3].
- **확장 우선순위(RFC 9218)**: HTTP/2의 의존성 트리 대신 `Priority` 헤더와 `PRIORITY_UPDATE` 프레임으로 리소스 긴급도와 점진적 처리 여부를 전달한다 [4][12].
- **Connection Migration**: 4-tuple 대신 고유 Connection ID로 세션을 식별해 클라이언트 IP나 포트가 바뀌어도 연결을 유지한다 [1].

![TCP 4-tuple 단절과 QUIC Connection ID 기반 Connection Migration 비교](assets/261222-quic-connection-migration.svg)

## 3. 동작 원리

브라우저가 HTTP/3를 발견하는 경로는 두 가지다. 기존 `Alt-Svc` 응답 헤더 방식은 첫 요청을 TCP/TLS로 보낸 뒤에야 HTTP/3 지원 여부를 알게 되므로 두 번째 연결부터 HTTP/3가 쓰인다 [5][8]. 반면 DNS HTTPS/SVCB 레코드(RFC 9460)에 `alpn="h3,h2"`와 IP 힌트·ECH 정보를 게시하면 브라우저는 DNS 조회 시점에 첫 연결부터 1-RTT QUIC 핸드셰이크를 시작한다 [5][8].

```diagram
종류: 시퀀스
[브라우저]
[DNS]
[엣지 서버]
[오리진 서버]
== 첫 방문 - HTTPS DNS 레코드 기반 1-RTT ==
브라우저 -> DNS : HTTPS 레코드 조회
DNS --> 브라우저 : alpn h3 및 IP 힌트 반환
브라우저 -> 엣지 서버 : QUIC Initial 및 TLS 1.3 ClientHello
엣지 서버 --> 브라우저 : ServerHello 및 암호화 파라미터 응답
브라우저 -> 엣지 서버 : HTTP/3 요청 스트림 전송
== 재방문 - PSK 기반 0-RTT Early Data ==
브라우저 -> 엣지 서버 : 0-RTT Initial 패킷에 GET 요청 동봉
엣지 서버 -> 오리진 서버 : Early-Data 1 헤더 추가 전달
오리진 서버 --> 엣지 서버 : 비멱등 요청 시 425 Too Early 반환
엣지 서버 --> 브라우저 : 425 응답으로 1-RTT 재시도 유도
```

초기 패킷 수신 시 RFC 9000은 IP 스푸핑 증폭 공격을 막기 위해 클라이언트 주소 검증 전까지 서버 응답을 수신 바이트의 3배로 제한하는 3× anti-amplification 규칙을 강제한다 [1]. 네트워크 전환으로 Connection Migration이 일어나면 새 경로로 트래픽을 옮기기 전 `PATH_CHALLENGE`와 `PATH_RESPONSE` 프레임으로 경로 소유권을 검증한다 [1]. UDP 443이 차단된 망에서는 TCP 기반 HTTP/2로 자동 폴백한다 [10].

## 4. 기본 사용법

HTTP/3는 HTTP 의미론이 동일해 프론트엔드 `fetch` 코드를 바꿀 필요가 없다 [2][8]. 실무에서는 W3C Resource Timing API의 `PerformanceObserver`와 `PerformanceObserverEntryList`로 `nextHopProtocol`과 `DOMHighResTimeStamp` 값을 수집해 실제 HTTP/3 적용률과 TTFB를 검증한다 [9].

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    const protocol = entry.nextHopProtocol || 'masked';
    const ttfb = entry.responseStart - entry.requestStart;
    console.log({
      name: entry.name,
      protocol,
      isH3: protocol === 'h3',
      ttfbMs: Number(ttfb.toFixed(1)),
      durationMs: Number(entry.duration.toFixed(1)),
    });
  }
});

observer.observe({ type: 'resource', buffered: true });
```

- 1행: `PerformanceObserver`를 생성해 리소스 타이밍 콜백에 `PerformanceObserverEntryList`(`list`)를 받는다 [9].
- 2~3행: `list.getEntries()`로 `PerformanceResourceTiming` 항목을 순회하고 `nextHopProtocol`을 읽는다. HTTP/3는 `'h3'`, 교차 출처에서 `Timing-Allow-Origin` 헤더가 없으면 빈 문자열(`''`)이 반환되므로 `'masked'`로 구분한다 [9].
- 4행: `DOMHighResTimeStamp` 값인 `responseStart`에서 `requestStart`를 빼 리소스 TTFB를 계산한다 [9].
- 5~11행: 리소스 URL, 실제 전송 프로토콜, `h3` 여부, TTFB, 전체 완료 시간(`duration`)을 집계한다 [9].
- 15행: `buffered: true`로 옵저버 등록 이전에 완료된 리소스까지 누락 없이 수집한다.

## 5. 실무 예시

### 사례 1: Meta(`mvfst`)와 Uber의 모바일 QUIC 전환과 테일 지연 측정

- **상황**: 변동성이 큰 셀룰러 환경에서 패킷 손실과 IP 전환으로 연결 오류와 테일 지연이 증가했다. Meta는 오픈소스 구현체 `mvfst`를 전사 엣지와 모바일 앱(Facebook, Instagram, WhatsApp)에 배포했고, Uber는 라이더·드라이버 앱 HTTPS 트래픽에 QUIC을 적용했다 [13][14].
- **코드**: 프론트엔드 RUM에서 `h3`와 `h2` 리소스의 `duration`을 분리해 p95 테일 지연을 비교한다.

```js
const buckets = { h3: [], h2: [] };
const p95 = (arr) => arr.sort((a, b) => a - b)[Math.floor(arr.length * 0.95)] ?? 0;

new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (e.nextHopProtocol in buckets) buckets[e.nextHopProtocol].push(e.duration);
  }
}).observe({ type: 'resource', buffered: true });

window.addEventListener('pagehide', () => {
  const payload = JSON.stringify({ h3P95: p95(buckets.h3), h2P95: p95(buckets.h2) });
  navigator.sendBeacon('/rum/protocol-latency', payload);
});
```

- **결과**: Meta는 전체 인터넷 트래픽의 75% 이상을 QUIC/HTTP/3로 전환해 요청 오류·연결 수립 시간·테일 지연·미디어 리버퍼링을 크게 줄였고, Uber는 프로덕션 테일 지연을 10~30% 단축했다 [13][14].
- **주의점**: 교차 출처 CDN·API 응답에 `Timing-Allow-Origin` 헤더가 빠지면 `nextHopProtocol`이 빈 문자열로 마스킹되어 `h3` 표본이 누락된다 [9].

### 사례 2: Cloudflare의 RFC 9218 우선순위 스케줄링과 LCP 개선

- **상황**: 제한된 QUIC 대역폭에서 여러 리소스가 동시에 전송될 때 CSS·히어로 이미지 같은 핵심 렌더링 자산이 밀려 LCP가 느려졌다 [4][12].
- **코드**: 스타일시트와 이미지 리소스의 `nextHopProtocol`과 `responseStart`를 분리 계측해 `h3` 적용 시 핵심 자산 응답 시점을 확인한다.

```js
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (e.initiatorType === 'img' || e.initiatorType === 'link') {
      console.log(e.initiatorType, e.nextHopProtocol || 'masked', e.responseStart);
    }
  }
}).observe({ type: 'resource', buffered: true });
```

- **결과**: Cloudflare는 HTTP/3 연결에 RFC 9218 기반 우선순위 스케줄링을 도입해 내부 벤치마크에서 LCP를 최대 37% 단축했다 [12].
- **주의점**: `Alt-Svc` 헤더만 쓰면 첫 방문은 HTTP/2로 열리므로 첫 방문 LCP 개선까지 노린다면 DNS HTTPS 레코드(RFC 9460)를 함께 배포해야 한다 [5][8].

### 사례 3: Chromium 연결 재사용 최적화와 0-RTT 비멱등 요청 방어

- **상황**: Chrome은 HTTP/3 기본 활성화 후 DNS·IP 불일치로 불필요한 HTTP/3 연결이 약 20% 생성되는 문제와 재방문 0-RTT Early Data의 재전송 공격 위험에 대응해야 했다 [6][11].
- **코드**: 비멱등 `POST` 요청에 멱등키를 넣고, 서버가 RFC 8470 `Early-Data: 1` 검사 후 `425 Too Early`를 반환하면 1-RTT로 1회 안전 재시도한다.

```js
async function postWithEarlyDataRetry(url, body, idempotencyKey) {
  const init = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Idempotency-Key': idempotencyKey },
    body: JSON.stringify(body),
  };
  const res = await fetch(url, init);
  if (res.status === 425) return fetch(url, init);
  return res;
}
```

- **결과**: Chrome(2024년 12월)은 HTTP/3 ORIGIN 프레임(RFC 9412)으로 불필요한 HTTP/3 연결 약 20%를 줄였고, Server's Preferred Address 마이그레이션에서 99% 이상 성공률과 평균 RTT 40~80% 단축, Google Search 지연 감소 및 YouTube 리버퍼링 감소를 확인했다 [11].
- **주의점**: 0-RTT는 기본 `GET`/`HEAD`로 제한하고, 상태 변경 요청에는 서버의 `Early-Data: 1` 검사와 `425 Too Early` 거부 또는 멱등키 강제를 병행해야 한다 [6].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| 스트림별 독립 손실 복구로 TCP HoL blocking을 해소해 모바일·고손실 망에서 TTFB·LCP를 단축한다 [1][2] | 사용자 공간 암호화·패킷 처리로 오리진 CPU 사용량이 TCP 대비 약 10~20% 증가해 UDP GSO/GRO나 CDN 엣지 종단이 필요하다 |
| TLS 1.3 통합으로 1-RTT/0-RTT 연결과 Connection ID 기반 네트워크 전환 유지를 지원한다 [1][12] | 기업 방화벽·구형 프록시·공용 Wi-Fi가 UDP 443을 차단할 수 있어 HTTP/2(TCP) 폴백을 상시 유지해야 한다 |
| HTTP 의미론이 동일해 프론트엔드 요청 코드 수정 없이 CDN·DNS 설정으로 점진 도입할 수 있다 [2][8] | 기존 TCP 중심 APM·관측 도구만으로는 QUIC 핸드셰이크 실패율·stateless reset·PMTUD를 파악하기 어렵다 |
| RFC 9218 우선순위와 암호화된 전송 헤더로 핵심 자산 전달을 높이고 중간 장비의 프로토콜 고착화를 막는다 [1][4] | RTT 5ms 미만의 무손실 유선·내부망에서는 HTTP/2 대비 체감 성능 차이가 작다 |

## 7. 한계와 함정

- **보안(0-RTT Replay Attack)**: 0-RTT 초기 데이터는 암호화돼도 중간자가 패킷을 복제·재전송할 수 있다. 결제나 상태 변경 같은 비멱등 요청(`POST`/`PUT`/`DELETE`)에 허용하면 중복 실행이 발생하므로 `GET`/`HEAD`로 제한하고 RFC 8470의 `Early-Data: 1` 헤더 검사 및 `425 Too Early` 응답이나 멱등키를 적용해야 한다 [6].
- **보안과 성능(3× 증폭 방지 제한)**: 주소 검증 전 서버 응답이 수신 바이트의 3배로 제한되므로 대형 TLS 인증서 체인을 쓰면 첫 왕복에 인증서를 다 보내지 못해 핸드셰이크가 1-RTT 이상 늘어난다 [1].
- **경계 사례(첫 방문 발견과 UDP 차단)**: `Alt-Svc`만 설정하면 첫 방문은 반드시 TCP/HTTP/2로 연결된다 [5][8]. 또한 암호화된 QUIC 헤더를 검사하지 못하는 중개 장비가 UDP 443을 차단·스로틀링할 때 폴백 타임아웃이 길면 초기 페이지 진입과 보조기술 사용자의 로드 대기가 오히려 길어진다.
- **개인정보 보호와 관측 마스킹**: 교차 출처 리소스가 `Timing-Allow-Origin` 헤더를 내려주지 않으면 브라우저는 정보 노출을 막기 위해 `nextHopProtocol`을 빈 문자열로 마스킹한다 [9].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| HTTP/3 (QUIC) | 모바일·셀룰러 비중이 높은 일반 웹 문서·정적 자산·API | CDN·DNS HTTPS 레코드 설정, 서버 CPU 10~20% 증가 가능 | UDP 443 차단 환경에서 HTTP/2 폴백 필수 [10] |
| HTTP/2 (TCP + TLS 1.3) | UDP 차단 환경 폴백, 무손실·저지연 유선 및 내부망 | 커널 TCP 스택 활용으로 오리진 CPU 효율 높음 | TCP HoL blocking, 2-RTT 초기 연결, 4-tuple 세션 단절 [1][8][11] |
| HTTP/1.1 | 레거시 API·봇·구형 프록시 호환(전체 요청의 약 27%) | 구현 단순, 광범위한 하위 호환 | 도메인당 복수 TCP 연결과 헤더 오버헤드 큼 |
| WebTransport (over HTTP/3) | 게임·실시간 미디어·저지연 양방향 스트리밍 | JS API로 스트림·데이터그램 직접 제어·구현 필요 | 일반 문서·REST/GraphQL 요청에는 과도함 [7] |

RTT가 5ms 미만인 무손실 내부망이나 UDP 443이 일괄 차단된 폐쇄망, CDN 엣지 종단이나 UDP GSO/GRO 없이 CPU 여유가 부족한 오리진에서는 HTTP/2를 유지하는 편이 낫다. 반대로 브라우저 코드에서 비신뢰 데이터그램이나 독립 스트림을 직접 제어해야 한다면 HTTP/3 대신 WebTransport를 고른다 [7].

## 9. 대비와 새로운 시도

- **Multipath QUIC(`draft-ietf-quic-multipath`)**: 단일 경로 전환에 그치던 Connection Migration을 확장해 Wi-Fi와 5G 등 복수 경로를 동시에 묶어 쓰도록 경로별 패킷 번호·독립 혼잡 제어·`PATH_AVAILABLE`/`PATH_ABANDON` 프레임을 표준화 중이다 [17].
- **MASQUE**: HTTP/3와 RFC 9297 HTTP Datagrams 위에서 UDP·IP 터널링과 프록싱을 표준화하는 IETF 프레임워크로, Apple Private Relay 같은 차세대 프록시 아키텍처의 기반이 됐다 [7].
- **Happy Eyeballs v3와 프로토콜 레이싱**: DNS HTTPS/SVCB 레코드(RFC 9460) 정보를 바탕으로 QUIC(HTTP/3)과 TCP(HTTP/2) 연결을 병렬 조율해 UDP 차단 환경의 폴백 지연을 줄인다 [5].
- **HTTP/3 ORIGIN 프레임(RFC 9412)과 Server's Preferred Address**: 기존 QUIC 연결의 재사용 범위를 넓혀 신규 연결을 약 20% 줄이고, 애니캐스트에서 최적 서버로 세션을 이동해 RTT를 40~80% 낮추는 최적화가 확산 중이다 [11].
- **WebTransport over HTTP/3와 HTTP/2 폴백**: RFC 9297 기반 신뢰 스트림과 비신뢰 데이터그램을 브라우저 API로 노출하고 UDP 차단 시 HTTP/2로 폴백하는 스택이 주요 브라우저 전반으로 자리 잡았다 [7].

## 10. 다른 사람에게 설명하기

HTTP/3는 기존 HTTP 의미론을 유지한 채 전송 계층을 TCP에서 UDP 기반 QUIC으로 교체해 단일 패킷 손실로 전체 요청이 멈추는 TCP Head-of-Line blocking을 없앤 프로토콜이다. TLS 1.3을 전송 계층에 통합해 초기 연결을 1-RTT(재방문 0-RTT)로 줄이고 Connection ID로 Wi-Fi와 셀룰러 전환 시에도 세션을 유지한다. 프론트엔드 코드는 그대로 두고 CDN과 DNS HTTPS 레코드로 도입할 수 있으며, `PerformanceObserver`의 `nextHopProtocol`과 `DOMHighResTimeStamp`로 실제 적용률과 지연 개선을 검증한다.

- `Alt-Svc` 헤더만 설정했을 때와 DNS HTTPS 레코드(RFC 9460)를 함께 설정했을 때 첫 방문 연결 흐름은 어떻게 다른가?
- 0-RTT Early Data가 활성화된 환경에서 결제 `POST` 요청이 안전하지 않은 이유와 서버·클라이언트 방어 수단은 무엇인가?
- RUM 수집 코드에서 교차 출처 CDN 리소스의 `nextHopProtocol`이 빈 문자열로 나올 때 확인해야 할 응답 헤더는 무엇인가?

## 핵심 낱말

- `Head-of-Line blocking` — 앞선 패킷 하나의 손실로 뒤따르는 독립 스트림 데이터까지 모두 대기하게 되는 전송 병목 현상
- `0-RTT / 1-RTT` — 연결·암호화 협상에 드는 왕복 횟수로, 재방문 시 PSK로 첫 패킷부터 요청을 싣는 단축 전송 기법
- `Connection Migration` — IP·포트 4-tuple 대신 Connection ID로 세션을 식별해 Wi-Fi와 셀룰러 전환 시에도 연결을 유지하는 기능
- `QPACK` — 순서가 다른 스트림 도착을 허용하는 QUIC 환경에서 헤더 압축 단계의 차단을 막도록 설계된 HTTP/3 헤더 압축 규격
- `HTTPS DNS record` — DNS 조회 단계에서 ALPN(h3)·IP 힌트·ECH 정보를 함께 내려 첫 방문부터 HTTP/3 연결을 여는 DNS 레코드(RFC 9460)
- `nextHopProtocol` — Resource Timing API에서 리소스를 실제 전송한 ALPN 프로토콜(`"h3"`, `"h2"` 등)을 노출하는 읽기 전용 속성
- `PerformanceObserverEntryList` — `PerformanceObserver` 콜백에 전달되어 수집된 리소스 타이밍 항목을 조회하게 해 주는 엔트리 목록 객체 (다시)
- `DOMHighResTimeStamp` — `responseStart`와 `duration` 같은 브라우저 성능 타이밍을 밀리초 단위 고정밀 수치로 나타내는 시간 값 (다시)

## 참고 자료

1. [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport (IETF)](https://datatracker.ietf.org/doc/html/rfc9000)
2. [RFC 9114: HTTP/3 (IETF)](https://datatracker.ietf.org/doc/html/rfc9114)
3. [RFC 9204: QPACK: Field Compression for HTTP/3 (IETF)](https://datatracker.ietf.org/doc/html/rfc9204)
4. [RFC 9218: Extensible Prioritization Scheme for HTTP (IETF)](https://datatracker.ietf.org/doc/html/rfc9218)
5. [RFC 9460: Service Binding and Parameter Specification via the DNS (SVCB and HTTPS Resource Records) (IETF)](https://datatracker.ietf.org/doc/html/rfc9460)
6. [RFC 8470: Using Early Data in HTTP (IETF)](https://datatracker.ietf.org/doc/html/rfc8470)
7. [RFC 9297: HTTP Datagrams and the Capsule Protocol (IETF)](https://datatracker.ietf.org/doc/html/rfc9297)
8. [HTTP/3 - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/HTTP_3)
9. [PerformanceResourceTiming: nextHopProtocol property - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/nextHopProtocol)
10. [HTTP/3 Browser Support - Can I use](https://caniuse.com/http3)
11. [Making Chrome QUICer - Chromium Blog](https://blog.chromium.org/2024/12/making-chrome-quicer.html)
12. [Introducing HTTP/3 Prioritization - Cloudflare Blog](https://blog.cloudflare.com/introducing-http3-prioritization/)
13. [How Facebook is bringing QUIC to billions - Meta Engineering](https://engineering.fb.com/2020/10/21/networking-traffic/how-facebook-is-bringing-quic-to-billions/)
14. [Employing QUIC Protocol to Optimize Uber's App Performance - Uber Engineering](https://eng.uber.com/employing-quic-protocol/)
15. [Usage statistics of HTTP/3 for websites - W3Techs](https://w3techs.com/technologies/details/ce-http3)
16. [Web Almanac 2025: CDN Chapter - HTTP Archive](https://almanac.httparchive.org/en/2025/cdn)
17. [Multipath Extension for QUIC (draft-ietf-quic-multipath) - IETF](https://datatracker.ietf.org/doc/draft-ietf-quic-multipath/)

조사: 2026-12-22

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
