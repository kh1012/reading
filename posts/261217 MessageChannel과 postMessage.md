# 261217 MessageChannel과 postMessage

> 분리된 실행 컨텍스트 사이에 1:1 양방향 채널을 열고 Structured Clone 깊은 복사 또는 Transferable 제로카피로 데이터를 교환하는 WHATWG 표준 API · 분야: 비동기 · 상태 · 데이터 흐름 · Baseline: Widely available · 읽는 시간 약 8분

## 1. 왜 쓰는가

브라우저에서 메인 스레드, `iframe`, Web Worker, Service Worker는 서로 다른 실행 컨텍스트와 메모리 공간을 사용한다[1][2]. `MessageChannel`이 없으면 두 컨텍스트가 직접 통신할 수 있는 통로가 제한되어 세 가지 실무 문제가 발생한다.

첫째, `window.postMessage()`만 사용하면 모든 메시지가 수신 창의 전역 `window` `message` 이벤트 리스너 하나로 모인다[5]. 한 페이지에 여러 `iframe`, 서드파티 위젯, 플러그인이 동시에 동작할 때 어떤 송신자가 보낸 메시지인지 일일이 분기해야 하며, `targetOrigin` 지정이나 `event.origin` 검증이 빠지면 교차 출처 데이터 유출과 메시지 스푸핑 위험이 생긴다[5].

둘째, 메인 스레드와 무거운 연산을 분리할 때 중간 경유 비용이 커진다. Web Worker 두 개가 서로 데이터를 주고받거나 `iframe`이 Worker와 직접 통신하려면 메인 스레드를 거쳐 메시지를 중계해야 하므로, 이벤트 루프 홉이 늘어나고 메인 스레드의 사용자 입력·렌더링과 자원을 다툰다. 또한 `setTimeout(..., 0)`으로 긴 작업을 쪼개어 메인 스레드에 제어권을 양보하면 중첩 호출 시 4ms 최소 지연(clamping)이 걸려 프레임 예산(16ms) 안에 작업을 재개하기 어렵다[10].

셋째, 대용량 바이너리 데이터를 일반 `postMessage()`로 복사하면 메인 스레드가 멈춘다. 32MB 크기의 `ArrayBuffer`를 깊은 복사로 넘기면 수십~수백 ms가 소요되어 50ms 이상 실행되는 Long Task를 유발한다[6][10]. `MessageChannel`과 `Transferable`은 1:1 전용 채널을 열고 메모리 복사 없이 소유권 포인터만 넘겨 이 세 가지 문제를 해결한다[1][6].

## 2. 핵심 개념

Channel Messaging API는 WHATWG HTML Living Standard(Communication / Channel Messaging 섹션 9.4)에 정의된 표준으로, 독립된 실행 컨텍스트 사이에 1:1 양방향 통신 채널을 구성한다[1][2].

![MessageChannel 핸드셰이크와 1:1 전용 채널 구조](assets/261217-channel-handshake.svg)

핵심 구성 요소는 `MessageChannel`과 `MessagePort`다. `new MessageChannel()`을 호출하면 내부적으로 서로 연결(`entangled`)된 두 개의 읽기 전용 `MessagePort` 인스턴스인 `port1`과 `port2`가 생성된다[1][3]. 생성 측은 `port1`을 유지하고 `port2`를 `window.postMessage()`나 `worker.postMessage()`의 `transfer` 배열에 담아 상대 컨텍스트로 넘긴다[2][4]. 소유권이 넘어간 `port2`는 송신 측에서 즉시 분리(`detached`)되어 사용할 수 없고, 수신 측은 `MessageEvent.ports` 배열에서 `port2`를 꺼내 `port1`과 직접 1:1 통신을 수행한다[2][4][6].

데이터를 보낼 때 브라우저는 두 가지 전달 방식 중 하나를 사용한다.

![Structured Clone 복사와 Transferable 소유권 이전 비교](assets/261217-clone-vs-transfer.svg)

