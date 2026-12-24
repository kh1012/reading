# 261224 Promise.race 타임아웃과 레이스 래퍼

> 응답 지연과 무한 대기를 차단하는 ECMAScript 레이스 래퍼의 상태 잠금 원리, 타이머·참조 정리 규칙, 플랫폼 취소 경계를 정리한다. · 분야: 비동기 · 동시성 · Baseline: Widely available · 읽는 시간 약 8분

## 1. 구조도

비동기 응답이 지연되거나 영구 대기(pending) 상태에 머물 때, 표준 ECMAScript 수준에서 제한 시간 내 미완료 작업을 실패 처리하는 구조는 문제 상황, 접근법, 해결법의 3단계로 나뉜다. 아래 도식은 각 단계의 핵심 자료구조와 상태 변수를 함께 표시한다.

![문제 상황, 접근법, 해결법의 3단 흐름과 핵심 자료구조 및 상태 변수](assets/261224-race-three-stage.svg)

각 단계를 관통하는 자료구조와 상태 변수는 다음과 같다.

- 문제 상황: 정산되지 않는 `taskPromise` (`[[PromiseState]]: "pending"`), 취소 메서드가 없는 프로미스 인스턴스, 만료 뒤에도 이벤트 루프에 남는 `timeoutId`와 클로저, 누적되는 내부 reaction record [1][5][13][15].
- 접근법: `NewPromiseCapability`가 생성한 단일 결과 객체 `resultCapability`, `CreateResolvingFunctions`가 두 정산 함수의 렉시컬 환경에 공유하는 `alreadyResolved = { [[Value]]: false }`, 래퍼 클로저가 보유한 `timeoutId`, 마이크로태스크 큐에 적재되는 `PromiseReactionJob` [1][2].
- 해결법: `Promise.race()`의 최초 1회 정산 채택, `Promise.prototype.finally()`의 단일 `clearTimeout(timeoutId)` 정리 경로, 그리고 실제 I/O 중단을 위한 선택적 `AbortController`·`DisposableStack` 결합 [3][5][17][21].

## 2. 문제 상황

표준 ECMAScript의 `Promise`는 이미 시작된 비동기 작업의 미래 결과 값을 대리하는 Eager Value Proxy로 설계되어 표준 `.cancel()` 메서드를 제공하지 않는다 [15]. 하나의 `Promise` 참조를 여러 소비자가 공유할 때 한쪽이 파괴적으로 취소하면 다른 소비자의 실행 흐름이 깨지는 문제 등으로 TC39의 `proposal-cancelable-promises` 제안은 철회되었다 [15]. 이 설계 때문에 단순 `await`만으로 네트워크 응답이나 비동기 작업을 기다리면 업스트림이 응답하지 않을 때 호출 컨텍스트가 무기한 대기 상태에 빠진다.

문제를 피하려고 `Promise.race()`에 타임아웃 프로미스를 덧붙이는 패턴이 흔히 쓰이지만, 정리 규칙과 취소 경계를 빠뜨리면 세 가지 결함이 발생한다.

1. 타이머와 클로저 잔존: 본 작업이 제한 시간보다 먼저 이행되어도 `clearTimeout()`을 호출하지 않으면 남은 지연 시간 동안 타이머와 이를 감싼 렉시컬 환경(클로저)이 이벤트 루프에 그대로 남아 메모리와 실행 자원을 점유한다 [5][16].
2. 패배 작업의 미취소와 부작용 누적: 표준 `Promise.race()`는 먼저 정산된 결과만 채택할 뿐, 뒤처진 `fetch` 요청이나 DB 쿼리, LLM 스트리밍 호출 자체를 중단하지 않는다 [5][18]. 화면은 타임아웃 실패로 전환되어도 백그라운드에서 CPU·대역폭·소켓·토큰 과금과 민감 응답 수신이 계속 진행된다.
3. 장기 미정산 프로미스의 reaction record 누적: `ECMA-262`에는 프로미스에 등록된 핸들러를 분리(unsubscribe)하는 연산이 없다 [5]. 실증 사례인 `nodejs/node #17469`(2017)에서는 프로세스 종료 대기처럼 오래 정산되지 않는 프로미스를 루프마다 `Promise.race()`에 전달할 때 내부 reaction record가 계속 누적되어 힙 한도에 도달하는 메모리 누수가 보고되었다 [13]. 플랫폼 신호 합성에서도 비슷한 함정이 있다. `nodejs/node #57584`에서는 `AbortSignal.any()`로 생성한 의존 시그널의 콜백 클로저가 외부 객체와 `AbortController`를 참조하면서 순환 참조 사슬이 형성되어 가비지 컬렉터가 수거하지 못하는 누수가 확인되었다 [14].

