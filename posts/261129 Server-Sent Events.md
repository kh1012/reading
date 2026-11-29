# 261129 Server-Sent Events

> Server-Sent Events(SSE)는 표준 HTTP 연결 위에서 서버가 클라이언트로 단방향 텍스트 이벤트를 지속적으로 밀어내는(push) 웹 플랫폼 표준 기술이다. · 분야: 네트워크 · 전송 계층 · Baseline: Widely available (2020년 1월 공식 Baseline 충족) · 읽는 시간 약 6분

## 1. 왜 쓰는가
전통적인 웹 환경에서 서버의 상태 변화를 실시간으로 브라우저에 전달하기 위해 사용되던 기법은 HTTP Long Polling이었다 [alternatives]. Long Polling 방식은 클라이언트가 요청을 보내 서버에서 데이터가 발생할 때까지 대기시킨 뒤, 응답을 수신하면 즉시 연결을 종료하고 새로운 HTTP 요청을 다시 개설하는 구조를 가졌다 [alternatives]. 이는 매 통신마다 HTTP 3-Way Handshake와 무거운 요청 및 응답 헤더가 왕복하는 불필요한 오버헤드를 발생시켰고, 네트워크 지연 시간을 증가시키는 근본적 원인이 되었다 [alternatives].

이를 극복하기 위해 등장한 WebSocket API는 양방향 전이중(Full-Duplex) 통신을 지원하지만, 별도의 프로토콜 전환 핸드셰이크(HTTP 101 Switching Protocols)와 독립적인 ws:// 및 wss:// 스킴을 사용해야 했다 [alternatives, pros]. 이로 인해 기업 환경의 웹 애플리케이션 방화벽(WAF), 사내 프록시, 로드 밸런서 계층에서 연결이 강제 차단되거나 추가 인프라 구성이 강제되었으며, 클라이언트 엔진 차원의 자동 재연결 기능이 없어 개발자가 재연결 및 상태 동기화 로직을 수동으로 구축해야 하는 비용이 수반되었다 [alternatives, pros].

Server-Sent Events(SSE)는 서버에서 클라이언트로의 일방향 데이터 푸시가 핵심인 대다수 웹 애플리케이션의 요구사항을 해결하기 위해 고안되었다 [summary]. 표준 HTTP 포트(80 및 443)와 표준 전송 규약을 그대로 유지하면서, 단 한 번의 연결 수립으로 텍스트 기반 스트림을 영구히 흘려보낼 수 있다 [pros]. 브라우저가 기본 내장한 자동 재연결(Auto-reconnect) 메커니즘과 유실 이벤트 복구 규약을 제공함으로써 복잡한 상태 관리 코드를 대폭 줄이고 실시간 데이터 전송 효율을 극대화한다 [1][pros].

## 2. 핵심 개념
![Server-Sent Events HTTP 바이트 스트림 프레임 구조와 파싱 단위](assets/261129-sse-framing.svg)

![HTTP 버전에 따른 SSE 전송 계층 구조 및 Head-of-Line Blocking 비교](assets/261129-sse-transport-layers.svg)

Server-Sent Events의 데이터 전송 모델은 `text/event-stream` MIME 타입을 가진 무한한 UTF-8 텍스트 바이트 스트림을 전제로 한다 [3]. 서버는 응답 헤더에 캐시 비활성화(`Cache-Control: no-cache`)와 장기 연결 유지(`Connection: keep-alive`)를 선언하고, 데이터를 정해진 필드 규약에 맞추어 순차적으로 방출한다 [3].

스트림 내부에서 개별 메시지를 구분하는 최소 파싱 단위는 연속된 두 개의 줄바꿈 문자(`\n\n`)로 정의되는 프레임 경계(Frame Boundary)다 [1]. 클라이언트 파서는 임의의 바이트 덩어리가 수신될 때마다 버퍼에 적재하며, 오직 `\n\n` 경계를 마주했을 때만 해당 블록을 하나의 완전한 메시지로 확정하여 상위 계층으로 올린다 [1].