- **Structured Clone Algorithm**: `postMessage()`의 기본 동작으로, 객체 그래프를 순회해 수신 측 메모리에 깊은 복사본을 만든다[5][7]. `JSON.stringify()`와 달리 순환 참조, `Date`, `RegExp`, `Map`, `Set`, `Blob`, `File`, `TypedArray`를 보존하지만 함수, DOM 노드, 프로토타입 체인을 넘기면 `DataCloneError` 예외가 발생한다[5][7].
- **Transferable 소유권 이전**: `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas` 같은 객체를 `postMessage(message, transfer)`의 두 번째(또는 `window.postMessage`의 세 번째) 인자로 전달하면 메모리를 복사하지 않고 소유권만 이동한다[6][7]. 전송 직후 원본 객체는 송신 측에서 `detached` 상태가 되어 읽거나 쓸 수 없다[6][7].
- **targetOrigin과 출처 검증**: `window.postMessage(message, targetOrigin, transfer)`로 초기 핸드셰이크를 할 때, 송신 측은 `data:` URL 같은 불투명 출처(opaque origin)가 아닌 한 `'*'` 대신 `scheme·host·port`가 정확히 일치하는 `targetOrigin`을 지정해야 한다[5]. 수신 측 역시 `event.origin`을 검사해 허용된 출처인지 확인해야 한다[5].

## 3. 동작 원리

`MessageChannel`과 `MessagePort`는 이벤트 루프의 태스크 큐를 기반으로 비동기 동작한다[1][4]. 스펙상 메시지 유실을 막기 위해 `MessagePort`의 내부 메시지 큐는 초기 생성 직후 일시 정지 상태로 시작한다[1][4].

```diagram
종류: 시퀀스
[메인]
[port1]
[port2]
[워커]
== 1. 채널 생성 및 포트 이전 ==
메인 -> port1 : MessageChannel 생성으로 port1과 port2 연결
메인 -> 워커 : worker.postMessage로 port2 소유권 이전
port2 -> port2 : 메인 측 참조 detached 상태 전환
== 2. 메시지 큐 활성화 및 송수신 ==
워커 -> port2 : onmessage 할당 또는 start 호출
메인 -> port1 : postMessage로 데이터 전송
port1 --> port2 : 수신 측 태스크 큐에 message 이벤트 적재
port2 -> 워커 : 이벤트 루프 턴에서 핸들러 실행
== 3. 연결 종료 ==
메인 -> port1 : close 호출로 entangled 상태 해제
```

핸들러 등록 방식에 따라 큐가 열리는 시점이 다르다[1][4]. `port.onmessage = handler`처럼 프로퍼티를 처음 할당하면 암묵적으로 `port.start()`가 호출되어 큐에 쌓여 있던 메시지가 순차적으로 디스패치된다[1][4]. 반면 `port.addEventListener('message', handler)`는 자동으로 큐를 열지 않으므로 반드시 `port.start()`를 직접 호출해야 메시지를 받을 수 있다[1][4].

전송 계층의 직렬화와 메모리 처리도 컨텍스트 경계에 따라 최적화된다. 기본 경로인 Structured Clone은 페이로드 크기에 비례하는 직렬화·역직렬화 비용이 든다[8]. 다만 WebKit 엔진은 동일 프로세스 내부에서 `structuredClone()`이나 `Worker.postMessage()`를 실행할 때 문자열 바이트 버퍼를 매번 복사하지 않고 스레드 안전한 참조 카운팅 문자열을 사이드 채널로 공유하는 최적화를 적용한다[11].

반면 `transfer` 목록에 포함된 `Transferable` 객체는 데이터 크기에 관계없이 소유권 포인터만 이전하고 송신 측 슬롯을 비활성화한다[6]. 통신이 끝나 `port.close()`를 호출하면 포트의 내부 `[[Detached]]` 슬롯이 `true`로 바뀌며 두 포트의 `entangled` 연결이 끊어진다(disentangle)[1][4]. WHATWG 스펙은 스레드나 프로세스 경계에서는 가비지 컬렉션이 즉시 일어나지 않을 수 있으므로 더 이상 쓰지 않는 포트는 명시적으로 `close()`를 호출하도록 권장한다[1][4].

