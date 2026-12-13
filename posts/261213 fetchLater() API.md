# 261213 fetchLater() API

> 페이지 이탈이나 bfcache 진입 시점까지 요청을 대기시켰다 브라우저가 대신 전송하는 지연 Fetch API · 분야: FE 엔지니어링(빌드 · 테스트 · 관측) · Baseline: Limited availability · 읽는 시간 약 8분

## 1. 왜 쓰는가

웹 애플리케이션에서 세션 종료 시점의 분석 지표나 성능 데이터를 수집할 때 기존 방식은 두 가지 구조적 결함을 안고 있었다. 첫째, `unload`나 `beforeunload` 이벤트 리스너를 등록하면 브라우저의 `bfcache`(Back/Forward Cache) 적중이 차단되고, 모바일 환경에서 탭을 강제 종료하거나 다른 앱으로 전환할 때 이벤트 자체가 실행되지 않아 데이터 유실이 잦았다 [5][7].

둘째, `pagehide`나 `visibilitychange` 이벤트 시점에 `navigator.sendBeacon()`이나 `fetch(..., { keepalive: true })`를 호출하는 대안도 종료 직전의 타이밍 경쟁과 브라우저별 구현 차이로 인해 완전한 전송 보장이 어려웠다 [5][7][8]. 게다가 Core Web Vitals의 INP나 CLS처럼 사용자가 페이지를 떠나기 직전까지 값이 계속 갱신되는 지표는 기존 API에 요청을 지연하거나 취소하고 교체하는 기능이 없어 매 갱신마다 중복 요청을 보내야 했다 [7][8].

`fetchLater()`는 전송 시점 제어와 생명주기 관리를 페이지 스크립트에서 브라우저로 옮겨 이 문제를 해결한다 [4][5]. 개발자가 이탈 이벤트를 직접 감시하지 않아도 브라우저가 안전한 시점에 대기 중인 요청을 발송하므로 모바일 유실률을 낮추고 `bfcache` 호환성을 유지할 수 있다 [2][5][7].

## 2. 핵심 개념

`fetchLater()`는 WHATWG Fetch Standard의 Section 4.12(Deferred fetching)에 `Window.fetchLater()`로 정의된 지연 전송 API다 [4]. 호출 즉시 네트워크 요청을 발생시키지 않고 브라우저 내부 대기열에 `PENDING` 상태의 deferred fetch record로 보관한 뒤, 정해진 발송 조건 중 하나가 충족될 때 전송한다 [1][4][5].

![fetchLater() 지연 요청 라이프사이클과 발송 조건](assets/261213-deferred-fetch-lifecycle.svg)

핵심 구성 요소는 다음 네 가지로 나뉜다.

- **`FetchLaterResult.activated`**: `fetchLater()` 호출 시 동기적으로 반환되는 `FetchLaterResult` 객체의 읽기 전용 불리언 속성이다 [3][5]. 아직 대기 중이면 `false`, 브라우저가 이미 전송을 시작했으면 `true`를 반환한다 [3][5].
- **`activateAfter`**: 페이지가 닫히지 않고 오래 열려 있을 때 지정한 밀리초(ms)가 지나면 대기 중인 요청을 강제로 발송하게 하는 타임아웃 옵션이다 [1][2][5].
- **`AbortController`**: `signal` 옵션을 통해 대기 중인(`activated === false`) 요청을 `controller.abort()`로 취소하고, 최신 페이로드를 담은 새 `fetchLater()` 요청으로 교체할 때 사용한다 [5][8].
- **문서 할당량과 `Permissions-Policy`**: 지연 요청이 브라우저 메모리와 대역폭을 과도하게 점유하지 않도록 최상위 문서 전체 총량은 `640 KiB`로 제한된다 [2][4]. 기본 배분은 최상위 출처 풀 `512 KiB`(단일 보고 출처당 동시 최대 `64 KiB`)와 교차 출처 서브프레임 공유 풀 `128 KiB`(서브프레임당 `8 KiB`, 최대 16개)로 나뉜다 [2][4].