여기에 호스트 오류 규격 불일치까지 겹친다. `Chrome 103`이 `AbortSignal.timeout()`을 최초 도입했을 당시 `fetch()`는 타임아웃 만료 시 `AbortError`로 거부되었으며, `Chrome 124`(2024년 4월)부터 명세대로 `TimeoutError` `DOMException`을 반환하도록 정렬되었다 [6][10][12]. 구형 환경을 고려하지 않으면 수동 취소와 시간 초과를 오류 이름으로 구분하지 못해 상태 처리와 재시도 분기가 오염된다.

## 3. 접근법

표준 ECMAScript 펀더멘탈만으로 최초 정산 1회만 채택하고 나머지를 차단하는 메커니즘은 `Promise.race()`의 내부 추상 연산에 이미 내장되어 있다 [1][2]. 직접 `let settled = false` 같은 가변 플래그를 중복 선언하지 않아도 언어 명세가 참조 동일성과 렉시컬 환경으로 단일 정산을 보장한다.

핵심 메커니즘은 세 단계로 동작한다.

1. 동기적 등록(`PerformPromiseRace`): `Promise.race(iterable)`은 먼저 `NewPromiseCapability`로 반환할 단일 결과 프로미스와 정산 함수 쌍 `resultCapability.[[Resolve]]`, `resultCapability.[[Reject]]`를 만든다 [1]. 이어서 `PerformPromiseRace`가 이터러블을 동기적으로 끝까지 순회하며 각 항목을 정규화한 뒤, 모든 입력 프로미스의 `.then()`에 동일한 `[[Resolve]]`와 `[[Reject]]` 함수 참조를 즉시 등록한다 [1].
2. 렉시컬 환경 기반 단일 잠금(`alreadyResolved`): `CreateResolvingFunctions`는 `{ [[Value]]: false }` 형태의 공유 가변 레코드 `alreadyResolved`를 하나 생성하고, `resolve`와 `reject` 두 클로저의 `[[AlreadyResolved]]` 내부 슬롯에 같은 객체 참조를 연결한다 [2]. 먼저 호출된 한쪽이 `[[Value]]`를 `true`로 변경하면 이후의 `resolve` 또는 `reject` 호출은 즉시 `undefined`를 반환하며 무시된다 [2].
3. 마이크로태스크 정산 전파(`PromiseReactionJob`): 입력 프로미스 중 어느 쪽이 정산되더라도 현재 실행 스택이 비워진 뒤 이벤트 루프의 마이크로태스크 큐에 적재된 `PromiseReactionJob`을 통해 결과 전파가 지연 실행된다 [1][5]. 따라서 가장 먼저 정산되어 반응 잡을 큐에 넣은 쪽이 최종 상태를 결정한다.

![CreateResolvingFunctions가 공유하는 alreadyResolved 레코드와 마이크로태스크 정산 경로](assets/261224-already-resolved-lock.svg)

호출 순서와 타이머 해제 시점은 아래 시퀀스 다이어그램과 같다. 여기서 `setTimeout`은 `ECMA-262`가 아니라 `WHATWG HTML` 타이머 명세에 속하는 호스트 API다 [9].

```diagram
종류: 시퀀스
[호출 스택]
[PerformPromiseRace]
[호스트 타이머]
[마이크로태스크 큐]
호출 스택 -> 호스트 타이머 : setTimeout 예약 후 timeoutId 보관
호출 스택 -> PerformPromiseRace : taskPromise 와 timeoutPromise 전달
PerformPromiseRace -> PerformPromiseRace : 동일 Resolve/Reject 참조를 .then()에 동기 등록
== taskPromise 가 먼저 이행된 경우 ==
마이크로태스크 큐 -> PerformPromiseRace : PromiseReactionJob 실행
PerformPromiseRace -> PerformPromiseRace : alreadyResolved 를 true 로 전환
마이크로태스크 큐 -> 호스트 타이머 : finally 에서 clearTimeout(timeoutId) 호출
== timeoutPromise 가 먼저 만료된 경우 ==
호스트 타이머 --> 마이크로태스크 큐 : 만료 콜백 실행 및 reject 호출
마이크로태스크 큐 -> PerformPromiseRace : alreadyResolved 를 true 로 전환
마이크로태스크 큐 -> 호스트 타이머 : finally 에서 clearTimeout(timeoutId) 호출
마이크로태스크 큐 --> PerformPromiseRace : 패배 프로미스의 후속 정산은 무시
```

