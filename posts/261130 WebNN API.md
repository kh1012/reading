# 261130 WebNN API

> 한 줄 요약 · 분야: FE × AI · Baseline: Limited availability (Chromium 기반 브라우저(Chrome·Edge)에서 플래그 및 오리진 트라이얼로 제공되며, W3C 표준화 진행 중으로 사파리·파이어폭스 전면 지원 전) · 읽는 시간 약 6분

## 1. 왜 쓰는가

웹 브라우저 환경에서 온디바이스 인공지능(AI) 모델을 구동할 때 전용 신경망 가속기(NPU)를 활용하여 메인 스레드 부하와 배터리 소모를 억제하려면 브라우저와 운영체제 하드웨어를 직접 연결하는 표준 인터페이스가 필요하다.

기존 브라우저 환경에서 온디바이스 딥러닝 추론을 실행하려면 CPU 기반의 WebAssembly(WASM)를 사용하거나 WebGL 및 WebGPU 셰이더로 텐서 연산을 모사해야 했다 [1]. 그러나 WASM은 다중 CPU 코어를 과도하게 점유하여 브라우저 메인 스레드의 렌더링 프레임 드롭을 유발하고 모바일 및 노트북 기기에서 심각한 발열과 배터리 소모를 초래한다 [2]. 또한 WebGPU는 범용 그래픽 및 컴퓨트 연산에 특화되어 브라우저 컴포지터 및 렌더링 파이프라인과 GPU 자원을 직접 다투며, 기기에 탑재된 저전력 전용 신경망 가속기(NPU)에는 접근할 수 없는 구조적 한계가 있다 [2].

운영체제(OS) 수준에는 Windows의 DirectML, macOS의 Core ML, Android의 TFLite 및 NNAPI처럼 하드웨어 칩셋에 최적화된 저수준 머신러닝 가속 프레임워크가 이미 갖추어져 있다 [4]. 하지만 웹 애플리케이션의 보안 샌드박스 내부에서 이러한 운영체제 계층을 안전하게 호출할 수 있는 공통 표준 API가 부재했다 [4].

WebNN(Web Neural Network API)은 W3C의 Web Machine Learning Working Group(WebML WG) 주도로 표준화가 진행 중인 저수준 계산 그래프 API다 [1]. DOM 명세를 제정하는 WHATWG나 자바스크립트 언어 규격을 다루는 TC39와 달리, 브라우저 엔진과 운영체제 및 기기 하드웨어 가속기 사이의 가교 표준을 정의하여 웹 샌드박스 안에서 고성능 온디바이스 추론을 가능하게 만든다 [1].

실제로 인텔과 마이크로소프트의 실증 벤치마크에 따르면 인텔 Core Ultra 프로세서의 NPU 환경에서 WebNN을 사용할 경우 기존 WASM CPU 추론 대비 최대 5.8배 빠른 실행 속도를 기록하면서도 전력 소비를 획기적으로 낮추는 결과를 증명했다 [5].

## 2. 핵심 개념

![WebNN 계층 구조 및 하드웨어 가속 연결](assets/261130-webnn-architecture.svg)

WebNN은 웹 애플리케이션과 저수준 하드웨어 신경망 가속기를 연결하기 위해 6가지 핵심 구성 요소를 중심으로 추상화 계층을 제공한다.

