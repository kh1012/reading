# 261204 Source Maps (ECMA-426)

> 한 줄 요약 · 분야: FE 엔지니어링(빌드 · 테스트 · 관측) · Baseline: 해당 없음(SourceMap HTTP 헤더는 2020년 1월부터 Baseline Widely available) · 읽는 시간 약 7분

## 1. 왜 쓰는가
프로덕션 프론트엔드 빌드는 LCP(Largest Contentful Paint)와 TBT(Total Blocking Time)를 줄이기 위해 공백 제거(minification), 식별자 축약(mangling), 번들링, TypeScript·JSX·SCSS 트랜스파일을 수행한다 [6][9]. 이 변환을 거친 번들은 실행 속도와 전송 크기가 개선되지만, 오류 발생 시 브라우저가 보고하는 스택 트레이스는 `app.min.js:1:45678`처럼 단일 행과 거대한 열 번호로 변해 원본 파일 위치와 변수명을 판별할 수 없다 [6][9].

이 문제를 해결하기 위해 축소된 결과물과 원본 소스 사이의 좌표를 1:1로 기록한 파일이 소스맵이다 [6]. 소스맵은 10년 넘게 구글 독스 기반의 비공식 Revision 3 제안 문서에 의존해 왔으나, 파싱 규칙의 모호성과 스펙 확장 한계가 누적되었다 [1][2][3]. 이를 해결하기 위해 2023년 7월 Ecma International의 TC39 산하에 전담 태스크 그룹 TC39-TG4가 결성되었고, Bloomberg·Igalia·Google·Mozilla·Microsoft 등이 참여해 2024년 12월 Ecma 총회에서 소스맵 1판 공식 표준 ECMA-426을 채택했다 [1][2][4].

## 2. 핵심 개념
ECMA-426 소스맵은 JSON 객체로 표현되며, 생성 코드의 좌표(줄·열)를 입력받아 원본 파일 경로, 원본 줄·열, 원본 식별자 이름으로 역매핑한다 [1][2].

![ECMA-426 소스맵 역매핑 구조](assets/261204-sourcemap-structure.svg)

ECMA-426 표준이 정의하는 핵심 필드와 관련 개념은 다음과 같다 [1][2][5][9].

- `TC39`: Ecma International 소속 기술 위원회로, 자바스크립트 언어 표준(ECMA-262), 국제화 API(ECMA-402), JSON(ECMA-404)과 함께 소스맵 표준 ECMA-426을 제정·관리한다 [1][4].
- `mappings`: 생성 코드의 각 줄을 세미콜론(`;`)으로, 줄 안의 세그먼트를 쉼표(`,`)로 구분해 상대 좌표를 저장하는 문자열 필드다 [1][2][3].
- `Base64 VLQ`: 가변 길이 정수를 6비트 Base64 문자(`A-Z`, `a-z`, `0-9`, `+`, `/`)로 압축하는 인코딩 방식이다 [2]. 최상위 비트(`0x20`)는 다음 문자가 이어지는지 나타내는 연속 플래그이고, 첫 문자의 최하위 비트(`0x01`)는 음수·양수를 구분하는 부호 비트다 [2].
- `sourcesContent`: 원본 소스 텍스트 전체를 문자열 배열로 내장하는 선택 필드다 [1][2]. 이 필드가 있으면 브라우저가 원본 소스를 별도 HTTP 요청으로 내려받지 않아도 된다 [1].
- `sourceRoot`와 `sections`: `sourceRoot`는 `sources` 경로 앞에 붙는 공통 접두사이고, `sections`는 여러 소스맵을 `offset`과 `map` 쌍으로 묶어 하나의 Index Map으로 합칠 때 사용한다 [1][2].
- `ignoreList`: `sources` 배열에서 `node_modules`나 프레임워크 내부 코드에 해당하는 인덱스를 정수로 나열한 배열이다 [1][7].
- `SourceMap`: 생성 파일의 위치를 HTTP 응답 헤더로 브라우저에 알리는 표준 헤더(`SourceMap: <url>`)다 [5].
- `debugId`: 빌드 산출물(`//# debugId=...`)과 `.map` 파일(`debug_id`)에 동일한 UUID를 심어, 파일명이나 CDN 경로가 바뀌어도 번들과 소스맵을 정확히 1:1로 매칭하는 식별자다 [6][9].