![fetchLater() 문서 할당량 640 KiB 구조](assets/261213-quota-architecture.svg)

교차 출처 서브프레임에는 HTTP `Permissions-Policy` 헤더의 `deferred-fetch` 지시어로 부모 풀에서 `64 KiB` 할당량을 위임하거나, `deferred-fetch-minimal` 지시어로 최소 풀만 허용하도록 제어할 수 있다 [1][2]. 할당량을 초과하거나 정책에 의해 차단되면 `QuotaExceededError` 예외가 발생한다 [1][2].

## 3. 동작 원리

`Window.fetchLater(resource, options)`가 호출되면 브라우저는 요청 본문 크기, 출처 신뢰성(HTTPS 여부), CSP `connect-src` 정책, 남은 문서 할당량을 즉시 검증한다 [1][4][5]. 검증을 통과하면 요청을 `PENDING` 상태의 deferred fetch record로 큐에 적재하고, 스크립트에는 `FetchLaterResult` 객체를 즉시 반환한다 [3][4][5].

```diagram
종류: 시퀀스
[페이지 스크립트]
[브라우저 대기열]
[문서 수명주기]
[수집 서버]
== 1. 지연 요청 등록과 교체 ==
페이지 스크립트 -> 브라우저 대기열 : fetchLater 호출 및 PENDING 레코드 생성
브라우저 대기열 --> 페이지 스크립트 : FetchLaterResult 반환
페이지 스크립트 -> 브라우저 대기열 : controller.abort 호출로 기존 레코드 취소
페이지 스크립트 -> 브라우저 대기열 : 최신 페이로드로 새 fetchLater 등록
== 2. 발송 조건 도달 시 전송 ==
문서 수명주기 -> 브라우저 대기열 : unload 또는 bfcache 진입 또는 activateAfter 만료
브라우저 대기열 -> 수집 서버 : PENDING 레코드 비동기 전송
```

적재된 `PENDING` 레코드는 다음 네 가지 조건 가운데 가장 먼저 도래하는 시점에 발송된다 [1][2][5].

1. **문서 파괴(`unload`)**: 사용자가 탭을 닫거나 다른 페이지로 이동해 문서가 종료될 때 발송된다 [1][5].
2. **`bfcache` 진입**: 페이지가 Back/Forward Cache로 들어갈 때 개인정보 보호와 상태 관리 원칙에 따라 대기 중인 모든 `fetchLater()` 요청을 즉시 발송(flush)한다 [2][5].
3. **`activateAfter` 만료**: 옵션으로 지정한 밀리초가 경과하면 페이지가 계속 열려 있더라도 요청이 발송된다 [1][2][5].
4. **브라우저 자체 판단**: 유휴 상태나 시스템 자원 상황 등 브라우저가 전송하기에 적절하다고 판단하는 시점에 발송된다 [1][2][5].

이 요청은 문서 종료 뒤에도 백그라운드에서 실행될 수 있도록 설계되었기 때문에 서버의 응답 본문이나 응답 헤더를 스크립트로 돌려주지 않는다 [3][5].

## 4. 기본 사용법

실무에서는 미지원 브라우저(Firefox·Safari)를 위한 기능 탐지, `AbortController` 기반 최신 페이로드 교체, 할당량 및 옵션 예외 처리(`try...catch`), `navigator.sendBeacon()` 폴백을 하나의 함수로 묶어 사용한다 [1][5][8].

```js
let pendingResult = null;
let pendingController = null;
let latestFallbackBody = null;
let isFallbackRegistered = false;

function queueTelemetry(endpoint, payload, delayMs = 60000) {
  const body = JSON.stringify(payload);

  if (!('fetchLater' in window)) {
    latestFallbackBody = body;
    if (!isFallbackRegistered) {
      isFallbackRegistered = true;
      window.addEventListener('pagehide', () => {
        if (latestFallbackBody !== null) {
          navigator.sendBeacon(endpoint, latestFallbackBody);
        }
      });
    }
    return;
  }

  if (pendingController && pendingResult && !pendingResult.activated) {
    pendingController.abort();
  }

  pendingController = new AbortController();

  try {
    pendingResult = window.fetchLater(endpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body,
      activateAfter: delayMs,
      signal: pendingController.signal,
    });
  } catch (error) {
    if (error.name === 'QuotaExceededError') {
      navigator.sendBeacon(endpoint, body);
    } else if (error.name === 'RangeError' || error.name === 'TypeError') {
      console.error('fetchLater 옵션 또는 출처 검증 실패:', error.message);
    }
  }
}
```