이벤트 블록은 네 가지 공식 필드와 주석 필드로 구성된다 [1].
- `data:`: 전달하고자 하는 실제 페이로드 텍스트를 지정한다 [1]. 하나의 이벤트 블록 안에서 `data:` 필드가 연속으로 여러 줄 선언되면, 브라우저 엔진 파서는 각 줄의 문자열을 단일 개행 문자(`\n`)로 병합하여 하나의 완성된 페이로드로 조립한다 [1].
- `event:`: 이벤트의 이름을 임의의 문자열로 정의한다 [1]. 기본값은 `message`이며, 사용자 정의 이벤트 이름을 부여할 경우 클라이언트의 `addEventListener(eventName, ...)`를 통해 수신할 수 있다 [1].
- `id:`: 해당 이벤트 메시지의 고유 식별자다 [1]. 이 값은 브라우저 내부 상태에 기록되며, 연결이 예기치 않게 끊어졌을 때 재연결 요청의 `Last-Event-ID` 헤더로 활용된다 [1][2].
- `retry:`: 연결이 단절되었을 때 브라우저가 재연결을 시도하기까지 대기할 지연 시간을 밀리초(ms) 단위의 정수로 설정한다 [1].
- `: (주석)`: 콜론(`:`)으로 시작하는 행은 파서에 의해 완전히 무시된다 [1]. 이는 장기 유휴 연결에서 중간 프록시나 방화벽에 의한 연결 차단을 방지하기 위한 하트비트(Heartbeat/Ping) 신호 전송에 활용된다 [1].
- `sentinel`: 데이터 스트림의 흐름 속에서 데이터의 완전한 종료를 알리기 위해 주입되는 특수 표식 값이다 [7]. LLM 스트리밍에서는 `data: [DONE]\n\n` 형태의 센티널 값을 전송하여 클라이언트가 스트림 종료 시점을 인지할 수 있도록 돕는다 [7].

## 3. 동작 원리
```diagram
종류: 시퀀스
[클라이언트]
[Nginx 프록시]
[백엔드 서버]
클라이언트 -> Nginx 프록시 : GET /api/stream (Accept: text/event-stream)
Nginx 프록시 -> 백엔드 서버 : GET /api/stream
백엔드 서버 --> Nginx 프록시 : HTTP 200 (text/event-stream, X-Accel-Buffering: no)
Nginx 프록시 --> 클라이언트 : HTTP 200 스트림 연결 수립
== 정상 이벤트 수신 단계 ==
백엔드 서버 -> Nginx 프록시 : id: 1\nevent: message\ndata: {"token":"안녕"}\n\n
Nginx 프록시 -> 클라이언트 : id: 1\nevent: message\ndata: {"token":"안녕"}\n\n
클라이언트 -> 클라이언트 : MessageEvent 발화 및 태스크 큐 등록
== 네트워크 단절 및 복구 단계 ==
클라이언트 -> 클라이언트 : 연결 끊김 감지 후 retry(기본 3초) 대기
클라이언트 -> Nginx 프록시 : GET /api/stream (Last-Event-ID: 1)
Nginx 프록시 -> 백엔드 서버 : GET /api/stream (Last-Event-ID: 1)
백엔드 서버 -> Nginx 프록시 : id: 2\nevent: message\ndata: {"token":"하세요"}\n\n
Nginx 프록시 -> 클라이언트 : id: 2\nevent: message\ndata: {"token":"하세요"}\n\n
```

Server-Sent Events 규격은 브라우저 표준 제정 기구인 WHATWG(Web Hypertext Application Technology Working Group)의 HTML Living Standard Section 9.2에 공식 명세화되어 있다 [1]. 언어 문법 규격을 다루는 TC39와 달리, WHATWG는 브라우저 런타임의 DOM, Fetch, EventSource 등의 상호운용성을 규정한다 [1].

브라우저의 `EventSource` 인터페이스는 `EventTarget`을 상속받아 인스턴스화된다 [1][2]. 네트워크 소켓으로부터 UTF-8 바이트 스트림이 들어오면 브라우저의 전용 파서 엔진이 이를 실시간 검사한다 [1]. 스트림 내에서 `\n\n` 경계(Frame Boundary)가 감지되는 즉시, 파서는 파싱된 데이터를 캡슐화한 `MessageEvent` 객체를 생성하여 브라우저 이벤트 루프의 태스크 큐(Task Queue, 매크로태스크)에 직접 인큐(Enqueue)한다 [1][2]. 이는 일회성 변경 스냅샷 배열을 마이크로태스크나 렌더링 파이프라인 단계에서 일괄 전달하는 Intersection Observer의 `entries` 동작과 달리, 개별 프레임 경계마다 즉각적이고 독립적인 이벤트로 태스크 큐에 발화되는 구조적 차이를 갖는다 [1].

통신 도중 TCP 소켓이 끊어지는 상황이 발생하면, 브라우저는 내부 타이머를 작동시켜 기본 3초(혹은 서버가 이전에 전달한 `retry:` 값) 동안 대기한 후 자동으로 GET 재연결을 개시한다 [1]. 이때 브라우저 엔진은 직전에 성공적으로 수신했던 이벤트의 `id:` 값을 HTTP 요청 헤더인 `Last-Event-ID`에 자동으로 첨부하여 발송한다 [1][2]. 서버는 수신한 `Last-Event-ID`를 검사하여 장애 구간 동안 클라이언트가 수신하지 못한 이벤트를 선별적으로 재생(Replay)함으로써 유실 없는 데이터 복구를 달성한다 [1][2].

