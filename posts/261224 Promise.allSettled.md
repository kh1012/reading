# 261224 Promise.allSettled

> 일부 작업 실패가 전체 결과를 중단시키지 않도록 모든 프로미스의 이행 · 거부 결과를 입력 순서 배열의 상태 디스크립터로 분리 수집하는 표준 조합기 · 분야: 비동기 · 동시성 · Baseline: Widely available (2020년 7월) · 읽는 시간 약 6분

## 1. 구조도

`Promise.allSettled(iterable)`는 ES2020 이전 Bluebird(`.reflect()`), Q, RSVP, lodash 등 주요 라이브러리가 각기 구현하던 결과 수집 패턴을 표준화한 기능으로, 2019년 TC39 Stage 4를 거쳐 ES2020에 편입되었다 [4][6]. 2020년 7월 이후 Chrome 76, Edge 79, Firefox 71, Safari 13, Node.js 12.9.0+에서 별도 폴리필 없이 기본 지원되는 Baseline Widely available 표준이다 [1][4][5][6].

이 조합기는 문제 상황(단락 예외 전파), 접근법(인덱스 고정과 이중 가드 카운터), 해결법(상태 디스크립터 배열 반환)의 3단계로 동작한다. 각 단계가 다루는 핵심 자료구조와 상태 변수는 아래와 같다.

![Promise.allSettled 3단계 구조도와 핵심 상태 변수](assets/261224-allsettled-flow.svg)

```diagram
@align center
[문제 상황]
  Promise.all 첫 거부 즉시 단락
  .map(.catch) 2N 할당 및 혼재
[접근법]
  values 배열과 index 슬롯 고정
  remaining = 1 과 alreadyCalled 공유
[해결법]
  fulfilled / rejected 디스크립터
  remaining 0 시점에 resolve(values)
문제 상황 -> 접근법 : 실패 결과 유실 해결
접근법 -> 해결법 : 1회 기록 및 종료 확인
```

실무에서 사용자 프로필 · 설정 · 활동 로그처럼 독립적인 다중 작업을 병렬 집계하거나, 결제 · 웹훅 발송 같은 배치 작업에서 개별 실패 항목만 재시도 큐로 분리할 때 이 3단계 구조가 부분 장애 격리를 보장한다 [15]. 빌드 파이프라인에서 비핵심 라우트 하나의 오류가 전체 컴파일을 중단시키지 않도록 결과를 수집하는 경우에도 동일한 원리가 적용된다.

## 2. 문제 상황

표준 ECMAScript에서 여러 비동기 작업을 병렬 실행할 때 `Promise.allSettled`가 없으면 다음 네 가지 문제가 서로 다른 실행 시점에 발생한다.

1. **예외 전파 단락(fail-fast / short-circuit)**: `Promise.all`은 가장 먼저 거부(rejected)된 프로미스의 마이크로태스크가 실행 컨텍스트에 도달하는 즉시 반환 프로미스의 `reject`를 호출한다 [4]. 이때 아직 `pending` 상태인 나머지 작업의 성공 값과 이후 발생하는 추가 거부 사유는 반환 경로에서 제외된다 [4].
2. **완료 순서 역전**: 각 프로미스의 후속 처리기에서 완료 시점마다 `results.push(value)` 형태로 배열에 누적하면, 마이크로태스크 실행이 먼저 끝난 작업이 앞 인덱스를 차지한다. 그 결과 입력 이터러블의 위치와 출력 배열의 인덱스 대응이 깨진다.
3. **우회 패턴의 프로미스 누적과 스키마 오염**: ES2020 이전에는 `promises.map(p => p.catch(err => err))`로 거부를 일반 값으로 바꾸는 우회 패턴을 사용했다 [4][6]. 그러나 성공 값과 에러 객체가 하나의 평탄한 배열에 섞여 판별이 모호해지고, `{ ok: false, err }` 같은 별도 형식을 쓰더라도 팀마다 규격이 달라진다 [4][6]. 또한 항목마다 `.catch()`가 중간 래퍼 프로미스를 추가 생성해 프로미스 객체 할당량이 N개에서 약 2N개로 늘어나며, V8 Nursery GC 압력과 마이크로태스크 큐 엔트리 비용이 증가한다 [16].
4. **비표준 `thenable`의 중복 · 동기 호출 오염**: `.then` 메서드를 직접 구현한 `thenable` 객체가 `resolve`나 `reject` 콜백을 여러 번 호출하거나 순회 루프 도중 동기적으로 호출하면, 미완료 카운터가 이중 감소하거나 순회가 끝나기 전에 반환 프로미스가 이행되는 조기 이행(premature fulfillment)과 슬롯 덮어쓰기 오염이 발생한다 [2][10].

