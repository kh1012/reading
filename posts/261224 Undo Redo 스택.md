# 261224 Undo/Redo 스택

> 과거(past)·미래(future) 두 LIFO 스택으로 현재 상태 포인터(present)를 이동해, 외부 의존성 없이 O(1) 되돌리기와 분기 정리를 보장하는 순수 ECMAScript 패턴 · 분야: 비동기 · 상태 · 데이터 흐름 · Baseline: 해당 없음(표준 ECMAScript 패턴) · 읽는 시간 약 5분

## 1. 구조도

Undo/Redo 스택은 상태 덮어쓰기와 이력 오염을 막기 위해 상태를 과거·현재·미래 세 영역으로 분리하는 자료구조다 [7]. 문제 상황에서 접근법, 해결법으로 이어지는 3단 흐름과 각 단계의 핵심 자료구조·상태 변수는 아래와 같다.

![Undo/Redo 스택 설계 3단 흐름](assets/261224-three-stage-flow-2.svg)

```text
[문제 상황] 단일 가변 변수 state 직접 덮어쓰기
  - 상태 변수: state (이전 참조 소실, 미래 분기 역전, 가변 오염, 예외 시 반쪽 갱신)
      |  (클로저 은닉 + 3영역 분리)
[접근법] past / present / future + limit + Object.is(SameValue) 가드
  - 자료구조: past: T[], present: T, future: T[], limit: number
      |  (끝단 LIFO O(1) push/pop + branch truncation)
[해결법] commit(updater) / undo() / redo() / clear()
  - 연산: commit(past.push -> 상한 절단 -> present 교체 -> future.length = 0)
         undo/redo(past.pop <-> future.push 대칭 이동)
```

Redux 공식 가이드의 `{ past, present, future }` 고차 리듀서 [7], 700바이트 미만으로 설계된 Zustand용 `charkour/zundo` 미들웨어 [10], Meta Lexical의 `HistoryExtension` [13]은 모두 이 3영역 분리를 기본 구조로 채택한다.

## 2. 문제 상황

상태 변경 이력을 별도 자료구조 없이 관리하면 다음 다섯 가지 오류가 정해진 시점에 발생한다.

- **이전 참조 소실(상태 덮어쓰기 직후)**: `state = next`처럼 단일 변수에 새 값을 대입하면 직전 상태 객체의 참조가 사라져 복원 경로가 없어진다.
- **순서 역전과 분기 혼선(Undo 후 새 변경 커밋)**: Undo로 `present`가 과거 시점을 가리킬 때 새 변경을 반영하면서 미래 배열을 비우지 않으면, 이전 미래 항목과 새 변경이 섞여 Redo 결과가 실제 입력 순서와 어긋난다 [7].
- **참조 동일성 오염(가변 객체 제자리 변이)**: `past`·`present`·`future`가 같은 객체 참조를 공유할 때 중첩 속성을 제자리에서 수정하면 과거 스냅샷 값까지 동시에 바뀐다. 표준 ECMAScript에는 깊은 불변 레코드·튜플 원시 타입이 없으며, 이를 제안한 TC39 `proposal-record-tuple`은 엔진 성능과 아키텍처 복잡도 등을 이유로 2025년 4월 14일 총회에서 공식 철회됐다 [19].
- **예외 중 반쪽 갱신(동기 계산 실패)**: 다음 상태를 계산하는 함수가 예외를 던지기 전에 `past`나 `future`를 먼저 변경하면 세 영역의 정합성이 깨져 이후 모든 Undo/Redo가 잘못된 상태를 반환한다.
- **O(n) 재정렬 비용과 메모리 누적(앞단 조작·무제한 보관)**: `shift()`/`unshift()`로 배열 앞단을 조작하면 매 연산마다 전체 요소 인덱스가 밀려 `O(n)` 비용이 발생한다 [1][5]. 또한 JavaScript의 mark-and-sweep GC는 도달 가능한 객체를 회수하지 않으므로, 클로저에 붙들린 배열에서 오래된 스냅샷을 제거하지 않으면 메모리가 `O(N × 상태 크기)`로 선형 증가한다 [3][4].

실무 도구인 `omnidan/redux-undo`(현재 아카이브됨)가 `limit`·`filter`·`groupBy`를 두고 [8], ProseMirror의 `prosemirror-history`가 기본 `depth` `100` [12], Lexical의 `HistoryExtension`이 FIFO 축출용 `maxDepth`(기본 `null`, 무제한) 옵션을 노출하는 이유도 누적과 오염을 구조적으로 차단하기 위해서다 [13].

## 3. 접근법

표준 ECMAScript만으로 이 다섯 문제를 통제하기 위해 클로저 은닉, 끝단 LIFO 고정, `SameValue` 비교, 지연 절단 네 가지 기준을 세운다.

