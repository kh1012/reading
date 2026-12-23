# 261223 WebGPU API

> 현대 GPU 아키텍처를 웹에 직접 노출해 3D 렌더링과 온디바이스 AI 추론을 가속하는 W3C 표준 API · 분야: FE × AI · Baseline: Limited availability · 읽는 시간 약 6분

## 1. 왜 쓰는가

브라우저 안에서 생성형 AI와 머신러닝 모델을 직접 실행하는 서비스가 빠르게 늘고 있다. Hugging Face Transformers.js v3는 ONNX Runtime Web의 WebGPU 백엔드를 통합해 임베딩과 Whisper 음성 인식에서 기존 WASM 대비 최대 100배 빠른 추론 속도를 기록했다 [11]. WebLLM은 Llama-3.1-8B를 브라우저 탭에서 실행하며 Apple M3 Max 기준 약 41.1 tokens/sec으로 동일 기기 네이티브(Metal) 성능의 71~80%를 유지했다 [13]. Google Meet은 실시간 배경 흐림과 세그멘테이션 파이프라인을 WebGPU로 오프로드해 CPU 부하와 배터리 소모를 줄였고 [9], Babylon.js는 Render Bundles로 복잡한 3D 씬 제출 속도를 10배 이상 높였으며 TensorFlow.js 이미지 확산 모델은 WebGL 대비 3배 이상 빨라졌다 [6]. Three.js와 Figma 역시 핵심 렌더링 파이프라인에 WebGPU를 채택했다 [6].

WebGPU 이전에는 이런 워크로드를 브라우저 GPU에서 효율적으로 처리하기 어려웠다. 2011년 도입된 OpenGL ES 기반 WebGL에는 범용 컴퓨트 셰이더가 없어 행렬 곱셈·합성곱·어텐션 같은 텐서 연산을 2D 텍스처 읽고 쓰기로 우회해야 했고, 드라이버 상태 검증 오버헤드도 컸다 [1][12]. CPU에서 동작하는 WebAssembly(WASM)는 대규모 행렬 연산에서 GPU 대비 수십 배에서 최대 100배까지 느리다 [11]. WebGPU API는 Vulkan·Metal·Direct3D 12 같은 현대 명시적 GPU API에 직접 대응해 낮은 CPU 오버헤드로 3D 렌더링과 범용 GPU 연산(GPGPU)을 1급 기능으로 지원하기 위해 등장했다 [1][4][8].

## 2. 핵심 개념

WebGPU와 전용 셰이더 언어 `WGSL`(WebGPU Shading Language)은 `WICG (Web Platform Incubator Community Group)`나 WHATWG가 아닌 W3C GPU for the Web Working Group에서 표준화하며, 두 스펙 모두 W3C Candidate Recommendation 단계에 도달했다 [2][3].

![WebGPU 실행 계층과 CPU-GPU 메모리 분리 구조](assets/261223-webgpu-architecture.svg)

- **`GPUAdapter`와 `GPUDevice`**: `GPUAdapter`는 시스템의 물리 GPU와 드라이버 구현을 대표하고, `GPUDevice`는 버퍼·파이프라인·명령 큐를 생성하는 논리 장치다 [1][2].
- **`WGSL`**: Rust와 유사한 정적 타입 문법과 배열 경계 검사를 제공하는 전용 셰이더 언어로, 브라우저가 플랫폼에 따라 Vulkan·Metal·Direct3D 12 코드로 변환한다 [3].
- **`compute shader`와 `workgroup`**: `compute shader`는 화면 렌더링과 무관하게 GPU의 다수 스레드에서 범용 병렬 연산을 실행하는 프로그램이다 [1][2]. 실행 시 스레드는 공유 메모리와 동기화를 함께 쓰는 `workgroup` 단위로 묶이며, 크기는 `@workgroup_size`로 지정한다 [2][3].
- **`GPUBuffer`와 `staging buffer`**: `GPUBuffer`는 GPU 메모리에 할당되는 원시 바이너리 블록이다 [1][2]. GPU 메모리는 CPU 힙과 분리되어 있어 JavaScript로 결과를 읽으려면 `staging buffer`에 복사한 뒤 비동기 매핑을 거쳐야 한다 [1][2].
- **`shader-f16`과 `subgroups`**: 16비트 반정밀도 부동소수점 연산으로 메모리 대역폭 병목을 줄이는 `shader-f16`과, 워크그룹 내부 스레드 간 공유 메모리 없이 SIMD 수준에서 데이터를 교환·집계하는 `subgroups` 확장이 제공된다 [9].