1. `MLContext`: WebNN에서 NPU, GPU, CPU 하드웨어 백엔드 연결과 텐서 메모리 자원을 총괄하는 실행 컨텍스트다 [1]. 웹 앱은 보안 컨텍스트에서 원하는 가속 장치 유형(`deviceType`)과 전력 선호도(`powerPreference`)를 전달하여 컨텍스트를 획득한다 [1].
2. `MLGraphBuilder`: 신경망의 연산자(Operator)와 텐서를 연결하여 수학적 계산 그래프(Computational Graph)를 구성하는 빌더 객체다 [1]. 합성곱(`conv2d`), 행렬 곱(`matmul`), 활성화 함수(`relu`), 전치 행렬(`gemm`), 공간 리샘플링(`resample2d`), 확률 분포 계산(`softmax`) 노드를 프로그래밍 방식으로 조립한다 [1].
3. `MLTensor`: 가속기(NPU 또는 GPU) 전용 메모리에 상주하며 연속 추론 시 불필요한 복사 비용을 없애는 불투명(Opaque) 버퍼다 [1].
4. `dispatch`: 컴파일된 `MLGraph`의 연산 작업을 하드웨어 가속기의 비동기 실행 타임라인에 등록하는 스케줄링 명령이다 [1].
5. `Execution Provider`: ONNX Runtime 등이 다양한 하드웨어 가속 백엔드(WebNN, WebGPU, WASM)를 통일된 인터페이스로 교체 및 연결하는 추상화 계층이다 [6].
6. `NPU (Neural Processing Unit)`: 행렬 곱셈과 합성곱 등 신경망 연산에 특화된 전용 하드웨어 가속기다 [2]. GPU 대비 극히 적은 전력으로 브라우저 렌더링에 영향을 주지 않고 상시 추론을 지속할 수 있다 [2], [5].

![WebNN MLTensor 기반 제로 카피 파이프라인](assets/261130-webnn-zerocopy.svg)

초기 명세의 `compute()` 메서드는 자바스크립트 `TypedArray`를 매 추론마다 CPU 호스트 메모리와 가속기 장치 메모리 사이에서 복사해야 하는 전송 병목이 있었다 [1]. 반면 최신 명세는 가속기 장치 메모리에 상주하는 `MLTensor`를 생성하고 `context.dispatch()`를 호출함으로써, 데이터 복사 오버헤드 없는 제로 카피(Zero-copy) 연속 추론 파이프라인을 지원한다 [1].

## 3. 동작 원리

WebNN은 브라우저 보안 검증, 컨텍스트 생성, 계산 그래프 빌드 및 네이티브 컴파일, 텐서 할당 및 비동기 디스패치의 4단계 수명주기로 동작한다 [1].

```diagram
종류: 시퀀스
[Web App]
[MLContext]
[MLGraphBuilder]
[Hardware Driver]
== 1. 컨텍스트 초기화 및 디바이스 바인딩 ==
Web App -> MLContext : navigator.ml.createContext(options)
MLContext -> Hardware Driver : DirectML 또는 Core ML 하드웨어 장치 핸들 요청
Hardware Driver --> MLContext : NPU 가속기 세션 핸들 반환
MLContext --> Web App : MLContext 인스턴스 반환
== 2. 계산 그래프 정의 및 네이티브 컴파일 ==
Web App -> MLGraphBuilder : new MLGraphBuilder(context)
Web App -> MLGraphBuilder : conv2d, matmul, relu 연산 노드 연결
Web App -> MLGraphBuilder : builder.build(outputs)
MLGraphBuilder -> Hardware Driver : 연산자 최적화 그래프 전달 및 컴파일
Hardware Driver --> MLGraphBuilder : 네이티브 최적화 바이너리 반환
MLGraphBuilder --> Web App : 불변 MLGraph 객체 반환
== 3. 텐서 할당 및 제로 카피 비동기 디스패치 ==
Web App -> MLContext : context.createTensor(descriptor)
MLContext -> Hardware Driver : 가속기 전용 VRAM에 메모리 버퍼 할당
Hardware Driver --> MLContext : MLTensor 버퍼 핸들 반환
Web App -> MLContext : context.dispatch(graph, inputs, outputs)
MLContext -> Hardware Driver : 가속기 실행 큐에 비동기 추론 작업 스케줄링 등록
Hardware Driver -> Hardware Driver : 하드웨어 타임라인에서 추론 연산 수행
Hardware Driver --> MLContext : 추론 연산 완료 신호 전달
```

첫째, 진입점 검증 및 컨텍스트 초기화다. WebNN은 보안 컨텍스트(HTTPS 또는 localhost)에서만 `navigator.ml` 객체를 노출한다 [1]. 애플리케이션이 `navigator.ml.createContext({ deviceType: 'npu' })`를 호출하면, 브라우저는 내부적으로 플랫폼에 적합한 운영체제 드라이버(Windows DirectML 또는 macOS Core ML)를 조회하여 가속 세션을 바인딩한다 [1], [4].