## 4. 기본 사용법

아래 코드는 메인 스레드에서 `MessageChannel`을 만들고 `port2`를 Web Worker로 이전한 뒤, 1MB `ArrayBuffer`를 제로카피로 전송하고 응답을 받은 다음 채널을 닫는 완전한 예시다.

```js
// main.js
const worker = new Worker('./worker.js');
const channel = new MessageChannel();

channel.port1.onmessage = (event) => {
  console.log('워커 응답 바이트:', event.data.bytes);
  channel.port1.close();
};

const buffer = new ArrayBuffer(1024 * 1024);
worker.postMessage({ type: 'INIT_PORT' }, [channel.port2]);
channel.port1.postMessage({ payload: buffer }, [buffer]);
console.log('전송 직후 송신 측 크기:', buffer.byteLength);
```

```js
// worker.js
self.onmessage = (event) => {
  if (event.data?.type !== 'INIT_PORT') return;
  const port = event.ports[0];

  port.addEventListener('message', (msgEvent) => {
    const received = msgEvent.data.payload;
    port.postMessage({ bytes: received.byteLength });
    port.close();
  });

  port.start();
};
```

- `const worker = new Worker('./worker.js')` — 별도 스레드에서 동작할 Web Worker 컨텍스트를 생성한다[2].
- `const channel = new MessageChannel()` — 서로 `entangled` 상태로 연결된 `port1`과 `port2`를 생성한다[1][3].
- `channel.port1.onmessage = (event) => { ... }` — `onmessage`를 할당해 암묵적으로 `port1.start()`를 활성화하고 워커 응답을 처리한다[1][4].
- `channel.port1.close()` — 응답을 받은 뒤 `port1`의 `[[Detached]]` 슬롯을 `true`로 설정하고 연결을 해제한다[1][4].
- `const buffer = new ArrayBuffer(1024 * 1024)` — 제로카피로 넘길 1MB 바이너리 버퍼를 할당한다[6].
- `worker.postMessage({ type: 'INIT_PORT' }, [channel.port2])` — `channel.port2`의 소유권을 워커로 이전한다. 이 시점 이후 메인 스레드에서는 `channel.port2`를 사용할 수 없다[2][4][6].
- `channel.port1.postMessage({ payload: buffer }, [buffer])` — `buffer`를 복사하지 않고 소유권만 워커의 `port2`로 전송한다[6].
- `console.log('전송 직후 송신 측 크기:', buffer.byteLength)` — 소유권이 이전되어 `buffer`가 `detached` 상태가 되었으므로 `0`을 출력한다[6][7].
- `const port = event.ports[0]` — 워커가 `MessageEvent.ports` 배열에서 전송받은 `port2`를 꺼낸다[2][4].
- `port.addEventListener('message', ...)` — 이벤트 리스너를 등록한다. 이 방식만으로는 메시지 큐가 열리지 않는다[1][4].
- `port.start()` — 일시 정지 상태였던 `port`의 메시지 큐를 열어 수신 대기를 시작한다[1][4].

## 5. 실무 예시

### 사례 1: React Scheduler (`packages/scheduler`)의 매크로태스크 양보

- **상황**: React의 동시성 렌더링 스케줄러(`Scheduler.js`)는 렌더링 작업을 잘게 나누어 실행한 뒤 브라우저의 입력 처리와 페인트에 제어권을 양보해야 한다[10]. 이때 `setTimeout(..., 0)`을 반복 호출하면 브라우저의 중첩 타이머 4ms 최소 지연(clamping)에 걸려 프레임 처리 시간이 낭비된다[10].
- **코드**:

```js
// packages/scheduler의 MessageChannel 기반 매크로태스크 양보 패턴
const taskQueue = [];
let isHostCallbackScheduled = false;

const channel = new MessageChannel();
const port = channel.port2;

channel.port1.onmessage = () => {
  isHostCallbackScheduled = false;
  const task = taskQueue.shift();
  if (task) {
    task();
    if (taskQueue.length > 0 && !isHostCallbackScheduled) {
      isHostCallbackScheduled = true;
      port.postMessage(null);
    }
  }
};

function scheduleWork(task) {
  taskQueue.push(task);
  if (!isHostCallbackScheduled) {
    isHostCallbackScheduled = true;
    port.postMessage(null);
  }
}

scheduleWork(() => console.log('작업 1 실행'));
scheduleWork(() => console.log('작업 2 실행'));
```

- **결과**: `port.postMessage(null)`은 중첩 `setTimeout(..., 0)`과 달리 4ms 최소 지연 제한을 받지 않고 즉시 다음 매크로태스크를 예약한다[10]. 각 작업 사이에서 브라우저가 입력 이벤트와 페인트를 처리할 수 있어 UI 응답성이 유지된다[10].
- **주의점**: 전역 `MessageChannel`이 존재한다고 가정하므로 이를 지원하지 않는 구형 JSDOM 테스트 환경에서 실행하면 `ReferenceError`가 발생할 수 있다. 최신 브라우저에서는 메인 스레드 양보 전용 표준 API인 `scheduler.yield()`로 대체하는 흐름이 진행되고 있다.

### 사례 2: Surma 연구와 AI 추론 워커(Transformers.js · WebLLM)의 대용량 버퍼 전송

- **상황**: Transformers.js나 WebLLM 같은 브라우저 AI 추론 엔진은 모델 가중치 로딩, WebGPU 셰이더 컴파일, 토큰 생성을 Web Worker로 오프로드해 메인 스레드 프리징을 막는다. 이때 마이크에서 수집한 `Float32Array` 오디오 샘플이나 이미지 버퍼를 워커로 보낼 때 복사 방식에 따라 프레임 드롭 여부가 갈린다.
- **코드**:

```js
// audio-client.js: 오디오 Float32Array 버퍼의 Transferable 전송 및 직렬화 예외 처리
const aiWorker = new Worker('./ai-worker.js');
const audioChannel = new MessageChannel();

aiWorker.postMessage({ role: 'AUDIO_CHANNEL' }, [audioChannel.port2]);

function sendAudioFrame(float32Samples) {
  try {
    // float32Samples.buffer 소유권을 제로카피로 이전
    audioChannel.port1.postMessage(
      { sampleRate: 16000, buffer: float32Samples.buffer },
      [float32Samples.buffer]
    );
  } catch (error) {
    if (error.name === 'DataCloneError') {
      console.error('전송 불가능한 객체 또는 이미 detached 된 버퍼:', error);
    }
  }
}

const samples = new Float32Array(16000 * 4);
sendAudioFrame(samples);
console.log('전송 후 원본 길이:', samples.length); // 0 (detached)
```

- **결과**: Surma(`surma.dev`)의 벤치마크에 따르면 Structured Clone 기반 `postMessage()` 비용은 데이터 크기에 비례하며, RAIL 모델 기준으로 60fps(16ms) 애니메이션 중에는 10 KiB 이하, 100ms 사용자 응답 예산 내에서는 저사양 모바일 기기에서도 100 KiB 이하 페이로드가 안정적으로 처리된다[8][9]. 반면 32MB `ArrayBuffer`를 일반 복사로 넘기면 수십~수백 ms가 걸려 Long Task(50ms 이상)가 발생하지만, `Transferable`로 소유권 포인터만 이전하면 전송 지연이 1ms 미만 수준으로 줄어든다[6][10].
- **주의점**: `Transferable`로 넘긴 버퍼는 송신 측에서 즉시 `detached` 상태(`length === 0`)가 되므로, 송신 측 화면에서 같은 버퍼를 동시에 그려야 한다면 사용할 수 없다[6]. 또한 연산량이 극히 작은 작업을 워커로 너무 자주 오프로드하면 스레드 경계 왕복 비용이 오히려 손해가 된다.

### 사례 3: VS Code Web · Figma · Comlink의 격리된 RPC 통신