![컴퓨트 셰이더 실행 공간 구조](assets/261223-compute-dispatch-grid.svg)

## 3. 동작 원리

WebGPU 연산은 초기화, 파이프라인 사전 검증, 커맨드 인코딩과 큐 제출, 비동기 결과 읽기의 4단계로 동작한다 [1][2]. 커맨드 인코더에 명령을 기록할 때는 GPU가 즉시 계산하지 않으며, `device.queue.submit()`으로 명령 버퍼를 제출한 뒤 GPU 타임라인에서 비동기로 실행된다 [1][2].

```diagram
종류: 시퀀스
[JS / Worker]
[GPUDevice]
[GPUQueue]
[GPU 메모리]
== 초기화 및 파이프라인 구성 ==
JS / Worker -> GPUDevice : requestAdapter() 후 requestDevice()
GPUDevice --> JS / Worker : GPUDevice 반환
JS / Worker -> GPUDevice : createShaderModule() · createComputePipeline()
== 커맨드 기록 및 비동기 제출 ==
JS / Worker -> GPUDevice : createCommandEncoder() · dispatchWorkgroups()
JS / Worker -> GPUDevice : copyBufferToBuffer(storage에서 staging으로)
JS / Worker -> GPUQueue : queue.submit([commandBuffer])
GPUQueue -> GPU 메모리 : 컴퓨트 패스 실행 및 스테이징 복사
== 결과 읽기 ==
JS / Worker -> GPU 메모리 : staging.mapAsync(READ)
GPU 메모리 --> JS / Worker : 매핑 완료 Promise resolve
JS / Worker -> JS / Worker : getMappedRange() 복사 후 unmap()
```

초기화는 `navigator.gpu.requestAdapter()`로 `GPUAdapter`를 얻고 `adapter.requestDevice()`로 `GPUDevice`를 생성하는 비동기 2단계다 [1][2]. 이후 `createShaderModule()`과 `createComputePipeline()`으로 파이프라인 상태를 미리 검증·확정해 호출 시점의 CPU 검증 비용을 줄인다 [1][2][4].

연산 결과를 JavaScript로 회수할 때는 `GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ` 플래그로 만든 `staging buffer`에 `copyBufferToBuffer()`로 데이터를 옮긴 뒤 `mapAsync(GPUMapMode.READ)` → `getMappedRange()` → `unmap()` 순서를 밟는다 [1][2]. GPU 검증과 실행이 메인 스레드와 비동기로 분리되므로 일반 `try...catch`로 오류를 잡을 수 없으며, `device.pushErrorScope('validation' | 'out-of-memory' | 'internal')`·`popErrorScope()` 스택과 복구 불가능한 손실을 알리는 `device.lost` Promise로 오류를 처리한다 [1][2].

## 4. 기본 사용법

아래 코드는 `Float32Array` 각 원소에 2를 곱하는 완전한 컴퓨트 셰이더 실행 예시다 [1][2][3].

