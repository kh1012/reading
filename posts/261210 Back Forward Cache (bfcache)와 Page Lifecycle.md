# 261210 Back/Forward Cache (bfcache)와 Page Lifecycle

> 뒤로·앞으로 가기 시 DOM과 JavaScript 힙 전체를 메모리에 동결했다가 즉시 복원하는 브라우저 캐시와 Page Lifecycle 전환 제어 · 분야: 브라우저 동작(렌더링 · 이벤트 루프) · Baseline: Widely available (PageTransitionEvent) / 제한적 (notRestoredReasons · freeze/resume) · 읽는 시간 약 7분

## 1. 왜 쓰는가
뒤로·앞으로 가기는 사용자가 가장 자주 실행하는 브라우저 탐색이지만, bfcache가 동작하지 않으면 이전 페이지로 돌아갈 때마다 네트워크 재요청과 HTML 파싱, 스크립트 재실행, 레이아웃 재계산이 처음부터 반복된다 [1][3]. HTTP 캐시가 응답 본문을 디스크에서 재사용하더라도 DOM 트리와 JavaScript 힙은 이미 파괴되었기 때문에 초기 렌더링 비용과 입력·스크롤 상태 유실을 피할 수 없다 [1][3]. Yahoo! JAPAN News 사례에서 `unload` 리스너와 불필요한 `Cache-Control: no-store` 등 차단 요인을 제거하자 모바일 bfcache 적중률이 0.04%에서 54.07%(+54.03%p), 데스크톱이 0.02%에서 47.30%로 뛰었고 모바일 PV +2.26%와 모바일 광고 매출 +9%로 이어졌다 [4]. bfcache는 세션 히스토리 탐색 시 `Document` 인스턴스를 파괴하지 않고 메모리에 일시 정지했다가 재활성화해 이력 복귀 지연을 없애기 위해 도입되었다 [2][3].

## 2. 핵심 개념
bfcache는 사용자가 페이지를 떠날 때 DOM, 애플리케이션 상태, JavaScript 힙을 포함한 전체 스냅샷을 메모리에 보존했다가 뒤로·앞으로 가기 시 네트워크 요청과 재초기화 없이 즉시 복원하는 인메모리 캐시다 [1][3].

![일반 재로드와 bfcache 복원 비교](assets/261210-bfcache-vs-reload.svg)

복원 시 `DOMContentLoaded`와 `load` 이벤트는 다시 발생하지 않으므로, 브라우저는 `PageTransitionEvent` 인터페이스의 `pageshow`와 `pagehide` 이벤트로 진입·복원 시점을 알린다 [1]. 이때 `persisted` 불리언 속성이 `pageshow`에서 `true`이면 bfcache 복원, `pagehide`에서 `true`이면 bfcache 저장을 뜻한다 [1].

![bfcache 상태 전이와 전방 · 후방 내비게이션 역할](assets/261210-page-lifecycle-bfcache.svg)

관련 핵심 용어는 다음과 같다.
- `bfcache`: 이력 내비게이션 시 페이지 스냅샷을 메모리에 동결(`freeze`)했다가 재개(`resume`)하는 캐시 메커니즘 [3].
- `notRestoredReasons`: `PerformanceNavigationTiming`에 포함되어 프레임 트리별로 bfcache 미복원 사유를 보고하는 속성 [8][14].
- `Cache-Control: no-store`: 디스크 캐시를 금지하는 응답 헤더로, 엔진과 보안 조건에 따라 bfcache 차단 또는 퇴거를 유발한다 [7][11].
- `prerender`와 `activationStart`: Speculation Rules가 아직 방문하지 않은 다음 페이지를 백그라운드에서 미리 렌더링해 `activationStart` 시점에 즉시 전환한다면, bfcache는 이미 방문한 이력 페이지 복원을 담당한다 [12].

## 3. 동작 원리
WHATWG HTML Living Standard의 세션 히스토리 탐색 모델은 `history.back()`과 `history.forward()` 이동 시 기존 `Document` 인스턴스를 매번 폐기하지 않고 메모리에 일시 정지(suspend)했다가 재활성화할 수 있도록 규정한다 [2].