`timeoutId`는 래퍼 함수의 렉시컬 환경에 보관하고, 비교나 분기 없이 `.finally()` 콜백에서 승패와 무관하게 한 번에 해제한다. 단, `Promise.race()`는 대기 중단까지만 담당한다. 실제 소켓·스트림·업스트림 LLM 호출을 끊으려면 `WHATWG DOM`의 `AbortController` 신호를 작업 함수에 전달하는 협력적 취소(cooperative cancellation) 경계를 맞대야 한다 [8][17][18].

## 4. 해결법

전체 보일러플레이트를 생략하고 판별, 상태 갱신, 잔여 자원 차단의 핵심 라인만 세 가지 패턴으로 발췌한다.

### 순수 ECMAScript 레이스 래퍼

가장 기본적인 형태는 `Promise.race()`로 단일 정산을 위임하고 `finally`에서 `clearTimeout()`으로 타이머와 클로저 참조를 해제하는 구조다 [1][3][5].

```js
function withTimeout(taskPromise, ms) {
  let timeoutId; // 승패와 무관하게 해제할 타이머 핸들
  const timeoutPromise = new Promise((_, reject) => {
    timeoutId = setTimeout(() => {
      reject(new Error(`Timeout after ${ms}ms`)); // 만료 시 거부 선점 시도
    }, ms);
  });

  // PerformPromiseRace가 두 프로미스에 동일 정산 함수 참조를 동기 등록
  return Promise.race([taskPromise, timeoutPromise]).finally(() => {
    clearTimeout(timeoutId); // 잔여 타이머와 클로저 참조 즉시 제거
  });
}
```

- `let timeoutId`와 `timeoutPromise`: `new Promise` 실행기(executor)는 동기적으로 실행되므로 `Promise.race()`가 호출되기 전에 `timeoutId`가 이미 할당된다. `taskPromise`가 이미 이행된 프로미스라도 `.then()` 반응 잡은 마이크로태스크로 지연되므로 `clearTimeout(timeoutId)`가 실행될 시점에 `timeoutId`는 항상 유효하다 [1][5].
- `Promise.race([taskPromise, timeoutPromise])`: 내부 `alreadyResolved` 레코드가 첫 정산 1회만 채택하고 이후 정산 호출을 차단한다 [1][2].
- `.finally(() => clearTimeout(timeoutId))`: 성공·거부 어느 쪽이 먼저 정산돼도 단일 정리 경로에서 타이머를 제거한다 [3][5].

### Promise.withResolvers()와 협력적 취소 결합

`ES2024`의 `Promise.withResolvers()`는 내부적으로 `NewPromiseCapability(C)`를 호출해 `{ promise, resolve, reject }` 객체를 반환한다 [4][20]. executor 클로저 밖에서 동일한 `resolve`/`reject` 참조를 보관할 수 있어 타임아웃, 수동 취소, 작업 정산 경로를 단일 진입점으로 통제하고 `AbortController`와 결합하기 쉽다 [4][20].

```js
function raceWithAbort(runTask, ms) {
  const { promise, resolve, reject } = Promise.withResolvers(); // 단일 capability
  const controller = new AbortController(); // 플랫폼 취소 경계

  const timeoutId = setTimeout(() => {
    const reason = new DOMException(`Timeout after ${ms}ms`, 'TimeoutError');
    reject(reason); // 리스너 예외와 무관하게 정산 잠금을 먼저 실행
    controller.abort(reason); // 하위 I/O 작업에 협력적 취소 전파
  }, ms);

  try {
    Promise.resolve(runTask(controller.signal)).then(resolve, reject); // 동기 예외 포착
  } catch (error) {
    reject(error);
  }

  return promise.finally(() => {
    clearTimeout(timeoutId); // 모든 경로에서 잔여 타이머 해제
  });
}
```