```js
async function doubleOnGPU(values) {
  if (!navigator.gpu) throw new Error('WebGPU 미지원');
  const adapter = await navigator.gpu.requestAdapter();
  if (!adapter) throw new Error('사용 가능한 GPUAdapter 없음');
  const device = await adapter.requestDevice();

  device.pushErrorScope('validation');
  const input = new Float32Array(values);
  const byteLength = input.byteLength;

  const storageBuffer = device.createBuffer({
    size: byteLength,
    usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_SRC | GPUBufferUsage.COPY_DST,
  });
  device.queue.writeBuffer(storageBuffer, 0, input);

  const stagingBuffer = device.createBuffer({
    size: byteLength,
    usage: GPUBufferUsage.MAP_READ | GPUBufferUsage.COPY_DST,
  });

  const shaderModule = device.createShaderModule({
    code: `
      @group(0) @binding(0) var<storage, read_write> data: array<f32>;
      @compute @workgroup_size(64)
      fn main(@builtin(global_invocation_id) id: vec3<u32>) {
        if (id.x < arrayLength(&data)) { data[id.x] = data[id.x] * 2.0; }
      }
    `,
  });

  const pipeline = device.createComputePipeline({
    layout: 'auto',
    compute: { module: shaderModule, entryPoint: 'main' },
  });
  const bindGroup = device.createBindGroup({
    layout: pipeline.getBindGroupLayout(0),
    entries: [{ binding: 0, resource: { buffer: storageBuffer } }],
  });

  const encoder = device.createCommandEncoder();
  const pass = encoder.beginComputePass();
  pass.setPipeline(pipeline);
  pass.setBindGroup(0, bindGroup);
  pass.dispatchWorkgroups(Math.ceil(input.length / 64));
  pass.end();
  encoder.copyBufferToBuffer(storageBuffer, 0, stagingBuffer, 0, byteLength);
  device.queue.submit([encoder.finish()]);

  await stagingBuffer.mapAsync(GPUMapMode.READ);
  const result = new Float32Array(stagingBuffer.getMappedRange().slice(0));
  stagingBuffer.unmap();

  const err = await device.popErrorScope();
  if (err) throw new Error(err.message);
  return result;
}
```

- 2~5줄: `navigator.gpu` 존재를 확인하고 `requestAdapter()`와 `requestDevice()`로 물리 어댑터와 논리 장치를 획득한다 [1][2].
- 7~9줄: 비동기 검증 오류를 수집할 에러 스코프를 열고 입력 배열과 바이트 크기를 준비한다 [1][2].
- 11~15줄: 셰이더가 읽고 쓸 `storageBuffer`를 생성한 뒤 `queue.writeBuffer()`로 입력 데이터를 GPU 메모리에 올린다 [1][2].
- 17~20줄: CPU 읽기 전용 `stagingBuffer`를 `MAP_READ | COPY_DST` 플래그로 생성한다 [1][2].
- 22~30줄: 64개 스레드 단위 워크그룹으로 각 인덱스를 2배 계산하는 WGSL 컴퓨트 셰이더 모듈을 컴파일한다 [2][3].
- 32~39줄: 컴퓨트 파이프라인을 생성하고 0번 바인드 그룹 슬롯에 `storageBuffer`를 연결한다 [1][2].
- 41~48줄: `CommandEncoder`에 워크그룹 디스패치와 스테이징 버퍼 복사 명령을 기록한 뒤 `queue.submit()`으로 제출한다 [1][2].
- 50~56줄: `mapAsync()` 완료 후 `slice(0)`으로 CPU 메모리에 복사하고 `unmap()`으로 해제한 뒤 `popErrorScope()` 결과를 확인한다 [1][2].

## 5. 실무 예시

### 사례 1. Hugging Face Transformers.js v3 — Web Worker 추론과 폴백

- **상황**: 브라우저에서 임베딩이나 Whisper 음성 인식을 실행할 때 WASM은 CPU 연산 한계로 지연이 크고, 메인 스레드에서 추론하면 화면 입력이 멈춘다 [11].
- **코드**:
```js
// worker.js
import { pipeline } from '@huggingface/transformers';

const device = self.navigator?.gpu ? 'webgpu' : 'wasm';
const extractor = await pipeline('feature-extraction', 'Xenova/all-MiniLM-L6-v2', { device });

self.onmessage = async ({ data }) => {
  const output = await extractor(data.text);
  self.postMessage(output.data);
};
```
- **결과**: ONNX Runtime Web의 WebGPU 백엔드를 적용한 Transformers.js v3는 임베딩과 Whisper 음성 인식 추론에서 기존 WASM 대비 최대 100배 빠른 성능을 보였다 [11].
- **주의점**: 양자화(`q4`/`q8`)를 거쳐도 모델 가중치가 수백 MB~수 GB에 달하므로 Cache API·IndexedDB 로컬 캐싱과 미지원 기기용 WASM 폴백을 반드시 병행해야 한다 [11][12].