둘째, 계산 그래프 구성 및 네이티브 컴파일이다. `new MLGraphBuilder(context)`를 통해 빌더 인스턴스를 생성하고, 모델 아키텍처에 정의된 입력 텐서와 가중치 텐서 및 연산자 노드를 결합한다 [1]. 그래프 선언이 끝나고 `builder.build()`가 호출되는 순간, 브라우저는 운영체제 드라이버에 그래프 정의를 넘긴다 [1]. 이때 하드웨어 드라이버 수준에서 연산자 융합(Operator Fusion)과 메모리 정렬 최적화가 수행되며, 불변(Immutable)의 네이티브 실행 그래프인 `MLGraph` 객체로 컴파일된다 [1].

셋째, 메모리 할당 및 제로 카피 디스패치다. 입력 및 출력 데이터는 `context.createTensor()`를 통해 가속기 내부 메모리에 `MLTensor` 버퍼로 직접 생성된다 [1]. 이어서 `context.dispatch(graph, inputs, outputs)`를 실행하면 연산 작업이 하드웨어 명령 큐에 등록되며, 메인 스레드 블로킹이나 자바스크립트 엔진과 가속기 간 데이터 복사 없이 순수 비동기로 추론이 수행된다 [1].

넷째, 네트워크 및 스트리밍 파이프라인 연계다. 수십~수백 MB의 대용량 가중치 파일을 가져올 때 브라우저는 HTTP/3 멀티플렉싱(Multiplexing)을 활용하여 여러 텐서 조각을 지연 없이 병렬 수신한다 [2]. 또한 카메라나 마이크에서 유입되는 실시간 미디어 스트림을 처리할 때는 Streams API의 배압(Backpressure) 메커니즘을 적용하여, 가속기 연산 처리 속도에 맞춰 입력 프레임 공급 속도를 조절함으로써 디스패치 큐의 오버플로를 방지한다 [2].

## 4. 기본 사용법

다음 코드는 WebNN 기본 API를 사용하여 행렬 곱셈(`matmul`)과 활성화 함수(`relu`)로 구성된 간단한 신경망 그래프를 컴파일하고 추론을 실행하는 완전한 자바스크립트 예제다 [1].

```js
// 1. 보안 컨텍스트 및 WebNN API 지원 여부 확인
if (!('ml' in navigator)) {
  throw new Error('이 브라우저는 WebNN API를 지원하지 않습니다.');
}

// 2. NPU 가속기를 우선 요청하는 MLContext 생성
const context = await navigator.ml.createContext({
  deviceType: 'npu',
  powerPreference: 'low-power'
});

// 3. 계산 그래프 빌더 생성 및 텐서 형상 정의
const builder = new MLGraphBuilder(context);
const inputDesc = { dataType: 'float32', dimensions: [1, 4] };
const weightDesc = { dataType: 'float32', dimensions: [4, 2] };

const inputNode = builder.input('input', inputDesc);
const weightNode = builder.constant(
  weightDesc,
  new Float32Array([0.5, -0.2, 0.1, 0.8, -0.4, 0.3, 0.7, -0.1])
);

// 4. matmul 연산 노드 및 relu 활성화 함수 노드 연결
const matmulNode = builder.matmul(inputNode, weightNode);
const outputNode = builder.relu(matmulNode);

// 5. 실행 가능한 불변 MLGraph 컴파일
const graph = await builder.build({ output: outputNode });

// 6. 가속기 메모리에 상주하는 입출력 MLTensor 생성
const inputTensor = await context.createTensor({
  dataType: 'float32',
  dimensions: [1, 4],
  readable: true,
  writable: true
});

const outputTensor = await context.createTensor({
  dataType: 'float32',
  dimensions: [1, 2],
  readable: true,
  writable: false
});

// 7. 입력 텐서에 추론 데이터 쓰기
const rawInput = new Float32Array([1.0, 2.0, -1.0, 0.5]);
context.writeTensor(inputTensor, rawInput);

// 8. 하드웨어 타임라인에 비동기 디스패치 등록 및 실행
context.dispatch(
  graph,
  { input: inputTensor },
  { output: outputTensor }
);

// 9. 가속기 출력 텐서 읽기
const resultBuffer = await context.readTensor(outputTensor);
const resultValues = new Float32Array(resultBuffer);
console.log('추론 결과:', resultValues);

// 10. 자원 해제
inputTensor.destroy();
outputTensor.destroy();
```