![Base64 VLQ 6비트 인코딩 구조](assets/261204-vlq-bit-layout.svg)

## 3. 동작 원리
일반 사용자가 웹 페이지를 방문할 때 브라우저는 `.map` 파일을 내려받지 않는다 [5][6]. DevTools가 열려 있지 않으면 소스맵 요청 자체가 발생하지 않으므로 초기 페이지 로드 성능에 직접적인 네트워크 부담을 주지 않는다 [5][6].

```diagram
종류: 시퀀스
[사용자 브라우저]
[DevTools]
[웹 서버]
[ECMA-426 파서]
== 일반 페이지 로드 ==
사용자 브라우저 -> 웹 서버 : app.min.js 요청
웹 서버 --> 사용자 브라우저 : 축소된 JS 반환
== DevTools 열람 시 ==
DevTools -> 웹 서버 : SourceMap 헤더 또는 sourceMappingURL로 .map 요청
웹 서버 --> DevTools : JSON 형식 .map 파일 반환
DevTools -> ECMA-426 파서 : mappings와 ignoreList 전달
ECMA-426 파서 --> DevTools : 원본 좌표 및 sourcesContent 복원 결과 반환
```

DevTools를 열면 브라우저는 먼저 응답의 `SourceMap` HTTP 헤더(구 `X-SourceMap`은 deprecated)를 확인하고, 헤더가 없을 때만 JS 파일 끝의 `//# sourceMappingURL=<url>` 또는 CSS 끝의 `/*# sourceMappingURL=... */` 주석을 읽는다 [5][6][7]. 두 방식이 모두 존재하면 `SourceMap` HTTP 헤더가 우선한다 [5][6].

```diagram
@align center
[응답 수신]
[SourceMap 헤더 존재] 조건
  HTTP SourceMap 헤더가 최우선
[sourceMappingURL 주석 확인]
  파일 끝 주석 경로 사용
[mappings 파싱]
  세미콜론 줄 분리와 쉼표 세그먼트 분리
[원본 복원 완료]
응답 수신 -> SourceMap 헤더 존재 : DevTools 열림
SourceMap 헤더 존재 -> mappings 파싱 : 있음
SourceMap 헤더 존재 -> sourceMappingURL 주석 확인 : 없음
sourceMappingURL 주석 확인 -> mappings 파싱 : 경로 추출
mappings 파싱 -> 원본 복원 완료 : Base64 VLQ 디코딩
```

스펙상 `mappings`의 모든 줄·열·배열 인덱스는 0부터 시작(zero-based)한다 [1][2][3]. 각 세그먼트는 직전 세그먼트 값에 대한 상대 오프셋으로 인코딩된 1개(`[generatedColumn]`), 4개(`[generatedColumn, sourceIndex, originalLine, originalColumn]`), 또는 5개(`+ [nameIndex]`)의 정수로 이루어진다 [2][3]. 이 정보는 디버거 브레이크포인트뿐 아니라 DevTools Performance 패널 플레임 차트와 Lighthouse의 Unused JavaScript·코드 커버리지 감사에서 원본 모듈 이름과 바이트 비중을 복원하는 데도 사용된다 [6][7].

## 4. 기본 사용법
아래 코드는 외부 라이브러리 없이 ECMA-426 형식의 소스맵 JSON에서 Base64 VLQ를 디코딩하고, 생성 코드 좌표 `(line: 0, column: 30)`이 원본의 어느 파일·위치·식별자에 해당하는지 조회하는 완전한 자바스크립트 구현이다.