### 사례 2. Microsoft ONNX Runtime Web — Segment Anything 가속과 IO Binding

- **상황**: Segment Anything처럼 인코더와 디코더가 연속 실행되는 모델은 중간 텐서를 CPU로 매번 복사하면 GPU 가속 효과가 줄어든다 [12].
- **코드**:
```js
import * as ort from 'onnxruntime-web/webgpu';

const session = await ort.InferenceSession.create('/sam-encoder.onnx', {
  executionProviders: ['webgpu', 'wasm'],
});
const gpuTensor = ort.Tensor.fromGpuBuffer(gpuBuffer, {
  dataType: 'float32',
  dims: [1, 256, 64, 64],
});
```
- **결과**: Intel Core i9 + NVIDIA RTX 3060 노트북 벤치마크에서 Segment Anything 인코더 19배, 디코더 3.8배 가속을 달성했고 `Tensor.fromGpuBuffer` 기반 IO Binding으로 중간 텐서의 CPU-GPU 복사를 제거했다 [12].
- **주의점**: 대용량 모델 가중치가 스펙 기본 `maxBufferSize`(256MB)나 `maxStorageBufferBindingSize`(128MB)를 넘으면 `requestDevice({ requiredLimits })`로 상향을 요청해야 한다 [1][2].

### 사례 3. Google Meet과 WebLLM — `shader-f16`·`subgroups` 최적화

- **상황**: 실시간 비디오 세그멘테이션(Google Meet)과 브라우저 내 LLM 추론(WebLLM)은 행렬-벡터 곱셈과 메모리 대역폭이 주된 병목이다 [9][13].
- **코드**:
```js
const adapter = await navigator.gpu.requestAdapter();
const canOptimize = adapter.features.has('shader-f16') && adapter.features.has('subgroups');
const device = await adapter.requestDevice(
  canOptimize ? { requiredFeatures: ['shader-f16', 'subgroups'] } : undefined,
);
// WGSL 상단 선언: enable f16, subgroups;
```
- **결과**: Google Meet은 Chrome 134의 `subgroups` 기능을 행렬-벡터 곱셈 셰이더에 벤치마크해 일부 기기에서 2.3~2.9배 속도 향상을 확인했다 [9]. WebLLM은 사전 컴파일된 WebGPU 커널과 Web Worker·Service Worker 분리로 Apple M3 Max에서 Llama-3.1-8B를 약 41.1 tokens/sec으로 구동하며 UI 프리징을 방지했다 [13].
- **주의점**: `shader-f16`과 `subgroups`는 선택 기능이므로 `adapter.features.has()` 검사가 필수이며, 둘을 함께 쓰려면 디바이스 요청 시 모두 활성화하고 WGSL에도 `enable f16, subgroups;`를 함께 선언해야 한다 [9].

## 6. 장점 · 단점

| 장점 | 단점 |
| --- | --- |
| 컴퓨트 셰이더 1급 지원으로 2D 텍스처 우회 없이 행렬 연산·AI 추론 구현 [1][12] | 어댑터·디바이스·파이프라인·바인드 그룹·정렬 등 저수준 보일러플레이트와 높은 진입 장벽 [1][2] |
| 사전 파이프라인 검증과 Render Bundles 재사용으로 CPU 오버헤드 대폭 절감 [1][6] | GPU-CPU 메모리 분리로 `staging buffer` 복사와 `mapAsync()` 비동기 왕복 비용 발생 [1][2] |
| 클라이언트 GPU 실행으로 서버 비용 절감, 데이터 로컬 유지, 오프라인 추론 가능 [11][13] | 양자화(`q4`/`q8`) 후에도 수백 MB~수 GB 모델 다운로드와 기기별 VRAM OOM 위험 [11][13] |
| WGSL 정적 타입·경계 검사 기반의 메모리 안전성과 멀티 백엔드 이식성 [3] | WGSL 콜드 스타트 컴파일 지연과 `pushErrorScope()`·`device.lost` 기반 비동기 디버깅 난이도 [1][2] |
| Transformers.js·ONNX Runtime Web·WebLLM·Three.js·Babylon.js 등 생태계 성숙 [6][11][12][13] | 플랫폼·드라이버 편차로 WASM·WebGL 폴백 유지 비용 발생 [1][5][8] |