전송 계층(Transport Layer) 구조에 따라 SSE의 소켓 동작은 차이를 보인다 [4]. HTTP/1.1 환경에서 브라우저는 동일 호스트 도메인당 최대 6개의 동시 TCP 연결만을 허용하도록 제한되어 있다 [4]. 따라서 영구 유지되는 SSE 연결 하나가 TCP 소켓 하나를 독점적으로 점유하면 가용 연결 풀이 급격히 줄어들며, 사용자가 여러 브라우저 탭을 열었을 때 추가 리소스 로딩이나 일반 API 요청이 차단되는 애플리케이션 계층 Head-of-Line Blocking이 발생한다 [4].

HTTP/2 환경에서는 단일 TCP 연결 내에서 수많은 가상 양방향 스트림을 다중화(Multiplexing)하므로 도메인당 6개 소켓 연결 제한 문제를 완전히 해결한다 [4]. 단일 TCP 연결 위에서 여러 개의 SSE 스트림과 일반 정적 파일 요청이 동시에 지연 없이 공존할 수 있다 [4]. 그러나 HTTP/2 역시 단일 TCP 기반이므로, 기저의 단 하나의 TCP 패킷이 네트워크상에서 유실되면 운영체제 커널이 재전송을 받아 순서를 재정렬할 때까지 해당 연결에 묶인 모든 다중화 스트림이 일제히 멈추는 TCP 전송 계층 Head-of-Line Blocking이 잔존한다 [4].

HTTP/3(QUIC) 프로토콜은 UDP 위에서 독립적인 데이터그램(Datagram) 기반 전송 제어를 수행한다 [4]. 스트림 간의 전송 계층 의존성이 완전히 제거되어 있어, 특정 패킷이 유실되더라도 해당 스트림만 복구 대기 상태에 들어갈 뿐 다른 독립 SSE 스트림은 일체의 멈춤 없이 데이터를 지속 수신하므로 전송 계층 Head-of-Line Blocking이 완전히 해소된다 [4].

## 4. 기본 사용법
```js
// 1: 서버의 text/event-stream 엔드포인트를 지정하여 EventSource 인스턴스를 생성한다.
const eventSource = new EventSource('/api/stream');

// 2: 연결 수립이 완료되어 통신 스트림이 열렸을 때 실행될 핸들러를 정의한다.
eventSource.onopen = (event) => {
  console.log('SSE 연결 수립 완료:', eventSource.readyState);
};

// 3: 서버에서 event 필드 없이 전송된 기본 'message' 이벤트를 수신하여 처리한다.
eventSource.onmessage = (event) => {
  console.log('수신된 이벤트 ID:', event.lastEventId);
  console.log('페이로드 데이터:', event.data);
};

// 4: 서버가 'event: alert'로 명시하여 발송한 사용자 정의 커스텀 이벤트를 구독한다.
eventSource.addEventListener('alert', (event) => {
  const alertData = JSON.parse(event.data);
  console.warn('사용자 지정 알림 이벤트 수신:', alertData);
});

// 5: 네트워크 에러나 연결 단절이 발생했을 때 readyState 상태를 확인하고 대응한다.
eventSource.onerror = (error) => {
  console.error('SSE 통신 오류 발생:', error);
  // readyState 0: CONNECTING (재연결 시도 중), 1: OPEN (정상 연결), 2: CLOSED (연결 완전 종료)
  if (eventSource.readyState === EventSource.CLOSED) {
    console.log('연결이 영구적으로 종료되었습니다.');
  }
};

// 6: 작업이 완료되었거나 컴포넌트 언마운트 시점에 명시적으로 스트림 연결을 닫는다.
function terminateStream() {
  eventSource.close();
  console.log('클라이언트 측에서 SSE 연결을 정상 종료했습니다.');
}
```
- 1줄: `new EventSource(url)`를 호출하여 브라우저 백그라운드 엔진이 지정된 URL로 HTTP GET 요청을 보내고 지속적인 스트림 연결 수립을 시도하게 한다 [1][2].
- 4줄: `onopen` 콜백을 등록하여 연결이 열린 시점을 감지하고 `eventSource.readyState`가 1(OPEN)로 전환되었음을 확인한다 [2].
- 9줄: `onmessage` 프로퍼티는 서버가 별도의 `event:` 이름을 붙이지 않은 모든 일반 메시지를 수신하며, 전달된 페이로드는 `event.data`를 통해 읽어낸다 [1][2].
- 15줄: `addEventListener`를 통해 서버에서 `event: alert`와 같이 특정 라벨을 달아 보낸 커스텀 이벤트를 선택적으로 분기 처리한다 [1][2].
- 21줄: `onerror` 이벤트 리스너를 바인딩하여 연결 이상을 감지한다 [2]. 브라우저가 자동 재연결을 시도 중인 상태(`CONNECTING`, 값 0)인지, 완전히 닫힌 상태(`CLOSED`, 값 2)인지를 판별한다 [2].
- 29줄: 명시적으로 `eventSource.close()` 메서드를 호출하여 소켓 연결을 끊고 자원 누수를 차단한다 [2].

