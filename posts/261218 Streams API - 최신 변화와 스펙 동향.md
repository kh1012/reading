# 261218 Streams API - 최신 변화와 스펙 동향

> 다시 보기 · 관점: 최신 변화와 스펙 동향 · 처음 글: 261114 Streams API · 분야: 비동기 · 동시성 · 읽는 시간 약 5분

## 1. 지난번 핵심

Streams API는 대용량 데이터를 전체 버퍼링 없이 청크 단위로 점진적 처리·변환·소비하는 웹 표준 비동기 데이터 파이프라인이다 [1][2]. `highWaterMark`에서 현재 내부 큐 크기를 뺀 `desiredSize`가 0 이하일 때 생산을 멈추는 `backpressure` 제어로 메모리 스파이크와 OOM 크래시를 방지한다 [1]. 독점 리더 잠금과 `ReadableStreamBYOBReader` 제로 카피 바이트 스트림을 지원해 LLM 토큰 스트리밍과 `fetch()` 업로드 스트리밍의 기반으로 활용된다 [1][3][7][9].

## 2. 이번 관점: 최신 변화와 스펙 동향

WHATWG가 리빙 스탠다드로 관리하는 Streams Standard는 2025~2026년 브라우저 호환성 공백을 대부분 채우는 동시에 구조적 성능 논쟁에 들어섰다 [1][4][5]. `ReadableStream`(2019년 1월), `WritableStream`(2022년 5월), `TransformStream`(2022년 6월), `TextDecoderStream`(2022년 9월), `CompressionStream`(2023년)은 이미 Baseline Widely available이며 2025년 1월 `Response.prototype.bytes()`가 Baseline Newly available에 도달했다 [2][8]. 이어 2026년 3월 24일 출시된 Safari 26.4가 `ReadableByteStream`, `ReadableStreamBYOBReader`, `ReadableStream[Symbol.asyncIterator]`를 탑재해 BYOB가 Baseline Newly available(2026년 3월)이 되었고 Chrome 124+·Firefox·Safari 26.4+에서 `for await...of` 순회가 동작한다 [2][3][7].

다만 2026년 말 기준 벤더 간 지원 격차가 일부 남아 있다 [2][7]. `ReadableStream.from()`은 Firefox 117+와 Safari 27이 지원하지만 Chrome/Chromium 정식 지원이 빠져 Limited availability에 머물며 WPT 테스트와 Web IDL 시퀀스 이슈를 정리 중이다 [2]. `fetch()` 요청 본문에 스트림을 넘기는 `duplex: 'half'`는 HTTPS 위의 HTTP/2·HTTP/3에서 Chrome 105+와 Safari 27.3이 지원하지만 Firefox는 미지원이다 [7].

같은 시기 서버·엣지 런타임 진영에서는 2014~2016년 설계의 오버헤드가 공론화되었다 [4]. 2026년 2월 27일 Cloudflare 수석 엔지니어 James M. Snell은 청크당 Promise·마이크로태스크·락 상태 머신·단기 객체 생성 비용, 권고형 `backpressure`, BYOB의 detach 관리와 `TransformStream` 비호환성을 지적했다 [4]. 이 논의는 웹 호환 서버 런타임 표준화 위원회 `WinterTC`(Ecma TC55) 산하 `WinterTC55/iter-streams` 제안으로 이어져 `AsyncIterable<Uint8Array[]>` 배칭, 지연 pull-through 변환, `strict`·`unbounded`·`drop-oldest`·`drop-newest` 명시적 백프레셔 정책을 탐구하고 있다 [6]. 이에 원 설계자 Domenic Denicola는 2026년 2월 28일 플랫폼 I/O와 Promise 통합 배경을 설명하면서도 pull 기반 단순화의 장점을 일부 인정했다 [5].

![WHATWG Web Streams와 WinterTC55/iter-streams 처리 구조 비교](assets/261218-streams-architecture.svg)

## 3. 실증 사례

