# 261224 디바운스(Debounce)와 타이머 취소

> 대기 창 내 재호출마다 이전 타이머를 취소해 과다 이벤트 실행을 병합하는 클로저·이벤트 루프 제어 패턴 · 분야: 비동기 · 동시성 · Baseline: Widely available · 읽는 시간 약 8분

## 1. 왜 쓰는가

`input`, `keydown`, `pointermove`, `scroll`, `resize` 같은 고빈도 이벤트는 짧은 구간에 수십 번 연속 발사된다. 이벤트가 들어올 때마다 무거운 연산, DOM 변경, 네트워크 요청을 동기 또는 무조건 실행하면 메인 스레드 처리 시간이 누적되어 50ms를 초과하는 Long Task가 발생하고 INP(Interaction to Next Paint)가 악화된다 [9]. 네트워크 요청이 연속 발사되면 서버 부하가 커질 뿐 아니라, 먼저 보낸 요청의 응답이 뒤늦게 도착해 최신 상태를 덮어쓰는 순서 역전과 상태 오염 위험도 커진다.

이 문제를 해결하려고 도입된 패턴이 디바운스(Debounce)다. 2009년 3월 John Hann이 폼 필드를 빠르게 Tab 키로 이동할 때 XHR 요청이 연쇄 발사되어 서버와 UI가 마비되는 현상을 막기 위해, 물리적 전기 스위치의 접점 떨림(chattering) 제거 기법을 자바스크립트 타이머 취소 메서드로 옮기면서 웹 개발에 정착했다 [7][8]. 규칙은 단순하다. 지정한 대기 창(`wait`) 안에 같은 함수가 다시 호출되면 이전에 예약한 타이머를 취소하고 새 타이머를 다시 등록해, 입력 폭주가 멈춘 뒤 마지막 호출(또는 최초 호출) 1회만 실행한다 [3][5][8].

실무에서도 입력 처리 병목 제어의 효과는 수치로 확인된다. 커머스 플랫폼 Trendyol은 상품 목록의 입력·클릭 처리에서 장시간 메인 스레드 점유를 줄여 모바일 실사용자 INP(기존 963ms)를 50% 단축하고 검색 클릭률(CTR)을 1% 높였다 [14]. Taboola는 Long Animation Frames(LoAF) API의 `PerformanceScriptTiming` 데이터로 이벤트 핸들러 지연 원인을 추적·해소해 파트너 사이트 전반의 INP를 최대 36% 개선했다 [15]. 디바운스는 이 가운데 과다 호출 빈도 자체를 줄여 메인 스레드와 네트워크의 불필요한 중복 실행을 차단하는 1차 방어선 역할을 한다 [9].

## 2. 핵심 개념

디바운스를 언어와 브라우저 표준 수준에서 분해하면 문제 상황, 접근법, 해결법의 3단 구조로 정리된다. 핵심은 호출 간 공유해야 할 상태를 클로저의 렉시컬 환경에 유지하고, 실행 예약과 취소는 브라우저의 타이머 ID 맵에 위임하는 분리 설계다 [1][2].

![문제 상황, 접근법, 해결법 3단 구조도와 핵심 상태 변수](assets/261224-debounce-3step-architecture.svg)

ECMA-262 명세에서 실행 컨텍스트(Execution Context)는 현재 실행 중인 코드의 평가 상태를 추적한다. 식별자와 값의 바인딩은 `Environment Record`에 저장되며, 바깥 스코프를 가리키는 `[[OuterEnv]]` 참조와 함께 Lexical Environment를 이루어 스코프 체인을 형성한다 [2]. 함수 객체가 생성될 때는 생성 시점의 외부 `Environment Record` 참조가 내부 슬롯 `[[Environment]]`에 기록된다 [2][5]. 디바운스 팩토리 함수의 실행 컨텍스트가 콜 스택에서 제거된 뒤에도 반환된 래퍼 함수가 `timerId`, `lastArgs`, `lastThis` 상태 변수를 읽고 갱신할 수 있는 근거가 바로 이 `[[Environment]]` 기반 클로저다 [2][5].