## 5. 실무 예시
### 실증 1: OpenAI Chat Completion API 스트리밍과 센티널 처리
- **상황**: 대규모 언어 모델(LLM)의 추론 결과를 한 번에 기다리지 않고, 토큰 단위의 델타(Delta) 텍스트를 실시간으로 브라우저에 표시하여 첫 토큰 렌더링 시간(TTFT, Time To First Token)을 단축해야 하는 서비스 환경이다 [7][examples].
- **코드**:
```js
async function consumeOpenAIStream() {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer ' + process.env.OPENAI_API_KEY,
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      messages: [{ role: 'user', content: '프론트엔드 네트워크 최적화' }],
      stream: true, // text/event-stream 활성화
    }),
  });

  const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();
  let buffer = '';

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    buffer += value;

    // 연속된 개행 프레임 경계 파싱
    const parts = buffer.split('\n\n');
    buffer = parts.pop(); // 완전하지 않은 마지막 청크 유지

    for (const part of parts) {
      const line = part.trim();
      if (!line.startsWith('data: ')) continue;
      const dataContent = line.slice(6).trim();

      // 스트림 종료 신호인 sentinel 감지
      if (dataContent === '[DONE]') {
        console.log('추론 완료 (Sentinel 도달)');
        return;
      }

      const parsed = JSON.parse(dataContent);
      const token = parsed.choices[0]?.delta?.content || '';
      process.stdout.write(token);
    }
  }
}
```
- **결과**: 백엔드가 `data: {"choices":[{"delta":{"content":"..."}}]}` 형식으로 토큰을 흘려보냄으로써, 수 초가 걸리는 전체 텍스트 완성을 기다리지 않고 첫 토큰 렌더링 시간(TTFT)을 수백 밀리초 단위로 단축시켰다 [7][examples].
- **주의점**: 네트워크 패킷 청크가 프레임 경계(`\n\n`) 한가운데에서 잘려 도착할 수 있으므로 분할된 미완성 버퍼를 누적한 뒤 파싱해야 하며, 스트림 종료 신호인 `data: [DONE]\n\n` 센티널(sentinel)을 정확히 감지하여 루프를 탈출해야 한다 [7][facts].

### 실증 2: Vercel AI SDK(`ai` 라이브러리)의 Data Stream Protocol 연동
- **상황**: React 애플리케이션에서 복잡한 상태 관리 계층과 실시간 스트리밍 데이터를 즉각적으로 바인딩하고 자연스러운 타자 효과(Typewriter Effect)를 UI에 반영해야 하는 상황이다 [7][examples].
- **코드**:
```js
// 클라이언트 React 컴포넌트
import { useChat } from 'ai/react';

export function ChatComponent() {
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat({
    api: '/api/chat',
  });

  return (
    <div>
      <div role="region" aria-live="polite">
        {messages.map((m) => (
          <div key={m.id}>
            <strong>{m.role}: </strong>
            <span>{m.content}</span>
          </div>
        ))}
      </div>
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} disabled={isLoading} />
        <button type="submit">전송</button>
      </form>
    </div>
  );
}

// 서버 엔드포인트 (/api/chat/route.js)
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(req) {
  const { messages } = await req.json();
  const result = await streamText({
    model: openai('gpt-4o'),
    messages,
  });

  // SSE 호환 Data Stream 응답 생성
  return result.toDataStreamResponse();
}
```
- **결과**: `useChat` 훅이 내부적으로 `fetch()` 기반 스트리밍을 제어하고 서버의 `streamText().toDataStreamResponse()`가 생성하는 SSE 호환 데이터 스트림을 실시간 소비하여, 별도의 수동 파서 작성 없이도 타자 치는 효과를 즉각 렌더링한다 [7][examples].
- **주의점**: 브라우저 표준 `EventSource`는 POST 요청 및 커스텀 요청 헤더를 전송할 수 없으므로, Vercel AI SDK는 내부적으로 Fetch API와 Streams API(`ReadableStream`, `TextDecoderStream`)를 결합하여 SSE 규격을 구현했다 [7][facts].