## 7. 한계와 함정

- **경계 사례**: 스펙상 기본 최소 한도인 `maxBufferSize`(256MB)와 `maxStorageBufferBindingSize`(128MB)를 넘는 LLM 가중치 버퍼는 `requiredLimits`를 요청하지 않으면 검증 오류로 실패한다 [1][2]. 또한 드라이버 충돌, 연산 타임아웃(TDR), VRAM 부족, 백그라운드 탭 자원 회수 시 `device.lost`로 장치가 영구 손실되므로 파이프라인·버퍼 재생성 복구 로직이 필요하다 [1][2]. Firefox Linux·Android와 구형 모바일 드라이버, 하드웨어 가속이 꺼진 기업 환경도 반드시 고려해야 한다 [1][5][8].
- **성능**: WGSL 셰이더 컴파일 콜드 스타트가 발생하며, 잦은 CPU-GPU 스테이징 복사는 GPU 이득을 상쇄한다 [1][2][3]. 무거운 파이프라인 생성이나 추론을 메인 스레드에서 실행하면 INP와 `requestAnimationFrame` 주기가 깨지므로 Web Worker 분리와 비동기 파이프라인 생성이 필수다 [11][13].
- **접근성**: WebGPU 렌더링 결과를 캔버스에 직접 그리면 시맨틱 DOM이 생성되지 않으므로, 스크린 리더와 키보드 사용자를 위한 별도 DOM 동기화 구조를 함께 설계해야 한다.
- **보안**: WebGPU는 HTTPS나 `localhost` 같은 `SecureContext`에서만 노출된다 [1][2]. 고정밀 시간 측정을 악용한 타이밍 사이드채널 공격을 막기 위해 `timestamp-query`는 선택 기능으로 제한된다 [2].
- **개인정보**: `GPUSupportedLimits`와 VRAM 할당 실패 패턴이 하드웨어 핑거프린팅 및 메모리 프로빙에 쓰일 수 있다 [2]. W3C 스펙은 브라우저가 기기 설정을 표준 버킷(최대 32개 이하 구분 권고)으로 정규화하고 `device.lost` 에러 메시지에 시스템 세부 정보를 담지 않도록 규정하므로, 앱이 실제 물리 GPU 사양을 100% 파악하기 어렵다 [2].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| --- | --- | --- | --- |
| **WebGPU API** | 브라우저 내 AI 추론(BYOM), 대규모 병렬 연산, 고성능 3D 렌더링 | 높은 초기 구현 복잡도, 모델 다운로드 및 로컬 캐싱 필요 | Limited availability, VRAM 상한, 비동기 메모리 읽기 비용 [1][5] |
| **WebGL 2** | 구형 기기 전반의 호환성이 필요한 2D/3D 렌더링 및 레거시 폴백 | 낮은 도입 장벽, 넓은 생태계 | 컴퓨트 셰이더 부재로 텐서 연산을 2D 텍스처로 우회, 상태 검증 오버헤드 큼 [1][12] |
| **WebAssembly (WASM)** | CPU 기반 범용 연산, WebGPU 미지원 환경의 자동 폴백 | GPU 드라이버 파편화·VRAM 제약 없음 | 대규모 행렬 곱셈·트랜스포머 추론에서 WebGPU 대비 수십~최대 100배 느림 [11] |
| **WebNN API** | 셰이더 작성 없이 OS 프레임워크(Core ML·DirectML)·NPU에 추론 위임 | 고수준 그래프로 구현 단순 | 커스텀 연산·렌더링 통합·저수준 메모리 제어는 WebGPU보다 제한적 [14] |
| **Chrome Built-in AI** | 모델 번들 관리 없이 브라우저 내장 모델(Gemini Nano 등)로 텍스트 작업 | 앱 번들 크기 증가 없음 | 특정 브라우저·데스크톱 하드웨어 요건과 내장 모델에 종속 |