## 3. 접근법

ECMA-262 명세의 `PerformPromiseAllSettled` 추상 연산은 클로저, 렉시컬 환경, 참조 동일성, 마이크로태스크 순서를 조합해 위 네 가지 원인을 제거한다 [2]. 핵심 설계는 자료구조, 상태 갱신 기준, 비교 · 해제 시점의 세 축으로 나뉜다.

### 핵심 자료구조

- `values`: 입력 이터러블과 같은 순서로 결과 디스크립터를 보관할 리스트다 [2].
- `remainingElementsCount`: `{ [[Value]]: 1 }`로 초기화되는 단일 레코드 객체다 [2]. 모든 원소의 이행 · 거부 핸들러 클로저가 이 객체의 동일한 참조를 공유한다. 초기값을 `0`이 아닌 `1`로 두는 이유는 순회 루프 자체를 미완료 요소 1개로 계산해, 순회 도중 동기적 `resolve`가 발생하거나 빈 이터러블이 입력되어도 조기 이행이 일어나지 않게 하기 위해서다 [2].
- `index`: `0`부터 원소마다 `1`씩 증가하는 정수다 [2]. 각 원소의 핸들러 렉시컬 환경에 고정되어 완료 순서와 무관하게 원래 위치 슬롯에 접근한다.
- `alreadyCalled`: 원소마다 `{ [[Value]]: false }`로 새로 생성되는 불리언 레코드다 [2][10]. 같은 원소의 이행 핸들러와 거부 핸들러 함수 쌍이 이 레코드 참조 하나를 공유한다 [2][10].

### 상태 갱신 기준

순회 중 각 원소는 생성자의 `resolve` 메서드로 감싸진 뒤 `.then(onFulfilled, onRejected)`에 연결된다 [2]. 원소 하나를 연결할 때마다 `remainingElementsCount.[[Value]]`를 `1` 증가시킨다 [2]. 핸들러가 실행되면 가장 먼저 `alreadyCalled.[[Value]]`를 검사해 `true`이면 즉시 `undefined`를 반환하고, 최초 호출에서만 `true`로 변경한다 [2][10]. 그 뒤 `values[index]`에 성공이면 `{ status: "fulfilled", value }`, 실패이면 `{ status: "rejected", reason }` outcome descriptor를 정확히 한 번만 기록한다 [1][2]. `value`는 이행 시에만, `reason`은 거부 시에만 프로퍼티로 존재한다 [1].

### 비교 · 해제 시점

개별 핸들러가 기록을 마친 뒤 `remainingElementsCount.[[Value]]`를 `1` 감소시킨다 [2]. 이와 별도로 이터러블 순회가 모두 끝난 시점에 초기 기준값 `1`을 제거하기 위해 `remainingElementsCount.[[Value]]`를 `1` 감소시킨다 [2]. 두 지점 중 어느 곳에서든 값이 `=== 0`이 되는 단 한 시점에만 `CreateArrayFromList(values)`로 최종 배열을 생성하고 `resultCapability.[[Resolve]]`를 호출해 반환 프로미스를 이행한다 [2].

![alreadyCalled와 remainingElementsCount 이중 가드 참조 구조](assets/261224-allsettled-guards.svg)