- `Promise.withResolvers()`: `resolve`와 `reject`를 별도 변수로 끌어올리는 보일러플레이트 없이 단일 `alreadyResolved` 잠금 쌍을 확보한다 [2][4][20].
- `reject(reason)` 이후 `controller.abort(reason)`: 만료 콜백에서 `reject(reason)`을 먼저 호출하면 `'abort'` 이벤트 리스너 내부에서 동기 예외가 발생해도 반환 프로미스는 의도한 `TimeoutError` 사유로 먼저 정산된다 [8].
- `try ... catch`: `runTask(controller.signal)`이 프로미스를 반환하기 전에 동기 예외를 던져도 `reject(error)`로 전환되며, `promise.finally()`가 동일하게 `clearTimeout(timeoutId)`를 수행한다.

### DisposableStack 기반 결정론적 정리

`TC39 Explicit Resource Management`(`using`, `DisposableStack`)는 Stage 4에 도달해 `Chrome·Edge 134`, `Firefox 141`, `Safari 27.3`에서 지원된다 [21][22]. `setTimeout`과 `AbortController`는 기본 `Symbol.dispose`를 구현하지 않으므로 `stack.defer()`와 `stack.adopt()`로 블록 스코프 종료 시점의 정리를 연결한다 [21].

```js
async function runWithDisposableTimeout(runTask, ms) {
  using stack = new DisposableStack(); // 스코프 종료 시 LIFO 순서로 정리
  let finished = false; // 정상 완료 시 불필요한 abort 방지
  const controller = stack.adopt(new AbortController(), (c) => {
    if (!finished) c.abort(); // 미완료 이탈 시에만 하위 작업 취소
  });
  const timeoutId = setTimeout(() => {
    controller.abort(new DOMException(`Timeout after ${ms}ms`, 'TimeoutError'));
  }, ms);
  stack.defer(() => clearTimeout(timeoutId)); // 가장 먼저 타이머 해제

  const result = await runTask(controller.signal);
  finished = true;
  return result;
}
```

- `stack.defer(() => clearTimeout(timeoutId))`: LIFO(후입선출) 순서로 실행되므로 블록 이탈 직후 `clearTimeout`이 가장 먼저 호출된다 [21].
- `if (!finished) c.abort()`: 정상 완료되어 `result`를 반환할 때는 `controller.abort()`를 호출하지 않고, 예외나 타임아웃으로 이탈할 때만 취소 신호를 보낸다.

## 5. 제어 흐름·경계 조건

성공, 예외, 타임아웃, 패배 프로미스의 지연 정산이 각각 어떤 경로로 흘러가며 부작용을 차단하는지 흐름도로 정리한다.

```diagram
@align center
[정산 도달] 조건
  먼저 정산된 쪽만
  alreadyResolved를 true로 전환
[작업 성공]
  이행 값 유지
[작업 거부]
  거부 사유 유지
[타임아웃 만료]
  TimeoutError 거부
  abort() 호출(결합 시)
[finally 실행]
  clearTimeout(timeoutId)
  예외 없으면 결과 통과
[후속 정산 무시]
  undefined 반환
  unhandledrejection 미발생
정산 도달 -> 작업 성공 : 이행 선점
정산 도달 -> 작업 거부 : 거부 선점
정산 도달 -> 타임아웃 만료 : 시간 초과 선점
작업 성공 -> finally 실행 : ThenFinally
작업 거부 -> finally 실행 : CatchFinally
타임아웃 만료 -> finally 실행 : CatchFinally
타임아웃 만료 -> 후속 정산 무시 : 패배 프로미스 뒤늦은 정산
```

실무에서 반드시 확인해야 하는 경계 조건은 여섯 가지다.