**WebGPU를 고르지 않는 경우**: 구형 기기 지원이 최우선이고 기본 3D 렌더링만 필요하다면 WebGL 2가 적합하다. 연산 규모가 작거나 드라이버 파편화를 피해야 한다면 WASM 단독 실행이 단순하다. 커스텀 셰이더 없이 NPU·OS ML 엔진에 표준 신경망 그래프 추론만 맡길 때는 WebNN API를, 앱 번들 부담 없이 내장 모델로 간단한 생성 기능을 붙일 때는 Chrome Built-in AI를 선택한다. 반대로 Whisper·Llama·임베딩 같은 오픈웨이트 모델을 개발자가 직접 선택해 크로스 브라우저로 실행(BYOM)해야 한다면 WebGPU가 적합하다.

## 9. 대비와 새로운 시도

- **3대 엔진 탑재와 Baseline 진입 추진**: Chrome 113(데스크톱)·Chrome 121(Android 12+), Firefox 141(2025년 7월 Windows, Rust 기반 `wgpu`·D3D12)과 Firefox 145(macOS), Safari 26.0(macOS·iOS·iPadOS·visionOS, Metal 매핑)까지 주요 3대 엔진에 모두 탑재되었다 [4][6][7][8]. 현재는 Firefox의 Linux·Android 안정화와 WPT(Web Platform Tests)·CTS(Conformance Test Suite) 통과율 확대를 통해 공식 Baseline(Newly available) 진입이 추진 중이다 [1][5][8].
- **WebGPU Compatibility Mode**: Chrome 146에서 `navigator.gpu.requestAdapter({ featureLevel: 'compatibility' })`가 정식 출시되어 OpenGL ES 3.1 기반 구형 Android·ChromeOS 기기까지 WebGPU 적용 범위가 넓어졌으며, Windows Direct3D 11 등 구형 드라이버 확장이 이어지고 있다 [10].
- **Subgroups 및 WGSL SIMD 고도화**: Chrome 134의 `subgroups` 도입 이후 Chrome 144(`subgroup_id`)·145(`subgroup_uniformity`)와 Safari 27.3에 탑재되었고, Firefox(`wgpu`) 구현 및 `@subgroup_size` 제어 확장이 진행 중이다 [9].
- **WebNN–WebGPU 제로 카피 연동**: W3C WebNN API에서 `exportableToGPU: true`로 생성한 `MLTensor`를 `mlContext.exportToGPU()`로 내보내면 NPU·OS ML 엔진의 추론 결과를 CPU 복사 없이 WebGPU 후처리·렌더링 파이프라인에 바로 연결할 수 있다 [14].
- **post-v1 행렬·리소스 확장**: W3C GPU for the Web 커뮤니티 그룹에서는 Tensor Core·Matrix Core 같은 하드웨어 행렬 연산 유닛을 WGSL에서 직접 활용하는 Cooperative Matrices(MMA) 제안과, 대규모 3D 씬 및 LLM 추론에서 바인드 그룹 한도를 넘어 다수의 버퍼·텍스처를 동적 색인하는 Bindless 리소스 아키텍처가 논의·설계 중이다.

## 10. 다른 사람에게 설명하기

WebGPU API는 Vulkan·Metal·Direct3D 12 같은 현대 GPU 인터페이스를 웹에 직접 노출해 낮은 CPU 오버헤드로 3D 렌더링과 WGSL 기반 범용 GPU 연산을 실행하는 W3C 표준이다. 기존 WebGL과 달리 컴퓨트 셰이더를 1급 기능으로 지원해 Transformers.js·ONNX Runtime Web·WebLLM 같은 브라우저 내 AI 추론을 WASM 대비 최대 수십~100배 가속한다. 주요 3대 엔진에 모두 출하되었지만 공식 Baseline은 아직 Limited availability이므로 실무에서는 Web Worker 분리, 모델 로컬 캐싱, WASM 폴백과 함께 설계해야 한다.

