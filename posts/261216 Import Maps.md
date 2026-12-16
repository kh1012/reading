# 261216 Import Maps

> HTML 문서 내 인라인 JSON 매핑으로 브라우저가 JavaScript 모듈의 bare specifier를 직접 해석하게 해 번들러 의존과 연쇄 캐시 무효화를 줄이는 표준 기술 · 분야: 프레임워크 · 렌더링 전략 · Baseline: Widely available · 읽는 시간 약 6분

## 1. 왜 쓰는가

Import Maps가 없던 시기의 브라우저 ES 모듈 로더는 `./`, `../`, `/`, `https://`로 시작하는 명시적 경로만 허용했다 [3][5]. 이 때문에 개발 코드에 `import { debounce } from "lodash"`처럼 패키지 이름만 적는 bare specifier를 쓰려면 Webpack·Rollup·Vite 같은 번들러가 빌드 시점에 해당 문자열을 실제 파일 경로로 치환해야 했다 [3][5].

번들러로 경로를 치환하더라도 대규모 캐싱과 독립 배포 환경에서는 구조적 문제가 남는다. 번들러가 청크 내부에 `./utils-c97f41bb.js`처럼 콘텐츠 해시가 포함된 URL을 직접 기록하면, 말단 모듈 `utils` 한 줄만 바뀌어도 이를 참조하는 모든 상위 청크의 내용과 해시가 연쇄적으로 바뀌는 cascading cache invalidation이 발생한다 [11]. 또한 전자상거래 테마·플러그인·마이크로 프론트엔드처럼 여러 주체가 독립 스크립트를 주입하는 환경에서는 공통 의존성을 중복 다운로드 없이 공유하거나 버전을 분리하기 어려웠다 [9][10].

Import Maps(`<script type="importmap">`)는 브라우저가 모듈 식별자를 실제 URL로 해석하는 매핑 테이블을 HTML에 직접 선언해 이 문제를 해결한다 [1][2]. 기본 사양은 2023년 3월 Chrome 89·Firefox 108·Safari 16.4에서 전 엔진 지원을 달성한 뒤 2025년 9월 Baseline Widely available에 도달했고, `integrity` 키(Chrome 127·Safari 18·Firefox 138)와 다중 import map 병합(Chrome 133·Safari 18.4·Firefox 162)까지 지원 범위가 넓어졌다 [3][4][6][7][8].

## 2. 핵심 개념

Import Maps는 HTML 문서의 `<script type="importmap">` 태그 안에 JSON을 작성해 논리적 모듈 식별자와 실제 리소스 URL의 대응 관계를 정의한다 [1][2]. WHATWG HTML Living Standard는 이 JSON 객체의 최상위 키로 `imports`, `scopes`, `integrity` 최대 세 가지만 허용한다 [2].

![Import map의 bare specifier 해석 및 scopes 우선순위 구조](assets/261216-import-map-resolution.svg)

- **bare specifier**: `./`나 `/` 같은 경로 접두사 없이 `"react"`, `"lodash"`처럼 패키지 이름만으로 모듈을 가리키는 식별자다 [1][5].
- **`imports`와 `scopes`**: `imports`는 문서 전역의 기본 모듈 매핑을 정의하고, `scopes`는 호출자 스크립트의 URL 경로 접두사별로 다른 매핑을 우선 적용해 한 페이지 안에서 라이브러리 다중 버전을 공존시킨다 [1][5].
- **trailing slash(`/`) 규칙**: 정확한 문자열 일치가 없으면 키와 값의 끝이 모두 `/`로 끝나는 접두사 중 가장 긴 공통 접두사를 매칭해 디렉터리 단위 경로를 해석하며, `../`를 이용한 경로 탈출은 차단한다 [5].
- **`integrity` 키**: 해석된 모듈 URL을 서브리소스 무결성(SRI) 해시(`sha384-...`)와 매핑해 정적 태그뿐 아니라 동적 `import()`와 전이 의존성에도 무결성 검증을 적용한다 [1][4].
- **cascading cache invalidation 억제**: 모듈 코드는 `"utils"` 같은 안정적인 논리 식별자만 참조하고 해시 URL은 HTML의 import map 한 곳에서만 갱신하므로, 변경되지 않은 상위 청크의 `immutable` 캐시를 유지할 수 있다 [11].