```diagram
종류: 시퀀스
[호출부]
[PerformPromiseAllSettled]
[thenable]
[반환 Promise]
호출부 -> PerformPromiseAllSettled : iterable 전달
PerformPromiseAllSettled -> PerformPromiseAllSettled : remaining = 1 과 values = [] 초기화
== 순회 루프 진행 ==
PerformPromiseAllSettled -> thenable : 원소 0 연결 (remaining = 2)
thenable -> PerformPromiseAllSettled : 동기 resolve 1차 호출
PerformPromiseAllSettled -> PerformPromiseAllSettled : alreadyCalled 잠금 · values[0] 기록 · remaining = 1
thenable -> PerformPromiseAllSettled : 동기 resolve 2차 호출
PerformPromiseAllSettled -> PerformPromiseAllSettled : alreadyCalled true 확인 후 즉시 return
PerformPromiseAllSettled -> thenable : 원소 1 연결 (remaining = 2)
== 순회 루프 종료 ==
PerformPromiseAllSettled -> PerformPromiseAllSettled : 기준값 1 제거 (remaining = 1)
thenable --> PerformPromiseAllSettled : 원소 1 비동기 reject (마이크로태스크)
PerformPromiseAllSettled -> PerformPromiseAllSettled : values[1] 기록 · remaining = 0
PerformPromiseAllSettled --> 반환 Promise : resolve(values) 1회 호출
반환 Promise --> 호출부 : outcome descriptor 배열 전달
```

## 4. 해결법

전체 보일러플레이트를 제외하고, `PerformPromiseAllSettled`의 판별 · 갱신 · 차단 핵심 라인만 순수 ECMAScript로 발췌하면 다음과 같다 [2][10].

```js
const values = [];                        // 입력 인덱스 순서의 결과 슬롯
const remaining = { value: 1 };           // 순회 중 조기 이행 차단용 기준값 1
let index = 0;

for (const item of iterable) {
  const i = index++;                      // 블록 렉시컬 환경에 원소 인덱스 고정
  const alreadyCalled = { value: false }; // 이행 · 거부 핸들러 쌍의 공유 가드
  remaining.value += 1;

  const settle = (descriptor) => {
    if (alreadyCalled.value) return;      // 비표준 thenable 중복 · 교차 호출 차단
    alreadyCalled.value = true;
    values[i] = descriptor;               // 완료 순서가 아닌 입력 인덱스에 기록
    if (--remaining.value === 0) resolve(values);
  };

  Promise.resolve(item).then(
    (value) => settle({ status: "fulfilled", value }),
    (reason) => settle({ status: "rejected", reason })
  );
}

if (--remaining.value === 0) resolve(values); // 초기 기준값 1 제거 및 빈 이터러블 마감
```

- `const i = index++`: `for...of` 반복마다 새 블록 렉시컬 환경이 생성되어 각 `settle` 클로저가 고유한 `i` 값을 참조한다. 완료 시점이 역전되어도 `values[i]`는 항상 입력 위치를 가리킨다.
- `if (alreadyCalled.value) return; alreadyCalled.value = true;`: 동일 원소의 이행 · 거부 콜백이 공유하는 객체 참조로 2회차 이후의 호출을 즉시 차단해 카운터 이중 감소와 슬롯 덮어쓰기를 방지한다 [2][10].
- `if (--remaining.value === 0) resolve(values)`: 루프 내부 원소 하나가 동기적으로 완료되더라도 초기 기준값 `1` 덕분에 루프 종료 전에는 `0`에 도달하지 않는다 [2]. 루프 종료 직후의 마지막 감소가 기준값 `1`을 제거한다 [2].

엔진 네이티브 구현은 이 로직을 내부에서 직접 수행하므로 `Promise.all(arr.map(p => p.catch(...)))` 우회와 달리 중간 래퍼 프로미스를 만들지 않는다 [16]. 그 결과 프로미스 할당량이 N개 수준으로 유지되어 GC와 마이크로태스크 비용이 줄어든다 [16].