- `Promise.prototype.finally()`의 통과 규칙과 예외 덮어쓰기: `ECMA-262`에서 `finally(onFinally)`는 내부적으로 `ThenFinally`와 `CatchFinally`를 생성해 인자 없이 `onFinally`를 실행하고, `onFinally`가 예외를 던지거나 거부된 프로미스를 반환하지 않는 한 원래 이행 값이나 거부 사유를 그대로 통과시킨다 [3]. 반대로 정리 콜백 내부에서 예외가 발생하면 기존 결과를 덮어쓰므로 `clearTimeout()` 같은 정리 코드는 예외가 발생하지 않도록 단순하게 유지해야 한다 [3].
- 패배 프로미스의 `unhandledrejection` 차단: `PerformPromiseRace`가 모든 입력 프로미스에 내부 거부 핸들러를 동기적으로 부착하기 때문에, 승자가 결정된 뒤 패배 프로미스가 늦게 거부되어도 `unhandledrejection` 이벤트는 발생하지 않는다 [1][5].
- 빈 이터러블과 영구 pending: `Promise.race([])`처럼 빈 이터러블을 넘기거나 모든 입력 프로미스가 영원히 정산되지 않으면 반환 프로미스는 영구 `pending` 상태에 머문다 [1][5].
- 타이머 정밀도 한계: `setTimeout`은 `ECMA-262`가 아닌 `WHATWG HTML` 타이머 명세에 속한다 [9]. 중첩 타이머가 5회를 넘으면 최소 지연이 4ms로 강제(클램핑)되며, 메인 스레드 블로킹이나 백그라운드 탭 스로틀링 때문에 밀리초 단위의 정확한 만료 시각은 보장되지 않는다 [9].
- 스트림 잠금과 취소 경계: `fetch()` 응답을 `ReadableStream`으로 소비하다 중단할 때는 `AbortSignal`로 요청을 끊는 동시에 `reader.cancel()`을 호출하고 `finally` 블록에서 `reader.releaseLock()`으로 스트림 소비 루프와 잠금을 해제해야 한다.
- 장기 참조 누수와 과금·개인정보 위험: 수명이 긴 미정산 프로미스를 반복해서 레이스하면 reaction record가 해제되지 않고 쌓인다 [5][13]. 마찬가지로 `AbortSignal.any()`를 수명이 긴 전역 신호와 반복 합성하면 단명 의존 시그널이 GC되지 못해 메모리가 증가할 수 있다 [7][14]. 또한 LLM 스트리밍 호출에서 업스트림 요청을 실제로 `abort`하지 않으면 화면이 실패 처리된 뒤에도 토큰 과금과 민감 응답 수신이 계속된다 [18].

## 6. 대안 비교

동일한 비동기 제어 영역에 속하지만 역할과 취소 범위, 비용이 다른 표준 접근법을 비교한다.

| 방법 | 역할·정산 규칙 | 실제 I/O 취소 | 핵심 한계·주의점 |
| --- | --- | --- | --- |
| `Promise.race()` + 타이머 | 최초 정산 1회(이행·거부 무관) 채택 [1][5] | 불가(대기만 중단) [5] | `clearTimeout` 누락 시 타이머 잔존, 장기 프로미스 반복 시 reaction record 누수 [13][16] |
| `Promise.any()` | 최초 이행 1회 채택, 모두 거부 시 `AggregateError` | 불가 | 초반 거부를 무시하므로 시간 초과 즉시 실패 규칙에 부적합 |
| `Promise.allSettled()` | 단락 평가 없이 모든 프로미스 정산 대기 | 불가 | 응답 지연·무한 대기 차단 불가, 전체 결과 요약 전용 |
| `Promise.withResolvers()` + 타이머 | 단일 `NewPromiseCapability`로 상태 일원화 [4][20] | 선택적 결합 | 직접 `try...catch`, `clearTimeout`, `abort()` 순서 설계 필요 [4] |
| `AbortSignal.timeout()` | 지정 시간 후 `TimeoutError` 사유로 자동 취소 [6][8] | 가능(`fetch`, 스트림 등) | 구형 Chromium(103~123)은 `AbortError` 반환, `WHATWG DOM` 의존 [6][10][12] |
| `AbortSignal.any()` | 수동 취소 신호와 타임아웃 신호를 하나로 합성 [7] | 가능 | 장기 시그널·순환 참조 클로저 결합 시 누수 위험(`nodejs/node #57584`) [7][14] |
| `DisposableStack` (`using`) | 스코프 종료 시 LIFO 순서로 결정론적 정리 [21] | 결합 시 가능 | `Chrome·Edge 134`, `Firefox 141`, `Safari 27.3` 기준, 기본 `Symbol.dispose` 없음 [21][22] |

Baseline 현황을 보면 `Promise.race()`(ES2015, 2015년 7월), `AbortSignal.any()`(2024년 3월, `Chrome·Edge 116`, `Firefox 124`, `Safari 17.4`), `AbortSignal.timeout()`(2024년 4월, `Chrome·Edge 124`, `Firefox 100`, `Safari 16`)은 모두 주요 브라우저에서 널리 지원된다 [6][7][10][11]. 따라서 실제 네트워크나 스트림을 끊는 것이 목적이라면 순수 레이스 래퍼 대신 `AbortSignal.timeout()`과 `AbortController`를 우선 선택하는 것이 표준이다.

주요 오픈소스는 이 경계를 이미 추상화해 실무에 적용하고 있다.