```js
const BASE64 = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";

const sourceMap = {
  version: 3,
  sources: ["src/calc.ts", "node_modules/helper/index.js"],
  sourcesContent: [
    "export function add(total: number, step: number) {\n  return total + step;\n}\n",
    "export const nop = () => {};\n"
  ],
  names: ["add", "total", "step"],
  ignoreList: [1],
  mappings: "gBAAgBA,EAAIC,EAAeC,GACjC,OAAOD,EAAQC"
};

function decodeVlqSegment(segment) {
  const values = [];
  let index = 0;
  while (index < segment.length) {
    let result = 0;
    let shift = 0;
    let continuation = true;
    while (continuation) {
      const sextet = BASE64.indexOf(segment[index++]);
      continuation = (sextet & 0x20) !== 0;
      result += (sextet & 0x1f) << shift;
      shift += 5;
    }
    const isNegative = (result & 0x01) === 1;
    const value = result >>> 1;
    values.push(isNegative ? -value : value);
  }
  return values;
}

function parseMappings(mappings) {
  let sourceIndex = 0;
  let origLine = 0;
  let origCol = 0;
  let nameIndex = 0;
  return mappings.split(";").map((line) => {
    let genCol = 0;
    if (!line) return [];
    return line.split(",").map((seg) => {
      const fields = decodeVlqSegment(seg);
      genCol += fields[0];
      if (fields.length === 1) return { genCol, sourceIndex: null };
      sourceIndex += fields[1];
      origLine += fields[2];
      origCol += fields[3];
      const entry = { genCol, sourceIndex, origLine, origCol, nameIndex: null };
      if (fields.length === 5) {
        nameIndex += fields[4];
        entry.nameIndex = nameIndex;
      }
      return entry;
    });
  });
}

function resolvePosition(map, targetLine, targetCol) {
  const parsedLines = parseMappings(map.mappings);
  const lineSegments = parsedLines[targetLine] || [];
  let matched = null;
  for (const seg of lineSegments) {
    if (seg.genCol <= targetCol) matched = seg;
    else break;
  }
  if (!matched || matched.sourceIndex === null) return null;
  const ignoredSet = new Set(map.ignoreList || []);
  return {
    source: map.sources[matched.sourceIndex],
    line: matched.origLine,
    column: matched.origCol,
    name: matched.nameIndex !== null ? map.names[matched.nameIndex] : null,
    ignored: ignoredSet.has(matched.sourceIndex)
  };
}

console.log(resolvePosition(sourceMap, 0, 30));
```

- 1행: Base64 문자 인덱스(0~63)를 조회하기 위한 표준 64자 테이블을 정의한다 [2].
- 3~12행: `version: 3`, `sources`, `sourcesContent`, `names`, `ignoreList`, `mappings`를 갖춘 ECMA-426 호환 소스맵 객체를 선언한다 [1][2].
- 14~31행: `decodeVlqSegment`는 세그먼트 문자열을 순회하며 각 Base64 문자의 6비트를 해석한다. `0x20` 비트(32)가 1이면 다음 문자를 이어서 읽고, 하위 5비트(`0x1f`)를 5비트씩 시프트해 합친 뒤, 최하위 비트(`0x01`)로 부호를 복원한다 [2].
- 33~53행: `parseMappings`는 `;`로 줄을, `,`로 세그먼트를 나눈다 [1][2]. `genCol`은 매 줄 0으로 초기화하지만 `sourceIndex`·`origLine`·`origCol`·`nameIndex`는 줄이 바뀌어도 직전 세그먼트 값을 누적해 상대 오프셋을 복원한다 [2][3].
- 55~71행: `resolvePosition`은 대상 줄에서 `genCol <= targetCol`인 마지막 세그먼트를 찾고, `ignoreList` 포함 여부와 함께 원본 경로·줄·열·식별자(`total`)를 반환한다 [1][7].

## 5. 실무 예시

### 사례 1: Sentry Debug ID와 Hidden Source Map
- **상황**: CDN 경로 변경, 리버스 프록시 재작성, 파일명 해시 변경이 잦은 프로덕션 환경에서는 파일 URL 기반 매칭으로 소스맵을 찾지 못하는 장애가 자주 발생하며, `.map` 파일을 공개 서버에 두면 원본 코드가 유출된다 [6][9].
- **코드**: Vite의 `hidden` 옵션과 Debug ID 주입 흐름은 다음과 같은 구조로 동작한다 [6][9].