![이중 스택 메모리 배치와 포인터 이동](assets/261224-dual-stack-ops.svg)

1. **클로저 렉시컬 환경으로 3영역 은닉**: 함수 선언 당시의 렉시컬 환경 안에 `past`·`present`·`future`를 유지하면 외부 코드가 배열 참조를 직접 변이할 수 없다 [3]. 파생 값 `canUndo`(`past.length > 0`)와 `canRedo`(`future.length > 0`)는 길이만 읽어 `O(1)`로 반환한다.
2. **배열 끝단(`length - 1`)을 Top으로 고정**: ECMA-262의 `Array.prototype.push()`와 `pop()`은 배열 끝단만 조작하므로 기존 인덱스를 이동하지 않는다 [1][5]. 두 스택 모두 끝단을 Top으로 통일하면 `undo()`와 `redo()`가 대칭 `O(1)`(분할 상환) 연산으로 동작한다 [1][5].
3. **비교 기준(`Object.is` / `SameValue`)**: `commit`에서는 `===` 대신 ECMA-262 추상 연산 `SameValue(x, y)`를 노출하는 `Object.is(present, next)`를 사용한다 [1][2]. `NaN`끼리는 `true`로 판별해 중복 엔트리를 막고, `+0`과 `-0`은 `false`로 구분해 부호 있는 0의 상태 변화를 유지한다 [2]. Redux 공식 가이드 역시 리듀서가 동일 참조(`present === newPresent`)를 반환할 때 스택을 건드리지 않고 기존 `state`를 반환해 무의미한 기록을 차단한다 [7].
4. **갱신·절단·해제 시점**: 새 변경이 예외 없이 계산되고 값 변화가 확인된 시점에만 `past.push(present)`, `present = next`, `future.length = 0`(branch truncation)을 수행한다 [7]. `past.length > limit`이면 앞단 항목을 잘라 GC 회수 대상으로 전환하고 [4], 외부 `updater`는 원본을 수정하지 않는 비변이 계약을 지켜야 한다. ES2023에서 도입된 `Array.prototype.toSpliced()`, `toReversed()`, `toSorted()`, `with()`는 원본 배열을 변이하지 않고 새 배열을 반환해 이 계약을 언어 수준에서 돕는다 [6].
5. **연속 입력 병합 기준**: 키 입력마다 스냅샷을 쌓으면 스택이 빠르게 포화된다. Meta Lexical은 기본 `delay` `300ms` [13], ProseMirror는 기본 `newGroupDelay` `500ms` [12], Yjs `Y.UndoManager`는 기본 `captureTimeout` `500ms`로 연속 변경을 하나의 엔트리로 병합(coalescing)한다 [15].

## 4. 해결법

외부 의존성과 보일러플레이트를 배제하고 판별·갱신·차단 핵심 라인만 담은 표준 ECMAScript 구현이다.

```js
function createHistory(initial, { limit = 50, isEqual = Object.is } = {}) {
  let past = [];        // Top = past[past.length - 1]
  let present = initial;
  let future = [];      // Top = future[future.length - 1]

  const commit = (updater) => {
    // 1) 예외 전파: updater가 throw하면 아래 스택 갱신은 실행되지 않음
    const next = typeof updater === "function" ? updater(present) : updater;
    // 2) 동일 값/참조 차단: Object.is로 NaN 중복 방지, +0/-0 구분
    if (isEqual(present, next)) return false;

    past.push(present);
    if (past.length > limit) past = past.slice(past.length - limit); // 상한 초과 참조 해제
    present = next;
    future.length = 0;  // 3) 새 분기 확정 시점에만 미래 스택 절단
    return true;
  };

  const undo = () => {
    if (past.length === 0) return false; // 빈 스택 경계 차단
    future.push(present);
    present = past.pop();                // 끝단 LIFO O(1) 이동
    return true;
  };

  const redo = () => {
    if (future.length === 0) return false;
    past.push(present);
    present = future.pop();
    return true;
  };

  const clear = () => { past = []; future = []; }; // GC 허용 및 잔존 데이터 해제
  return {
    commit, undo, redo, clear,
    get: () => present,
    canUndo: () => past.length > 0,
    canRedo: () => future.length > 0,
  };
}
```