브라우저 측 상태는 WHATWG HTML Living Standard의 Timers 규격이 관리한다. 각 전역 객체(`Window`, `WorkerGlobalScope`)는 양의 정수 ID를 고유 내부 핸들(`uniqueHandle`)에 매핑하는 공용 ID 맵을 유지하며, `setTimeout`과 `setInterval`이 같은 ID 풀을 공유한다 [1].

실행 시점은 호출 경계에 따라 나뉜다.
- `trailing edge`: 대기 창 내 연속 호출이 모두 멈춘 뒤 마지막 호출을 지연 실행한다 [3][8].
- `leading edge`: 대기 창이 비어 있을 때 들어온 최초 호출을 즉시 실행하고, 이어지는 대기 창 내 재호출은 타이머를 연장하며 추가 실행을 억제한다 [8].
- `maxWait`: `trailing edge`에서 이벤트가 대기 창보다 짧은 간격으로 끊임없이 유입되어 콜백이 영영 실행되지 못하는 기아(`starvation`)를 막기 위해, 첫 호출 이후 최대 지연 상한을 두고 실행을 강제 보장한다 [8].

![trailing edge, leading edge, maxWait 실행 타임라인 비교](assets/261224-debounce-timeline-edges.svg)

## 3. 동작 원리

디바운스 래퍼가 호출되고 대기 창 안에서 재호출된 뒤 최종 실행되기까지의 호출 차례는 다음과 같다.

```diagram
종류: 시퀀스
[입력 이벤트]
[디바운스 래퍼]
[타이머 맵]
[이벤트 루프]
== 1차 호출 (t = 0ms) ==
입력 이벤트 -> 디바운스 래퍼 : 호출(args1)
디바운스 래퍼 -> 디바운스 래퍼 : lastArgs와 lastThis 갱신
디바운스 래퍼 -> 타이머 맵 : setTimeout 등록(id 1, handle A)
== 대기 창 내 재호출 (t = 120ms) ==
입력 이벤트 -> 디바운스 래퍼 : 재호출(args2)
디바운스 래퍼 -> 타이머 맵 : clearTimeout(1)로 항목 제거
디바운스 래퍼 -> 디바운스 래퍼 : lastArgs를 args2로 덮어쓰기
디바운스 래퍼 -> 타이머 맵 : 새 setTimeout 등록(id 2, handle B)
== 대기 창 만료 (t = 320ms) ==
타이머 맵 --> 이벤트 루프 : uniqueHandle B 대조 후 태스크 적재
이벤트 루프 --> 디바운스 래퍼 : 콜 스택이 비면 콜백 실행
디바운스 래퍼 -> 디바운스 래퍼 : timerId와 참조 선초기화 후 apply 실행
```

1. **등록과 취소**: 재호출 시 `clearTimeout(timerId)`는 전역 객체의 타이머 ID 맵에서 해당 `id` 항목을 삭제한다. 초기 상태(`null` 또는 `undefined`)나 이미 만료된 ID를 넘겨도 명세상 예외 없이 무시된다 [1][4].
2. **핸들 대조와 태스크 큐 적재**: 지정한 지연 시간이 만료되면 브라우저는 타이머 ID 맵의 현재 값이 예약 당시 부여된 `uniqueHandle`과 일치하는지 검증한다 [1]. 숫자 ID가 재사용되더라도 이전 `uniqueHandle`과 다르면 실행이 차단된다 [1][4]. 검증을 통과한 콜백은 `timer task source`를 통해 태스크 큐에 적재된다 [1][6].
3. **이벤트 루프와 최소 지연**: `setTimeout`의 지연 값은 정확한 실행 시각이 아니라 태스크 큐 진입까지의 최소 대기 시간이다. 콜 스택이 완전히 비어야 이벤트 루프가 해당 매크로태스크를 꺼내 실행하므로, 메인 스레드가 다른 동기 작업으로 점유되어 있으면 실제 실행 시점은 대기 창보다 더 늦어진다 [3][6].
4. **예외 전파 단절과 상태 선초기화**: 타이머 콜백은 래퍼 호출부와 분리된 새 매크로태스크에서 실행된다. 따라서 콜백 내부에서 포착되지 않은 예외가 발생해도 래퍼를 호출한 쪽의 `try/catch`로 전파되지 않으며, 해당 태스크가 중단된 뒤 WHATWG HTML의 `report an exception` 알고리즘에 따라 전역 객체에 `ErrorEvent`(`error` 이벤트)가 발송된다 [1]. 만약 `func.apply(context, args)` 호출 뒤에 `timerId`나 `lastArgs`·`lastThis`를 정리하면, 예외 발생 시 정리 코드가 건너뛰어져 상태가 잠기거나 이전 이벤트 객체 참조가 남는다 [2][5].