줄별 동작은 다음과 같다.

- `1~4행`: 현재 대기 중인 `FetchLaterResult`와 `AbortController`, 폴백용 최신 본문과 `pagehide` 리스너 중복 등록 방지 플래그를 선언한다.
- `7~19행`: `'fetchLater' in window`로 지원 여부를 판별한다 [1]. 미지원 환경에서는 `latestFallbackBody`만 갱신하고 `pagehide` 이벤트에서 `navigator.sendBeacon()`을 한 번만 등록해 중복 전송을 피한다 [5][8].
- `21~23행`: 이전 요청이 존재하고 `pendingResult.activated`가 `false`인 경우에만 `pendingController.abort()`를 호출해 전송 전 요청을 취소한다 [3][5][8]. 이미 발송된 요청(`true`)은 취소하지 않는다 [3][5].
- `25행`: 새 요청에 연결할 `AbortController` 인스턴스를 생성한다 [5].
- `28~34행`: `window.fetchLater()`에 엔드포인트, 본문, `activateAfter` 타임아웃(`60000` ms), `signal`을 전달해 `PENDING` 레코드를 등록한다 [1][5].
- `35~41행`: 문서 할당량(`640 KiB`)이나 보고 출처 한도(`64 KiB`)를 넘겨 `QuotaExceededError`가 발생하면 `navigator.sendBeacon()`으로 즉시 폴백하고 [1][2][4], 음수 `activateAfter`(`RangeError`)나 `ReadableStream` 본문·비HTTPS 출처(`TypeError`) 오류를 구분해 기록한다 [1][5].

## 5. 실무 예시

### 사례 1: Google web-vitals 라이브러리 연동

**상황**: CLS와 INP는 사용자가 페이지에 머무는 동안 상호작용과 레이아웃 이동에 따라 값이 계속 바뀐다 [8]. Google의 `web-vitals` 콜백(`onCLS`, `onINP`, `onLCP`)이 실행될 때마다 매번 네트워크 요청을 보내면 트래픽과 서버 부하가 커지므로 세션당 최종 지표 1건만 전송해야 한다 [8].

**코드**:

```js
import { onCLS, onINP, onLCP } from 'web-vitals';

const vitalsState = {};
let vitalsController = null;
let vitalsResult = null;

function sendVitalsBeacon(metric) {
  vitalsState[metric.name] = metric.value;
  const body = JSON.stringify(vitalsState);

  if (!('fetchLater' in window)) {
    navigator.sendBeacon('/api/vitals', body);
    return;
  }

  if (vitalsController && vitalsResult && !vitalsResult.activated) {
    vitalsController.abort();
  }

  vitalsController = new AbortController();

  try {
    vitalsResult = window.fetchLater('/api/vitals', {
      method: 'POST',
      body,
      signal: vitalsController.signal,
    });
  } catch (error) {
    if (error.name === 'QuotaExceededError') {
      navigator.sendBeacon('/api/vitals', body);
    }
  }
}

onCLS(sendVitalsBeacon);
onINP(sendVitalsBeacon);
onLCP(sendVitalsBeacon);
```

**결과**: 지표 콜백이 여러 번 호출되어도 아직 발송되지 않은 이전 `fetchLater()` 요청을 `abort()`로 취소하고 최신 지표가 담긴 요청으로 교체하므로, 페이지 종료 시 최종 Core Web Vitals 스냅샷 1건만 서버로 전달된다 [5][8].

**주의점**: 미지원 브라우저 분기에서 `navigator.sendBeacon()`을 바로 호출하면 갱신 횟수만큼 요청이 나가므로, 실제 프로덕션에서는 4절처럼 `pagehide` 기반 단일 전송 폴백을 함께 두어야 한다 [5][8].