코드의 주요 단계별 동작 원리는 다음과 같다.
- 1~2행: 브라우저 진입점인 `navigator.ml`의 유효성을 검사한다 [1].
- 7~10행: `deviceType: 'npu'`와 `powerPreference: 'low-power'`를 전달하여 운영체제 가속기 중 저전력 신경망 가속 장치에 연결된 `MLContext`를 초기화한다 [1].
- 13~21행: `MLGraphBuilder`를 초기화하고 1×4 입력 텐서와 4×2 가중치 텐서의 정적 형상을 선언한다 [1]. 가중치는 `builder.constant`로 불변 노드화된다 [1].
- 24~25행: 두 텐서를 `matmul`로 결합한 후 그 출력을 음수 값을 0으로 정류하는 `relu` 연산자로 연결한다 [1].
- 28행: `builder.build()`를 호출하여 정의된 연산자 노드를 운영체제 가속기에 적합한 불변 `MLGraph` 네이티브 객체로 컴파일한다 [1].
- 31~44행: 가속기 전용 메모리에 상주하는 `inputTensor`와 `outputTensor`를 생성한다 [1].
- 47~48행: `context.writeTensor`로 CPU 호스트 데이터를 가속기 텐서에 1회 적재한다 [1].
- 51~55행: `context.dispatch()`를 호출하여 하드웨어 큐에 연산을 비동기 스케줄링한다 [1].
- 58~60행: `context.readTensor()`를 통해 가속기 버퍼의 결과 데이터를 비동기로 반환받는다 [1].
- 63~64행: 사용이 끝난 가속기 메모리 버퍼를 즉시 반환하여 VRAM 누수를 방지한다 [1].

## 5. 실무 예시

WebNN은 저수준 API를 직접 다루는 대신, 실무 웹 생태계에서 널리 검증된 상위 AI 런타임 프레임워크와 결합하여 배포된다.

### 1. ONNX Runtime Web 연동

사전 학습된 ResNet, MobileNet, Whisper 등의 ONNX 모델을 브라우저에 배포할 때, `onnxruntime-web`의 실행 프로바이더(Execution Provider) 배열에 `webnn`을 선언하여 NPU 또는 GPU 가속을 적용한다 [6].

```js
import * as ort from 'onnxruntime-web';

// WebNN NPU 가속 세션 생성 및 WASM 자동 폴백 설정
const session = await ort.InferenceSession.create('/models/mobilenet_v2.onnx', {
  executionProviders: ['webnn', 'wasm'],
  providerOptions: {
    webnn: {
      deviceType: 'npu',
      powerPreference: 'default'
    }
  }
});

// 이미지 텐서 생성 및 추론 실행
const feeds = { input: imageTensor };
const results = await session.run(feeds);
console.log('분류 결과:', results.output.data);
```

이 구현을 적용하면 WebNN을 지원하는 브라우저에서는 NPU 가속 경로로 즉시 진입하고, WebNN을 지원하지 않는 브라우저에서는 별도의 분기 코드 없이 `wasm` CPU 엔진으로 안전하게 무중단 폴백된다 [6].

다만 ONNX 모델에 포함된 모든 복잡한 사용자 정의 연산자가 WebNN 표준 및 각 운영체제 드라이버에 완전히 매핑되지 않는 경우가 존재한다 [6]. 이 경우 일부 지원되지 않는 연산자 노드로 인해 런타임 도중 CPU 폴백이 발생하여 병목이 생길 수 있으므로 사전에 지원 연산자 집합을 검증해야 한다 [6].

### 2. Hugging Face Transformers.js v3 파이프라인

웹 워커(Web Worker) 내부에서 자연어, 컴퓨터 비전, 음성 인식 모델을 추론할 때 Hugging Face의 `Transformers.js` v3 파이프라인에서 WebNN 디바이스를 지정하여 구동한다 [7].