```diagram
종류: 시퀀스
[사용자]
[브라우저]
[페이지 A]
[페이지 B]
== 페이지 이탈 및 bfcache 저장 ==
사용자 -> 브라우저 : 링크 클릭으로 이동
브라우저 -> 페이지 A : pagehide (persisted=true)
페이지 A -> 페이지 A : IndexedDB · WebSocket 정리
브라우저 -> 페이지 A : JS 힙 · 타이머 동결 (freeze)
브라우저 -> 페이지 B : 새 문서 로드 및 렌더링
== 뒤로 가기 및 즉시 복원 ==
사용자 -> 브라우저 : 뒤로 가기 실행
브라우저 -> 페이지 A : 동결 해제 (resume)
브라우저 -> 페이지 A : pageshow (persisted=true)
페이지 A --> 사용자 : 기존 스크롤 · DOM 즉시 표시
```

bfcache에 진입할 때 브라우저는 타이머, 보류 중인 Promise, 태스크 큐 등 JavaScript 실행을 동결(`freeze`)하고 복원 시 재개(`resume`)한다 [3]. 다만 동일 출처의 다른 탭이 함께 접근하는 자원(`IndexedDB` 미완료 트랜잭션, 미해제 `Web Locks`, 열린 `BroadcastChannel`·`WebSocket`)이 동결 상태에 걸리면 다중 탭 동기화 교착이나 메시지 유실이 생길 수 있어 브라우저가 저장을 차단한다 [3].

```diagram
@align center
[이탈]
  pagehide 발생
[조건 검사] 조건
  차단 API · 헤더 확인
[동결 저장]
  bfcache에 스냅샷 보관
[문서 폐기]
  notRestoredReasons 기록
이탈 -> 조건 검사 : 내비게이션 시작
조건 검사 -> 동결 저장 : 차단 요인 없음
조건 검사 -> 문서 폐기 : 차단 요인 존재
```

차단 규칙은 엔진마다 다르다. Firefox(Gecko)는 `unload` 리스너와 `Cache-Control: no-store` 모두에서 bfcache를 차단하고, Safari(WebKit)는 `unload`로 차단하지 않지만 실행을 보장하지 않으며 `Cache-Control: no-store`에서는 차단한다 [11]. Chrome(Blink)은 2025년 3~4월 쿠키 변경 등 민감 조건 위반이 없는 `no-store` 페이지에 bfcache를 허용하도록 변경했다 [7].

## 4. 기본 사용법
`PageTransitionEvent`는 2020년 1월 이후 Baseline Widely available이므로 [1] `pageshow`·`pagehide`로 복원과 자원 정리를 구현하고, `unload` 대신 `visibilitychange`와 `navigator.sendBeacon`을 사용한다 [10].

```js
const statusEl = document.querySelector('#cache-status');

window.addEventListener('pageshow', (event) => {
  if (event.persisted) {
    statusEl.textContent = 'bfcache에서 복원됨';
    refreshDynamicData();
  } else {
    statusEl.textContent = '일반 내비게이션으로 로드됨';
  }
});

window.addEventListener('pagehide', (event) => {
  if (event.persisted) {
    closeSharedConnections();
  }
});

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    const payload = JSON.stringify({ event: 'page_hidden', ts: Date.now() });
    navigator.sendBeacon('/telemetry', payload);
  }
});

function refreshDynamicData() {
  fetch('/api/session-state').then((res) => res.json()).catch(() => {});
}

function closeSharedConnections() {
  console.info('pagehide 시점에 공유 연결 정리');
}

const navEntries = performance.getEntriesByType('navigation');
const navEntry = navEntries[0];
if (navEntry && 'notRestoredReasons' in navEntry && navEntry.notRestoredReasons) {
  console.info('bfcache 미복원 원인:', JSON.stringify(navEntry.notRestoredReasons));
}
```

- 1줄: 복원 여부를 화면에 표시할 DOM 요소를 조회한다.
- 3~10줄: `pageshow`에서 `event.persisted`가 `true`이면 bfcache 복원으로 판단해 동적 데이터를 재조회하고 [1][3], `false`이면 일반 로드로 처리한다.
- 12~16줄: `pagehide`에서 `event.persisted`가 `true`이면 bfcache 저장 직전이므로 공유 연결을 정리한다 [1][3].
- 18~23줄: `unload` 대신 `visibilitychange`의 `hidden` 상태에서 `navigator.sendBeacon`으로 이탈 비콘을 전송한다 [10].
- 25~31줄: 복원 시 최신 세션 상태를 가져오는 함수와 정리 훅을 정의한다.
- 33~37줄: `PerformanceNavigationTiming`의 `notRestoredReasons`가 존재하면 차단 원인을 JSON으로 기록한다 [8][14].