- **상황**: VS Code Web(`vscode-jsonrpc/browser`)은 `BrowserMessageReader`와 `BrowserMessageWriter`에 `MessagePort`를 연결해 전용 `MessageChannel` 위에서 Language Server Protocol(LSP)용 JSON-RPC 2.0 통신을 메인 UI와 분리한다. Figma 플러그인은 문서 캔버스에 접근하는 헤드리스 샌드박스(`code.js`)와 `iframe` UI(`ui.html`)를 격리하고 모든 상호작용을 비동기 `postMessage`로 교환한다. Google Chrome Labs의 Comlink(~1.1 kB)는 ES6 `Proxy`를 써서 이런 `MessageChannel` 통신을 `await worker.task()` 같은 일반 비동기 메서드 호출로 감싼다. StackBlitz WebContainers와 Builder.io Partytown 역시 워커·Service Worker 간 통신과 DOM 중계를 `MessageChannel`과 `postMessage`로 처리해 INP와 TBT를 보호한다.
- **코드**:

```js
// iframe-rpc.js: targetOrigin 검증 핸드셰이크 후 전용 MessagePort로 요청-응답 처리
const ALLOWED_ORIGIN = 'https://plugin-ui.example.com';
const pendingRequests = new Map();
let nextId = 1;

function connectIframe(iframeEl) {
  const channel = new MessageChannel();

  channel.port1.onmessage = (event) => {
    const { id, result, error } = event.data;
    const deferred = pendingRequests.get(id);
    if (!deferred) return;
    pendingRequests.delete(id);
    if (error) deferred.reject(new Error(error));
    else deferred.resolve(result);
  };

  // '*' 대신 정확한 targetOrigin을 지정해 포트 전달
  iframeEl.contentWindow.postMessage(
    { type: 'HANDSHAKE' },
    ALLOWED_ORIGIN,
    [channel.port2]
  );

  return {
    call(method, params) {
      const id = nextId++;
      return new Promise((resolve, reject) => {
        pendingRequests.set(id, { resolve, reject });
        channel.port1.postMessage({ id, method, params });
      });
    },
    dispose() {
      channel.port1.close();
      pendingRequests.clear();
    }
  };
}
```

- **결과**: 초기 핸드셰이크에서만 `targetOrigin`을 검증한 `window.postMessage`를 쓰고 이후 모든 RPC 패킷은 `MessagePort`로 교환하므로, 여러 위젯이나 플러그인이 공존해도 전역 `window` 리스너 충돌 없이 독립 채널을 유지할 수 있다[1][5].
- **주의점**: `MessagePort`에는 아직 모든 브라우저가 지원하는 표준 `close` 이벤트가 널리 자리잡지 않아 상대 `iframe`이나 워커가 크래시될 때 `pendingRequests`가 응답 없이 남을 수 있다. 따라서 요청 타임아웃이나 `dispose()` 같은 수명주기 정리 로직을 함께 구현해야 한다.

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| 초기 핸드셰이크 후 `port1`·`port2`끼리만 1:1로 직접 통신해 전역 `window` 리스너 충돌이 없고 워커 간·`iframe`-워커 직결 구조를 만들 수 있다[1][2] | `Transferable` 없이 수~수십 MB 데이터를 보내면 Structured Clone 깊은 복사 비용이 크기에 비례해 증가하며 Long Task(50ms 이상)를 유발한다[6][8][10] |
| `ArrayBuffer`·`MessagePort`·`ImageBitmap`·`OffscreenCanvas`를 `Transferable`로 넘기면 수십 MB 데이터도 1ms 미만의 제로카피로 이전한다[6][10] | `Transferable`로 넘긴 객체는 송신 측에서 즉시 `detached` 상태가 되므로 송신자가 계속 읽어야 하는 공유 상태 모델에 그대로 쓰기 어렵다[6][7] |
| `setTimeout(..., 0)`과 달리 중첩 호출 시 4ms 최소 지연 제한을 받지 않아 협력적 스케줄링 트리거로 활용할 수 있다[10] | 교차 브라우저에 표준 `close` 이벤트가 널리 보급되지 않아 상대 문서 크래시·GC·포트 종료를 즉시 감지하기 까다롭다 |
| `JSON.stringify()`가 실패하는 순환 참조·`Map`·`Set`·`TypedArray`·`Blob`·`Date`를 별도 직렬화 코드 없이 Structured Clone으로 전달한다[5][7] | `window.postMessage()`는 전역 `message` 리스너를 공유하므로 여러 스크립트가 섞일 때 메시지 충돌이나 출처 검증 누락 위험이 생긴다[5] |