```js
// vite.config.js: 번들에 sourceMappingURL 주석을 남기지 않고 .map만 별도 생성
export default {
  build: {
    sourcemap: "hidden"
  }
};

// 빌드 후처리 단계(sentry-cli 2.17.0+ 및 플러그인 동작 모델):
// 1. 번들 하단에 //# debugId=<UUID> 추가
// 2. 비공개 업로드할 .map JSON 최상단에 "debug_id": "<UUID>" 기록
// 3. SDK(7.47.0+)가 오류 페이로드의 debug_meta에 동일 UUID를 실어 전송
```

- **결과**: Sentry(SDK 7.47.0+, `sentry-cli` 2.17.0+)와 Datadog 환경에서 URL·파일명과 무관하게 `debug_meta`와 `debug_id`의 1:1 매칭으로 100% 결정적 디미니파잉을 수행한다 [6][9].
- **주의점**: CI/CD 파이프라인에서 비공개 업로드를 마친 뒤 공개 CDN 정적 호스팅 경로에서 `.map` 파일을 제거하지 않으면 `sourcesContent`가 외부에 그대로 노출된다 [6].

### 사례 2: Angular 14.1.0과 Chrome 106의 `ignoreList` 협업
- **상황**: 프레임워크 내부 코드와 `node_modules` 서드파티 코드가 스택 트레이스 대부분을 차지하면 실제 애플리케이션 오류 원인을 파악하고 디버거로 한 단계씩 추적(F11)하는 데 시간이 오래 걸린다 [7].
- **코드**: 빌드 도구가 `.map` 파일의 `ignoreList`(초기 `x_google_ignoreList`)에 프레임워크 파일 인덱스를 기록하고 DevTools가 이를 필터링하는 구조다 [1][7].

```js
const angularMap = {
  version: 3,
  sources: ["src/app/order.component.ts", "node_modules/zone.js/fesm2015/zone.js"],
  ignoreList: [1],
  mappings: "..."
};

function filterUserFrames(frames, map) {
  const ignored = new Set(map.ignoreList || []);
  return frames.filter((frame) => !ignored.has(frame.sourceIndex));
}
```

- **결과**: Chrome 106과 Angular 14.1.0 협업에서 사용자가 별도 정규식 제외 규칙을 수동 설정하지 않아도 콘솔 스택 트레이스 자동 축약과 F11 스텝 인 건너뛰기가 기본 동작으로 제공되었다 [1][7].
- **주의점**: 서드파티 라이브러리 내부의 실제 동작을 추적해야 할 때는 DevTools 설정에서 ignore list 필터를 일시 해제해야 해당 프레임으로 진입할 수 있다 [7].

### 사례 3: `@jridgewell/trace-mapping`과 Firefox DevTools Rust+Wasm 최적화
- **상황**: 대형 번들의 `.map` 파일은 수만 개 이상의 세그먼트를 포함하므로, 기존 파서처럼 전체 세그먼트 객체를 한꺼번에 메모리에 할당하면 빌드 도구나 브라우저 DevTools가 심한 메모리·CPU 병목을 겪는다 [8][10].
- **코드**: 전체 줄을 미리 객체로 변환하지 않고 조회 대상 줄만 지연(lazy) 디코딩해 메모리 할당을 억제하는 패턴이다 [10].

```js
function decodeLineLazily(mappings, targetLine) {
  let currentLine = 0;
  let start = 0;
  for (let i = 0; i <= mappings.length; i++) {
    if (i === mappings.length || mappings[i] === ";") {
      if (currentLine === targetLine) {
        const slice = mappings.slice(start, i);
        return slice ? slice.split(",") : [];
      }
      currentLine++;
      start = i + 1;
    }
  }
  return [];
}
```