## 5. 실무 예시

### 사례 1. Yahoo! JAPAN News — `unload`와 불필요한 `no-store` 제거
- 상황: 초기 측정에서 모바일 bfcache 적중률이 0.04%, 데스크톱이 0.02%에 불과해 뒤로 가기 시 매번 전체 재로드가 발생했다 [4].
- 코드: 레거시 `unload` 텔레메트리 핸들러를 `visibilitychange` + `keepalive` 요청으로 대체해 bfcache 차단을 없앤다 [4][10].

```js
function sendExitMetric(url, data) {
  fetch(url, {
    method: 'POST',
    body: JSON.stringify(data),
    headers: { 'Content-Type': 'application/json' },
    keepalive: true
  }).catch(() => {});
}

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    sendExitMetric('/api/pv-exit', { path: location.pathname, ts: performance.now() });
  }
});
```

- 1~8줄: 페이지가 닫혀도 전송이 유지되도록 `keepalive: true` 옵션으로 비콘을 보낸다.
- 10~14줄: `unload` 대신 `visibilitychange`에서 이탈 시점을 감지해 bfcache 진입을 방해하지 않는다 [10].
- 결과: 모바일 적중률 0.04% → 54.07%(+54.03%p), 데스크톱 0.02% → 47.30%, 모바일 PV +2.26%, 모바일 광고 매출 +9%를 기록했다 [4].
- 주의점: 서드파티 스크립트나 중첩 `<iframe>` 하나만 `unload`를 등록해도 페이지 전체가 탈락하므로 [3] `Permissions-Policy: unload=()`와 함께 전수 점검이 필요하다 [10].

### 사례 2. The Times of India(TOI) · Monrif — `prerender`와 bfcache 양방향 결합
- 상황: 전방 이동은 Speculation Rules `prerender`로, 뒤로·앞으로 이동은 bfcache로 가속하되 복원 시 광고 가시성과 지표 시점을 정확히 측정해야 했다 [5][6][12].
- 코드: 전방 `prerender` 페이지의 `activationStart`와 bfcache 복원(`pageshow`)을 구분해 광고·노출 추적을 재평가한다 [3][12].

```js
const adEl = document.querySelector('#top-ad');
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      console.info('광고 노출 감지:', entry.target.id);
    }
  }
});

if (adEl) {
  observer.observe(adEl);
}

window.addEventListener('pageshow', (event) => {
  const navEntry = performance.getEntriesByType('navigation')[0];
  if (event.persisted && adEl) {
    observer.unobserve(adEl);
    observer.observe(adEl);
  } else if (navEntry && navEntry.activationStart > 0) {
    console.info('prerender 활성화 시각(ms):', navEntry.activationStart);
  }
});
```

- 1~12줄: 상단 광고 슬롯의 뷰포트 진입을 감지하는 `IntersectionObserver`를 연결한다 [3].
- 14~21줄: `pageshow`에서 `event.persisted`가 `true`이면 관찰을 재등록해 `TrackImpression` 누락을 막고 [3][4], 전방 `prerender` 전환인 경우 `activationStart`로 활성화 시점을 확인한다 [12].
- 결과: TOI는 사이트 내 이동 LCP 33% 단축, 재방문 LCP 45% 단축, TTFB 93% 감소, CLS 90% 감소, 광고 매출 +38%, CTR +242%, CPM +185%, 광고 가시성 +12%를 달성했다 [5]. Monrif는 대상 페이지 LCP 최대 17.9% 개선과 특정 세그먼트 참여도 +8.9% 상승을 기록했다 [6].
- 주의점: 복원 시 `load`가 재실행되지 않으므로 [1] 정적 초기화 코드에만 노출 추적을 두면 뒤로 가기 PV와 광고 집계가 빠진다 [4].