- **Cloudflare `jasnell/new-streams`와 `WinterTC55/iter-streams`** — 상황: 1KB 단위 등 고빈도 소형 청크에서 청크당 Promise·락·GC 병목이 발생했다 [4]. 한 일: `AsyncIterable<Uint8Array[]>` 배칭과 지연 pull-through 파이프라인으로 재설계했다 [4][6]. 결과: Cloudflare Workers·Node.js·Deno·Bun 및 주요 브라우저 벤치마크에서 기존 Web Streams 대비 2배~120배 빠른 성능을 기록했다 [4]. 출처: [4][6].
- **WordPress Playground와 `CompressionStream`** — 상황: 브라우저 내 Wasm PHP·SQLite 부팅 시 OPFS 스트리밍 해제에서 WebKit BYOB 미지원(Bugzilla #283065)이 걸림돌이었고, 일반 압축에는 약 45~50KB(minified) 외부 `zlib`/`pako` 번들이 필요했다 [7][8]. 한 일: Safari 26.4의 `ReadableByteStream`·BYOB 탑재로 WebKit 제약을 해소했고, gzip·deflate 파이프라인에는 `pipeThrough(new CompressionStream('gzip'))`을 사용한다 [3][7][8]. 결과: 전 주요 브라우저에서 제로 카피 바이트 스트림 처리가 가능해졌고 외부 번들 없이 일정한 메모리로 압축·해제한다 [7][8]. 출처: [3][7][8].
- **AI 토큰 스트리밍과 React SSR** — 상황: LLM 스트리밍과 서버 렌더링은 런타임별 청크 오버헤드 차이가 크다 [9][10]. 한 일: Chrome Prompt API는 `LanguageModel.create()` 후 `session.promptStreaming()`이 `ReadableStream`을 반환해 `for await...of`와 `AbortSignal` 중단을 지원하며 [9], Vercel AI SDK는 `streamText().toUIMessageStreamResponse()`로 공급자 비동기 이터러블을 `ReadableStream` 기반 UI 스트림으로 변환해 `useChat` 훅과 연결한다. React SSR은 Edge·Workers·Deno에 `renderToReadableStream`, Node.js에 `renderToPipeableStream`을 분리 권장한다 [10]. 결과: 브라우저·엣지는 단일 웹 스트림으로 통합하고 Node.js는 청크당 오버헤드를 회피한다 [9][10]. 출처: [9][10].

## 4. 코드로 확인하기

```js
const byteStream = new ReadableStream(
  {
    type: 'bytes',
    pull(controller) {
      if (controller.desiredSize <= 0) return;
      const view = controller.byobRequest?.view;
      if (view) {
        new Uint8Array(view.buffer, view.byteOffset, view.byteLength).set([72, 105]);
        controller.byobRequest.respond(2);
      } else {
        controller.enqueue(new Uint8Array([72, 105]));
      }
      controller.close();
    },
  },
  { highWaterMark: 16 }
);
const reader = byteStream.getReader({ mode: 'byob' });
try {
  const { value } = await reader.read(new Uint8Array(8));
  console.log(new TextDecoder().decode(value));
} finally { reader.releaseLock(); }
const s = new ReadableStream({ start(c) { c.enqueue('a'); c.enqueue('b'); c.close(); } });
for await (const x of s.values({ preventCancel: true })) { console.log(x); break; }
for await (const x of s) console.log(x);
console.log('ReadableStream.from:', typeof ReadableStream.from === 'function');
```

- `1~3줄, 16줄`: `type: 'bytes'`와 바이트 단위 `highWaterMark: 16`으로 바이트 스트림을 생성한다 [1].
- `4~6줄`: `pull(controller)`에서 `desiredSize <= 0`이면 생산을 멈추고 `byobRequest?.view` 존재 여부를 확인한다 [1][3].
- `7~13줄`: `view`가 있으면 소비자 `ArrayBuffer` 뷰에 `[72, 105]`를 직접 써서 `respond(2)`로 반환하고, 없으면 `enqueue`한 뒤 스트림을 닫는다 [1][3].
- `18~22줄`: `getReader({ mode: 'byob' })`로 8바이트 버퍼를 넘겨 읽고 디코딩한 뒤 `finally`에서 `releaseLock()`으로 락을 해제한다 [3].
- `23~25줄`: 두 청크를 담은 스트림을 `values({ preventCancel: true })`로 읽어 `break` 시 자동 취소를 막고, 이어 `for await...of`로 남은 `b`를 소비하며 락을 자동 해제한다 [2][7].
- `26줄`: Chrome 미지원 상태인 `ReadableStream.from` 존재 여부를 기능 탐지한다 [2].

## 5. 실무에서 걸리는 곳

- **경계 사례**: `tee()` 분기 중 한쪽을 방치하거나 느리게 읽으면 빠른 소비자 속도에 맞춰 내부 큐에 청크가 무한 누적된다. `getReader()` 후 예외·조기 `return`으로 `releaseLock()`을 빠뜨리면 `TypeError`가 나며, 기본 `for await...of`에서 `break`하면 원본 스트림이 자동 취소되므로 `preventCancel: true`가 필요하다 [2][7]. BYOB는 `ArrayBuffer` detach와 부분 채움 관리가 필요하고 `TransformStream`·async iteration과 호환되지 않는다. `CompressionStream`은 `.zip`을 미지원해 `fflate`·`pako`가 필요하며 [8], `fetch()` `duplex: 'half'`는 HTTP/1.1과 전이중(`duplex: 'full'`)에서 동작하지 않는다 [7].
- **측정 방법**: `controller.desiredSize`가 0 이하로 머무는 비율로 백프레셔 지속 구간을 확인하고, 1KB 단위 등 고빈도 소형 청크 처리 시 초당 청크 수와 Promise·GC 시간 비중을 측정한다 [1][4].
- **디버깅 순서**: 1) `ReadableStream.from`·BYOB·HTTP/2 이상 `duplex: 'half'` 지원 여부를 기능 탐지로 확인한다 [2][7]. 2) `stream.locked` 값, `releaseLock()` 누락, `preventCancel` 누락 여부를 점검한다 [2]. 3) `desiredSize`와 `tee()` 분기 소비 속도를 추적한다 [1]. 4) 소형 청크 병목이 확인되면 배칭, `AsyncGenerator` 직접 소비, Node.js `renderToPipeableStream` 분리를 적용한다 [4][10].