- **결과**: 순수 JS 동기식과 지연 VLQ 디코딩을 결합한 `@jridgewell/trace-mapping`은 `amp.js.map`(45,120세그먼트) 벤치마크에서 디코딩 메모리 `414,164`바이트(`source-map 0.6.1`의 `17,587,160`바이트, `0.8.0`의 `8,812,155`바이트 대비 대폭 감소)와 초당 약 `204,406`회 순차 조회 속도를 기록하며 Rollup·Vite·Babel·Jest 생태계의 표준 기반 유틸리티로 채택되었다 [10]. 또한 Mozilla Firefox DevTools는 VLQ 파싱·조회 핫패스를 Rust로 재작성해 WebAssembly로 컴파일함으로써 기존 JS 대비 최대 `5.89배~10.9배` 빠른 처리 속도와 일관된 지연 시간을 달성했다 [8].
- **주의점**: 다단계 빌드 파이프라인에서 중간 플러그인이 기존 소스맵을 이어받아 병합(chaining)하지 않으면 아무리 빠른 파서를 써도 틀어진 좌표를 계산하게 된다.

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| 프로덕션 번들의 축소·트리쉐이킹·맹글링 상태를 유지해 LCP와 전송 성능을 해치지 않고 원본 TS·JSX·CSS 기준 디버깅과 스택 트레이스 복원이 가능하다 [6][9]. | `sourcesContent`가 포함된 `.map` 파일을 공개 서버에 함께 배포하면 원본 소스 구조, 주석, 내부 API 경로, 실수로 포함된 시크릿까지 역복원될 수 있다 [6]. |
| Base64 VLQ와 상대 좌표 인코딩으로 수만 개 세그먼트를 간결하게 직렬화하며, 지연 디코딩 파서로 메모리·CPU 부담을 크게 낮출 수 있다 [2][10]. | 인라인 소스맵(`data:application/json;base64,...`)을 프로덕션에 사용하면 번들 용량이 300% 이상 늘어나 초기 로드 성능을 크게 악화시킨다. |
| DevTools Performance 플레임 차트, Lighthouse Unused JavaScript 감사, 번들 분석기가 원본 모듈 이름과 용량 비중을 정확히 산출한다 [6][7]. | 분리된 CDN 도메인이나 Basic Auth·쿠키 인증 환경에서는 CORS 헤더 누락이나 401/SameSite 제약으로 DevTools가 `.map` 요청을 조용히 실패하는 경우가 잦다. |
| ECMA-426 공식 표준화와 `ignoreList` 도입으로 번들러·브라우저·APM 간 파편화가 줄고 프레임워크 코드 자동 필터링이 가능하다 [1][7]. | 점(point) 매핑만으로는 변수 섀도잉, 함수 인라이닝, 블록 스코프 축약 후 DevTools Scope 패널에서 원래 변수값을 정확히 평가하기 어렵다 [3][7]. |