```diagram
@align center
[만료 또는 flush]
  타이머 만료 또는 강제 실행
[상태 선초기화]
  args와 context 지역 복사
  timerId와 클로저 참조 null 처리
[콜백 실행] 조건
  func.apply(context, args) 호출
[정상 종료]
  클로저 참조 잔류 없음
[예외 발생]
  전역 ErrorEvent로 전파
  내부 상태 오염 차단

만료 또는 flush -> 상태 선초기화 : 실행 진입
상태 선초기화 -> 콜백 실행 : 상태 정리 완료
콜백 실행 -> 정상 종료 : 성공
콜백 실행 -> 예외 발생 : 예외 투척
```

실제 호출 직전에 지역 변수로 인자와 `this`를 옮기고 클로저 변수를 먼저 `null`로 초기화해야, 콜백 내부에서 예외가 던져지거나 콜백이 디바운스 래퍼를 다시 동기 호출하는 재진입(re-entrancy) 상황에서도 상태 머신이 오염되지 않는다 [2][5].

## 4. 기본 사용법

표준 ECMAScript와 WHATWG Timers만으로 `trailing`, `leading`, `maxWait`, `cancel`, `flush`를 모두 지원하는 구현은 다음과 같다.

```js
function debounce(func, wait, { leading = false, trailing = true, maxWait } = {}) {
  let timerId = null;
  let lastArgs = null;
  let lastThis = null;
  let lastInvokeTime = 0;
  const hasMaxWait = typeof maxWait === "number";

  function invoke(now) {
    const args = lastArgs;
    const context = lastThis;
    lastArgs = null;
    lastThis = null;
    lastInvokeTime = now;
    return func.apply(context, args);
  }

  function schedule(delay) {
    clearTimeout(timerId);
    timerId = setTimeout(onTimerExpire, delay);
  }

  function onTimerExpire() {
    const now = Date.now();
    timerId = null;
    if (trailing && lastArgs !== null) {
      invoke(now);
    } else {
      lastArgs = null;
      lastThis = null;
    }
  }

  function debounced(...args) {
    const now = Date.now();
    const isFirstCall = timerId === null;
    lastArgs = args;
    lastThis = this;

    if (isFirstCall && leading) {
      lastInvokeTime = now;
      schedule(wait);
      return invoke(now);
    }

    if (hasMaxWait) {
      if (isFirstCall) lastInvokeTime = now;
      const elapsed = now - lastInvokeTime;
      if (elapsed >= maxWait) {
        schedule(wait);
        return invoke(now);
      }
      schedule(Math.min(wait, maxWait - elapsed));
      return;
    }

    schedule(wait);
  }

  debounced.cancel = function cancel() {
    clearTimeout(timerId);
    timerId = null;
    lastArgs = null;
    lastThis = null;
    lastInvokeTime = 0;
  };

  debounced.flush = function flush() {
    if (timerId === null) return;
    clearTimeout(timerId);
    timerId = null;
    if (lastArgs !== null) {
      return invoke(Date.now());
    }
  };

  return debounced;
}

const syncLayout = debounce((width) => {
  console.log("layout width:", width);
}, 200, { maxWait: 600 });

syncLayout(1024);
syncLayout(1280);
syncLayout.flush();
syncLayout.cancel();
```