## 7. 한계와 함정

- **경계 사례**: `addEventListener('message', ...)`를 등록하고 `port.start()`를 호출하지 않으면 메시지 큐가 일시 정지 상태로 남아 메시지가 영구히 전달되지 않는다[1][4]. 함수, DOM 노드, 프로토타입 체인을 보내면 `DataCloneError`가 발생하며[5][7], 전송이 끝난 `Transferable` 객체에 다시 접근해도 `detached` 상태로 인해 실패하거나 `0` 바이트를 반환한다[6]. 또한 `Transferable Streams`(`ReadableStream`, `WritableStream`, `TransformStream`)는 Chrome 87과 Firefox 103에서 지원되지만 Safari 지원이 늦어 `Limited availability` 상태다[11][12]. React 19 등 `MessageChannel` 전역을 가정하는 코드를 구형 JSDOM 환경에서 돌리면 `ReferenceError`가 발생할 수 있다.
- **성능과 수명주기**: 페이로드가 크지 않더라도 작은 작업을 워커로 너무 자주 오프로드하면 스레드 경계 왕복 오버헤드가 오히려 커진다. 반대로 대용량 버퍼나 스트림을 백프레셔(backpressure) 없이 연속 전송하면 메모리 부족(OOM)이나 워커 크래시가 발생할 수 있다. `bfcache`(Back/Forward Cache)에 페이지가 들어가 자바스크립트가 일시 중지되면 열려 있던 포트의 메시지 전달이 중단되거나 유실될 수 있다[12][13]. `pagehide` 이벤트는 탭 종료뿐 아니라 `bfcache` 진입 시에도 발생하므로 채널 정리 타이밍을 오판하기 쉬우며, 열려 있는 포트를 명시적으로 `close()`하지 않으면 프로세스 간 GC 지연으로 일시적 메모리 점유가 커질 수 있다[1][4][13].
- **보안과 개인정보**: `window.postMessage(message, targetOrigin, transfer)` 호출 시 `data:` URL 같은 불투명 출처가 아님에도 `targetOrigin`을 `'*'`로 두면, 사용자가 다른 출처로 이동한 창에 민감한 사용자 데이터나 인증 토큰이 그대로 노출될 수 있다[5]. 수신 리스너에서 `event.origin` 검증을 생략하면 악성 출처가 보낸 메시지로 XSS나 메시지 인젝션이 발생할 수 있다[5].
- **상호작용 응답성(INP · TBT)**: `MessageChannel` 자체는 DOM 접근성과 직접 맞닿은 API가 아니지만, 메인 스레드에서 큰 객체를 Structured Clone으로 직렬화하면 Long Task가 발생해 사용자 입력 응답성(INP)과 화면 갱신이 지연된다[6][9][10]. 반대로 Partytown이나 AI 추론 워커처럼 무거운 스크립트를 워커로 격리하고 `Transferable`을 활용하면 INP와 TBT를 보호할 수 있다.

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| `BroadcastChannel API` | 동일 출처(`same-origin`)의 여러 탭·`iframe`·워커에 1:N 브로드캐스트를 보낼 때[12] | 채널 이름 기반 1:N 구독으로 초기 핸드셰이크 코드가 불필요하며 Structured Clone 비용 발생[12] | 교차 출처(`cross-origin`) 통신이 불가능하고 1:1 격리 파이프라인이나 `Transferable` 직결 구조를 만들기 어렵다[12] |
| `SharedArrayBuffer + Atomics` | 복사나 소유권 이전 없이 여러 스레드가 동일 바이너리 메모리를 직접 공유해야 할 때 | 초기 메모리 할당 후 복사 비용이 없으나 원자적 연산(`Atomics`)과 락 설계 복잡도가 높음 | Spectre 완화용 COOP/COEP 헤더(cross-origin isolation)가 필수이며 구조화된 JS 객체는 직접 공유할 수 없다 |
| `scheduler.yield()` | `MessageChannel` 트릭 없이 메인 스레드에 작업을 양보하고 후속 작업을 우선 재개할 때 | API 한 줄로 양보하며 별도 채널·포트 객체 관리 비용이 없음 | 스레드·컨텍스트 간 데이터 전송 API가 아니므로 워커·`iframe` 통신을 대체하지 못한다 |
| `Comlink / vscode-jsonrpc` | 원시 `postMessage`와 `MessagePort` 리스너 대신 메서드 호출이나 RPC 프로토콜이 필요할 때 | Comlink(~1.1 kB) 등 런타임 래퍼 번들과 프록시/JSON-RPC 직렬화 계층 추가 | 내부적으로 여전히 `postMessage`·`MessageChannel` 제약(Structured Clone, `Transferable`, 포트 종료 감지)을 따른다 |