### 사례 2: RUMvision 도입과 Nic Jansma 실측 벤치마크

**상황**: 실사용 모니터링(RUM) 도구인 RUMvision은 모바일 환경에서 탭 종료 시 INP·CLS 데이터가 유실되는 문제와 중간 비콘이 여러 번 발생하는 문제를 해결하기 위해 `fetchLater()`를 도입했다 [8]. 이와 관련해 성능 연구자 Nic Jansma(`nicj.net`)는 2024년 7월 Chrome Origin Trial 환경에서 대규모 실측 비교를 수행했다 [7].

**코드**:

```js
let rumController = null;
let rumResult = null;

function updateRumSession(sessionMetrics) {
  if (!('fetchLater' in window)) {
    return;
  }

  if (rumController && rumResult && !rumResult.activated) {
    rumController.abort();
  }

  rumController = new AbortController();

  try {
    rumResult = window.fetchLater('/api/rum', {
      method: 'POST',
      body: JSON.stringify(sessionMetrics),
      activateAfter: 300000,
      signal: rumController.signal,
    });
  } catch (error) {
    if (error.name === 'QuotaExceededError') {
      navigator.sendBeacon('/api/rum', JSON.stringify(sessionMetrics));
    }
  }
}
```

**결과**: Nic Jansma의 약 50만 건 샘플 버킷 분석에서 `fetchLater()`는 `onload` 구간 기준 약 `98%`의 전송 성공률을 기록해 `navigator.sendBeacon()` 및 XHR과 `1%` 미만 차이를 보였다 [7]. 특히 긴 `activateAfter`를 설정한 페이지 이탈 시나리오에서는 `92.3%`대(약 `92%` 이상)의 도달률을 보여, 기존 다중 이벤트 폴백 조합의 약 `83%`보다 높은 수집 신뢰성을 나타냈다 [7].

**주의점**: 위 수치는 Chrome Origin Trial 환경에서 측정된 결과이며, 페이지가 매우 오래 열려 있는 세션에서는 `activateAfter` 만료로 중간 전송이 발생한 뒤의 추가 상호작용을 놓치지 않도록 `activated === true` 여부를 확인해 새 요청을 등록해야 한다 [3][7].

### 사례 3: 영상 플레이어 이어보기 상태 저장

**상황**: 동영상 서비스에서 사용자가 재생 중 브라우저 탭을 갑자기 닫아도 마지막 시청 지점(Continue Watching)을 서버에 보존해야 한다. 주기적 API 호출 대신 마지막 재생 위치만 남기면 불필요한 서버 쓰기 요청을 줄일 수 있다.

**코드**:

```js
const video = document.querySelector('video');
let progressController = null;
let progressResult = null;
let lastSavedSecond = -1;

video.addEventListener('timeupdate', () => {
  const currentSecond = Math.floor(video.currentTime);
  if (currentSecond === lastSavedSecond || !('fetchLater' in window)) {
    return;
  }
  lastSavedSecond = currentSecond;

  if (progressController && progressResult && !progressResult.activated) {
    progressController.abort();
  }

  progressController = new AbortController();

  try {
    progressResult = window.fetchLater('/api/watch-progress', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ videoId: video.dataset.id, position: currentSecond }),
      activateAfter: 60000,
      signal: progressController.signal,
    });
  } catch (error) {
    if (error.name === 'QuotaExceededError') {
      navigator.sendBeacon('/api/watch-progress', JSON.stringify({ position: currentSecond }));
    }
  }
});
```

**결과**: 재생 중 1초 단위로 대기 중인 `fetchLater()` 페이로드만 교체해 두었다가, 탭이 닫히거나 `60000` ms의 `activateAfter`에 도달한 시점에 최신 재생 위치가 전송된다 [1][5][8].