줄별 핵심 동작은 다음과 같다.
- `let timerId = null; ... const hasMaxWait = ...`: 팩토리 함수의 `Environment Record`에 타이머 ID, 최신 인자, 최신 `this` 수신자, 마지막 실행 시각을 저장한다 [2][5].
- `invoke(now)`: `func.apply(context, args)`를 부르기 전에 `lastArgs`와 `lastThis`를 지역 변수로 복사하고 클로저 참조를 즉시 `null`로 비운다. 콜백이 예외를 던지거나 재진입 호출을 일으켜도 이전 DOM·이벤트 객체가 잔류하지 않는다 [2][5].
- `schedule(delay)`: 대기 창 내 재호출이 들어올 때마다 기존 `timerId`를 `clearTimeout`으로 해제하고 새 `setTimeout` 핸들을 덮어쓴다 [1][3].
- `onTimerExpire()`: `timerId = null`을 먼저 기록해 활성 대기 창을 닫은 뒤, `trailing`이 켜져 있고 보류 중인 `lastArgs`가 남아 있을 때만 `invoke`를 실행한다. `leading` 실행 후 추가 재호출이 없었다면 `lastArgs`가 이미 `null`이므로 중복 실행되지 않는다.
- `debounced(...args)`: 최초 호출에서 `leading`이 활성화되어 있으면 즉시 실행하고 쿨다운 타이머를 건다. `maxWait`가 지정된 경우 경과 시간(`now - lastInvokeTime`)을 계산해 상한 도달 시 즉시 실행하거나 남은 시간(`maxWait - elapsed`)과 `wait` 중 짧은 값으로 예약해 기아를 차단한다 [8].
- `debounced.cancel()` / `debounced.flush()`: 화면 이탈이나 언마운트 시 예약 타이머와 포획된 참조를 폐기하고, 폼 제출 직전에는 대기 중인 최종 변경분을 즉시 반영한다.

## 5. 실무 예시

### 검색 자동완성 입력 분리와 요청 취소 (web.dev 패턴)

- **상황**: 검색창의 `input` 이벤트마다 목록 필터링과 API 호출을 함께 동기 실행하면 처리 시간이 50ms를 넘어 타이핑이 끊기고 INP가 악화된다 [9]. 또한 디바운스 대기 창이 끝난 뒤 첫 번째 `fetch`가 진행 중인 상태에서 사용자가 다시 입력해 두 번째 `fetch`를 보내면, 먼저 보낸 요청의 응답이 늦게 도착해 결과를 덮어쓸 수 있다.
- **코드**:

```js
const inputEl = document.querySelector("#search");
const previewEl = document.querySelector("#preview");
const listEl = document.querySelector("#results");

let activeController = null;

const fetchSuggestions = debounce(async (query) => {
  if (activeController) activeController.abort();
  activeController = new AbortController();

  try {
    const res = await fetch(`/api/suggest?q=${encodeURIComponent(query)}`, {
      signal: activeController.signal,
    });
    const items = await res.json();
    listEl.textContent = items.join(", ");
  } catch (err) {
    if (err.name !== "AbortError") throw err;
  }
}, 200);

inputEl.addEventListener("input", (event) => {
  const query = event.target.value;
  previewEl.textContent = query;
  fetchSuggestions(query);
});
```

- **결과**: 입력값 반영(`previewEl.textContent`)은 즉시 동기로 끝나 다음 페인트를 막지 않고, 무거운 네트워크 요청만 150~300ms 구간의 디바운스 콜백으로 분리된다 [9].
- **주의점**: `clearTimeout`은 예약된 타이머만 취소할 뿐 이미 발사된 `fetch`는 중단하지 못한다 [1][4]. 진행 중인 비동기 I/O를 중단하고 응답 순서 역전을 막으려면 `AbortController`나 시퀀스 카운터를 반드시 조합해야 한다.

### 경량 클로저와 AbortSignal 통합 (es-toolkit 실측 사례)

- **상황**: 기존 레거시 유틸리티(`lodash-es`)의 디바운스 구현은 다양한 호환 방어 코드와 독자적 `.cancel()` API 중심으로 설계되어 번들 크기와 호출 오버헤드가 컸다 [13].
- **코드**: 표준 `AbortSignal`을 디바운스 수명 주기에 직접 결합하면 컴포넌트 정리 시 타이머와 네트워크 요청을 하나의 신호로 닫을 수 있다.