![번들 직접 참조의 연쇄 캐시 무효화와 Import map 분리 구조 비교](assets/261216-cascading-cache-invalidation.svg)

- **`modulepreload`**: ESM 의존성 트리를 순차 요청할 때 생기는 네트워크 워터폴을 줄이기 위해 브라우저가 모듈을 미리 내려받고 파싱·컴파일하게 하는 링크 힌트다.

## 3. 동작 원리

`<script type="importmap">` 태그는 HTML 명세상 인라인 JSON으로만 작성해야 하며 `src`, `async`, `defer`, `nomodule`, `crossorigin`, `integrity`, `referrerpolicy` 속성을 함께 사용할 수 없다 [1]. HTML 파서가 해당 스크립트를 만나면 JSON을 파싱해 문서의 import map 상태로 등록한다 [2].

초기 스펙과 브라우저(Chrome 89~132, Safari 16.4~18.3, Firefox 108~161)에서는 문서당 단 하나의 import map만 허용되었고 어떤 모듈 로드라도 시작된 뒤에 import map이 등장하면 `TypeError`가 발생했다 [4][6][9]. 이후 WHATWG HTML 스펙에 `merge existing and new import maps` 알고리즘이 도입되면서 Chrome 133·Safari 18.4·Firefox 162부터는 한 문서에 여러 `<script type="importmap">`을 순차 병합할 수 있다 [2][4][6][8]. 단, 이미 해석이 끝난 모듈 식별자는 후속 import map으로 덮어쓸 수 없다 [2][4].

```diagram
종류: 시퀀스
[HTML 파서]
[Import Map 레지스트리]
[모듈 로더]
[네트워크 페처]
== 문서 파싱 및 병합 ==
HTML 파서 -> Import Map 레지스트리 : 인라인 JSON 파싱 및 유효성 검사
Import Map 레지스트리 -> Import Map 레지스트리 : 기존 맵과 신규 맵 순차 병합
== 모듈 해석 및 검증 ==
HTML 파서 -> 모듈 로더 : module 스크립트 실행 요청
모듈 로더 -> Import Map 레지스트리 : scopes 우선 탐색 후 imports 조회
Import Map 레지스트리 --> 모듈 로더 : 해석된 URL과 integrity 해시 반환
모듈 로더 -> 네트워크 페처 : 해석된 URL 요청 및 SRI 해시 검증
네트워크 페처 --> 모듈 로더 : 검증된 ESM 응답 반환
```

모듈 식별자를 해석하는 스펙 알고리즘(`resolve an imports match`)은 다음 순서로 동작한다 [5].
1. 호출자 스크립트의 URL 경로 접두사와 일치하는 항목을 `scopes`에서 먼저 찾는다 [5].
2. 일치하는 `scopes` 매핑이 없으면 전역 `imports`를 확인한다 [5].
3. 각 맵 안에서 정확한 문자열 일치를 먼저 검사하고, 없으면 키와 값 끝이 `/`로 끝나는 접두사 중 가장 긴 접두사를 결합하되 `../` 경로 탈출을 차단한다 [5].
4. 최종 URL이 결정되면 `integrity` 맵에서 해당 URL의 SRI 해시를 조회해 네트워크 요청 검증에 적용한다 [1][4].

## 4. 기본 사용법

정적 HTML에서는 `<head>` 안에 `<script type="importmap">`을 인라인으로 직접 선언하며, 실행 환경에서 동적으로 import map을 구성해 모듈을 로드할 때는 아래와 같이 `imports`, `scopes`, `integrity` 세 최상위 키를 갖춘 JSON을 삽입한다 [1][2].