- WebGPU에서 연산 결과를 JavaScript로 읽어올 때 `staging buffer`와 `mapAsync()` 단계가 반드시 필요한 이유는 무엇인가?
- 브라우저 내 AI 추론에서 일반 `try...catch` 대신 `pushErrorScope()`와 `device.lost`를 별도로 다뤄야 하는 이유는 무엇인가?
- 모델 가중치가 256MB를 넘거나 구형 기기에서도 동작해야 하는 AI 웹 앱을 설계할 때, WebGPU 초기화와 폴백 전략은 어떻게 구성해야 하는가?

## 핵심 낱말

- `WGSL` — WebGPU 전용 셰이더 언어로, Rust와 유사한 정적 타입 문법과 안전성을 갖추어 Vulkan·Metal·D3D12로 변환된다.
- `compute shader` — 화면 렌더링과 무관하게 GPU의 다수 스레드에서 행렬 곱셈 같은 범용 병렬 연산(GPGPU)을 수행하는 셰이더 프로그램.
- `workgroup` — 컴퓨트 셰이더 실행 시 공유 메모리와 동기화를 함께 쓰는 스레드 묶음 단위로, `@workgroup_size`로 크기를 정한다.
- `GPUBuffer` — GPU 메모리에 할당되는 원시 바이너리 데이터 블록으로, 연산용 스토리지 버퍼나 CPU 읽기용 스테이징 버퍼로 쓰인다.
- `staging buffer` — GPU 전용 메모리와 CPU(JavaScript) 사이에서 `mapAsync()`로 데이터를 복사·교환하기 위해 두는 중간 버퍼.
- `shader-f16` — WGSL에서 16비트 반정밀도 부동소수점(`f16`)을 허용해 AI 텐서 연산의 메모리 대역폭 병목을 줄이는 선택 기능.
- `subgroups` — 워크그룹 내부 스레드들이 공유 메모리를 거치지 않고 SIMD 수준으로 데이터를 교환·집계하게 해주는 병렬 확장 기능.
- `WICG (Web Platform Incubator Community Group)` — 웹 플랫폼 초기 제안을 인큐베이팅하는 W3C 커뮤니티 그룹으로, WebGPU와 WGSL은 이곳이 아닌 W3C GPU for the Web Working Group에서 표준화한다. (다시)

## 참고 자료

1. [MDN Web Docs — WebGPU API](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API)
2. [W3C — WebGPU Specification](https://www.w3.org/TR/webgpu/)
3. [W3C — WebGPU Shading Language (WGSL)](https://www.w3.org/TR/WGSL/)
4. [web.dev — WebGPU is now supported in major browsers](https://web.dev/blog/webgpu-supported-major-browsers)
5. [Web Platform Status — WebGPU](https://webstatus.dev/features/webgpu)
6. [Chrome for Developers — Chrome ships WebGPU](https://developer.chrome.com/blog/webgpu-release)
7. [WebKit Blog — WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)
8. [Mozilla Gfx Team Blog — Shipping WebGPU on Windows in Firefox 141](https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/)
9. [Chrome for Developers — What's New in WebGPU (Chrome 134)](https://developer.chrome.com/blog/new-in-webgpu-134)
10. [Chrome for Developers — What's New in WebGPU (Chrome 146)](https://developer.chrome.com/blog/new-in-webgpu-146)
11. [Hugging Face Blog — Transformers.js v3: WebGPU Support, New Models & Tasks, and More…](https://huggingface.co/blog/transformersjs-v3)
12. [Microsoft Open Source Blog — ONNX Runtime Web unleashes generative AI in the browser using WebGPU](https://opensource.microsoft.com/blog/2024/02/29/onnx-runtime-web-unleashes-generative-ai-in-the-browser-using-webgpu/)
13. [arXiv — WebLLM: A High-Performance In-Browser LLM Inference Engine (arXiv:2412.15803)](https://arxiv.org/abs/2412.15803)
14. [W3C — Web Neural Network API (WebNN)](https://www.w3.org/TR/webnn/)

조사: 2026-12-23

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