- `sindresorhus/p-timeout`: 임의 프로미스를 타임아웃으로 감싸 `TimeoutError`를 던지면서 취소 훅·`AbortController` 연계로 최선의 정리를 수행한다 [16].
- `sindresorhus/ky`: `fetch` 기반 클라이언트에서 `AbortController`와 `clearTimeout()`을 결합해 시간 초과 시 실제 네트워크 요청을 중단하고 `TimeoutError`를 발생시킨다 [17].
- `TanStack Query`: 모든 `queryFn`에 `AbortSignal`을 주입해 컴포넌트 언마운트나 쿼리 무효화 시 진행 중인 요청을 즉시 취소해 대역폭과 서버 자원을 절약한다 [19].
- `Vercel AI SDK`(`streamText` / `generateText`): 단일 타임아웃의 한계를 넘어 `timeout: { totalMs, stepMs, firstChunkMs, chunkMs }`로 총 시간, 단계 시간, 첫 청크 지연, 청크 간 정체를 분리해 제어하고 `abortSignal`(`req.signal`, `AbortSignal.timeout()`)과 `onAbort` 훅으로 중단 상태를 정리한다 [18].

사용자 공간에서는 `ECMA-262` 프로미스에 없는 핸들러 분리(unsubscribe) 문제를 우회하기 위해 구독 해제 가능한 래퍼 패턴도 계속 사용된다. 정리하면, 언어 내부의 단일 정산 잠금에는 `Promise.race()`나 `Promise.withResolvers()`를 쓰고, 외부 I/O 중단과 스트리밍 단계별 시간 제어에는 `AbortController`·`AbortSignal.timeout()`·`DisposableStack` 계층을 명확히 분리해 결합하는 것이 현재 프론트엔드 실무의 기준선이다.

## 핵심 낱말

- `PerformPromiseRace` — `Promise.race()` 내부에서 이터러블을 동기 순회하며 모든 항목에 동일한 `resolve`/`reject` 참조를 부착하는 ECMA-262 추상 연산
- `alreadyResolved` — `resolve`와 `reject` 클로저가 공유해 첫 정산 이후의 중복 호출을 무시하게 잠그는 내부 boolean 레코드
- `PromiseReactionJob` — 프로미스 정산 시 마이크로태스크 큐에 적재되어 후속 반응 핸들러를 지연 실행하는 명세상 잡(Job)
- `unhandledrejection` — 거부 핸들러가 없는 프로미스가 거부될 때 발생하는 이벤트(`Promise.race` 패배 항목은 이미 핸들러가 부착되어 미발생)
- `clearTimeout` — 선승자가 결정된 즉시 잔여 타이머와 클로저 참조를 이벤트 루프에서 제거하는 정리 호출
- `AbortSignal.timeout()` — 지정 밀리초 후 `TimeoutError` 사유로 자동 취소되는 `AbortSignal`을 반환하는 표준 정적 메서드
- `TimeoutError` — 타임아웃 만료를 수동 취소(`AbortError`)와 구분하기 위해 `AbortSignal.timeout()`이 설정하는 표준 `DOMException` 이름
- `DisposableStack` — `Symbol.dispose`가 없는 `setTimeout`·`AbortController`를 `defer()`/`adopt()`로 묶어 스코프 종료 시 정리하는 명시적 리소스 컨테이너

## 참고 자료