### 사례 3. `web-vitals` 패턴과 다중 탭 공유 자원 정리
- 상황: `web-vitals`의 `onLCP`·`onINP`·`onCLS`는 `event.persisted`를 감지해 복원을 별도 `navigationType`으로 보고하지만 [3][4], 애플리케이션의 열린 `BroadcastChannel`이나 `WebSocket`은 bfcache 진입 자체를 막는다 [3].
- 코드: `pagehide`에서 채널을 닫고 `pageshow`에서 다시 열어 다중 탭 교착 없이 bfcache를 유지한다 [3].

```js
let syncChannel = new BroadcastChannel('app-sync');

function bindChannel(channel) {
  channel.addEventListener('message', (msg) => {
    console.info('탭 간 동기화 메시지:', msg.data);
  });
}

bindChannel(syncChannel);

window.addEventListener('pagehide', (event) => {
  if (event.persisted && syncChannel) {
    syncChannel.close();
    syncChannel = null;
  }
});

window.addEventListener('pageshow', (event) => {
  if (event.persisted && !syncChannel) {
    syncChannel = new BroadcastChannel('app-sync');
    bindChannel(syncChannel);
  }
});
```

- 1~9줄: 동일 출처 탭 간 메시지를 수신하는 `BroadcastChannel`을 열고 리스너를 붙인다.
- 11~16줄: bfcache 진입(`pagehide` with `persisted=true`) 시 채널을 닫아 차단 요인을 없앤다 [3].
- 18~23줄: 복원(`pageshow` with `persisted=true`) 시 채널을 다시 열어 메시지 유실을 막는다 [3].
- 결과: 다중 탭 공유 자원으로 인한 bfcache 탈락을 방지하고, `web-vitals`처럼 일반 로드와 복원 세션을 분리 측정할 수 있다 [3][4].
- 주의점: `freeze`·`resume` 이벤트는 Chromium 계열 중심으로 지원되므로 [13] 모든 브라우저에서 동작하려면 `pagehide`·`pageshow`를 기준으로 작성해야 한다 [1].

## 6. 장점 · 단점
| 장점 | 단점 |
| :--- | :--- |
| 뒤로·앞으로 가기 시 네트워크 왕복·파싱·초기 실행을 건너뛰어 LCP·TTFB·CLS를 크게 낮춘다 [4][5]. | `DOMContentLoaded`와 `load`가 다시 발생하지 않아 초기 로드 훅 기반 PV·광고·`TrackImpression`이 누락될 수 있다 [1][4]. |
| 스크롤 위치, 입력 폼, DOM·JS 힙 상태가 유지되어 MPA에서도 즉각적인 복귀 경험을 제공한다 [1][5]. | 로그인·장바구니·실시간 피드를 `pageshow`에서 갱신하지 않으면 이탈 전 오래된 UI가 그대로 노출된다 [3]. |
| `Speculation Rules` `prerender`와 결합해 전방·후방 양방향 즉시 내비게이션을 완성할 수 있다 [4][5][6]. | 일시 정지된 `setTimeout`·`setInterval`이 복원 후 이어져 타이머 기준 시각이 어긋날 수 있다 [3]. |
| `PageTransitionEvent`는 표준화되어 즉시 적용 가능하고 `notRestoredReasons`로 병목을 추적할 수 있다 [1][8]. | 서드파티 스크립트나 `<iframe>` 하나만 `unload`·미완료 `IndexedDB`·`Web Locks`를 가져도 전체가 탈락한다 [3]. |

## 7. 한계와 함정
- 보안 · 개인정보: 공용 기기에서 로그아웃한 뒤 뒤로 가기를 누르면 메모리에 남은 인증 화면이 노출될 위험이 있다 [7][11]. 민감 페이지는 `Cache-Control: no-store`를 유지하고 `pageshow`에서 인증·쿠키 상태를 재검증해야 한다 [7][11].
- 경계 사례 · 브라우저 파편화: `freeze`·`resume`·`document.wasDiscarded`는 비Chromium 브라우저에서 지원이 제한적이며 [13], `notRestoredReasons`는 Chrome·Edge 125+에서만 지원되고 Firefox와 Safari에서는 미지원이어서 RUM 수집 범위가 Chromium 트래픽에 한정된다 [8][9].
- 성능 · 메모리 비결정성: bfcache 적재와 보관 기간은 기기 가용 메모리와 브라우저 휴리스틱(쿠키 변경, 열린 연결 등)에 좌우되므로 복원이 항상 보장되지는 않는다 [3][7].
- 화면 상태 불일치(접근성·UX 맥락): 기존 스크롤 위치와 폼 입력이 보존되는 장점이 있지만 [1][5], 백그라운드 동안 바뀐 상태나 뷰포트 내 요소가 `pageshow`에서 재평가되지 않으면 사용자에게 보이는 화면과 실제 상태가 어긋난다 [3].