```js
const importMap = {
  imports: {
    "lodash-es": "https://cdn.example.com/lodash-es@4.17.21/lodash.js",
    "utils/": "/static/utils-v2/"
  },
  scopes: {
    "/legacy/": {
      "lodash-es": "https://cdn.example.com/lodash-es@4.17.15/lodash.js"
    }
  },
  integrity: {
    "https://cdn.example.com/lodash-es@4.17.21/lodash.js": "sha384-exampleHashValue"
  }
};

const mapScript = document.createElement("script");
mapScript.type = "importmap";
mapScript.textContent = JSON.stringify(importMap);
document.head.append(mapScript);

const { debounce } = await import("lodash-es");
const { formatDate } = await import("utils/date.js");
```

- `1~14행`: WHATWG 스펙이 허용하는 `imports`, `scopes`, `integrity` 세 키를 정의한다 [2]. `"lodash-es"`는 정확한 문자열 일치 매핑이고 `"utils/"`는 양쪽 끝이 `/`인 접두사 매핑이다 [5].
- `6~10행`: `/legacy/` 경로 아래에서 실행되는 스크립트가 `"lodash-es"`를 요청할 때만 `4.17.15` 버전을 우선 적용하도록 격리한다 [1][5].
- `11~13행`: 해석 결과 URL에 대응하는 SRI 해시를 지정해 동적 `import()`와 전이 의존성까지 무결성을 검증한다 [1][4].
- `16~19행`: `<script type="importmap">` 요소를 생성해 직렬화한 인라인 JSON을 `document.head`에 추가한다 [1]. 구형 단일 맵 환경 호환을 위해서는 어떤 모듈 로드보다 먼저 파싱되도록 `<head>` 최상단에 정적으로 배치한다.
- `21~22행`: bare specifier `"lodash-es"`와 접두사 경로 `"utils/date.js"`를 각각 `https://cdn.example.com/...`과 `/static/utils-v2/date.js`로 해석해 로드한다 [5].

## 5. 실무 예시

**사례 1. Shopify Engineering — 다중 테마·앱 블록의 동적 모듈 공유** [9]
- **상황**: 온라인 스토어 에디터와 테마·앱 블록이 스크립트를 동적으로 주입하는 환경에서는 기존 단일 import map의 순서 제약 때문에 모듈 로드 이후 새 맵이 삽입되면 `TypeError`가 잦았다 [4][9].
- **코드**: 호스트가 코어 맵을 먼저 선언한 뒤, 앱 블록이 자신의 진입점 식별자를 별도 import map으로 추가 병합한다 [2][9].
```js
const coreMap = document.createElement("script");
coreMap.type = "importmap";
coreMap.textContent = JSON.stringify({
  imports: { "cart-api": "/assets/cart-api-v3.js" }
});
document.head.append(coreMap);

const appBlockMap = document.createElement("script");
appBlockMap.type = "importmap";
appBlockMap.textContent = JSON.stringify({
  imports: { "review-widget": "/apps/reviews/widget.js" }
});
document.head.append(appBlockMap);
```
- **결과**: Shopify는 HTML 스펙과 Chromium·WebKit에 다중 import map 병합 기여를 진행했고, 여러 테마와 앱 블록이 `cart-api` 같은 공통 의존성을 중복 번들 없이 공유·캐싱할 수 있게 됐다 [9].
- **주의점**: 이미 해석이 끝난 모듈 식별자는 후속 import map으로 덮어쓸 수 없으므로, 공통 코어 의존성은 초기 import map에 먼저 등록해야 한다 [2][4].

**사례 2. WordPress 6.5~6.9 — Script Modules API와 우선순위 제어** [10]
- **상황**: 코어와 플러그인 블록이 각자 ESM 모듈 트리를 로드할 때 중복 번들을 막고 초기 렌더링 대역폭 경쟁을 줄여야 했다 [10].
- **코드**: WordPress 코어는 `wp_register_script_module`과 `wp_enqueue_script_module`로 등록된 트리를 기반으로 `<script type="importmap">`을 자동 생성하며, 6.9에서는 비핵심 블록 모듈 스크립트에 낮은 fetch 우선순위와 footer 배치를 적용한다 [10].
```js
const nonCriticalModule = document.createElement("script");
nonCriticalModule.type = "module";
nonCriticalModule.setAttribute("fetchpriority", "low");
nonCriticalModule.textContent = 'import "wp-interactivity/accordion";';
document.body.append(nonCriticalModule);
```
- **결과**: WordPress 6.9에서 비핵심 인터랙티브 블록 모듈에 `fetchpriority="low"`를 기본 적용하고 footer 출력(`in_footer=true`)을 지원해 블록 테마 테스트에서 LCP를 중앙값 기준 약 7~9% 단축했다 [10].
- **주의점**: `<script type="module">`은 기본적으로 높은 fetch 우선순위로 요청되므로 비핵심 모듈에 우선순위 하향이나 footer 배치를 적용하지 않으면 LCP 이미지와 대역폭을 경쟁한다.