호출부는 반환된 배열에서 `status` 프로퍼티로 성공과 실패를 명시적으로 분리한다 [1].

```js
const results = await Promise.allSettled([
  Promise.resolve("profile"),
  Promise.reject(new Error("settings timeout")),
  Promise.resolve("logs")
]);

const fulfilled = results
  .filter((item) => item.status === "fulfilled")
  .map((item) => item.value);

const rejected = results
  .filter((item) => item.status === "rejected")
  .map((item) => item.reason);
```

- `item.status === "fulfilled"` 분기에서는 `item.value`만 수집한다 [1].
- `item.status === "rejected"` 분기에서는 `item.reason`을 별도 수집해 후속 오류 처리나 재시도로 넘긴다 [1][15].

## 5. 제어 흐름·경계 조건

1. **빈 이터러블 입력**: `for...of` 본문이 실행되지 않고 종료 시점의 감소에서 `remaining`이 `1`에서 `0`으로 내려가 즉시 `[]`로 이행된 Promise를 반환한다 [1][2]. 단, 호출부가 등록한 `.then` 콜백은 마이크로태스크 큐를 통해 비동기적으로 실행된다.
2. **이터러블 · 이터레이터 단계 예외(`IfAbruptRejectPromise`)**: `Promise.allSettled`는 진입 시 `this`가 객체인지 확인하고 `NewPromiseCapability(C)`를 실행한다 [2]. 이 두 단계의 실패는 동기 `TypeError`로 예외 전파된다 [2]. 이후 `GetIterator(iterable)`와 순회 `next()`에서 발생하는 abrupt completion(비이터러블 `TypeError`, `[Symbol.iterator]` 예외 등)은 `IfAbruptRejectPromise`가 포착해 동기 `throw` 대신 거부된 Promise로 변환해 반환한다 [2][3][18].
3. **호출 전 동기 예외**: `Promise.allSettled([fn1(), fn2()])`처럼 인자 배열 표현식을 평가하는 도중 동기 예외가 발생하면 `Promise.allSettled` 호출 전에 실행 컨텍스트가 중단되므로 포착되지 않는다. ES2025/TC39 Stage 4인 `Promise.try()`로 각 함수 호출을 감싸면 동기 예외도 거부된 Promise로 정규화된다 [8].
4. **미처리 거부 감지(`unhandledrejection`)**: 정상 경로에서는 이터러블 소비 시점에 모든 원소에 거부 핸들러가 즉시 연결되어 `unhandledrejection`이 발생하지 않는다 [1][14]. 그러나 프로미스를 먼저 생성해 두고 다음 마이크로태스크 턴 이후에 지연 전달하거나 이터러블이 늦게 생성되면, 엔진의 미처리 거부 감지 시점이 먼저 도래해 경고가 발생할 수 있다.
5. **무시 · 조용한 실패(silent failure)와 정보 노출 차단**: 개별 거부는 반환 배열의 데이터 객체 `{ status: "rejected", reason }`로 흡수된다 [1]. 호출부가 `status === "rejected"`를 명시적으로 확인하지 않으면 장애 신호가 호출부에 전달되지 않은 채 사라진다 [13][14]. 또한 `reason`에는 내부 상태나 스택 정보가 포함될 수 있으므로 외부로 반환하기 전에 필터링해야 한다.
6. **메모리 수명 · 클로저 참조 정리 · tail latency**: 모든 항목이 `settled` 상태가 될 때까지 `values` 배열이 N개의 디스크립터와 각 `value` · `reason` 참조를 계속 유지한다 [1][14][16]. 각 핸들러 클로저가 큰 외부 변수를 렉시컬 환경에 캡처하면 배치 전체가 끝날 때까지 GC 대상이 되지 않는다. 동시 실행 수(concurrency) 상한도 없고 가장 느린 프로미스 하나에 전체 완료가 차단되므로(tail latency) [13][14], 대량 입력은 분할 실행 후 완료된 결과 배열 참조를 해제하고 필요 시 `Promise.race` 타임아웃 프로미스로 개별 항목을 감싸 조합한다.