- `past`·`present`·`future`를 반환 객체에 노출하지 않아 호출부가 배열 참조를 획득하거나 `push`/`splice`로 이력을 훼손할 수 없다 [3].
- `const next = ...`를 모든 스택 갱신보다 앞에 배치해 `updater` 예외 발생 시 원자적 무변경을 보장한다.
- `if (isEqual(present, next)) return false;`가 `future.length = 0;`보다 앞에 있으므로, Undo 직후 무변화 갱신이 들어와도 `future` 스택이 유지된다 [2][7].
- `past = past.slice(past.length - limit)`는 초과한 오래된 스냅샷의 참조를 끊어 mark-and-sweep GC가 회수하게 만든다 [4]. 배열을 제자리 수정하는 비변이 계약(`updater`에서 `toSpliced()`·전개 구문 사용)과 결합하면 참조 오염이 발생하지 않는다 [6].

## 5. 제어 흐름·경계 조건

`commit` 호출 시 정상 갱신, 동일 값 무시, 예외 전파 세 갈래가 내부 스택에 미치는 영향은 다음 순서대로 분기된다.

```diagram
종류: 시퀀스
[호출자]
[commit]
[updater]
[내부스택]
== 정상 커밋 ==
호출자 -> commit : commit(updater)
commit -> updater : updater(present)
updater --> commit : next 반환
commit -> commit : isEqual(present, next) == false
commit -> 내부스택 : past.push(present), 상한 절단
commit -> 내부스택 : present = next, future.length = 0
commit --> 호출자 : true
== 동일 값 무시 (Object.is) ==
호출자 -> commit : commit(updater)
commit -> updater : updater(present)
updater --> commit : 동일 참조 또는 NaN
commit -> commit : isEqual == true (조기 반환)
commit --> 호출자 : false (future 유지)
== 예외 전파 (반쪽 갱신 차단) ==
호출자 -> commit : commit(updater)
commit -> updater : updater(present)
updater --> commit : Error throw
commit --> 호출자 : 예외 그대로 전파 (스택 무변경)
```

경계 조건과 실무 운영 시 차단해야 할 부작용은 다음과 같다.

- **빈 스택 경계**: `past.length === 0`일 때 `undo()`, `future.length === 0`일 때 `redo()`는 아무 상태도 바꾸지 않고 `false`를 반환한다.
- **비정상 `limit` 방어**: 위 코드는 `limit >= 0`인 정수를 전제한다. 음수나 `NaN`이 유입되면 `slice` 범위가 의도와 달라지므로 생성 시점에 `Math.max(0, limit)` 등으로 정규화해야 한다.
- **부분 실패·비사용자 변경 차단**: tldraw의 `HistoryManager`는 실패·취소된 작업의 부작용을 `bail()`과 `squashToMark()`로 롤백하며, `'record'`(Redo 초기화)·`'record-preserveRedoStack'`(Redo 유지)·`'ignore'`(미기록) 세 모드로 보조 변경이 사용자 스택을 오염시키지 못하게 차단한다 [16]. Yjs `Y.UndoManager`는 `trackedOrigins` Set으로 로컬·원격 변경을 분리하고 `stopCapturing()`으로 병합 단위를 끊는다 [15].
- **얕은 비교와 불변성 한계**: `Object.is`는 얕은 참조/값 동일성만 검사하므로 내용이 같아도 새로 생성된 객체는 중복 엔트리로 쌓인다 [2]. `Object.freeze` 역시 중첩 객체 변이를 막지 못하며, 깊은 불변 원시 타입 제안(`proposal-record-tuple`)은 2025년 철회됐다 [19]. `zundo`는 `partialize`로 추적 필드를 좁히고 `equality`(shallow 등) 콜백으로 불필요한 스냅샷을 차단한다 [10].
- **메모리·민감 데이터 정리**: 클라이언트 메모리의 `past`·`future`에는 개인정보·토큰 등 이전 입력값이 남을 수 있다. 로그아웃·문서 전환·권한 해제 시 `clear()`로 두 배열 참조를 끊어 GC 회수를 허용해야 한다 [4].
- **접근성 피드백**: UI는 `canUndo()`·`canRedo()` 값으로 조작 가능 여부를 노출하고, 복원 결과와 `future` 절단 발생을 시각·스크린 리더 알림으로 전달해야 한다.

## 6. 대안 비교

동일한 상태 이력 문제를 다루는 대표 접근법과 역할 차이는 다음과 같다.

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| Undo/Redo 이중 스택 | 단일 사용자·표준 ECMAScript, 작은~중간 스냅샷 | `push`/`pop` O(1), 메모리 `O(N × 상태 크기)` | 가변 객체 오염 위험, 협업 충돌 미지원 |
| 단일 배열 + 인덱스 포인터 | 시각적 타임라인에서 임의 인덱스로 이동할 때 | `cursor` 증감 O(1), 분기 시 꼬리 절단 | `cursor + 1` 이후 구간 절단 관리 필요 |
| Command + 역연산(`Step.invert()`) | 대용량 문서·다중 사용자 편집(ProseMirror 등) [12] | 변경 연산 크기만큼 누적 | 모든 연산이 역변환 구현 필요, 비대칭 연산 취약 [18] |
| Patch/Delta(`produceWithPatches`) | 중첩 트리에서 구조적 공유가 필요할 때(Immer) [11] | 순·역 패치 저장, 복원 시 패치 적용 비용 | 라이브러리 의존성 추가 |
| Memento 패턴 | 객체 내부 구조를 은닉한 스냅샷 복원 | 스냅샷 복사 및 보관 비용 | 상한(`limit`) 없으면 메모리 증가 [17] |
| CRDT 선택적 Undo(`Y.UndoManager`) | 실시간 협업에서 로컬 변경만 되돌릴 때 [15] | `trackedOrigins` 추적 및 CRDT 오버헤드 | 순수 ECMAScript 범위 초과, 복잡도 상승 |