```js
function debounceWithSignal(func, wait, { signal } = {}) {
  let timerId = null;
  let lastArgs = null;
  let lastThis = null;

  function clear() {
    clearTimeout(timerId);
    timerId = null;
    lastArgs = null;
    lastThis = null;
  }

  if (signal) {
    if (signal.aborted) return () => {};
    signal.addEventListener("abort", clear, { once: true });
  }

  return function debounced(...args) {
    if (signal?.aborted) return;
    lastArgs = args;
    lastThis = this;
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      const invokeArgs = lastArgs;
      const invokeThis = lastThis;
      timerId = null;
      lastArgs = null;
      lastThis = null;
      func.apply(invokeThis, invokeArgs);
    }, wait);
  };
}
```

- **결과**: 모던 유틸리티 `es-toolkit`은 레거시 방어 검사를 걷어내고 경량 클로저와 네이티브 `AbortSignal` 옵션을 통합해, `lodash-es` 대비 관련 번들 크기를 최대 95% 이상 줄이고 mitata 벤치마크 기준 실행 속도를 2~3배 개선했다 [13].
- **주의점**: `signal.addEventListener("abort", clear, { once: true })`처럼 1회성 등록을 사용하거나 수명 종료 시 리스너를 제거하지 않으면, 장수명 `AbortSignal`이 `clear` 클로저를 참조해 메모리가 회수되지 않는다.

### INP 병목 진단과 작업 분할 병행 (Trendyol · Taboola 사례)

- **상황**: 고빈도 입력의 호출 횟수를 디바운스로 줄이더라도, 최종 실행되는 콜백 1회가 50ms 이상 메인 스레드를 점유하면 사용자 상호작용 응답성은 여전히 나빠진다 [9].
- **사례와 수치**: Trendyol은 상품 목록 페이지의 입력·클릭 처리에서 장시간 메인 스레드 점유를 해소하기 위해 `scheduler.yield()` 기반 작업 분할을 적용해 모바일 실사용자 INP(기존 963ms)를 50% 단축하고 검색 클릭률(CTR)을 1% 끌어올렸다 [14]. Taboola는 Long Animation Frames(LoAF) API의 `PerformanceScriptTiming` 엔트리로 이벤트 핸들러와 스크립트 병목을 실사용자 환경에서 추적·개선해 파트너 사이트 전반의 INP를 최대 36% 줄였다 [15].
- **주의점**: 디바운스는 호출 빈도 제어 도구이지 긴 연산 자체를 짧게 만드는 도구가 아니다. LoAF의 `PerformanceScriptTiming`으로 50ms를 넘는 콜백 본체가 관측되면 작업 분할을 병행해야 한다 [9][14][15].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| ECMAScript 클로저(`[[Environment]]`)와 표준 타이머(`setTimeout`/`clearTimeout`)만으로 추가 의존성 없이 모든 브라우저·런타임에서 동작한다 [1][2]. | `trailing edge` 기본 동작은 마지막 이벤트 이후 `wait`만큼 실행이 지연되므로 즉각적 시각 피드백에 적용하면 UI가 둔하게 느껴진다 [8][9]. |
| 연속 입력·리사이즈·스크롤 폭주 시 중복 연산과 중복 요청을 마지막 1회(또는 최초 1회)로 병합해 메인 스레드 부하와 서버 비용을 줄인다 [7][9]. | 이벤트가 `wait` 이내 간격으로 끊임없이 유입되면 타이머가 계속 초기화되어 콜백이 실행되지 않는 기아(`starvation`)가 발생한다 [8]. |
| `cancel()`과 `flush()` 메서드를 부착해 화면 이탈 시 잔여 작업을 폐기하거나 폼 제출 직전 최종 변경분을 즉시 반영할 수 있다. | `setTimeout` 콜백은 별도 매크로태스크로 분리되므로 래퍼 호출부의 `try/catch`로 예외를 포착할 수 없고 동기 반환값 전달도 어렵다 [1][6]. |
| 최신 호출 기준으로 `lastThis`와 `lastArgs`를 덮어써 이벤트 발생 컨텍스트와 최종 입력값을 손실 없이 전달한다 [2][5]. | `clearTimeout`은 예약된 타이머만 취소하며 이미 실행 중인 비동기 I/O는 되돌리지 못하므로 `AbortController`나 시퀀스 카운터 조합이 필요하다 [1][4]. |