## 6. 대안 비교

표준 ECMAScript에서 여러 비동기 작업을 다루는 다른 접근과 `Promise.allSettled`의 역할 차이는 다음과 같다.

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| `Promise.allSettled` | 독립 작업의 성공 · 실패를 모두 보존해 분리 수집할 때 | 프로미스 N개와 결과 디스크립터 N개 할당 | 동시성 미제한, 가장 느린 항목까지 차단(tail latency), 검사 누락 시 silent failure |
| `Promise.all` | 모든 작업이 상호 의존해 1건 실패 시 전체를 무효화할 때 | 첫 거부 시 단락 평가, 디스크립터 생성 없음 | 실패 즉시 나머지 성공 값과 후속 거부 사유 유실 |
| `Promise.all(arr.map(p => p.catch(...)))` | ES2020 이전 런타임 우회 | 항목당 중간 래퍼 생성으로 약 2N 프로미스 할당, GC 부담 증가 | 성공 · 실패 스키마가 비표준이며 혼재 위험 |
| `Promise.any` (ES2021) | 가장 먼저 이행된 결과 1건만 필요할 때 | 최초 이행 시 즉시 반환 | 일부 거부 사유가 개별 결과로 남지 않음(전원 거부 시 `AggregateError`) |
| `Promise.race` | 가장 먼저 settle된 1건으로 결정하거나 타임아웃을 합성할 때 | 최초 settle 1건 시 즉시 반환 | 나머지 작업의 결과 · 거부를 수집하지 못함 |
| `for await...of` 순차 실행 | 동시성과 메모리 상한을 엄격히 제한하고 결과를 즉시 소비할 때 | 직렬 실행으로 추가 조합기 배열 불필요 | 전체 소요 시간이 각 작업 지연의 합으로 증가 |
| `Promise.allSettledKeyed` (Stage 3) | 배열 위치 대신 객체 키로 결과를 수집할 때 | 키 매핑 결과 객체 생성 | 아직 Stage 3 제안으로 런타임 기본 지원 여부 확인 필요 |

`Promise.allSettled`를 고르지 않는 경우는 명확하다. 하나라도 실패하면 전체 트랜잭션을 중단해야 하는 원자적 작업에는 `Promise.all`을, 최초 성공 1건으로 충분한 경우에는 `Promise.any`를 사용한다. 대량 이터러블을 그대로 넘기면 모든 작업이 즉시 동시 실행되어 하위 자원을 과부하(thundering herd)시키고 `values` 배열이 힙 메모리를 오래 점유하므로, 동시성 상한이 필요하면 `for await...of` 순차 처리나 분할 배치 실행으로 전환한다.

후속 표준 흐름에서도 이 한계를 보완하는 제안이 진행 중이다. TC39 Await Dictionary(`tc39/proposal-await-dictionary`, Stage 3)는 객체 키 그대로 `{ status, value | reason }`를 반환하는 `Promise.allSettledKeyed()`와 `Promise.allKeyed()`를 정의해 위치 기반 구조 분해 실수를 줄이며, `core-js`가 폴리필을 추적하고 `es-toolkit`이 사용자 공간 API(`allKeyed`)로 제공한다 [7][11][12]. 함께 Stage 4에 도달한 `Promise.try()`는 호출 전 동기 예외를 거부된 Promise로 통일하고 [8], `Promise.withResolvers()`는 `{ promise, resolve, reject }` 참조를 외부로 노출해 `Promise.race` 기반 타임아웃 래퍼나 커스텀 수집기 구현을 단순화한다 [9].

## 핵심 낱말