**사례 3. Vite — `build.chunkImportMap`을 통한 연쇄 캐시 무효화 차단** [11]
- **상황**: 번들 청크 내부에 `./utils-c97f41bb.js` 같은 해시 파일명을 직접 박아 넣으면 말단 모듈 수정 시 상위 청크 해시까지 연쇄 무효화된다 [11].
- **코드**: 실험적 옵션 `build.chunkImportMap`을 활성화하면 번들러가 청크 내부 참조를 안정적인 청크 ID로 유지하고 해시 매핑은 import map으로 분리한다 [11].
```js
export default {
  build: {
    chunkImportMap: true
  }
};
```
- **결과**: 말단 청크의 해시가 바뀌어도 상위 청크 파일 내용은 변하지 않으므로, HTML의 import map만 갱신해 기존 상위 청크의 브라우저 장기 캐시 적중률을 유지할 수 있다 [11].
- **주의점**: 실험적 기능이며 빌드 산출물로 생성되는 `importmap.json` 매핑을 HTML 문서에 정확히 주입하는 서버·배포 연동이 필요하다 [11].

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| 번들러 없이도 bare specifier를 브라우저가 직접 해석해 빌드 단계를 없애거나 줄이고, 마이크로 프론트엔드·테마·플러그인 간 공통 의존성 중복 다운로드를 막는다 [1][9]. | 번들 없이 네이티브 ESM을 그대로 서빙하면 A → B → C 순차 import로 네트워크 워터폴이 깊어져 FCP·LCP가 악화될 수 있고 HTTP/1.1에서 병목이 두드러진다. |
| 해시 URL 매핑을 HTML의 import map 한 곳에 모아 하위 청크 변경 시 상위 청크의 연쇄 캐시 무효화를 차단하고 `immutable` 캐시 적중률을 높인다 [11]. | `modulepreload`와 HTTP/2·HTTP/3 멀티플렉싱을 함께 쓰지 않으면 다수의 소형 모듈 요청이 초기 로딩을 지연시킨다. |
| `scopes`로 경로 접두사별 라이브러리 버전을 격리해 대규모 레거시 마이그레이션과 독립 배포 팀 간 버전 충돌을 완화한다 [1][5]. | `<script type="module">`의 기본 fetch 우선순위가 높아 비핵심 모듈이 LCP 자원과 대역폭을 경쟁하므로 `fetchpriority="low"`나 footer 배치가 필요하다 [10]. |
| `integrity` 키와 다중 import map 병합으로 동적 `import()`와 분산 스크립트 환경에서 SRI 보안과 실행 순서 안정성을 확보한다 [1][4][9]. | 전역 `imports`는 동일 식별자를 하나의 URL로만 해석하므로 팀별 다중 버전 공존을 위해 `scopes` 설계가 정교해야 한다 [1][5]. |

## 7. 한계와 함정