## 6. 다른 사람에게 설명하기

WHATWG Streams API는 2026년 3월 Safari 26.4의 BYOB·`Symbol.asyncIterator` 합류로 핵심 브라우저 호환성을 대부분 확보했지만 `ReadableStream.from()`과 `fetch()` `duplex: 'half'`에는 벤더 격차가 남아 있다 [2][7]. AI 스트리밍과 엣지 SSR 확산 속에서 청크당 Promise·락 오버헤드 한계가 드러났고, `WinterTC55/iter-streams`는 `AsyncIterable<Uint8Array[]>` 배칭과 지연 pull 모델로 2배~120배 빠른 벤치마크를 기록하며 차세대 표준 논의를 이끌고 있다 [4][6]. 실무에서는 `desiredSize`·`releaseLock()`·`preventCancel`·`tee()` 균형을 제어하면서 런타임 특성에 따라 웹 스트림과 `AsyncGenerator`·Node.js 네이티브 스트림을 선택한다 [1][4][10].

- `for await...of` 순회를 `break`로 중단할 때 원본 스트림이 자동 취소되지 않게 하려면 어떤 옵션을 써야 하는가?
- `WinterTC55/iter-streams`가 기존 Web Streams보다 2배~120배 빠른 성능을 얻기 위해 바꾼 핵심 처리 구조는 무엇인가?
- React SSR과 압축 파이프라인에서 웹 표준 스트림 대신 Node.js 네이티브 스트림이나 유저랜드 라이브러리를 선택하는 조건은 무엇인가?

## 핵심 낱말

- `backpressure` — 느린 소비자가 빠른 생산자에게 속도 조절 신호를 보내 메모리 폭증을 막는 흐름 제어 규약
- `highWaterMark` — 백프레셔를 걸기 전까지 스트림 내부 큐에 쌓아둘 수 있는 최대 크기 임계값(바이트 또는 청크 수)
- `desiredSize` — `highWaterMark`에서 현재 큐 크기를 뺀 값으로, 0 이하가 되면 생산 중단을 알리는 지표
- `ReadableStreamBYOBReader` — 소비자가 직접 넘긴 `ArrayBuffer` 뷰에 중간 복사 없이 바이트 데이터를 채우는 제로 카피 스트림 리더
- `duplex: 'half'` — `fetch()` 요청 본문에 `ReadableStream`을 전달할 때 요청 전송 완료 후 응답을 받는 반이중 방식을 명시하는 옵션
- `preventCancel` — `for await...of` 또는 `stream.values()` 순회를 `break`로 조기 중단할 때 원본 스트림이 자동 취소되지 않게 막는 옵션
- `WinterTC` — Node.js·Deno·Bun·Cloudflare Workers 등 웹 호환 서버 런타임 API 표준을 다루는 Ecma TC55 기술 위원회

## 참고 자료

1. [WHATWG Streams Standard](https://streams.spec.whatwg.org/)
2. [MDN Web Docs — Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API)
3. [MDN Web Docs — ReadableStreamBYOBReader](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStreamBYOBReader)
4. [Cloudflare Blog — We deserve a better streams API for JavaScript (James M. Snell, 2026-02-27)](https://blog.cloudflare.com/we-deserve-a-better-streams-api-for-javascript/)
5. [Domenic Denicola — On the Streams Standard (2026-02-28)](https://domenic.me/2026/02/28/on-the-streams-standard/)
6. [GitHub — WinterTC55/iter-streams](https://github.com/WinterTC55/iter-streams)
7. [WebKit Blog — WebKit Features for Safari 26.4 등 스트림 릴리스 노트](https://webkit.org/blog/)
8. [web.dev — Compression Streams API](https://web.dev/articles/compression-streams)
9. [Chrome for Developers — Prompt API](https://developer.chrome.com/docs/ai/prompt-api)
10. [React Reference — renderToReadableStream](https://react.dev/reference/react-dom/server/renderToReadableStream)

조사: 2026-12-18

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