- `settled` — 프로미스가 pending을 벗어나 fulfilled 또는 rejected 중 하나로 확정된 상태
- `outcome descriptor` — 각 입력 프로미스의 결과 상태와 value 또는 reason을 담는 `{ status, value | reason }` 객체
- `fail-fast / short-circuit` — 첫 거부 시 즉시 전체를 거부해 나머지 작업을 기다리지 않는 `Promise.all`의 단락 동작
- `remainingElementsCount` — `PerformPromiseAllSettled`에서 미완료 원소 수를 추적하며 조기 이행 방지를 위해 1로 초기화되는 카운터 레코드
- `alreadyCalled` — 비표준 thenable의 중복 resolve/reject 호출로부터 `values[index]`와 카운터를 보호하는 원소별 공유 불리언 레코드
- `IfAbruptRejectPromise` — 동기 예외(abrupt completion)를 잡아 반환 프로미스의 reject로 변환하는 ECMA-262 추상 연산 매크로
- `thenable` — `.then` 메서드를 보유한 객체로, 중복 호출 · 동기 호출 등 경계 조건을 검증해야 하는 프로미스 유사체
- `silent failure` — 일부 실패가 데이터 객체로 흡수되면서 호출부가 검사하지 않을 경우 장애가 가려지는 현상

## 참고 자료