### 실증 3: Nginx 리버스 프록시 대규모 운영 환경 최적화
- **상황**: 대규모 실시간 주식 시세 및 푸시 알림 환경에서 백엔드가 방출한 SSE 이벤트가 Nginx 중간 프록시의 내부 버퍼에 갇혀 클라이언트로 즉시 전달되지 않고 지연되는 병목이 발생한 상황이다 [examples][limits].
- **코드**:
```nginx
# Nginx 프록시 설정 블록
location /api/stream {
    proxy_pass http://backend_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    
    # SSE 프록시 버퍼링 완전 비활성화
    proxy_buffering off;
    proxy_cache off;
    
    # 롱런 타임아웃 차단 방지 (24시간 유지)
    proxy_read_timeout 86400s;
    proxy_send_timeout 86400s;
}
```
```js
// 백엔드 Node.js 응답 헤더 설정
app.get('/api/stream', (req, res) => {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    'Connection': 'keep-alive',
    'X-Accel-Buffering': 'no', // Nginx에 버퍼링 비활성화를 직접 지시
  });
  res.write(': ping\n\n');
});
```
- **결과**: Nginx의 기본 4KB~16KB 버퍼링 축적 동작을 `proxy_buffering off;`와 `X-Accel-Buffering: no` 헤더로 무력화하여, 데이터가 발생하는 즉시 지연 없이 클라이언트로 전달되는 1초 미만 푸시 환경을 완성했다 [examples][limits].
- **주의점**: 프록시 계층의 gzip 또는 brotli 동적 압축 미들웨어가 활성화되어 있으면 압축 효율을 위해 데이터를 다시 버퍼에 모으므로, `text/event-stream` 경로에서는 동적 압축을 반드시 비활성화해야 한다 [limits].

## 6. 장점 · 단점
| 장점 | 단점 |
| :--- | :--- |
| 표준 HTTP(Port 80/443) 위에서 구동되어 사내 방화벽, 프록시, 웹 애플리케이션 방화벽(WAF)의 차단 간섭 없이 안정적으로 통과한다 [pros]. | 서버에서 클라이언트로 흐르는 단방향 통신만 지원하므로, 클라이언트가 연속 데이터를 전송해야 하는 양방향 협업 도구나 실시간 게임에는 부적합하다 [cons]. |
| 브라우저 엔진 자체에 자동 재연결(Auto-reconnect)과 지수 백오프 제어 로직이 내장되어 있어 클라이언트 수동 구현 비용이 없다 [1][pros]. | 네이티브 `EventSource` API가 HTTP GET 메서드만 허용하여 대규모 JSON 요청 페이로드나 프롬프트를 본문(Body)으로 실어 보낼 수 없다 [2][cons]. |
| 서버가 `id:` 값을 부여하면 재연결 시 `Last-Event-ID` 헤더를 통해 장애 구간 동안 유실된 이벤트를 서버에서 복구(Event Replay)할 수 있다 [1][pros]. | 네이티브 생성자에서 커스텀 HTTP 헤더 전달을 지원하지 않아 `Authorization: Bearer <token>` 헤더 기반의 현대적 토큰 인증을 직접 적용하기 어렵다 [cons]. |
| WebSocket과 같은 프로토콜 전환(101 Switching)이나 바이너리 프레이밍 없이 단순 줄바꿈(`\n\n`) 기반 텍스트 파싱으로 동작하여 구현과 디버깅이 단순하다 [pros]. | UTF-8 텍스트 전용 프로토콜이므로 이미지, 오디오 원시 프레임 등 바이너리 데이터를 직접 전송하지 못하며 Base64 인코딩 시 오버헤드가 발생한다 [cons]. |
| 기존 HTTP 인프라의 쿠키 기반 인증, 세션 관리, CORS 정책, 로드 밸런서 헬스 체크, TLS 암호화 계층을 일체의 수정 없이 그대로 재활용할 수 있다 [pros]. | HTTP/1.1 전송 계층에서는 브라우저의 도메인당 6개 소켓 연결 제한으로 인해 탭을 여러 개 열었을 때 소켓이 고갈되어 사이트 전체 통신이 멈춘다 [4][cons]. |
| HTTP/2 및 HTTP/3 다중화 환경에서 단일 연결을 공유하므로, 클라이언트와 서버의 TCP 소켓 자원 낭비 없이 대규모 푸시 채널을 운용할 수 있다 [4][pros]. | - |