**이것을 고르지 않는 경우**: 동일 출처의 여러 탭이나 워커에 상태 변경 알림을 일괄 전파할 때는 `MessageChannel`보다 `BroadcastChannel`이 간결하다[12]. 여러 스레드가 대용량 메모리를 동시에 읽고 써야 하며 COOP/COEP 헤더 설정이 가능한 환경이라면 `SharedArrayBuffer + Atomics`가 적합하다. 스레드 간 통신 목적이 아니라 오직 메인 스레드 Long Task 분할만 필요하다면 `scheduler.yield()`가 직접적인 표준 해법이며, 실무에서 보일러플레이트를 줄이려면 Comlink나 `vscode-jsonrpc` 같은 상위 추상화를 선택한다.

## 9. 대비와 새로운 시도

`MessageChannel`의 고질적인 한계인 종료 감지, 스트리밍 호환성, `bfcache` 충돌을 해결하려는 표준 및 브라우저 엔진 작업이 진행 중이다.

- **MessagePort `close` 이벤트 표준화**: 상대 포트가 `close()`를 호출하거나 소유 문서가 종료·크래시·GC로 연결이 끊어질(disentangle) 때 반대편 포트에 네이티브 `close` 이벤트를 전달하는 사양(WHATWG HTML Issue #1766 / ChromeStatus)이 Chromium에서 `Prepare to ship` 단계로 추진되고 있다. 이 기능이 보급되면 요청 타임아웃에 의존하지 않고 포트 단절을 즉시 감지할 수 있다.
- **Transferable Streams 호환성 확대**: `ReadableStream`, `WritableStream`, `TransformStream`을 스레드 경계 너머로 넘기면서 백프레셔를 유지하는 Transferable Streams는 Chrome 87과 Firefox 103에 이어 WebKit 다운스트림에서도 구현 작업이 진행되며 교차 브라우저 스트리밍 호환성이 넓어지고 있다[11][12].
- **bfcache와 메시지 포트 수명주기 개선**: Chrome 123 이상에서는 확장 프로그램 메시지 포트가 열린 페이지가 `bfcache`에 진입할 때 채널을 선제적으로 닫아 `onDisconnect` 이벤트를 발생시키는 등 포트와 `bfcache` 간 충돌을 줄이는 엔진 개선이 이어지고 있다.
- **AI 추론 오프로딩과 프론트엔드 실행 격리 흐름**: Transformers.js와 WebLLM이 모델 로딩·WebGPU 셰이더 컴파일·토큰 생성을 워커로 넘기고 `Float32Array`나 이미지 버퍼를 `Transferable`로 주고받는 구조가 자리잡고 있으며, StackBlitz WebContainers와 Partytown처럼 워커·Service Worker를 `MessageChannel`로 엮어 메인 스레드의 INP와 TBT를 보호하는 아키텍처가 확산되고 있다.

## 10. 다른 사람에게 설명하기

`MessageChannel`은 서로 분리된 브라우저 실행 컨텍스트 사이에 `port1`과 `port2`를 연결해 전역 `window` 리스너 충돌 없는 1:1 비동기 통신 채널을 연다[1][2][5]. 데이터는 기본적으로 Structured Clone으로 깊은 복사되지만, `ArrayBuffer`나 `MessagePort` 같은 `Transferable` 객체는 소유권만 이전해 수십 MB도 1ms 미만으로 넘기는 대신 송신 측 원본이 즉시 `detached` 상태가 된다[6][7][10]. 초기 핸드셰이크 시 `targetOrigin`과 `event.origin`을 검증하고, `addEventListener` 사용 시 `port.start()` 호출과 작업 종료 후 `port.close()` 정리를 지키는 것이 실무의 핵심이다[1][4][5].

스스로 확인할 질문:
1. `port.onmessage`를 할당했을 때와 `port.addEventListener('message', ...)`를 등록했을 때 메시지 큐의 활성화 동작은 어떻게 다른가?
2. `ArrayBuffer`를 `Transferable`로 전송한 직후 송신 측 코드에서 해당 버퍼의 `byteLength`를 읽으면 어떤 상태가 되며, RAIL 예산(16ms·100ms) 관점에서 언제 Structured Clone 대신 Transferable을 써야 하는가?
3. `window.postMessage()`로 `MessagePort`를 처음 전달할 때 송신 측의 `targetOrigin` 지정과 수신 측의 `event.origin` 검증이 각각 어떤 보안 사고를 막아주는가?

## 핵심 낱말

- `MessageChannel` — 서로 연결된 `port1`과 `port2` 한 쌍을 만들어 두 실행 컨텍스트 사이에 1:1 양방향 통신 채널을 여는 Web API 인터페이스
- `MessagePort` — `MessageChannel`의 각 끝점을 나타내며 `postMessage()`·`start()`·`close()`로 메시지를 송수신하고 연결을 닫는 객체
- `Structured Clone Algorithm` — `postMessage()`와 `structuredClone()`이 순환 참조·`Map`·`Date`·`Blob` 등 다양한 JS 값을 깊은 복사할 때 사용하는 표준 직렬화 알고리즘
- `Transferable` — 메모리를 복사하지 않고 소유권을 다른 컨텍스트로 넘겨 제로카피로 전달할 수 있는 객체(`ArrayBuffer`·`MessagePort`·`OffscreenCanvas` 등)
- `detached` — `Transferable` 객체의 소유권이 전송되거나 `port.close()`가 호출된 뒤 원래 컨텍스트에서 비활성화되어 읽고 쓸 수 없게 된 상태
- `targetOrigin` — `window.postMessage()` 호출 시 수신 창의 `scheme·host·port`가 정확히 일치할 때만 메시지를 전달하도록 제한하는 보안 파라미터
- `entangled` — `MessageChannel`의 두 `MessagePort`가 서로 짝을 이루어 한쪽 포트의 전송이 반대쪽 포트의 `message` 이벤트로 이어지는 연결 상태

## 참고 자료

1. [HTML Living Standard — Channel messaging (WHATWG)](https://html.spec.whatwg.org)
2. [Channel Messaging API — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Channel_Messaging_API)
3. [MessageChannel — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel)
4. [MessagePort — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/MessagePort)
5. [Window: postMessage() method — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
6. [Transferable objects — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects)
7. [Window: structuredClone() method — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
8. [Is postMessage slow? — Surma](https://surma.dev/things/is-postmessage-slow/)
9. [Use web workers to run JavaScript off the browser's main thread — web.dev](https://web.dev/articles/off-main-thread)
10. [Optimize Long Tasks — web.dev](https://web.dev/articles/optimize-long-tasks)
11. [Transferable streams — Chrome for Developers](https://developer.chrome.com/blog/transferable-streams-rtc)
12. [BroadcastChannel — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)
13. [Back/forward cache (bfcache) — web.dev](https://web.dev/articles/bfcache)

조사: 2026-12-17

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