1. [MDN Web Docs — Promise.allSettled()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
2. [TC39 ECMA-262 — Promise.allSettled & PerformPromiseAllSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFBeOPNBX5OHVhY4EALDIwnrPetOOcMcp-5ES00F5v76IHhLeYh4OYuBCgHeB7TkNG_RXG39PAnDTSA813ZZLbTyu5kctxW6OTN82hubKXxsSu8A64-kdOlevjhDA0H9FSeRw==)
3. [TC39 ECMA-262 — IfAbruptRejectPromise](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF0oFqX3zixXGKZkAnViEqW7S7k3tSn80xRtdo8-yCNjtIWM-78KTm3kbjUvZMFzuIBmT3rWSkEPeEy36GKtkWTce9H24n1gckBg0VszB9oQWd5nFWCT76yEraMaCs6Y1y-mAfbtV6vU9Rl5gfT3azHHAwwwygwioY=)
4. [V8 Blog — Promise combinators](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH4-uQMdav4dk9rGQqlCn_VsKabzhVHwXETgRsO3mjztM9qLZ62BvidyXANsd_O2SS0qzOZ1dyzIU_0NXBUnxr3XtHpC8F4ipddUp4UcaQm7PMdsrBl-Tc1eQe1kOdzbDIv)
5. [Can I use — Promise.allSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF81_wcHj1io1Gb0HhrfvhSXU1h2F4IFE8hwjmQY5CtXYZnLKGQ9H2HOU5y7QR0uPGXo6tz3gZqlSw-28TzaBAutX6S-BE2Mgn5Vg_vXHHEMiP9ENojh-6crVMLgzW_20f2uI8y)
6. [GitHub — tc39/proposal-promise-allSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEQshyEaLDvdIniHUUPNLDPdeqp94-5Fw_Tnqb7uUdhvjg5e7s_jKd4K0FrJ6RNUR66pYXkNFB9OkGtyLr9OireSsgLT2L8beu0pSvuh4fdls4O7NgC3gmGVvqbD5KDjUG_gc6ExV5D_3w=)
7. [GitHub — tc39/proposal-await-dictionary](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEOk8-xsmxaItn7JEz0v1kdDgg_XJizbctQFHnu6wlgyYsxm5VeEP2tEOuQytz9S9w8kGk-GasGylWDsnq6YC5I1wfjszx1JRkMHuk4X_4XD4Xw8lTnK2QDWxa-ypVWC1v)
8. [TC39 — Promise.try proposal](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE5Cwr1Kq3TPZOJHdBVhZJ7L6Jq9n686mO_BWRZyZCVJ9bEJ02oy4JuPiQKDVFVjTCS22zw2fSbqFAmQv2hvwufq_38O12pCEFC2Pc64dFnJ2XXIGWeSGH2QGU=)
9. [GitHub — tc39/proposal-promise-with-resolvers](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF9SN2baYJuJOpozxgsX73rgrhwOrI-PHJSaml3WVQZoJeXnOd3amXilrKX6kDKxdkezfbghUHhyhkLxdKbCT6CEy_o1VyQ5_8mv0OIhJXBChFwftO5HDXvWR0i5S3mg_E_sew4x5HHkM4GIf8=)
10. [Test262 / GitHub — AlreadyCalled record guard in Promise.allSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEAI5CxTftnJLBv84egOllXcDW3Fz0UTdia0YQlfTHjy4RzaiR39DNhH74pPu1zzquR8YNShlr6fRNPQ8q8Yk75MVknNV1tkuwfvokEwLjtarOb80DhbBPs6xSt9xuF-OywbQ==)
11. [es-toolkit Docs — allKeyed](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHtm4l8dnMxHSjdA2xdhKW03Sbn5Ol8SphFOlRz85zIjr2hn25rLxUrcTniPsgv2y7vM6oWDzP8wxxJLeSd09fYSsYDet8EEQc6lHhojEO9qhZmUZhRWvJhNmvPjpzoc4ls1V04layt-O0HlA=)
12. [core-js — Await Dictionary (Promise.allKeyed / Promise.allSettledKeyed)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH5fj4UaTeqqeUv971OGrHY8d3AWzlEbLII3sCoTPC74SY7FkNsdgDOddGuHMHwZ-u1Zf3-oFaG8Y12l_L803FwOFE4cwvCxoSPUDulD4eGmwmQT0moW-5WusQIeRQGK675JmS7CwydL_4rPPeYA5mDBw==)
13. [LogRocket — Promise.allSettled pitfalls & tail latency](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGC_77zLjcSCnXFvULv95PYrVluPHDbLLkXTym9lG38nJD-TXggwKNL5hbCanB0ZyKhtzWIFFdmHGjRJ6Dpxh214iTOP1ixj0Oq3SYkXhGAiC9zQZlLNhUwYM3Z1JXZ8MaBUq-mIemyMpjJcb5IgiV86v6e)
14. [DEV Community — Batch processing, concurrency & memory pitfalls with Promise.allSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHFb9wGIEuGlPpJERLw6QlZO85L3QIlgliNA-oENovbQUVa_S7uFEce-Z21OO0tZR28asQeipLPy4ClPFC_Cc3gc7hc0tV4f4Sm06mjglKTbpC1pBO1KxQY2Xjx6j0uccpWeohaU2Rnz4-0-ODrhUKDdUloT00aL8pT6vQ79ZRgFhfV3vtpNzUyBEdKBqvrFYzE89WCDwmmtrY18q2FcI4grTZ9vudEyQ8BCBHoKucuxw==)
15. [Swizec Teller — Resilient batch operations with Promise.allSettled](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGhHa_Ckm6u536a9bUkbtrm24nMQ2Uft49Al6AQdOI3zxoTTMVGDjZfKigwwDbkxJUjO5gwcVM4T2Fb-fHaPwedL_nkAGxJtA2NjcT9Xqa0NZXGdIprqD1L8DcoUg8bXdfCvbjOJCd9hrM2uumFwtsRGyuIOynutEyF28KQnm7jAMNH4A==)
16. [Tunney.dev — Promise.allSettled vs Promise.all + .catch() overhead](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGjejiy14EWwzEi91QblfDfgMxYlDgprAYVAHtfjqjA-uEoE8Nb_iRh_p5b9XEdKCi3JGksTzn0TRVppgBGqV-3Ml5Wtd9NpDzYcnblWIil_DvEv-PHQbav3ZteMcf9ZLGORCMrAGSH)
17. [MDN Web Docs — Using promises (Concurrency)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
18. [MDN Web Docs — TypeError: 'x' is not iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/Not_iterable)

조사: 2026-12-24

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