## 7. 한계와 함정
- **경계 사례(모바일 절전 및 무음 소켓 종료)**: iOS Safari나 안드로이드 Chrome 환경에서 사용자가 앱을 백그라운드로 전환하거나 기기가 절전 모드로 진입하면, 운영체제는 네트워크 소켓을 사전 통보 없이 강제로 닫는다 [limits]. 브라우저는 소켓 단절 여부를 즉시 알지 못해 유령(Ghost) 연결이 유지되므로, 서버는 15초에서 30초 주기로 `: ping\n\n` 형태의 주석 하트비트를 지속 발송하여 유휴 타임아웃을 방지하고 연결 유효성을 검증해야 한다 [1][limits].
- **성능(프록시 및 압축 버퍼링)**: Nginx, Apache 등 중간 리버스 프록시는 대역폭 효율화를 위해 기본 4KB에서 16KB 단위로 응답을 버퍼링한다 [limits]. 이로 인해 백엔드가 실시간 토큰을 방출하더라도 버퍼가 찰 때까지 사용자 화면에 글자가 나타나지 않는 현상이 발생한다 [limits]. 백엔드 응답 헤더에 `X-Accel-Buffering: no`를 명시하거나 프록시 설정에 `proxy_buffering off;`를 강제해야 하며, 동적 압축(gzip/brotli) 역시 버퍼링을 유발하므로 스트림 경로에서 해제해야 한다 [limits].
- **성능(서버리스 및 엣지 실행 시간 제한)**: Vercel, AWS Lambda, Cloudflare Workers 등 서버리스 환경에서 장기 실행 SSE 연결을 열어둘 경우 플랫폼의 함수 실행 제한 시간(보통 10초~60초)에 걸려 `504 Gateway Timeout` 에러가 발생하며 스트림이 강제 중단된다 [limits]. 스트리밍 전용 엣지 런타임(Edge Runtime)을 채택하고 최대 실행 시간(`maxDuration`)을 명시적으로 연장해야 한다 [limits].
- **보안(토큰 유출 및 XSS 취약점)**: 표준 `EventSource`는 커스텀 인증 헤더를 보낼 수 없어 URL 쿼리 스트링(`?token=...`)으로 인증 토큰을 전달하는 안티 패턴에 의존하기 쉽다 [cons]. 이는 프록시 서버 접근 로그, CDN 캐시 기록, 브라우저 방문 히스토리에 민감한 자격 증명을 노출시키는 보안 취약점이 된다 [cons]. 또한 SSE로 수신된 텍스트 데이터를 검증 없이 DOM의 `innerHTML`에 직접 삽입할 경우 DOM-based XSS 공격에 무방비로 노출되므로, 반드시 `textContent`를 사용하거나 신뢰할 수 있는 이스케이프 파서를 거쳐야 한다 [limits].
- **접근성(Screen Reader 동기화)**: 토큰이나 알림이 실시간으로 연속 삽입되는 화면 영역에 아무런 접근성 속성을 부여하지 않으면, 화면 낭독기(Screen Reader) 사용자는 상태 변경을 전혀 인지할 수 없다 [limits]. 실시간 스트리밍 영역에 `aria-live="polite"` 속성을 부여하여 스크린 리더가 현재 읽고 있는 음성을 방해하지 않으면서 새로운 텍스트 갱신을 순차적으로 낭독할 수 있게 배려해야 한다 [limits].

## 8. 다른 방법과 비교
| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| **Server-Sent Events (SSE)** | 서버에서 클라이언트로의 일방향 실시간 데이터 스트리밍(LLM 추론, 알림, 대시보드 시세) [summary] | 표준 HTTP 인프라, TLS, 로드 밸런서를 그대로 사용하므로 인프라 및 구현 비용이 매우 낮음 [pros] | 단방향 전송만 가능하며, 표준 EventSource는 GET 메서드와 UTF-8 텍스트에 한정됨 [cons] |
| **WebSocket API** | 실시간 양방향 전이중 통신이 필수적인 환경(온라인 게임, 화상 협업 캔버스, 채팅) [alternatives] | 프로토콜 전환(101 Switching), 별도 방화벽 규칙, 수동 재연결 로직 구현 등 높은 인프라/개발 비용 [alternatives] | HTTP 기반 캐싱 및 인증 체계를 직접 재사용하기 어렵고 프록시 호환성 문제가 상존함 [alternatives] |
| **WebTransport API** | 극저지연 통신 및 비신뢰성 패킷 전송이 필요한 차세대 미디어/게임 애플리케이션 [alternatives] | HTTP/3 및 QUIC 인프라 구축이 필수적이며 최신 서버 스택 지원이 요구됨 [alternatives] | 브라우저 엔진 간의 구현 지원 범위(Baseline)가 여전히 제한적임 [alternatives] |
| **Fetch API + ReadableStream** | POST 본문 전달, 커스텀 헤더 인증이 필요한 모던 LLM 스트리밍 클라이언트 [alternatives][7] | 표준 Fetch API를 재사용하지만, 프레임 경계 파싱과 재연결 로직을 수동 구현하거나 외부 라이브러리 사용 필요 [alternatives] | 브라우저 내장 자동 재연결 및 Last-Event-ID 복구 기능을 직접 코드로 관리해야 함 [alternatives] |
| **HTTP Long Polling** | 구형 브라우저 호환성이 절대적으로 요구되는 레거시 유지보수 환경 [alternatives] | 매 통신마다 새로운 HTTP 핸드셰이크와 요청/응답 헤더가 오가므로 네트워크 및 서버 자원 소모 극심 [alternatives] | 지연 시간이 길고 연결 단절 빈도가 높아 대규모 실시간 서비스에 부적합함 [alternatives] |