```js
import { pipeline } from '@huggingface/transformers';

// WebNN GPU 또는 NPU 가속 디바이스를 바인딩한 이미지 분류 파이프라인 생성
const classifier = await pipeline('image-classification', 'onnx-community/mobilenetv4', {
  device: 'webnn-npu'
});

// 이미지 입력에 대한 온디바이스 실시간 추론 수행
const output = await classifier(canvasElement);
console.log('인식된 객체 클래스:', output[0].label);
```

복잡한 텐서 형상 정의나 그래프 빌더 호출 없이 `device: 'webnn-npu'` 또는 `device: 'webnn-gpu'` 설정만으로 브라우저 온디바이스 AI 파이프라인에 즉시 하드웨어 가속을 부여한다 [7].

그러나 온디바이스 실행을 위해서는 수십~수백 MB의 모델 가중치 파일을 네트워크를 통해 최초 다운로드해야 한다. 이에 따라 초기 로딩 시 네트워크 대역폭과 클라이언트 메모리(RAM/VRAM)가 일시적으로 급증하므로, 캐시 스토리지(Cache Storage) 기반의 오프라인 저장 전략과 다운로드 프로그레스 UI 처리를 반드시 병행해야 한다 [7].

### 3. 화상회의 실시간 미디어 처리

인텔 Core Ultra 프로세서 기반 노트북 환경의 브라우저 화상 통화에서 웹캠 비디오 프레임의 실시간 배경 블러(SegFormer 모델), 시선 추적, 오디오 노이즈 억제를 처리한다 [5].

```js
import * as ort from 'onnxruntime-web';

// SegFormer 세그멘테이션 모델을 NPU 백엔드로 로드
const segSession = await ort.InferenceSession.create('/models/segformer_b0.onnx', {
  executionProviders: ['webnn'],
  providerOptions: { webnn: { deviceType: 'npu' } }
});

// 실시간 비디오 프레임 단위 연속 추론
async function processFrame(videoFrameTensor) {
  const output = await segSession.run({ 'pixel_values': videoFrameTensor });
  return output.logits;
}
```

화상 회의 도중 화면 공유와 비디오 디코딩으로 GPU가 이미 높은 부하를 받는 상태에서도, NPU가 독립적으로 배경 분할 추론을 전담한다 [2], [5]. 그 결과 기존 WASM CPU 추론 대비 최대 5.8배 빠른 처리 속도를 달성하며, 메인 스레드 렌더링 프레임 저하 없이 발열과 배터리 소모를 억제한다 [5].

단, NPU 백엔드는 고정된 차원의 텐서를 요구하는 정적 형상 제약이 있다. 웹캠 해상도가 동적으로 변경되는 경우 세션을 재초기화하거나 고정 크기로 캔버스를 리샘플링하여 전달해야 한다.

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| 전용 NPU 가속 지원: 브라우저 렌더링에 사용되는 GPU에 부하를 주지 않고 저전력 전용 신경망 가속기(NPU)를 직접 활용 가능 [2] | 브라우저 파편화: Chromium 기반 브라우저 중심으로 개발·배포가 진행 중이며 WebKit(Safari)과 Gecko(Firefox)의 지원 지연으로 프로덕션에서 WASM 폴백 설계 필수 [3] |
| 저지연 온디바이스 실행 및 프라이버시: 네트워크 지연(RTT) 없이 기기 로컬에서 즉시 계산되며 사용자의 민감한 미디어 데이터가 서버로 유출되지 않음 [2] | 모델 파일 다운로드 부하: 온디바이스 실행을 위해 수십~수백 MB의 가중치 파일을 네트워크로 전송받아야 하므로 초기 로딩 대역폭 및 기기 메모리(RAM/VRAM) 소모가 발생함 [2] |
| 제로 카피 텐서 파이프라인: `MLTensor` 기반 메모리 격리로 CPU ↔ 가속기 간 반복적인 데이터 복사 병목을 제거하여 연속 추론 성능 극대화 [1] | 연산자 커버리지 제약: ONNX/PyTorch의 모든 복잡한 사용자 정의 연산자가 WebNN 표준 및 각 OS 드라이버에 완전히 매핑되지 않아 부분적인 CPU 폴백이 생길 수 있음 [6] |
| 표준 AI 런타임과의 매끄러운 결합: ONNX Runtime Web 및 Transformers.js의 실행 프로바이더로 즉시 투입 가능한 실무 호환성 [6], [7] | 운영체제 드라이버 의존성: DirectML 또는 Core ML 레이어 및 벤더 하드웨어 드라이버 상태에 따라 실행 신뢰성 및 부동소수점 정확도가 좌우됨 [4] |