**주의점**: 재생 중에는 이전 요청을 취소하고 새 요청을 등록하는 동안에도 동일 출처 할당량(`64 KiB`) 내에서 동작해야 하며, 일시정지 상태로 장시간 탭이 유지되어 `activateAfter`로 이미 발송(`activated === true`)된 뒤 다시 재생할 때 새 요청이 등록되도록 처리해야 한다 [2][3][5].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| `unload`·`pagehide` 이벤트 핸들러에 의존하지 않고 브라우저가 안전한 시점에 전송해 모바일 탭 강제 종료·앱 전환 시 데이터 유실을 줄인다 [5][7]. | 2026년 12월 현재 Firefox와 Safari 안정 버전이 미지원이라 실무에서는 `'fetchLater' in window` 분기와 `navigator.sendBeacon()` 폴백이 필수다 [1][6]. |
| `unload` 리스너를 사용하지 않아 `bfcache` 적중을 방해하지 않으면서 이탈 시점 텔레메트리를 안정적으로 수집한다 [2][5][7]. | 서버 응답 본문과 헤더를 전혀 읽을 수 없어 전송 성공 여부를 클라이언트 코드에서 확인하거나 응답 기반 재시도 로직을 작성할 수 없다 [3][5]. |
| `AbortController`로 대기 중인 비콘을 취소·교체할 수 있어 세션 내내 변하는 INP·CLS·노출 지표를 최종 1회만 전송할 수 있다 [5][8]. | 문서 전체(`640 KiB`) 및 보고 출처당(`64 KiB`) 할당량이 제한되어 서드파티 스크립트가 많은 페이지에서 `QuotaExceededError`가 발생할 수 있다 [1][2][4]. |
| `activateAfter` 옵션으로 장기 체류 탭에서도 지정한 주기마다 데이터를 확정 전송할 수 있다 [1][2][5]. | `bfcache` 진입 시 대기 요청이 즉시 전송되므로 뒤로 가기(`pageshow`)로 복원된 뒤의 추가 상호작용을 추적하려면 요청을 새로 등록해야 한다 [2][5]. |

## 7. 한계와 함정

**경계 사례**: 문서가 `bfcache`에 들어가면 대기 중이던 요청이 즉시 전송되므로, 사용자가 뒤로 가기로 돌아와 `pageshow` 이벤트로 페이지가 복원된 뒤 발생하는 이벤트는 기존 레코드에 담기지 않는다 [2][5]. 복원 이후 추적을 이어가려면 `pageshow` 핸들러(`event.persisted === true`)에서 `fetchLater()`를 새로 등록해야 한다 [2][5]. 또한 `Window` 환경 전용 API이므로 Service Worker에서는 사용할 수 없다 [1][4]. `activateAfter`에 음수를 전달하면 `RangeError`, 본문으로 `ReadableStream`을 넘기거나 비보안 출처(HTTP)로 요청하면 `TypeError`가 즉시 발생한다 [1][5].

**성능과 할당량**: 최상위 문서 전체 누적 지연 요청 한도는 `640 KiB`이며, 단일 보고 출처는 동시에 최대 `64 KiB`, 교차 출처 서브프레임은 기본 `8 KiB`(전체 풀 `128 KiB`, 최대 16개)로 제한된다 [2][4]. 서드파티 트래커나 광고 스크립트가 다수 탑재된 페이지에서는 할당량 소진으로 `QuotaExceededError`가 발생할 수 있으므로 `try...catch` 감싸기가 필수다 [1][2][4]. 또한 응답 상태 코드를 확인할 수 없고 서버 오류 시 자동 재전송을 보장하지 않는다 [3][5].