## 8. 다른 방법과 비교
| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| bfcache (`pageshow` · `pagehide`) | 이미 방문한 페이지로 뒤로·앞으로 갈 때 [1][3] | 표준 이벤트 처리 외 추가 번들 비용 없음 [1] | 메모리·차단 API·`no-store` 조건에 따라 탈락 가능 [3][7] |
| Speculation Rules (`prerender`) | 아직 방문하지 않은 다음 페이지로 이동할 때 [12] | 백그라운드 렌더링 메모리·네트워크 선소비 | 이력 복귀가 아니라 전방 내비게이션 대상 [12] |
| HTTP 캐시 + 일반 재로드 (`304`/`200`) | bfcache가 비활성화되거나 메모리에서 퇴거된 뒤 | HTML 파싱·JS 실행·레이아웃 매번 재수행 | DOM과 JS 힙, 스크롤·입력 상태 유실 [1][3] |
| SPA 클라이언트 라우팅 + 상태 보존 | 단일 앱 셸 내부 뷰 전환이 중심일 때 | 프레임워크 번들·상태 관리 복잡도 증가 | 외부 링크 왕복이나 MPA 탐색에서는 bfcache 필요 |
| `visibilitychange` + `sendBeacon` / `keepalive` | 페이지 비가시화·이탈 시 텔레메트리를 보낼 때 [10] | 브라우저 내비게이션 가속 기능은 아님 | 렌더링 복원용이 아닌 이탈 전송 전용 경로 [10] |

공용 기기에서 로그아웃 직후 민감 정보가 절대 재노출되면 안 되는 화면에는 bfcache 대신 `Cache-Control: no-store`와 `pageshow` 재검증을 적용해야 하며 [7][11], 아직 방문하지 않은 다음 문서의 로딩을 앞당기려면 `Speculation Rules`의 `prerender`를 선택한다 [12].

## 9. 대비와 새로운 시도
WHATWG HTML Living Standard에 `PerformanceNavigationTiming.notRestoredReasons`(`NotRestoredReasons`, `NotRestoredReasonDetails`)가 통합되어 메인 프레임과 중첩 `<iframe>` 트리의 차단 원인을 구조화해 보고할 수 있게 되었으며 Chrome·Edge 125+에서 구현되었다(Safari·Firefox 미구현) [8][9][14]. 또한 Chrome은 과거 모바일 17%·데스크톱 7%의 히스토리 탐색이 `Cache-Control: no-store` 때문에 탈락하던 문제를 줄이기 위해 쿠키 변경 등 민감 조건 위반이 없을 때 `no-store` 페이지도 bfcache를 허용하는 변경을 2025년 3~4월 100% 배포했다 [7]. 아울러 Chrome은 `Permissions-Policy: unload=()` 도입과 기본 비활성화로 레거시 `unload` 차단을 제거하며 `pagehide`·`visibilitychange` 전환을 유도하고 있고 [10], 실무에서는 전방 `prerender`와 후방 bfcache를 결합하는 구성이 확산되고 있다 [4][5][6].

## 10. 다른 사람에게 설명하기
bfcache는 뒤로·앞으로 가기 시 페이지를 다시 파싱하지 않고 메모리에 동결해 둔 DOM과 JavaScript 힙 스냅샷을 즉시 복원하는 브라우저 최적화다 [1][3]. 복원 시 `load` 이벤트가 다시 발생하지 않으므로 `pageshow`의 `event.persisted`로 동적 상태와 노출 추적을 갱신하고, `pagehide`에서 공유 연결을 정리하며 `unload`를 제거해야 적중률이 올라간다 [1][3][4]. 전방 이동을 담당하는 `Speculation Rules`의 `prerender`와 결합하면 사이트 내 탐색 전반을 즉시 내비게이션으로 구성할 수 있다 [5][12].