## 7. 한계와 함정

WebNN을 프로덕션 환경에 도입할 때 엔지니어가 반드시 직면하게 되는 기술적 한계와 함정은 5가지 영역으로 나뉜다.

첫째, 경계 사례로서 정적 형상(Static Shape) 강제다. 다수의 NPU 하드웨어 백엔드는 컴파일 시점에 결정된 고정 차원 텐서만을 지원한다. 따라서 가변 길이 텍스트를 처리하는 대규모 언어 모델(LLM)이나 자연어 처리 파이프라인을 실행할 때 입력 시퀀스를 최대 길이에 맞추어 강제로 패딩(Padding)하거나, 런타임 옵션으로 `free_dimension_overrides`를 지정하여 고정 차원으로 고정해야 한다.

둘째, 리소스 점유 및 초기 성능 비용이다. 모델 실행을 위해서는 수십~수백 MB에 달하는 가중치를 네트워크로 수신해야 하므로 초기 구동 지연(Cold Start Latency)이 발생한다. 더불어 모델을 초기화할 때 기기의 물리 시스템 메모리(RAM)와 그래픽 메모리(VRAM)를 상당량 점유하므로 저사양 기기 환경에서 메모리 부족(OOM)으로 탭이 비정상 종료될 위험이 존재한다.

셋째, 부채널 타이밍 공격(Timing Attack)과 기기 핑거프린팅(Device Fingerprinting) 위험이다. 하드웨어 가속기에서 연산이 실행될 때 입력 데이터의 패턴이나 특성에 따라 미세한 클록 실행 시간 차이가 발생할 수 있다. 악의적인 스크립트가 이 연산 시간 차이를 측정하여 기기 칩셋을 식별하거나 부채널 경로로 정보를 탈취할 수 있으므로, WebNN은 보안 컨텍스트(HTTPS)와 교차 출처 격리(Cross-Origin Isolation) 메커니즘을 필수 요건으로 강제한다.

넷째, 개인정보 보호(Privacy)의 양면성이다. 영상, 음성, 문서 등의 원본 데이터가 외부 클라우드 서버로 전송되지 않고 기기 로컬 샌드박스 내부에서만 처리되므로 네트워크 스니핑 위험은 원천 차단된다. 그러나 로컬 브라우저 캐시에 저장된 모델 가중치 파일의 무결성이 훼손될 경우 잘못된 추론 결과가 유도될 수 있으므로 전송 구간의 무결성 검증이 요구된다.

다섯째, 운영체제 레이어 및 하드웨어 벤더 드라이버 의존성이다. WebNN은 운영체제의 DirectML 또는 Core ML 드라이버 구현체를 직접 통과한다 [4]. 이로 인해 구형 그래픽/NPU 드라이버가 설치된 사용자 기기에서는 드라이버 결함으로 인해 브라우저 충돌이 발생하거나 부동소수점 정밀도 손실로 인해 비정상적인 결과(NaN 또는 Infinity)가 도출될 수 있다.

## 8. 다른 방법과 비교