## 7. 한계와 함정
- **변환 체이닝 누락과 좌표 불일치**: `TypeScript -> Babel -> Rollup/Vite -> Terser`처럼 여러 도구가 순차 변환을 수행할 때 중간 플러그인 하나라도 입력 소스맵을 전달받아 갱신하지 않으면 브레이크포인트와 스택 트레이스 줄 번호가 어긋난다.
- **성능 함정**: 외부 소스맵은 일반 사용자에게 전송되지 않지만 [5][6], 로컬 개발용 인라인 소스맵 설정(`inline`)이 실수로 프로덕션 빌드에 남으면 번들 다운로드 크기와 파싱 시간이 급증한다.
- **접근성 및 디버깅 가독성**: 소스맵은 런타임 DOM이나 보조공학용 API가 아니며 개발 도구용 데이터 포맷이다. 다만 `ignoreList`를 누락하면 거대한 서드파티 스택이 노출되어 오류 원인을 좁히는 작업 효율이 떨어진다 [7].
- **보안과 개인정보**: 공개 CDN에 `sourcesContent`가 포함된 `.map`을 올리면 소스 코드 지식재산권뿐 아니라 코드 내 주석, 미출시 기능 경로, 하드코딩된 테스트 계정·API 키가 외부에 노출된다. 반면 이를 막기 위해 사내 인증 뒤에 `.map`을 숨기면 CORS나 401·SameSite 정책 때문에 브라우저 DevTools가 자동으로 파일을 받지 못한다.
- **WebAssembly 바이너리 한계**: C·C++·Rust에서 컴파일한 WebAssembly 바이너리는 선형 메모리, 구조체, 포인터 타입 정보를 표현해야 하므로 ECMA-426 소스맵보다 DWARF 포맷이 요구된다.

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| 외부 ECMA-426 `.map` | 스테이징이나 공개 오픈소스 라이브러리 디버깅 | DevTools 미사용 시 런타임 전송 비용 0 [5] | 공개 배포 시 `sourcesContent` 통한 원본 노출 위험 |
| Hidden Source Map + Debug ID | 프로덕션 보안과 APM 오류 추적을 함께 달성할 때 [6][9] | CI/CD 비공개 업로드 파이프라인 구축 필요 [6][9] | 공개 브라우저 DevTools에서는 자동 디미니파잉 불가 |
| 인라인 소스맵 (`data:` URL) | 로컬 개발 서버나 단일 파일 빠른 확인 | 번들 크기 300% 이상 증가 | 프로덕션 배포 시 LCP·네트워크 전송 비용 치명적 |
| `//# sourceURL=filename.js` | `eval()`이나 동적 `<script>`에 가상 파일명 부여 | 주석 한 줄 추가 | 행·열 역매핑과 원본 식별자 복원 기능 없음 |
| DWARF (+ DevTools 확장) | C·C++·Rust 기반 WebAssembly 디버깅 | 별도 DWARF 생성 및 브라우저 확장 필요 | JS·CSS·TS 프론트엔드 번들 도구와 호환되지 않음 |
| 비압축 / 스테이징 빌드 | 내부 QA 서버에서 원본 형태 그대로 검증 | 축소·트리쉐이킹 비활성화로 번들 크기 증가 | 프로덕션 최적화 번들의 실제 장애 재현 불가 |

프로덕션에서 C·C++·Rust Wasm 바이너리의 메모리·타입을 디버깅해야 한다면 소스맵 대신 DWARF를 선택해야 한다. 또한 비공개 소스 코드를 지키면서 APM 서버 업로드를 운영할 여력이 없는 환경이라면 공개 `.map` 배포를 피하고 Hidden Source Map 정책만 유지해야 한다.

## 9. 대비와 새로운 시도
ECMA-426 1판 채택 이후에도 `tc39/ecma426` 저장소에서는 기존 점(point) 매핑과 비표준 관행의 한계를 넘기 위한 후속 제안들이 단계적으로 표준화되고 있다 [3].

- **Scopes 제안 (Stage 3)**: 원본 렉시컬 스코프 트리와 생성 코드 범위를 `scopes` 필드에 기록해, 변수명 맹글링이나 함수 인라이닝이 적용된 코드에서도 DevTools Scope 패널 변수 표시와 콘솔 표현식 평가를 정확히 복원한다 [3][7]. 현재 Chrome DevTools와 Webpack 등에서 구현이 진행 중이다 [3][7].
- **Debug ID 제안 (Stage 2)**: Sentry 등이 선제 도입해 실무 표준처럼 쓰이는 UUID 기반 매칭을 소스맵 최상위 `debugId` 속성과 `//# debugId=<UUID>` 주석 공식 스펙으로 편입해 번들러·브라우저·APM 간 상호운용성을 확보하려 한다 [3][9].
- **Range Mappings 제안 (Stage 2)**: 단일 시작 좌표만 찍는 기존 방식에서 나아가 코드의 시작·끝 범위(range)를 표현해 구문 강조, 오류 밑줄, 스마트 스텝 실행 정밀도를 높이는 제안이다 [3].
- **Env 및 Ignore try/catch 제안 (Stage 1)**: 실행 환경 메타데이터 표현과 `try/catch` 블록 관련 스택 트레이스 필터링 개선이 초기 단계에서 논의되고 있다 [3].