스스로 확인할 질문:
1. `pageshow` 핸들러에서 `event.persisted`를 확인하지 않고 `DOMContentLoaded`에만 의존하면 어떤 실무 지표와 UI 상태가 깨지는가?
2. `IndexedDB` 미완료 트랜잭션이나 `BroadcastChannel`을 `pagehide`에서 닫지 않았을 때 브라우저가 bfcache를 차단하는 이유는 무엇인가?
3. 동일하게 `Cache-Control: no-store`가 설정된 페이지에 대해 Chrome, Firefox, Safari의 bfcache 동작은 어떻게 다른가?

## 핵심 낱말
- `bfcache` — 뒤로/앞으로 가기 시 DOM·JS 힙·실행 상태를 메모리에 동결했다가 즉시 복원하는 브라우저 캐시
- `PageTransitionEvent` — `pageshow`·`pagehide` 이벤트에서 bfcache 저장·복원 여부(`persisted`)를 전달하는 표준 이벤트 인터페이스
- `persisted` — `pageshow`에서는 bfcache 복원, `pagehide`에서는 bfcache 진입 여부를 뜻하는 불리언 속성
- `notRestoredReasons` — `PerformanceNavigationTiming`에서 프레임 트리별로 bfcache 차단 사유를 노출하는 진단 속성
- `freeze / resume` — 페이지가 동결 상태로 들어가거나 해제될 때 발생하는 Chromium 중심 Page Lifecycle 이벤트
- `Cache-Control: no-store` — HTTP 디스크 캐시를 금지하는 헤더로, 브라우저 엔진·보안 조건에 따라 bfcache 차단 또는 퇴거를 유발함
- `prerender` — 아직 방문하지 않은 다음 페이지를 백그라운드에서 미리 렌더링해 전방 내비게이션을 즉시화하는 Speculation Rules 기능 (다시)
- `activationStart` — `prerender` 페이지가 실제 화면으로 전환된 시각으로, bfcache의 `pageshow`와 대비되는 즉시 내비게이션 기준점 (다시)