**이중 스택을 고르지 않는 경우**: 문서 크기가 커서 스냅샷 누적 비용을 감당하기 어렵다면 ProseMirror의 `Step.invert()` [12]나 Immer `produceWithPatches`의 구조적 공유 [11]로 전환한다. 다중 사용자 실시간 협업에서는 단순 스냅샷 복원이 다른 사용자의 편집을 덮어쓰므로, Undo 시점에 Redo 스택을(Redo 시점에 Undo 스택을) 동적으로 재작성하고 서버가 속성별 Last-Writer-Wins로 직렬화하는 Figma 방식 [14]이나 Yjs의 `trackedOrigins` 분리 [15]가 필요하다. 실무 생태계도 아카이브된 `omnidan/redux-undo` [8] 같은 전체 스냅샷 고차 리듀서에서 Immer 기반 `EskiMojo14/history-adapter` [7][9]와 700바이트 미만 경량 `zundo` [10]로 무게중심이 이동하고 있다.

## 핵심 낱말

- `Undo/Redo stack` — 과거(past)·미래(future) 두 LIFO 스택으로 현재 상태 포인터(present)를 오가는 이력 관리 구조
- `SameValue` — NaN끼리 같고 +0과 -0을 구분하는 ECMA-262 동일성 비교 알고리즘(Object.is로 노출)
- `lexical environment` — 클로저가 은닉된 이력 변수(past·present·future)를 수명 내내 유지하는 스코프 환경
- `structural sharing` — 변경되지 않은 하위 객체의 참조를 이전 스냅샷과 재사용해 메모리 복제를 줄이는 기법
- `coalescing` — 짧은 시간 창(delay·newGroupDelay) 안의 연속 입력을 단일 이력 엔트리로 묶는 규칙
- `history limit` — past 스택의 최대 길이를 제한해 오래된 참조를 FIFO로 축출하고 GC를 허용하는 상한
- `branch truncation` — Undo로 과거에 있을 때 새 변경이 커밋되면 future 스택을 비워 분기를 정리하는 연산
- `inverse patch` — 전체 스냅샷 대신 직전 상태로 되돌리는 역방향 변경 연산(Step.invert·inversePatches)

## 참고 자료

1. [ECMAScript® Language Specification (ECMA-262) — SameValue & Array.prototype](https://tc39.es/ecma262/)
2. [MDN Web Docs — Object.is()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is)
3. [MDN Web Docs — Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)
4. [MDN Web Docs — Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Memory_management)
5. [MDN Web Docs — Array.prototype.push()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
6. [MDN Web Docs — Array.prototype.toSpliced()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSpliced)
7. [Redux Official Documentation — Implementing Undo History](https://redux.js.org/usage/implementing-undo-history)
8. [GitHub — omnidan/redux-undo](https://github.com/omnidan/redux-undo)
9. [GitHub — EskiMojo14/history-adapter](https://github.com/EskiMojo14/history-adapter)
10. [GitHub — charkour/zundo](https://github.com/charkour/zundo)
11. [Immer Documentation — Patches](https://immerjs.github.io/immer/patches/)
12. [ProseMirror Reference Manual — prosemirror-history](https://prosemirror.net/docs/ref/#history)
13. [Lexical Official Documentation — History Extension](https://lexical.dev/docs/extensions/history)
14. [Figma Engineering Blog — How Figma's multiplayer technology works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)
15. [Yjs Documentation — UndoManager](https://docs.yjs.dev/api/undo-manager)
16. [tldraw Documentation — HistoryManager](https://tldraw.dev/reference/editor/HistoryManager)
17. [Refactoring.Guru — Memento Pattern](https://refactoring.guru/design-patterns/memento)
18. [Refactoring.Guru — Command Pattern](https://refactoring.guru/design-patterns/command)
19. [GitHub — tc39/proposal-record-tuple (Withdrawn Apr 2025)](https://github.com/tc39/proposal-record-tuple)

조사: 2026-12-24

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