- **경계 사례 (Workers와 파싱 순서)**: Web Workers, Shared Workers, Service Workers는 DOM을 공유하지 않는 `WorkerGlobalScope`에서 실행되므로 HTML 문서의 `<script type="importmap">`을 상속받지 못한다. 워커 전용 네이티브 import map API도 아직 표준화되지 않았다. 또한 다중 import map 미지원 구형 브라우저까지 고려하려면 import map을 `<head>` 최상단에 두어 `<link rel="modulepreload">`나 `<script type="module">`보다 먼저 파싱되게 해야 한다.
- **성능**: 번들링 없이 깊은 모듈 그래프를 서빙할 때 생기는 네트워크 워터폴과, `<script type="module">`의 기본 높은 fetch 우선순위로 인한 LCP 이미지 대역폭 경쟁이 주요 위험이다 [10]. HTTP/2·HTTP/3 멀티플렉싱, `modulepreload`, 비핵심 모듈의 `fetchpriority="low"` 및 footer 배치를 함께 적용해야 한다 [10].
- **보안 (CSP·경로 탈출·SRI)**: `<script type="importmap" src="...">` 외부 파일 로드가 지원되지 않아 모든 페이지에 인라인으로 삽입해야 하므로, `unsafe-inline`을 금지하는 엄격한 CSP 환경에서는 서버가 요청마다 `nonce` 또는 해시를 발급해야 한다. 반면 경로 해석 단계에서는 `../` 경로 탈출을 차단하며 [5], `integrity` 키로 전이 의존성까지 SRI를 검증할 수 있다 [1][4].
- **접근성·개인정보**: Import Maps 사양 자체는 모듈 URL 해석 메커니즘이므로 접근성 트리나 개인정보 수집 동작에 직접 관여하는 전용 규칙은 없다.

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| 번들러 정적 번들링 (Webpack·Rollup·Vite 기본) | 네트워크 워터폴을 없애고 소수 청크로 최적화해야 할 때 | 빌드 파이프라인 구축·유지 비용 | 하위 청크 해시 변경 시 상위 청크까지 연쇄 캐시 무효화 발생 [11] |
| Module Federation (Webpack·Rspack) | 마이크로 프론트엔드 간 런타임 모듈 공유와 버전 협상이 필요할 때 | 특정 번들러 런타임과 복잡한 설정 비용 | 특정 번들러 에코시스템에 강하게 종속 |
| `es-module-shims` 폴리필 | import map 미지원 구형 브라우저나 Web Worker 컨텍스트에서 유사 동작이 필요할 때 | 런타임 폴리필 스크립트 크기 및 파싱·실행 비용 | 브라우저 네이티브 파서·프리로드 최적화와 완전 동일하지 않음 |
| 해시 없는 고정 URL + 짧은 `Cache-Control` / ETag | 연쇄 캐시 무효화를 피하면서 빌드 구조를 단순하게 유지할 때 | 매 방문마다 네트워크 왕복·재검증 비용 | 장기 `immutable` 캐싱을 적용할 수 없음 |

**Import Maps를 고르지 않는 경우**
- Web Worker·Service Worker 내부 모듈 그래프 해석이 핵심 요구사항인 경우
- 인라인 `<script>`에 `nonce`나 해시를 동적으로 발급할 수 없는 엄격한 CSP 정적 호스팅 환경인 경우
- `modulepreload`나 HTTP/2·HTTP/3 없이 수백 개의 세분화된 ESM 파일을 번들 없이 배포해야 하는 경우

## 9. 대비와 새로운 시도

현재 표준화 기구와 주요 도구 생태계에서는 Import Maps의 남은 제약을 해소하는 후속 작업이 진행 중이다.