## 참고 자료
1. [MDN Web Docs — PageTransitionEvent (pageshow · pagehide · persisted) Baseline](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGmkbmlqz3-mXyaYcoDeQtYMDpwXpHBoeeVEuXg0NzXxvcmga7_6zc03lEmj9B7b39GDyzrXLhR8z7C1FKl5fOmLFO-6rTH6cubEUX4My_H_zIJ8zbEPvvWOFhV-oiqoMBkQrvg5YWsKoAmuCNyPnTmxTn1CQ8w_DUxiw==)
2. [WHATWG HTML Living Standard — Session history & Document lifecycle](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHrUrQBTMJEvvxc6Qd5RQ2hawsX5OX0ePMNoBi2zrRCwOyXV529szwdNGWaMhptbGIG7x3LlxMkyGaEQMp7uiSFrJu8nsVNXYspl8u-KijnHRv1tMYhUaLL07gVfY12YFEtb6ezS9x29FjbD31NmIExkVM=)
3. [web.dev — Back/forward cache (bfcache)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHw06yqeo4LsJWfiQH52dLGze1eLa8pjyRrSw3sieyFs0Mqrb9aqIc3SFkYUYqus1TYCAOYJ4PDQv-GL2IrgKENGF_g2tw0To19f1AxFwsc5k102_k8vA==)
4. [web.dev — Yahoo! JAPAN News bfcache case study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQENKwtVZfHxY4g7lqI3iBAqEvftrKWPqtkCK3eNqBhHMJli-55ckq7WRc6BtJAK-Mm23IBwPzKilBl1j1f_a7_1Zq6GEMvTe9L8Zb6B2ym4lY1ltpeiplWAL5iSYv5xuNC0CeJ8ej2vIl8h)
5. [web.dev — The Times of India (bfcache + Speculation Rules) case study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGBTLiuJZ7FpOYGsnZMMYaeCWSyXQCXGxoeRMSFv0UWRPmVsjJaH0Ma2RfHivsILNLbJT_T8qcMyJb_9SDEEXP8lPGk3Pc_W4E7WhlLJ3SfETLL-4MDSCky4_nEz76ywK_Cna8tf1ITdHg3QqUMJSb1dNE3MMSipp3fDA==)
6. [web.dev — Monrif (bfcache + Speculation Rules prerender) case study](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG0NxurSGkkoJn5UXidgMBaGziiUIzmLu5AmIFP12ZzDMpMJSOTOdx6RrTRNHDLcBlwvclu2xE45bISJy3VHdkfBD9nw9McNsCSu7pLtdpKoVKfrB919TxURjwSFg==)
7. [Chrome for Developers — Cache-Control: no-store and bfcache (2025 rollout)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEjcRGIlKu7QMDdwB74Ow8TQZ7TmI_oRUM5ljThFJc5ZcyXQ9WAyeu_vNbiJFnptnD5n2bU8FOjvRrw7VaN3xs-dSQRVBUvgGafDVEyFElcEE5cEcXonjJE3YSfeiYoanXj1pNXfNr8lEQLQsJg7r_6Lw==)
8. [MDN Web Docs — PerformanceNavigationTiming.notRestoredReasons](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG02dM6HeanF7SnRSVP25Od3wsQnbk3_BWpmpWJebBzRRxWxedqOOzqpCul9uWai5Sv2b2X2BFKmxYz-m3zj9df6yow_LpkAxRgxOXk9zwmFKsWwr2cefsQy0IRloO0MUyIdltbamCWAA5umP0TrJ9vHgs0KYxF8Gpt)
9. [Can I Use — PerformanceNavigationTiming: notRestoredReasons](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGaQurdCXoQLQy4-6mt7NrcgqiuFk9TJU7jMoRu2R2fOPPR5CBqjj4Un5H3PlD9_fKgVvNzuMx_LujJYq-J_lCVAPd0AdDjVBSko6ERL-mdE6EI_e5DPcQQi2m1MIfnNPl_SetYwRd1jDb0PnbTunGP1D_PHphpVvaMebfaoA43LA==)
10. [Chrome for Developers — Deprecating the unload event (Permissions-Policy)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE6hPpg-tXM4l0H0JPx3P7BgoDw6CUejb7FH80CJDVS6dkB577wbKE-mk5o9r8V4ulEwgqj_TFV1eGVaIU87WIaEN7wXUyh04AJK39jSQa5a4hFb1H0C18L9P9YubALEhwDk2JrALH85GQvRaNYAryUTGUlfVDmaQ==)
11. [MDN Web Docs — Mozilla Gecko bfcache blocking conditions](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFTKfFURs8UTesc5mFjcX0tc-gXdHLGIJKFeEaTqpTlQRx9OcS6US91Q0jMh5O080l7HnQ3qwhidOpoaV6gPdmE03a9BKqjhJUlJitxyfur2lM6b87_oG2_gtrNNt8-DIx3z1EAh5QvyNMr5yN4DDzmo10SPYUbcd7MePfgt51kKTIdFXXpUFuyHi4nnQYtNeL1Ig6Gqg==)
12. [web.dev — Speculation Rules prerender & activationStart](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGPLxL2SPuEQpFpOGYAxGYPYKkgT2bo0pezDpS4AKo4B1cpkOp6T1OQklP4Isu-mMKvZ-W83cj_7lTXRq6nAt4P7miSOWboelRGMXyAe3MooKYAT2srYroCWhf7EpUpzg==)
13. [Can I Use — Page Lifecycle API (freeze, resume, wasDiscarded)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGZhsVUc7p3773UvaDRN8GHAV5TpwMdGUKY2eWxW9GIoXFCSnByCY8QuVyjnccg8yBjT3rEqh8wnLJEwCWCc-s4h_yezsh-WC6Likcs5Ipmp8QpDdceau86-5WfAEukCof1VTaJEfqwiIFjZDzVjxab6HvltonYY99nIXyAjqKn4F6CDc7PiYX6LF-cajH9Ja4wN_5r404FpwM7tRYEgUnaqdst9zvLSF8sRA==)
14. [W3C / WICG — bfcache notRestoredReasons in WHATWG HTML](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE8D18-cxkgvM6VKhhSHmc_Ta25kSFmeM_HIhkw4MUXFQ9usdUwe6qUrxNqkpoScJXXdN-CIo6cx0m4aYk7TiNpLOlcGl71pZssaHvna770RZEuA7pV_H3Hzt-jxLlksjxUyj4ZxNRV3vFtQHbUKA==)
조사: 2026-12-10

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