온디바이스 및 브라우저 머신러닝 실행 방식은 대상 하드웨어와 브라우저 지원 범위에 따라 구분된다.

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| WebNN | NPU/GPU 가속을 활용해 지속적인 실시간 비전·오디오 추론을 저전력으로 실행할 때 [2] | 브라우저 표준 엔진 탑재로 추가 런타임 오버헤드 최소, 모델 다운로드 대역폭 필요 [1] | Chromium 중심 구현(사파리·파이어폭스 미지원), 정적 텐서 차원 강제 [3] |
| WebAssembly (WASM + SIMD / XNNPACK) | 사파리, 파이어폭스를 포함한 모든 구형 브라우저에서 절대적인 호환성을 보장해야 할 때 [1] | 수백 KB의 WASM 바이너리 번들 추가, 높은 CPU 코어 점유 및 배터리 소모 [2] | 메인 스레드 경합, 심한 기기 발열, 대형 신경망 모델에서 큰 레이턴시 발생 [2] |
| WebGPU (Compute Shader) | 전용 NPU가 없는 기기에서 복잡한 행렬 병렬 연산 및 LLM 셰이더 파이프라인을 구축할 때 [2] | WGSL 셰이더 작성 및 런타임 컴파일 오버헤드, 대규모 GPU VRAM 점유 [2] | 브라우저 렌더링/컴포지터와 GPU 자원 경합, 전용 NPU 하드웨어 가속기 접근 불가 [2] |
| Chrome Prompt API (Built-in AI) | 별도 가중치 다운로드 없이 브라우저 내장 Gemini Nano로 텍스트 요약·교정을 빠르게 호출할 때 | 번들 모델 활용으로 모델 다운로드 대역폭 0, API 호출 비용 없음 | 특정 텍스트 작업에 한정된 블랙박스 형태, 커스텀 비전·오디오·임베딩 모델 탑재 불가 |

다음과 같은 상황에서는 WebNN을 단독 채택하지 않고 다른 대안을 조합한다.
- 사파리(WebKit)와 파이어폭스(Gecko) 환경을 필수적으로 지원해야 하며, 연산량이 적어 CPU로도 요구 레이턴시를 충족할 수 있을 때는 WebAssembly(WASM) 백엔드를 기본 실행 경로로 설정한다 [1], [3].
- 고성능 외장 GPU 환경에서 대규모 언어 모델(LLM)을 실행하거나 3D WebGL 씬 렌더링 셰이더와 직접 통합된 행렬 연산 파이프라인을 구축할 때는 WebGPU를 선택한다 [2].
- 커스텀 모델 가중치를 배포할 네트워크 대역폭 여유가 없고, 브라우저가 제공하는 Gemini Nano 모델을 통해 단순 텍스트 교정 및 요약 기능만 빠르게 충족하고자 할 때는 Chrome Prompt API를 선택한다.

## 9. 대비와 새로운 시도

WebNN 표준화 그룹과 브라우저 벤더들은 현재의 기술적 제약을 해소하기 위해 4가지 새로운 명세 작업을 진행하고 있다.

첫째, WebNN과 WebGPU 간의 제로 카피 상호운용성(Interoperability)이다. 현재 W3C WebML WG에서는 `exportToGPU()` 명세를 통해 `MLTensor`를 WebGPU의 `GPUBuffer`와 물리 메모리 복사 없이 상호 공유하는 표준을 수립하고 있다. 이 인터페이스가 표준화되면 WebNN NPU에서 추론한 객체 분할 마스크나 이미지 특징 맵을 메모리 복사 없이 곧바로 WebGPU 캔버스 셰이더 파이프라인으로 전달하여 실시간 그래픽 렌더링을 완성할 수 있다.

둘째, 동적 형상(Dynamic Shapes) 지원 확장이다. 트랜스포머 아키텍처 기반의 모델들이 가변 길이 토큰 시퀀스를 처리할 때 겪는 정적 패딩 오버헤드를 줄이기 위해, 컴파일러 차원에서 텐서 차원의 동적 확장을 처리하는 최적화 작업이 진행 중이다.

셋째, 저전력 양자화(Int4, Int8, FP8) 표준 연산자 추가다. 최신 NPU 가속기 하드웨어 칩셋의 특성에 맞추어 추론 정밀도 손실을 최소화하면서도 텐서 가중치 크기와 메모리 대역폭을 획기적으로 줄이는 저전력 양자화 연산자 표준이 추가되고 있다.

넷째, 브라우저 벤더 및 생태계 확장이다. 크로미엄(Chromium) 프로젝트는 인텔, 마이크로소프트, 구글의 긴밀한 협력을 바탕으로 데스크톱 Chrome 및 Edge에서 오리진 트라이얼과 실험 플래그를 통해 점진적인 배포를 이어가고 있다 [3]. 프론트엔드 엔지니어링에서는 ONNX Runtime Web의 다중 실행 프로바이더 설계를 통해 WebNN의 성장 흐름에 맞춘 점진적 기능 향상(Progressive Enhancement) 전략을 수립해야 한다 [6].