## 10. 다른 사람에게 설명하기
Source Maps(ECMA-426)는 압축·난독화된 프로덕션 번들의 줄·열 좌표를 `mappings` 필드의 Base64 VLQ 상대 좌표로 기록해 원본 소스 위치와 식별자 이름으로 역매핑하는 Ecma 공식 표준 포맷이다 [1][2]. 브라우저는 DevTools를 열 때만 `SourceMap` HTTP 헤더(또는 `sourceMappingURL` 주석)로 `.map` 파일을 내려받으므로 일반 사용자의 초기 로드 성능을 해치지 않으며, `ignoreList`로 프레임워크 코드를 걸러낼 수 있다 [5][6][7]. 프로덕션 보안이 필요한 실무에서는 `sourcemap: "hidden"` 빌드와 `debugId` 기반 비공개 APM 업로드를 결합해 원본 코드 유출 없이 오류 스택을 복원한다 [6][9].

- `SourceMap` HTTP 응답 헤더와 `//# sourceMappingURL=` 주석이 동시에 존재할 때 브라우저는 어느 쪽을 우선하며, DevTools가 닫혀 있을 때 `.map` 요청이 발생하지 않는 이유는 무엇인가?
- `mappings` 문자열에서 Base64 문자 6비트 중 `0x20` 비트와 `0x01` 비트는 각각 어떤 역할을 담당하는가?
- 프로덕션 환경에서 `sourcesContent`가 포함된 `.map` 파일을 CDN에 그대로 배포할 때의 위험은 무엇이며, Hidden Source Map과 `debugId` 조합은 이를 어떻게 해결하는가?

## 핵심 낱말
- `TC39` — ECMA-262(JS)와 ECMA-426(소스맵) 등을 표준화하는 Ecma International 산하 기술 위원회
- `Base64 VLQ` — 가변 길이 정수를 6비트 Base64 문자(연속·부호 비트 포함)로 압축하는 소스맵 좌표 인코딩 방식
- `mappings` — 생성 코드의 줄(`;`)·세그먼트(`,`) 단위로 원본 파일·줄·열·식별자 상대 좌표를 저장하는 핵심 문자열 필드
- `sourcesContent` — 원본 소스 텍스트 전체를 JSON 배열에 내장해 별도 소스 요청 없이 디버깅하게 하는 선택 필드
- `SourceMap` — 코드 주석(`sourceMappingURL`)보다 우선해 소스맵 URL을 브라우저에 알리는 HTTP 응답 헤더
- `ignoreList` — `node_modules`·프레임워크 파일 인덱스를 지정해 DevTools가 스택 트레이스와 스텝 실행에서 건너뛰게 하는 배열 필드
- `debugId` — 파일명·CDN 경로가 바뀌어도 프로덕션 번들과 비공개 소스맵을 정확히 1:1 연결하는 고유 UUID 식별자

## 참고 자료
1. [ECMA-426: Source map format specification (Ecma International)](https://426.ecma-international.org/)
2. [TC39 ECMA-426 Living Draft](https://tc39.es/ecma426/)
3. [tc39/ecma426 GitHub Repository (Proposals: Scopes, Debug ID, Range Mappings)](https://github.com/tc39/ecma426)
4. [TC39 Official Website (Ecma International Technical Committee 39)](https://tc39.es/)
5. [MDN Web Docs: SourceMap HTTP Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/SourceMap)
6. [web.dev: What are source maps?](https://web.dev/articles/source-maps)
7. [Chrome for Developers: Use a source map (Chrome DevTools)](https://developer.chrome.com/docs/devtools/javascript/source-maps)
8. [Mozilla Hacks: Oxidizing Source Maps with Rust and WebAssembly](https://hacks.mozilla.org/2018/01/oxidizing-source-maps-with-rust-and-webassembly/)
9. [Sentry Engineering Blog: Self Identifying JavaScript Source Maps — The Case for Debug IDs](https://blog.sentry.io/self-identifying-javascript-source-maps-the-case-for-debug-ids/)
10. [jridgewell/trace-mapping GitHub Repository & Benchmarks](https://github.com/jridgewell/trace-mapping)

조사: 2026-12-04

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