## 7. 한계와 함정

- **타이머 클램핑과 백그라운드 쓰로틀링**: WHATWG HTML 타이머 초기화 단계에서 현재 실행 중인 태스크의 `timer nesting level`이 5를 초과하고 요청 지연이 4ms 미만이면 지연 시간이 최소 4ms로 강제 보정(`clamping`)되며, 0 미만 값은 0으로 보정된다 [1][3]. 또한 Chrome 등 모던 브라우저는 백그라운드·숨김 탭의 타이머를 기본 1,000ms(1초) 단위로 제한하며, Chrome 88부터 도입된 Intensive Wake Up Throttling 조건(5분 이상 백그라운드 + 타이머 체인 깊이 5 이상 + 30초 이상 무음 + WebRTC 미사용)을 모두 만족하면 분당 1회(60,000ms)까지 지연된다 [3][10].
- **32비트 정수 오버플로**: 브라우저는 `setTimeout`의 지연 값을 32비트 부호 있는 정수로 저장한다. 최대 허용치인 `2,147,483,647ms`(2^31 - 1, 약 24.8일)를 초과하는 값을 전달하면 예외 없이 정수 오버플로가 발생해 타이머가 즉시 실행될 수 있다 [3].
- **예외 전파 단절과 메모리 누수**: 콜백 내부에서 발생한 미포착 예외는 호출부 `try/catch`를 통과하지 않고 전역 `ErrorEvent`로 이동한다 [1]. 또한 이벤트 핸들러가 전달한 `Event` 객체나 DOM 노드 참조가 `lastArgs`·`lastThis`에 담긴 채 실행 전 비워지지 않거나 컴포넌트 언마운트 시 `cancel()`이 누락되면 GC가 해당 객체를 회수하지 못해 메모리 누수와 해제 후 상태 갱신 버그가 생긴다 [2][5].
- **접근성과 UX 함정**: 키보드 입력 반영, 스크린 리더용 라이브 리전 알림, 실시간 폼 검증 피드백에 과도한 `wait`를 설정하면 사용자가 입력 누락이나 멈춤으로 오인한다. 사용자가 타이핑 직후 엔터나 제출 버튼을 누를 때 `flush()`를 호출하지 않으면 대기 중이던 마지막 입력이 저장되지 않고 유실된다.
- **보안 · 개인정보 고려**: 민감한 폼 입력값이나 인증 컨텍스트 객체가 `lastArgs` 클로저에 대기 창 동안 메모리에 남는다. 로그아웃이나 계정 전환 시 `cancel()` 또는 `AbortSignal`로 즉시 보류 타이머와 참조를 지우지 않으면 이전 세션의 입력값이 새 화면 상태에서 뒤늦게 전송될 위험이 있다.
- **네이티브 스케줄러 호환성**: 우선순위와 취소를 결합한 `scheduler.postTask`/`scheduler.yield`는 Safari 미지원(Limited availability)이므로 프로덕션 코드에서는 기능 탐지와 `setTimeout` 폴백이 필수다 [11].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| Debounce (`trailing` / `leading`) | 입력·리사이즈 폭주가 멈춘 뒤 최종 1회(또는 최초 1회)만 실행할 때 | 클로저 상태와 타이머 1개 유지 | 연속 입력 시 `starvation` 위험, 진행 중 I/O 취소 불가 [1][8] |
| Throttle | 무한 스크롤 위치 계산·포인터 추적처럼 일정 간격마다 최대 1회 샘플링할 때 | 마지막 실행 시각 비교와 선택적 타이머 1개 | 대기 창이 끝난 뒤 멈춘 시점의 정밀 반응보다 주기적 실행에 초점 [8] |
| `requestAnimationFrame` 쓰로틀 | 스크롤·레이아웃 연동 시각 업데이트를 화면 갱신 주기에 맞출 때 | 60Hz 약 16.6ms · 120Hz 약 8.3ms 주기에 동기화 | 시각 업데이트 외의 네트워크 요청 제어 용도에는 부적합 |
| `maxWait` 결합 디바운스 | 입력 종료 시 실행하되 연속 입력 중에도 일정 주기로 중간 갱신을 보장할 때 | `lastInvokeTime` 추적과 남은 상한 시간 계산 | `maxWait`를 `wait`와 같게 두고 `leading`·`trailing`을 켜면 쓰로틀과 동일해져 설계 의도가 겹침 [8] |
| `AbortController` + 시퀀스 카운터 | 이미 전송된 비동기 요청을 중단하거나 늦은 응답의 상태 덮어쓰기를 차단할 때 | 요청당 컨트롤러 또는 단조 증가 카운터 유지 | 이벤트 발사 빈도 자체를 줄이지 못하므로 디바운스와 병행 필요 |
| `IntersectionObserver` / `ResizeObserver` | 요소 가시성 노출이나 크기 변화를 감지할 때 | 브라우저 네이티브 비동기 관찰로 강제 리플로우 제거 | 키보드 입력·네트워크 검색 같은 일반 이벤트 빈도 제어는 대상 외 |
| `scheduler.postTask` / `scheduler.yield` | 우선순위 제어·`AbortSignal` 취소·긴 작업 분할로 INP를 개선할 때 | 태스크 우선순위 스케줄링과 청크 단위 양보 | Safari 미지원(Limited availability)으로 폴백 분기 필요 [11] |