## 10. 다른 사람에게 설명하기

1. WebNN API는 브라우저가 DirectML과 Core ML 같은 운영체제 계층을 통해 기기에 내장된 저전력 NPU 및 GPU 하드웨어에 직접 접근하여 신경망 추론을 수행할 수 있도록 돕는 W3C 표준 웹 인터페이스다.
2. 기존 WASM의 과도한 CPU 점유와 WebGPU의 NPU 미지원 한계를 극복하고, MLTensor 기반의 제로 카피 파이프라인을 통해 연속 추론의 지연 시간을 획기적으로 단축한다.
3. 실무에서는 ONNX Runtime Web 및 Transformers.js의 Execution Provider로 즉시 결합되며, 인텔 Core Ultra NPU 환경에서 기존 대비 최대 5.8배 빠른 속도와 압도적인 저전력 효율을 제공한다.

스스로 확인할 질문:
1. WebNN이 브라우저 렌더링 파이프라인이나 컴포지터 스레드와 GPU 자원을 다투지 않고 저전력으로 실시간 상시 추론을 유지할 수 있는 하드웨어적 이유는 무엇인가?
2. 초기 명세의 `compute()` 메서드와 최신 명세의 `context.dispatch()` 및 `MLTensor` 방식 간의 메모리 복사 관점에서의 핵심 차이는 무엇인가?
3. 프로덕션 웹 애플리케이션에서 WebNN을 도입할 때 사파리 및 파이어폭스의 미지원 파편화와 NPU의 정적 형상 제약을 극복하기 위해 취해야 할 아키텍처 설계는 무엇인가?

## 핵심 낱말

- `MLContext` — WebNN에서 NPU·GPU·CPU 하드웨어 백엔드 연결과 텐서 자원을 총괄하는 실행 컨텍스트
- `MLGraphBuilder` — 신경망의 연산자(Operator)와 텐서를 연결하여 계산 그래프를 구성하는 빌더 객체
- `MLTensor` — 가속기(NPU/GPU) 메모리에 상주하며 연속 추론 시 제로 카피를 실현하는 불투명 버퍼
- `dispatch` — 컴파일된 MLGraph의 연산 작업을 하드웨어 가속기 타임라인에 비동기로 등록하는 실행 명령
- `Execution Provider` — ONNX Runtime 등이 다양한 가속 백엔드(WebNN, WebGPU, WASM)를 통일된 인터페이스로 교체·연결하는 추상화 계층
- `NPU (Neural Processing Unit)` — 신경망 행렬 연산에 특화되어 GPU 대비 매우 적은 전력으로 상시 추론을 처리하는 전용 하드웨어 가속기
- `Multiplexing` — 하나의 전송 연결 안에서 여러 데이터 스트림을 독립적으로 동시에 다중화하여 전송하는 네트워크 기법 (다시)
- `Backpressure` — 수신 측의 데이터 처리 역량에 맞춰 송신 측의 데이터 공급 흐름을 능동적으로 제어하는 배압 기법 (다시)

## 참고 자료

1. [Web Neural Network API - W3C Working Draft](https://www.w3.org/TR/webnn/)
2. [Accelerate client-side AI with WebNN - Chrome for Developers](https://developer.chrome.com/docs/ai/webnn-webgpu)
3. [Web Neural Network API - Chrome Platform Status](https://chromestatus.com/feature/5176273954144256)
4. [WebNN Developer Preview on Windows with DirectML - Microsoft](https://learn.microsoft.com/en-us/windows/ai/directml/webnn-overview)
5. [Accelerating Web AI with WebNN on Intel Core Ultra Processors - Intel](https://community.intel.com/t5/Blogs/Tech-Innovation/Artificial-Intelligence-AI/Accelerating-Web-AI-with-WebNN/ba-p/1589332)
6. [WebNN Execution Provider - ONNX Runtime](https://onnxruntime.ai/docs/execution-providers/webnn-execution-provider.html)
7. [Transformers.js Documentation - Hugging Face](https://huggingface.co/docs/transformers.js/en/index)
조사: 2026-11-30

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