**접근성·보안·개인정보**: `fetchLater()`는 화면 렌더링이나 DOM 포커스·ARIA 트리를 차단하지 않고 백그라운드 큐에서 동작하며, `unload` 리스너를 없애 `bfcache` 기반의 즉각적인 이전 페이지 복원을 유지한다 [2][5]. 보안 측면에서는 CSP `connect-src` 지시어의 제약을 받으며 [1][5], `Permissions-Policy`의 `deferred-fetch` 및 `deferred-fetch-minimal`로 교차 출처 서브프레임이 과도한 추적 데이터를 지연 보관하지 못하도록 통제할 수 있다 [1][2]. `bfcache` 진입 시 대기 요청을 즉시 발송하는 규칙 역시 캐시된 페이지 상태에 이전 세션의 미전송 데이터가 남지 않도록 하는 개인정보 보호 및 상태 관리 원칙에 따른 동작이다 [2][5].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| `fetchLater()` | 페이지 이탈·`bfcache`·타임아웃 시 최종 상태 1회 전송 | 초기 등록 후 교체 시 네트워크 요청 0회(최종 1회만 전송) | Firefox·Safari 미지원, `640 KiB`/`64 KiB` 할당량 제한, 응답 확인 불가 [1][2][3][6] |
| `navigator.sendBeacon()` | 전 브라우저에서 이탈 시 단발성 비콘 전송 | 이벤트 발생 시마다 즉시 네트워크 요청 발생 | `pagehide`/`visibilitychange` 직접 연결 필요, 등록 후 취소·교체·지연 옵션 없음 [5][7][8] |
| `fetch(url, { keepalive: true })` | 이탈 중에도 Promise로 응답 처리나 커스텀 헤더가 필요할 때 | 요청마다 연결 비용 발생 | 전송 예약·취소·교체 기능 없어 갱신되는 지표는 매번 새 요청 필요 [5][8] |
| `visibilitychange + pagehide` 폴백 | `fetchLater()` 미지원 브라우저 대응 시 | 이벤트 리스너 관리 및 중복 방지 로직 구현 비용 | `bfcache` 복원·모바일 백그라운드 전환 시 중복 전송·누락 방지를 직접 구현해야 함 [5][7][8] |

**이것을 고르지 않는 경우**: 결제 완료 확인이나 주문 트랜잭션처럼 서버의 HTTP 상태 코드와 응답 본문 확인, 실패 시 재시도가 반드시 필요한 작업에는 `fetchLater()`가 적합하지 않다 [3][5]. Service Worker 내부에서 백그라운드 요청을 보내야 하거나 `64 KiB`를 초과하는 대용량 페이로드를 전송해야 하는 경우, 그리고 폴백 코드 없이 Firefox와 Safari까지 단일 API로 동작해야 하는 프로젝트에서도 선택하지 않는다 [1][2][4][6].

## 9. 대비와 새로운 시도

`fetchLater()`는 초기 WICG `pending-beacon` 제안에서 출발해 API 형태와 할당량 모델을 다듬은 뒤 WHATWG Fetch Standard의 Section 4.12(Deferred fetching)로 편입되었다 [4][11]. 브라우저 탑재 현황을 보면 2025년 4월 1일 출시된 Chrome 135를 비롯해 Edge 135, Opera 120 등 Chromium 계열 브라우저에서는 정식 지원된다 [1][5][6].

표준 진영의 후속 작업도 진행 중이다. Mozilla는 `standards-positions #703`에서 긍정적(positive) 입장을 채택하고 Bugzilla `#1936180`으로 Firefox 구현을 추적하고 있다 [9]. Apple WebKit 역시 `standards-positions #85`에서 지지 입장을 밝히고 대안 및 추적 완화 설계 논의를 이어가고 있으나, 2026년 12월 현재 Firefox와 Safari 정식 릴리스에는 아직 포함되지 않았다 [6][10].

실무 생태계에서는 Chrome 135 정식 출시 이후 Google의 `web-vitals` 연동 가이드와 RUMvision 같은 실사용 모니터링 도구를 중심으로 `fetchLater()`를 우선 사용하고 `navigator.sendBeacon()`으로 폴백하는 이중화 패턴이 표준 관행으로 자리 잡고 있다 [8].

## 10. 다른 사람에게 설명하기