**디바운스를 고르지 않는 경우**: 연속 이동 중 일정한 간격의 중간 좌표가 필요하면 Throttle을, 프레임 지터 없이 화면을 그려야 하면 `requestAnimationFrame`을, 스크롤·리사이즈 기반 요소 기하 측정이라면 과거처럼 디바운스 리스너에서 `getBoundingClientRect`를 호출하는 대신 `IntersectionObserver`나 `ResizeObserver`를 선택한다. 이미 전송된 비동기 응답의 순서 역전 방지에는 `AbortController`와 시퀀스 카운터를, 1회 실행 자체가 50ms를 넘는 긴 작업에는 `scheduler.yield()`를 적용한다 [9][11].

## 9. 대비와 새로운 시도

- **WICG Prioritized Task Scheduling API**: `scheduler.postTask({ delay, priority, signal })`와 `scheduler.yield()`는 단순 타이머 큐 대신 우선순위(`user-blocking`, `user-visible`, `background`), 지연 시간, `AbortSignal` 취소를 단일 표준 인터페이스로 통합한다. Chrome(94+/129+)에 이어 Firefox 142에서도 지원이 추가되었으나 Safari 미지원으로 아직 Limited availability 상태다 [11].
- **WICG Observable API (`EventTarget.prototype.when()`)**: DOM 이벤트를 선언적 비동기 스트림으로 다루는 표준 제안으로 Chromium에서 프로토타이핑과 명세 논의가 진행 중이다. 다만 코어 API 경량화 원칙에 따라 `debounce`·`throttle` 같은 시간 연산자는 초기 프리미티브에서 제외되어 후속 확장 또는 사용자 코드 영역으로 남아 있다 [12].
- **웹 표준 `AbortSignal` 통합 흐름**: `es-toolkit` 등 최근 유틸리티는 독자적 `.cancel()` 메서드 대신 표준 `AbortSignal`을 옵션으로 받아 `fetch`, `addEventListener`, 디바운스 타이머의 취소 수명 주기를 하나로 통일하고 있다 [13].
- **LoAF API와 `PerformanceScriptTiming` 기반 관측**: 기존 Long Tasks API를 넘어 어떤 이벤트 핸들러와 타이머 스크립트가 50ms 이상 프레임을 막았는지 실사용자 환경(RUM)에서 정밀 식별해, 디바운스와 작업 분할 대상을 데이터로 결정하는 실무 흐름이 자리잡고 있다 [15].

## 10. 다른 사람에게 설명하기