### 이것을 고르지 않는 경우
- 클라이언트가 서버로 대용량 데이터를 실시간 전송해야 하거나 마우스 포인터 좌표, 캔버스 드로잉 입력 등 빈번한 양방향 상호작용이 요구되는 서비스의 경우, 단방향 구조의 SSE 대신 전이중 통신을 지원하는 WebSocket이나 WebTransport를 선택해야 한다 [alternatives][cons].
- 오디오 원시 프레임, 압축되지 않은 비디오 스트림, 바이너리 `ArrayBuffer`의 직접 전송이 필수적인 시나리오에서는 텍스트 인코딩 오버헤드가 발생하는 SSE 대신 바이너리 프레임을 네이티브로 다루는 프로토콜을 사용해야 한다 [alternatives][cons].
- 대규모 JSON 객체나 장문의 사용자 프롬프트를 HTTP 요청 본문(Body)으로 전송해야 하고 `Authorization` 토큰 헤더가 필수적인 환경에서는, 네이티브 `EventSource` 대신 Fetch API와 `ReadableStream` 조합을 선택해야 한다 [alternatives][cons].
- 네트워크 패킷 손실 시 지연 시간을 감수하는 재전송 대신 일부 프레임을 과감히 폐기하는 비신뢰성 데이터그램(Datagram) 전송이 필요한 극저지연 환경에서는 WebTransport를 채택해야 한다 [alternatives].

## 9. 대비와 새로운 시도
원격 AI 에이전트와 도구(Tools) 서버 간의 개방형 통신 표준인 Model Context Protocol(MCP)은 2025년 차세대 명세로 Streamable HTTP 표준화를 추진하고 있다 [6][newWork]. 기존의 원격 통신은 클라이언트가 서버로부터 알림을 받기 위해 SSE GET 엔드포인트를 열고, 메시지를 보내기 위해 별도의 HTTP POST 엔드포인트를 두는 번거로운 이원화(Dual-Endpoint) 구조를 가졌다 [6][newWork]. Streamable HTTP 규약은 단일 HTTP 엔드포인트에서 클라이언트의 POST 요청을 수신한 뒤, 서버가 필요에 따라 `text/event-stream`으로 복수의 진행률 알림(Progress Notifications) 및 JSON-RPC 2.0 응답을 즉시 스트리밍하도록 통합하는 작업을 진행 중이다 [6][newWork].

브라우저 웹 표준 진영에서는 네이티브 `EventSource`의 구조적 한계를 해소하기 위해 WHATWG Fetch 스펙과의 기능 통합 제안이 지속적으로 논의되고 있다 [5][newWork]. 표준 `EventSource` 생성자에 POST 메서드 허용, 요청 본문(Body) 첨부, 커스텀 HTTP 헤더 주입 옵션을 추가하는 방안과 함께, Fetch API의 `Response` 객체에서 SSE 파서를 직접 꺼내 쓸 수 있도록 Web Stream 기반의 고수준 파서를 표준 인터페이스로 제공하려는 시도가 병행되고 있다 [5][newWork].

프론트엔드 프레임워크 영역에서는 Vercel AI SDK의 Data Stream Protocol이 단순 텍스트 토큰 전송을 넘어선 새로운 규약으로 자리 잡고 있다 [7][newWork]. 단일 `text/event-stream` 파이프라인 안에서 `0:`(텍스트 청크), `2:`(커스텀 데이터 객체), `8:`(도구 호출 메타데이터), `9:`(도구 실행 결과) 등의 프리픽스를 활용하여, AI 모델의 도구 호출(Tool Calling)과 구조화된 실행 상태를 실시간으로 UI 계층에 동기화한다 [7][newWork].