`fetchLater()`는 페이지 스크립트가 `unload` 이벤트를 직접 감시하지 않아도 문서 종료, `bfcache` 진입, 또는 `activateAfter` 만료 시점에 브라우저가 대기 중인 요청을 대신 전송해 주는 WHATWG Fetch 표준 API다 [1][2][4]. `AbortController`로 아직 발송되지 않은 요청을 취소하고 최신 데이터로 교체할 수 있어 INP나 CLS 같은 세션 누적 지표를 중복 없이 최종 1회만 전송할 수 있으며, 실제 벤치마크에서도 이탈 구간 도달률 `92.3%`대로 기존 폴백 조합(`83%`)보다 높은 신뢰성을 보였다 [5][7][8]. 다만 Firefox와 Safari 정식 버전에는 아직 탑재되지 않았고 문서당 `640 KiB`(보고 출처당 `64 KiB`) 할당량 제한이 있으므로 `navigator.sendBeacon()` 폴백과 `QuotaExceededError` 예외 처리를 함께 구성해야 한다 [1][2][6].

스스로 확인할 질문:
- `bfcache`에 페이지가 진입한 뒤 뒤로 가기로 다시 복원되었을 때, 이전 세션에서 등록한 `fetchLater()` 요청은 어떤 상태가 되며 추가 추적을 위해 무엇을 해야 하는가?
- 세션 중 여러 번 갱신되는 지표를 `fetchLater()`로 교체할 때 `AbortController.abort()` 호출 전에 `FetchLaterResult.activated`를 먼저 확인해야 하는 이유는 무엇인가?
- 한 페이지에 여러 서드파티 스크립트와 교차 출처 서브프레임이 함께 동작할 때 `640 KiB` 전체 할당량은 어떻게 배분되며, 초과 시 어떤 예외가 발생하고 어떻게 대응해야 하는가?

## 핵심 낱말

- `fetchLater()` — 요청을 즉시 보내지 않고 페이지 이탈·`bfcache` 진입·지정 시간 만료 시점까지 브라우저가 보관했다가 전송하는 WHATWG Fetch API 메서드
- `activateAfter` — 페이지가 닫히지 않더라도 지정한 밀리초가 지나면 대기 중인 `fetchLater` 요청을 강제로 전송하게 하는 타임아웃 옵션
- `FetchLaterResult.activated` — `fetchLater()` 호출 시 동기적으로 반환되는 결과 객체의 속성으로, 해당 요청이 이미 전송되었는지 여부를 알려주는 불리언 값
- `deferred-fetch` — 교차 출처 서브프레임의 `fetchLater` 할당량(`64 KiB` 등) 허용 여부를 제어하는 `Permissions-Policy` 지시어
- `AbortController` — 대기 중인 `fetchLater` 요청을 전송 전에 취소하고 최신 페이로드로 교체할 때 `signal`로 연결하는 표준 취소 제어기
- `WHATWG` — HTML·Fetch·DOM 등 핵심 브라우저 Living Standard를 제정·관리하는 웹 표준화 기구(Web Hypertext Application Technology Working Group)
- `bfcache` — 뒤로·앞으로 가기 시 페이지 상태를 메모리에 보존하는 캐시로, `fetchLater`는 진입 시 대기 요청을 즉시 전송해 호환성을 유지함

## 참고 자료

1. [Window: fetchLater() method - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetchLater)
2. [Using Deferred Fetch - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Deferred_Fetch)
3. [FetchLaterResult - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/FetchLaterResult)
4. [Fetch Standard (Deferred fetching) - WHATWG](https://fetch.spec.whatwg.org/#deferred-fetching)
5. [fetchLater() API - Chrome for Developers](https://developer.chrome.com/blog/fetch-later-api)
6. [fetchLater - Can I use](https://caniuse.com/fetchLater)
7. [Beaconing In Practice: fetchLater() - NicJ.net](https://nicj.net/beaconing-in-practice-fetchlater/)
8. [Introducing fetchLater API: A new way to collect Core Web Vitals - RUMvision](https://www.rumvision.com/blog/introducing-fetchlater-api/)
9. [mozilla/standards-positions #703 (fetchLater / PendingBeacon)](https://github.com/mozilla/standards-positions/issues/703)
10. [WebKit/standards-positions #85 (fetchLater / PendingBeacon)](https://github.com/WebKit/standards-positions/issues/85)
11. [WICG/pending-beacon (fetchLater evolution & quota design)](https://github.com/WICG/pending-beacon)
조사: 2026-12-13

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