- **외부 파일 로드와 CSP 개선 논의**: WHATWG HTML 이슈(#8355·#13262 등)에서 `<script type="importmap" src="...">` 지원과 엄격한 CSP 환경 개선이 논의되고 있으나, 동기적 파싱 요구와 speculative preloader 차단 문제로 아직 표준으로 확정되지 않았다.
- **Worker 컨텍스트 확장 논의**: Web Workers·Service Workers에서 import map을 전달하거나 선언할 수 있도록 워커 모듈 해석을 개선하는 논의가 WHATWG·WICG에서 이어지고 있다.
- **다중 import map 상호운용성 확보**: Chrome 133(2025년 2월)과 Safari 18.4(2025년 봄)에 이어 Firefox 162(2026년 12월, Bug 1916277·2093267)에서 다중 import map 병합이 기본 활성화되며 Baseline Newly available에 도달했다 [4][6][8].
- **번들러·플랫폼 하이브리드 전략**: Ruby on Rails의 `importmap-rails`처럼 zero-build 환경에서 `modulepreload`와 함께 쓰는 방식뿐 아니라, Vite의 `build.chunkImportMap`처럼 번들러가 청크 캐시 효율을 위해 import map을 생성하거나 [11], WordPress·Shopify처럼 서버·에지 플랫폼이 모듈 그래프와 `fetchpriority`를 자동 조합해 출력하는 흐름이 확산되고 있다 [9][10].

## 10. 다른 사람에게 설명하기

Import Maps는 HTML 문서 안에 인라인 JSON 매핑을 선언해 브라우저가 `"react"` 같은 bare specifier를 실제 URL로 직접 해석하게 만드는 WHATWG 웹 표준이다 [1][2]. 해시 URL 관리를 HTML의 import map 한 곳에 모아두기 때문에 하위 청크가 수정돼도 상위 청크의 해시가 연쇄적으로 깨지는 문제를 막고 장기 캐시를 유지할 수 있다 [11]. 또한 `scopes`로 경로별 다중 버전을 격리하고 `integrity`로 SRI를 검증하며, 최신 브라우저에서는 여러 import map의 순차 병합까지 지원한다 [1][4][6].

**스스로 확인할 질문**
1. Q. `scopes`와 `imports`에 같은 bare specifier가 동시에 존재할 때 브라우저는 어떤 순서와 규칙으로 URL을 선택하는가?
2. Q. 하위 유틸리티 모듈의 콘텐츠 해시가 변경되었을 때 `build.chunkImportMap`이 상위 청크의 캐시를 지킬 수 있는 구조적 이유는 무엇인가?
3. Q. 다중 `<script type="importmap">`을 병합할 때 후속 import map이 덮어쓸 수 없는 대상은 무엇이며, Web Worker에서는 왜 HTML의 import map이 동작하지 않는가?

## 핵심 낱말

- `bare specifier` — 상대·절대 URL 경로 없이 패키지 이름만으로 모듈을 가리키는 식별자
- `cascading cache invalidation` — 하위 모듈의 해시가 바뀔 때 이를 하드코딩해 참조하던 상위 청크들의 해시까지 연쇄적으로 깨지는 현상
- `scopes` — 호출자 스크립트의 URL 경로 접두사별로 다른 모듈 매핑을 적용해 다중 버전을 공존시키는 최상위 키
- `trailing slash` — 키와 값 끝을 `/`로 맞춰 디렉터리·패키지 전체를 최장 접두사 일치로 해석하는 규칙
- `integrity` — import map으로 해석된 모듈 URL에 Subresource Integrity(SRI) 해시를 매핑하는 보안 키
- `modulepreload` — ESM 의존성 워터폴을 줄이기 위해 브라우저가 모듈을 미리 내려받고 파싱·컴파일하게 하는 링크 힌트
- `WHATWG` — HTML·DOM·Fetch 등 핵심 웹 플랫폼 명세를 Living Standard로 관리하는 웹 표준화 기구

## 참고 자료

1. [MDN Web Docs — <script type="importmap">](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap)
2. [WHATWG HTML Living Standard — Import maps](https://html.spec.whatwg.org/multipage/webappapis.html#import-maps)
3. [web.dev — JavaScript import maps are now supported cross-browser](https://web.dev/blog/javascript-import-maps-are-now-supported-cross-browser)
4. [Chrome for Developers — Chrome 133 Release Notes (Multiple import maps)](https://developer.chrome.com/release-notes/133)
5. [Mozilla SpiderMonkey Blog — JavaScript Import maps](https://spidermonkey.dev/blog/)
6. [Mozilla Bugzilla — Bug 1916277 (Support multiple import maps)](https://bugzilla.mozilla.org/show_bug.cgi?id=1916277)
7. [Can I use — Import maps](https://caniuse.com/import-maps)
8. [Web Platform Status (webstatus.dev)](https://webstatus.dev/)
9. [Shopify Engineering — Resilient Import Maps: Better Theme Development and Beyond](https://shopify.engineering/resilient-import-maps)
10. [Make WordPress Core — WordPress 6.9 Frontend Performance Field Guide](https://make.wordpress.org/core/2025/11/18/wordpress-6-9-frontend-performance-field-guide/)
11. [Vite Documentation — build.chunkImportMap](https://vite.dev/config/build-options#build-chunkimportmap)

조사: 2026-12-16

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