전송 인프라 측면에서는 IETF의 HTTP/3 표준화 및 QUIC 배포 확산에 맞추어 SSE의 하부 계층 최적화가 가속화되고 있다 [4][newWork]. 독립적인 데이터그램(Datagram) 기반의 전송 계층 스트림을 활용함으로써, 다중 탭 환경이나 불안정한 모바일 무선망에서도 패킷 유실로 인한 Head-of-Line Blocking 없이 안정적으로 고속 데이터 스트림을 유지하는 전송 인프라 전환이 이루어지고 있다 [4][newWork].

## 10. 다른 사람에게 설명하기
- Server-Sent Events(SSE)는 표준 HTTP 연결과 `text/event-stream` 규격을 기반으로 서버가 브라우저에 단방향 텍스트 데이터를 실시간으로 밀어내는 웹 표준 기술이다.
- 연속된 두 개의 줄바꿈(`\n\n`)을 프레임 경계로 삼아 메시지를 파싱하며, 브라우저가 자동 재연결과 `Last-Event-ID`를 통한 유실 이벤트 복구를 내장 제어하므로 웹소켓 대비 인프라와 상태 관리 부담이 대폭 줄어든다.
- 최근 대규모 언어 모델(LLM)의 실시간 토큰 스트리밍과 Model Context Protocol(MCP)의 원격 전송 규약으로 급부상했으나, 네이티브 `EventSource` API의 GET 전용 제약과 헤더 커스텀 불가 한계로 인해 실무에서는 Fetch API와 `ReadableStream` 조합이 병행된다.

### 스스로 확인할 질문
1. HTTP/1.1 환경에서 브라우저 탭을 여러 개 열고 SSE를 사용할 때 발생하는 소켓 고갈 및 Head-of-Line Blocking 현상을 HTTP/2와 HTTP/3는 전송 계층에서 각각 어떤 구조적 차이로 해결하는가?
2. 네트워크 일시 단절 후 브라우저가 재연결을 시도할 때 미수신 이벤트를 복구하기 위해 자동으로 첨부하는 요청 헤더는 무엇이며, 서버는 이벤트 블록의 어떤 필드를 통해 이를 식별하는가?
3. Nginx 리버스 프록시를 통해 SSE를 서비스할 때 백엔드가 보낸 실시간 토큰이 즉시 브라우저로 방출되지 않고 모였다가 한 번에 전달되는 두 가지 원인과 그 해결책은 무엇인가?

## 핵심 낱말
- `text/event-stream` — Server-Sent Events 전송을 위해 HTTP 응답 헤더에 선언하는 UTF-8 텍스트 기반 MIME 타입.
- `Frame Boundary` — 임의의 연속 바이트 스트림에서 개별 이벤트 메시지를 구분 짓는 연속된 두 개의 줄바꿈 문자열(\n\n).
- `Last-Event-ID` — 네트워크 단절 후 재연결 시 브라우저가 마지막으로 수신했던 이벤트 식별자를 서버에 전달하는 자동 복구용 HTTP 요청 헤더.
- `Head-of-Line Blocking` — 앞선 패킷이나 연결의 처리 지연으로 인해 뒤따르는 모든 데이터 스트림이 순차적으로 대기하며 멈추는 병목 현상. (다시)
- `Datagram` — 독립적으로 주소 지정되어 전송되는 패킷 단위로, HTTP/3 QUIC에서 개별 스트림 손실 격리를 가능케 하는 비연결성 데이터 전송 단위. (다시)
- `sentinel` — 스트림이나 데이터 구조의 끝을 알리기 위해 데이터 흐름 속에 삽입하는 특수한 경계 표식 값. (다시)
- `X-Accel-Buffering` — Nginx 프록시 계층에서 응답 버퍼링을 즉시 비활성화하여 SSE 청크를 클라이언트에 지연 없이 즉각 흘려보내도록 지시하는 전용 HTTP 헤더.

## 참고 자료
1. [WHATWG HTML Living Standard — 9.2 Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
2. [MDN Web Docs — EventSource API](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
3. [MDN Web Docs — Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
4. [IETF RFC 9113 — HTTP/2 (Multiplexing) & RFC 9000 — QUIC](https://datatracker.ietf.org/doc/html/rfc9113)
5. [Azure / @microsoft/fetch-event-source — GitHub](https://github.com/Azure/fetch-event-source)
6. [Model Context Protocol — Transports Specification](https://spec.modelcontextprotocol.io/specification/basic/transports/)
7. [Vercel AI SDK Documentation — Streaming and Data Stream Protocol](https://sdk.vercel.ai/docs/ai-sdk-core/streaming)
조사: 2026-11-29

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