디바운스는 대기 창 안에 이벤트가 재호출될 때마다 클로저(`[[Environment]]`)에 보관한 이전 타이머를 `clearTimeout`으로 취소하고 새 타이머를 등록해 과다 호출로 인한 연산 누적과 Long Task를 1회로 병합하는 패턴이다 [2][3][9]. 브라우저는 전역 타이머 ID 맵의 `uniqueHandle`을 대조해 취소된 타이머의 오실행을 막고 만료 콜백을 `timer task source` 태스크 큐로 넘기며, 콜백 실행 직전에 `timerId`·`lastArgs`·`lastThis`를 먼저 비워야 예외 전파 단절로 인한 상태 오염과 메모리 누수를 차단할 수 있다 [1][2][5]. 연속 입력 기아를 막으려면 `maxWait`를 결합하고, 이미 발사된 비동기 요청의 순서 역전에는 `AbortController`나 시퀀스 카운터를, 1회 실행 자체가 무거운 작업에는 `scheduler.yield()`를 병행하는 것이 실무 기준이다 [8][11][14].

스스로 확인할 질문:
1. 대기 창 내 재호출로 `clearTimeout(timerId)`를 호출했는데도, 이미 발사된 `fetch` 응답이 최신 UI 상태를 덮어쓸 수 있는 이유는 무엇인가?
2. 타이머 만료 콜백에서 `func.apply(context, args)`를 실행하기 직전에 `timerId`와 `lastArgs`·`lastThis`를 먼저 `null`로 초기화하지 않으면 콜백 예외 시 어떤 문제가 발생하는가?
3. 연속 입력이 끊임없이 유입되는 상황에서 `trailing edge` 디바운스, `maxWait` 결합 디바운스, `requestAnimationFrame` 쓰로틀은 각각 어떤 조건에서 선택해야 하는가?

## 핵심 낱말

- `Environment Record` — ECMA-262에서 식별자와 값의 바인딩을 실제로 저장하는 스코프 저장소 구조체
- `[[Environment]]` — 함수 객체가 생성 시점의 외부 Environment Record 참조를 보관해 클로저를 성립시키는 내부 슬롯
- `timer task source` — WHATWG HTML 이벤트 루프에서 `setTimeout`·`setInterval` 만료 콜백이 대기하는 태스크 소스
- `uniqueHandle` — WHATWG 타이머 ID 맵이 숫자 ID 재사용 시 취소된 이전 타이머의 오실행을 막기 위해 대조하는 고유 핸들
- `clamping` — 중첩 깊이 5 초과 타이머를 최소 4ms로 보정하고 음수 지연을 0으로 제한하는 타이머 지연 제한 규칙
- `starvation` — 대기 창보다 짧은 간격으로 이벤트가 끊임없이 들어와 `trailing edge` 디바운스 콜백이 실행되지 못하는 현상
- `IntersectionObserver` — 스크롤 이벤트 디바운스 기반 기하 계산을 대체해 요소 가시성을 비동기 관찰하는 브라우저 API (다시)
- `PerformanceScriptTiming` — Long Animation Frames API에서 50ms 이상 프레임을 점유한 스크립트와 이벤트 핸들러 지연을 기록하는 엔트리 (다시)

## 참고 자료

1. [WHATWG HTML Living Standard — Timers](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers)
2. [TC39 ECMA-262 — Environment Records & Execution Contexts](https://tc39.es/ecma262/#sec-environment-records)
3. [MDN Web Docs — Window: setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout)
4. [MDN Web Docs — Window: clearTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/Window/clearTimeout)
5. [MDN Web Docs — Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
6. [MDN Web Docs — The event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
7. [John Hann — Debouncing Javascript Methods (2009)](https://unscriptable.com/2009/03/20/debouncing-javascript-methods/)
8. [CSS-Tricks — Debouncing and Throttling Explained Through Examples](https://css-tricks.com/debouncing-throttling-explained-examples/)
9. [web.dev — Optimize long tasks](https://web.dev/articles/optimize-long-tasks)
10. [Chrome for Developers — Heavy throttling of chained JS timers beginning in Chrome 88](https://developer.chrome.com/blog/timer-throttling-in-chrome-88)
11. [MDN Web Docs — Scheduler: postTask()](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/postTask)
12. [WICG — Observable API Specification](https://wicg.github.io/observable/)
13. [es-toolkit Reference — debounce](https://es-toolkit.dev/reference/function/debounce)
14. [web.dev — How Trendyol reduced INP by 50%](https://web.dev/articles/trendyol-inp)
15. [web.dev — How Taboola used LoAF to improve INP up to 36%](https://web.dev/case-studies/taboola-loaf)

조사: 2026-12-24

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