1. [TC39 ECMA-262 — Promise.race / PerformPromiseRace](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHMGweol4gg0_zpid8qX5QEmf5cbeA-93eD7BUWgU0NFL1CSoQ52OwhAMZsiK_6EUSTgSB-uE61gLpKC-TCAzEImGLy_-vRcVMg_3PkhBvfHBU58Fz2r4I3cLxMGLdE5_l1-L-8gOsaxQllZlSyZ3mFNiAYdV5cfk=)
2. [TC39 ECMA-262 — CreateResolvingFunctions / alreadyResolved](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFql2b-RNEOxYMyzjKvn7NG6a_REj5IZ9sx5j4__Nj9EDkHb_Ws_uKt8ZIWGe0eqpIlJrieFlsa6UmJlWgUXnJvC4rcU4caGF5eGfU_4f76qHlWgv-gCSMhkqFbaN61yuUlYi7SyyuY)
3. [TC39 ECMA-262 — Promise.prototype.finally (ThenFinally / CatchFinally)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFeBb07Jb1uY_gy4T-i_m44jx_NozVlOT666mtGNzqjISXjEAsJl0-BdEnvJREdM8GwLTZ7vrVBk5cLFkrBKIKAtWfosJbDR0MKMbJ8Y0xRobYzkbHB4u-cTgUH1b-G)
4. [TC39 ECMA-262 — Promise.withResolvers / NewPromiseCapability](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGrJD4dbBTUjbc08x-_scxNeEeRQ8nfAwOcz-uD7S84dzA8VnIJ5-ggpOWVWZ7V9nnYBziX2uuq9qwjqlIF6jlRTpoytLAga4-3eh3kUDBots_qbVBAnPHXS0CSdWS9y5jNf1Jhr8dCS0aToElI8p-E_9yDWr7kP7k=)
5. [MDN Web Docs — Promise.race()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFdrqU_L9Fgpn60-HxU8fiOTJosxxwnyrc312VjmPkGj4BTyD69cJPbtmwko2qWbRwJHrLU9O21V_gNC9vyUhIx4U4CMOBLrQ4yFaqcsx7DpBli40GS8P6yXEataJRrKnv4tESsdrS10FVjLH0PwdbqbZT93phLyl3dOwiOl-1nNE33iUt6t1BfKhviz2GuHD7Xe8M=)
6. [MDN Web Docs — AbortSignal.timeout()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEm8WK8IvhOzaApiQMV-hXJz71_cXk1qAFUNcYlAEnbggKBWOqPdoRqJQFHf1AxYyh24TyE4_feHoEEGhPyTS5yRtJzEBnD4R29tLTyuCm5uEw6MiVJ4vY-6yXEataJRrKnv4tESsdrS10FVjLH0PwdbqbZT93phLyl3dOwiOl-1nNE33iUt6t1BfKhviz2GuHD7Xe8M=)
7. [MDN Web Docs — AbortSignal.any()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEQmfXDdlDXY4MR_MSosAULwcrfUPA23QT68qFd2Yr5Qtbo3ZsIRvD8TrgonaNfQaao9ju1a4R56kqH99FEys4KlVZWd0zZMDkAZn0gRyORqTfRR0sV6bChK5MBIQwL-j8ySezzD1tOwU2XgT72Sx5GwLCPxMygX8dW8SUS9w==)
8. [WHATWG DOM Standard — AbortSignal.timeout() & Abort Reason](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGuZB235E9GYIin8DkVkGvxK3qdUYBFQZQYYLSN7-5xE32IuRBvsaDuJp9Oo4etTBYbKU4C5mJR2-4JehnzAZ-Kgd22VTMQV74pMNxD5FK77tOU)
9. [WHATWG HTML Standard — Timers (setTimeout nested 4ms clamp)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGIw-TcEUnoyKOyELErlJNDeBE_e8E8Qu25Qrc8cbSjk3_-U59A4UgAWl1R9MdYkfRTC7PPUuIc3yDomNj56tWGoGLBzNkM9o55fQ5IJuCzPmboCMqTMTO2-fQhXWdrn6HNWUEKJayzBXEkW0xNdTrX_sfOUJKymb4)
10. [webstatus.dev — AbortSignal.timeout() Baseline 현황](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQETzwOGVpgghYdBw0b1ckPtQwXpaTGYD2isr0JIjA_XjHcg3qJlvNs1T0h0FJTe3JxCp9y0IXZrL1EQ895ARBuW9K-Kdl4FjZvHahaa5AV9-1lOyHGrLpY91umNk5pQJi1jqgJk81Kp5A==)
11. [webstatus.dev — AbortSignal.any() Baseline 현황](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEYgP1eqGyISzSWaWbFwoRFXnVpTqST_WeyA6BNYdsOjkwpJ7_Ck1WBVHNcbgao40rpLVjVE0EcumSdWZcMxBCIWwqSR9zTCoXvZFSI6ZnUjI1pM9LxWcnK4bcaCvP8WfV0iE_3)
12. [Chrome for Developers — AbortSignal.timeout() (Chrome 103)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEhQgXt1eCgpKY5bW_ASntHt6jAxYi5CIdjWMf8PyCZ5LQ4C4-qt3RFh_Si2hrcJ2pWDCBH1er6CesExU_ih3GkEij_k3JqWoGVJmSrK7H3K43kj0yMr1XgkQ8Yv3ohGBJfFEAwIM7WMjGSK2BpusE=)
13. [GitHub nodejs/node #17469 — Promise.race lead to memory leak](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEFeD6p-qyrf6FheI9uBNYt3sBsI5sM311nA5x-vqMc9ekzXqsg3rlR39gkPgdCf3IyJIddu3-N8y5j8cNZtkKV-5CaM_5r8_sQBms11UtBLNdxSaWtFbVrWjh9615MRNc=)
14. [GitHub nodejs/node #57584 — AbortSignal.any() 메모리 누수 이슈](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF-1NtwdfmNnHQC_Ve7cRZmBMM3qRWVlbJIPc_IoiI-he93SLAQgCAKGJAYq2z0NlcwIEqN5sf_-0PNtA3wkhnSlRCFN5AVlRaLcGD74G-l4Vr0PwmtxCu8og4c-pcs-xEB)
15. [GitHub tc39/proposal-cancelable-promises — 취소 가능한 프로미스 철회 논의](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGsDi32Xt1djhrOjx4gd_BdZKqfFprpW0bLM4YPjSIzAcbNtXSDWD2lQ7pUN4Un4lt3ue-T9mnRe7Larc_Wh3t9fuNBvYfm1Pj3DDIw2w2s5rOXRSsrHWDWgB00C-9A8qxCyiis=)
16. [GitHub sindresorhus/p-timeout — 프로미스 타임아웃 래퍼](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQElQYZBFVaJ9sIghf0yKhCxnvMKd8JCZktWWbNzeXPHU04Ea5Pm49VZ2EsxvadPpcPxveDXDFSnN3WK-jX_M8auvjCitqv4oUYDqBoRFCYGjQShsis60GUK-hkO3QOipA==)
17. [GitHub sindresorhus/ky — TimeoutError 및 AbortController 구현](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG0qJI7PI4TpGV0Yv4fI8Q-UsR7U7fpcJfz74s9GvufHnjw2rYhuaLsMi10YFBa9aTcL2M94N7mBM53txbRXstlvZtcMW2PrwHivkVZ0GdHITGRjNE7bKZJKtrsPz1llRvBE_FLDFiLiNe4vLcI18AsOar8Xg==)
18. [Vercel AI SDK — timeout (totalMs, stepMs, firstChunkMs, chunkMs) & abortSignal](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEJav6g_uU1KYPcvjxRReYmf73HJcIyuB_oH7bpdgBS4Pf88bJPT6na3BAHfjr497vXZ58vuhwJg9mRaZjoJddv-5CEdueAEMMlXqkdzCfRagl_vuz8o6gaI5A0RpZ65ZY2Pw==)
19. [TanStack Query — Query Cancellation (AbortSignal)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHXlX4isVAOweRu-grFLT9L4EdAWBAO34lBUlJMwsL6cx1aPO-7HE4h8LgrKuKSYzKroYZ9aVp2lCS6e7COJo3c6UQRsLo_psaC4gzhhBPWFt70ZrfU9NtPQDDj-_sSUeCmFdxCq3tD4vAAk2vDJoM8irsAaBCjNSzOmI9o0EzDW6x6QBKx0Q==)
20. [MDN Web Docs — Promise.withResolvers()](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFkdRPRBub1CT0P__HLJLviQBPhkkgD_H3nJ2e3g1XPg3te3FEbBFGXbgYICNkLDfyVLy9KnD3FyMxcx75JyUufqu4ML44qpzfOn7vjmNaAKuh4CIQCwGGu8G794fxVLXvF7skALmJl2xnSr5QR7yjN1NVldjPIDQ1m3YvMzkcdol0Bc3H0_3Ngz3Ig49RuSBLNb0XRoOEplUsOM1s=)
21. [V8 Blog — Explicit Resource Management (using, DisposableStack)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHnf-0CPWJNIVTsEtqi7o7rASGJxHMv-7vXG5aJewnBZINIvQ-UHIf1opf1dadwKQg0X5cXF3zB2l28pQ2e6sW0U_yX0u_O_YBAKervCncYoR4PDZZhTVkJOcCb-GGFVUxOpzslC-xrKIzdgu2EJzF)
22. [webstatus.dev — Explicit Resource Management 브라우저 호환 현황](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHcrdWZ9S0BF7x-7m_Ubxuqqka28Il6shciU0iLx1ALqez29zENr8RlxjlSIWVD6KmOuStUns0cvMqZL9JIh_iarHrDhVjPkhVSrJfYWVPdf_x-h16LG6Nnm7unN8ltvMDHC6lRqAxrvRMHjt88fGdmcw==)
조사: 2026-12-24

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
