# 261230 Trusted Types API - 최신 변화와 스펙 동향

> 다시 보기 · 관점: 최신 변화와 스펙 동향 · 처음 글: 261101 Trusted Types API · 분야: 보안 · 읽는 시간 약 7분

## 1. 지난번 핵심

Trusted Types API는 `Element.innerHTML`, `document.write`, `eval`, `script.src` 같은 DOM sink에 검증되지 않은 원시 문자열을 직접 대입하지 못하도록 브라우저 엔진이 차단하는 W3C 웹 보안 표준이다 [1][3]. 개발자가 `TrustedTypePolicy`로 생성한 불변 타입 객체(`TrustedHTML`, `TrustedScript`, `TrustedScriptURL`)만 싱크가 수락한다 [3]. 구동 조건은 HTTP `Content-Security-Policy` 헤더의 `require-trusted-types-for 'script'` 및 `trusted-types` 지시어다 [3][7]. 이 구조로 보안 감사 범위를 전체 코드베이스가 아니라 소수의 정책 정의 위치로 축소한다 [7].

## 2. 이번 관점: 최신 변화와 스펙 동향

Trusted Types API는 2026년 들어 브라우저 호환성, 프레임워크 지원, 동반 표준 정비가 동시에 맞물리며 실무 도입 조건이 크게 달라졌다 [1][5][8].

![Trusted Types API 주요 변화 타임라인](assets/261230-trusted-types-timeline.svg)

**주장 1: 2026년 2월 Baseline Newly available에 도달해 폴리필 없이 주요 최신 브라우저에 배포할 수 있다.** Chrome/Edge 83(2020년 5월) 이후 5년 이상 Chromium 중심 기능에 머물렀지만, Safari 26.0(2025년 9월 15일)과 Firefox 148(2026년 2월 24일)이 기본 지원을 완료했다 [3][4][5][6][16]. 예를 들어 2026년 기준 Web Platform Status(wpt.fyi) WPT 통과율은 Firefox 약 99.2%, Safari 약 86.1%이며, Interop 트래커 이슈(#500, #800, #1138 등)를 통해 엔진 간 테스트 정합성 작업이 이어지고 있다 [6].

**주장 2: W3C 스펙 개정으로 동적 코드 실행과 워커 영역, 신규 HTML 싱크의 분류가 명확해졌다.** W3C Web Application Security Working Group(편집자 Krzysztof Kotowicz, Google LLC)이 관리하는 Recommendation 트랙의 W3C Working Draft는 2025~2026년 반복 개정을 거쳐 최신 공개본이 2026년 10월 7일 자다 [1][2]. 이에 따라 `eval()`과 `Function` 생성자는 `TrustedScript`를, `Worker()`·`SharedWorker()`·`importScripts()`는 `TrustedScriptURL`을 요구하도록 스펙과 테스트가 정비됐고, 워커 내부에서도 `WorkerGlobalScope.trustedTypes`로 정책 팩토리에 접근한다 [3][14]. 아울러 CSP에서 `unsafe-eval`을 열지 않고 `TrustedScript` 정책으로 `eval`을 통제하려는 `trusted-types-eval` 제안이 W3C GitHub 이슈에서 논의 중이다 [14].

**주장 3: HTML Sanitizer API(`setHTML()`)는 보완 관계이나 아직 비-Baseline이라 분기가 필요하다.** Firefox 148(2026년 2월)과 Chrome/Edge 146(2026년 3월)이 `Element.setHTML()`을 기본 배포했지만, Safari는 아직 미지원이라 Limited availability 상태다 [5][13]. 최신 스펙에서 `setHTML()`은 브라우저 내장 살균을 수행하므로 `TrustedHTML` 래퍼 없이 호출할 수 있는 반면, `setHTMLUnsafe()`는 HTML 주입 싱크로 분류돼 `require-trusted-types-for 'script'` 강제 시 원시 문자열을 넘기면 `TypeError`가 발생한다 [13][14][16].

**주장 4: 프레임워크와 정적 분석 생태계의 병목이 해소됐다.** React 19.3(2026년 9월 9일)은 `dangerouslySetInnerHTML` 등에 전달된 Trusted Types 객체를 원시 문자열(`'' + value`)로 강제 변환하지 않고 DOM 싱크까지 그대로 전달한다 [8][9]. 예를 들어 React·Next.js 앱에서도 strict CSP와 `DOMPurify.sanitize(html, { RETURN_TRUSTED_TYPE: true })` 조합을 네이티브로 사용할 수 있다 [8][9].

| 구분 | 브라우저·표준 상태 (2026년 기준) | Trusted Types API와의 관계 |
| --- | --- | --- |
| Trusted Types API | Baseline Newly available (Chrome 83, Safari 26.0, Firefox 148) [3][4][5][6] | 정책 기반 불변 타입 강제 [3] |
| `Element.setHTML()` | Limited availability (Chrome 146, Firefox 148, Safari 미지원) [5][13] | 브라우저 내장 살균 싱크, 래퍼 불필요 [13][14] |
| `Element.setHTMLUnsafe()` | HTML 주입 싱크로 분류 [13][14] | 강제 시 `TrustedHTML` 필수, 위반 시 `TypeError` [13][16] |
| `safevalues` + `tsec` | Google 오픈소스 TypeScript 도구 [15][18] | 빌드타임 검증 및 안전한 타입 래퍼 제공 [15][18] |

## 3. 실증 사례

### 사례 1. Google 1st-party 서비스 (Gmail · Docs · YouTube · Cloud Console · AppSheet)
- **상황**: Google VRP 내부 분석에서 DOM XSS가 도입 전 전체 XSS 버그의 50% 이상을 차지했다 [17].
- **한 일**: Gmail, Docs/Workspace, YouTube, Cloud Console과 인수 제품 AppSheet 등 대규모 코드베이스를 단계적으로 리팩터링하고 Trusted Types를 배포했다 [10][11][12].
- **결과(수치)**: 완전 전환된 1st-party 서비스에서 DOM XSS 보고 건수가 0건 수준(100% 감축)으로 줄었다 [10][11][12]. 완화책 확대 후 Google VRP XSS 포상금 총액은 2018년 $360K에서 2022년 $95K로 감소했고, 기존 정적 분석이 탐지하지 못한 DOM XSS 벡터의 최소 61%를 런타임에 차단했다 [12][17].
- **출처**: Google Online Security Blog [10], Google Bug Hunters [11], Google Research / Chrome [12], Google VRP Summary [17].

### 사례 2. React 19.3 네이티브 지원
- **상황**: React 19.3 이전 버전은 내부에서 전달 값을 문자열로 강제 변환(`'' + value`)해 정상적인 `TrustedHTML` 객체도 싱크에서 거부됐다 [8][9].
- **한 일**: 2026년 9월 9일 출시된 React 19.3에서 React DOM이 Trusted Types 객체를 변형 없이 DOM 싱크에 그대로 전달하도록 변경했다 [8][9].
- **결과(수치)**: strict CSP 환경의 React·Next.js 앱에서 별도 우회 없이 `DOMPurify({ RETURN_TRUSTED_TYPE: true })`를 네이티브로 적용할 수 있게 됐다. 전환 건수나 취약점 감소율 수치는 공개되지 않았다 [8][9].
- **출처**: React Official Blog [8], OpenReplay [9].

### 사례 3. `safevalues` + `tsec` (빌드타임 차단과 AI 생성 코드 대응)
- **상황**: 커스텀 `createPolicy()`를 여러 위치에 중복 작성하거나, LLM이 생성한 동적 HTML과 AI 코딩 에이전트가 삽입한 위험한 DOM sink 코드가 런타임 배포 뒤에야 발견될 위험이 있다 [15][18].
- **한 일**: Google 오픈소스는 검증된 타입 생성 래퍼 라이브러리 `safevalues`와, 공식 TypeScript 컴파일러(`tsc`)를 래핑해 컴파일 타임에 위반 싱크를 탐지하는 `tsec`을 제공한다 [15][18].
- **결과(수치)**: 런타임 방어를 CI/빌드 단계로 이동시켜 개발 및 AI 에이전트 코드 생성 단계에서 위반 싱크를 사전에 차단한다. 별도 오탐률·차단율 수치는 공개되지 않았다 [15][18].
- **출처**: `google/safevalues` [15], `google/tsec` [18].

이 밖에도 Angular는 `angular`, `angular#bundler`, `angular#unsafe-bypass` 공식 정책 이름으로 SPA 템플릿 갱신과 지연 로딩 청크를 지원하고, Microsoft(Azure Portal, Microsoft 365, Teams Web, LinkedIn, Clarity, Office.js SDK)와 Shopify(Checkout, Merchant Admin)도 프로덕션 및 SDK에 적용했다.

## 4. 코드로 확인하기

아래 코드는 `Report-Only` 전환 중 위반 이벤트를 수집하면서, `Element.setHTML()` 지원 브라우저에서는 내장 살균 싱크를 사용하고 미지원 브라우저(예: Safari)에서는 `TrustedHTML` 정책으로 폴백하는 완전한 브라우저 JS 예시이다 [5][7][13].

```js
window.addEventListener("securitypolicyviolation", (event) => {
  if (event.violatedDirective.startsWith("require-trusted-types-for")) {
    console.warn("[TT violation]", {
      blockedURI: event.blockedURI,
      sample: event.sample,
      sourceFile: event.sourceFile,
      lineNumber: event.lineNumber,
    });
  }
});

let htmlPolicy = null;
function getHtmlPolicy() {
  if (htmlPolicy) return htmlPolicy;
  if (!window.trustedTypes || !window.trustedTypes.createPolicy) return null;
  if (typeof window.DOMPurify?.sanitize !== "function") {
    throw new Error("DOMPurify가 없어 TrustedHTML 정책을 생성할 수 없습니다.");
  }
  htmlPolicy = window.trustedTypes.createPolicy("app-html", {
    createHTML(raw) {
      return window.DOMPurify.sanitize(raw, { RETURN_TRUSTED_TYPE: false });
    },
  });
  return htmlPolicy;
}

function renderUntrustedHtml(target, rawHtml) {
  if (typeof target.setHTML === "function") {
    target.setHTML(rawHtml);
    return "sanitizer-api";
  }
  const policy = getHtmlPolicy();
  if (policy) {
    target.innerHTML = policy.createHTML(rawHtml);
    return "trusted-types";
  }
  if (typeof window.DOMPurify?.sanitize === "function") {
    target.innerHTML = window.DOMPurify.sanitize(rawHtml);
    return "dompurify-fallback";
  }
  throw new Error("안전한 HTML 삽입 경로가 없습니다.");
}

const preview = document.getElementById("preview");
if (preview) {
  const mode = renderUntrustedHtml(
    preview,
    "<p>안녕하세요</p><img src=x onerror=alert(1)>"
  );
  console.log("적용 경로:", mode);
}
```

- 1~10줄: `securitypolicyviolation` 이벤트를 수신해 `require-trusted-types-for` 지시어 위반 시 싱크 URI(`blockedURI`), 샘플(`sample`), 파일·줄 번호를 기록한다 [7].
- 12~15줄: `htmlPolicy` 변수를 모듈 범위에서 재사용한다. `window.trustedTypes` 또는 `createPolicy` 미지원 환경에서는 `null`을 반환한다 [3].
- 16~18줄: `DOMPurify.sanitize`가 없으면 정책 생성을 중단하고 `Error`를 발생시킨다. 정규식 기반 자체 살균으로 대체하지 않는다.
- 19~24줄: `"app-html"` 정책을 생성하고 `createHTML` 내부에서 `DOMPurify.sanitize(raw, { RETURN_TRUSTED_TYPE: false })`로 문자열을 살균한 뒤 브라우저가 `TrustedHTML`로 감싸게 한다.
- 25줄: 캐시된 `htmlPolicy`를 반환한다.
- 27~31줄: `target.setHTML` 존재 여부를 확인한다. Chrome 146·Firefox 148 등 지원 브라우저에서는 `TrustedHTML` 래퍼 없이 `setHTML()`을 호출한다 [5][13][14].
- 32~36줄: `setHTML()` 미지원 환경에서는 `getHtmlPolicy()`가 반환한 정책으로 `TrustedHTML`을 만들어 `target.innerHTML`에 대입한다 [3][13].
- 37~40줄: 구형 브라우저에서 `trustedTypes`까지 없으면 `DOMPurify.sanitize` 결과만 삽입한다.
- 41줄: 안전한 살균 경로가 모두 없으면 즉시 예외를 던진다.
- 44~51줄: `#preview` 요소를 조회해 비신뢰 HTML을 삽입하고 실제 선택된 경로(`sanitizer-api`, `trusted-types`, `dompurify-fallback`)를 출력한다.

React 19.3 이상에서 `dangerouslySetInnerHTML`에 직접 넣을 때는 위 `createHTML` 내부와 달리 `DOMPurify.sanitize(raw, { RETURN_TRUSTED_TYPE: true })`가 반환한 `TrustedHTML` 객체를 그대로 전달한다 [8][9].

## 5. 실무에서 걸리는 곳

### 경계 사례
- **Safari 정합성 격차와 `setHTML()` 미지원**: 2026년 기준 Trusted Types WPT 통과율은 Firefox 약 99.2% 대비 Safari 약 86.1%다 [6]. 또한 `Element.setHTML()`은 Safari 미지원 상태라 피처 디텍션과 `DOMPurify` 폴백이 필수다 [5][13].
- **레거시·서드파티와 구버전 프레임워크**: 광고·분석·채팅 위젯이나 React 19.3 이전 버전이 원시 문자열 대입 또는 암묵적 문자열화(`'' + value`)를 수행하면 즉시 `TypeError`가 발생한다 [8][9].
- **정책 오류와 `defaultPolicy` 함정**: `defaultPolicy`는 CSP `trusted-types` 지시어에 `default`를 명시적으로 허용해야만 실행되며, 콜백이 `null`이나 잘못된 타입을 반환하면 `TypeError`가 발생한다 [3][7].
- **mXSS 및 비대상 경로**: 살균기가 구버전이거나 SVG·MathML·중첩 태그로 브라우저 HTML 파서 재구성이 일어나면 `TrustedHTML` 통과 이후에도 mXSS가 발생할 수 있다. `location.href` 같은 소스를 무검증 래퍼에 통과시키거나 `javascript:` URL 네비게이션 싱크를 다루는 경로는 별도 검증이 필요하다 [3].
- **런타임 오버헤드**: 고빈도 동적 렌더링과 저사양 기기에서는 DOM 대입마다 살균 연산과 불변 래퍼 객체 생성·GC 비용이 누적된다.

### 측정 방법
- `Content-Security-Policy-Report-Only` 헤더에 `require-trusted-types-for 'script'`를 결합하고 `report-uri`/`report-to`(Reporting API), `ReportingObserver`, `securitypolicyviolation` 이벤트로 위반 싱크와 샘플을 차단 없이 전수 수집한다 [7].
- CI 단계에서는 `tsec`으로 TypeScript 컴파일 시점의 위반 싱크 개수를 추적한다 [18].

### 디버깅 순서
1. `Report-Only` 리포트에서 `violated-directive`, `sample`, `sourceFile`을 분류해 자체 코드와 서드파티 위젯을 분리한다 [7].
2. 프레임워크 버전(React 19.3 이상 여부)과 `trusted-types` 허용 정책 목록(`default` 포함 여부)을 점검한다 [7][8][9].
3. `defaultPolicy` 반환값이 `null`이 아닌 정확한 타입인지 확인한다 [3][7].
4. `setHTML()` 지원 브라우저와 미지원 브라우저(Safari)에서 분기 동작과 SVG·MathML 입력의 살균 결과를 각각 검증한다 [5][13].
5. 메인 스레드 외에 `Worker`, `SharedWorker`, `importScripts`와 `eval`/`Function` 호출부를 `WorkerGlobalScope.trustedTypes`, `TrustedScript`, `TrustedScriptURL` 기준으로 확인한다 [3][14].

## 6. 다른 사람에게 설명하기

Trusted Types API는 2026년 2월 Safari 26.0과 Firefox 148 지원으로 Baseline Newly available에 도달해 모든 주요 최신 브라우저에서 폴리필 없이 사용할 수 있다 [3][4][5][6]. W3C Working Draft(2026-10-07)에서 워커·`eval`·`setHTMLUnsafe()` 규정이 정비됐고, React 19.3(2026-09-09)이 객체의 암묵적 문자열화를 제거하며 프레임워크 제약도 해소됐다 [1][8][13][14]. 실무에서는 `Report-Only`와 Reporting API로 위반을 먼저 수집하고, `safevalues`·`tsec` 빌드타임 검사와 `setHTML()` 피처 디텍션 폴백을 조합해 단계적으로 전환한다 [5][7][15][18].

- `require-trusted-types-for 'script'` 환경에서 `Element.setHTML()`과 `Element.setHTMLUnsafe()`가 요구하는 입력 타입은 어떻게 다른가?
- React 19.3 이전 버전에서 정상적인 `TrustedHTML` 객체가 DOM sink에서 거부된 원인은 무엇인가?
- `defaultPolicy`를 등록했는데도 호출되지 않거나 `TypeError`가 나는 대표 조건 두 가지는 무엇인가?

## 핵심 낱말

- `require-trusted-types-for` — 원시 문자열을 위험한 DOM sink에 넘기지 못하게 막고 Trusted Types 객체만 허용하는 CSP 지시어
- `DOM sink` — `innerHTML`·`eval()`·`script.src`처럼 문자열이 HTML이나 코드로 해석·실행되는 위험한 DOM/JS API 지점
- `defaultPolicy` — 전환 과도기에 미처리 문자열이 싱크로 흘러들 때 자동으로 호출되는 특수 폴백 정책(`trustedTypes.defaultPolicy`)
- `TrustedHTML` — 신뢰된 정책(`createHTML`)을 거쳐 안전성이 검증된 HTML 문자열을 감싸는 불변 래퍼 타입
- `mXSS` — 살균을 통과한 문자열이 브라우저 HTML 파서의 재구성 과정에서 실행 가능한 XSS 페이로드로 변형되는 공격(Mutation XSS)
- `setHTML()` — HTML Sanitizer API의 메서드로, 브라우저가 기본 살균과 삽입을 수행해 `TrustedHTML` 래퍼 없이 호출 가능한 대체 싱크
- `tsec` — TypeScript 컴파일러(`tsc`)를 래핑해 빌드타임에 Trusted Types 위반 패턴을 차단하는 Google의 정적 분석 도구
- `W3C Working Draft` — W3C 워킹그룹이 권고안(Recommendation) 트랙에서 공개 검토·개정 중인 표준 초안 단계

## 참고 자료

1. [W3C Trusted Types Specification (Working Draft, 2026-10-07)](https://www.w3.org/TR/trusted-types/)
2. [W3C Trusted Types Publication History](https://www.w3.org/standards/history/trusted-types/)
3. [MDN Web Docs — Trusted Types API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGuBjSg2sKz5MvZRNsVGG7K51xcTL6msymUnyy2fE3nFnxLp8rvhqNY5PSPkyXw30kE924wPwgn0GGZ1t-O3vOP7uDZ_JO7X6cI9-qoJB4u8FBZKAvhEHFR2o-GGoHNtPytXakIDAFC5KlwiQey3PTTiJFDCOS3g==)
4. [WebKit — Safari 26.0 Release Notes](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGpdSbBMtQHkQ_Jjgv6LUmLVsu_wXWqe_GhmneV53RgMrbAxBOvENvKPVW5uvl3qasg6VgHt1Y6a07mMDapkCw6EWLP0d2Kn35rXvgxcT4PH9CDjnYhdGOcchxpN-J7KpCiKbTv4r1tpvvblgy_HNJ8NUqN)
5. [Mozilla — Firefox 148 Release Notes](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHSm8dfOUiKa3D3ZNT3qWSv0hiMMnaHiS8ntgJmIFGpIQbzaAqjD7NFfEaqbwP-zrIiCc90zusdgQWZo770YzcJtiSyilMR4t5uSWfgu1JpVoI0sS27M0JMIZBWEkdZyFCcSV0uW5uf4nC6Z6uq2_KZNg4y73CUBBLadbQ=)
6. [Web Platform Status (webstatus.dev) — Trusted Types](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH3g8GgKPiHwW4pT-k0w9XSor7OwJHeoDBK1cVq73UevDrfx8gPd7q2sh3fQW6qx1h9fo48tCBEU11n7-5QxNTGfKUmCMgROcy6FMfb_7jvWZXQdZnNLNPiKwaGUA1vs92L)
7. [web.dev — Prevent DOM-based XSS with Trusted Types](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGBnaRUJMsUATd0TPOjew7PdLNolg39xWL2UXmOEPUB8QVTat_K_FcJT1LTh5a6s2gz5omr30bxEfGY38VZrFnjqAlVBhexmk4FKsg5xKwNXmADNjpHEpRoCER)
8. [React Official Blog — React 19.3 (2026-09-09)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHWmhkWK2VfeQKPibWeDbDdYHC_nqSfZDU_OOCnGPfpf5vhDRWwDKhP7jAcfw6ROwB8zJi45MVAe7S3hlUoZoy7k0ZNw5cgiTVhI0kQLSO4SFmYJ2sWm0bY-wyYNEHMtc4q)
9. [OpenReplay — React 19.3 Trusted Types Support Analysis](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFCC21TOfayZkAZIOvjhNwexTidFCtSPadpoylmD76wRrYqCotQNf0t5eX0sfYmNbdeSBvJQn4nK_zs2FygA50Ai6iTlxce_SakYYsBJAllgi0vB-sRk0DvFC1R7m7PQg8VdSIzxj_13J8QX6Ta6J1s2Fml9x0)
10. [Google Online Security Blog — Towards native security defenses for the web ecosystem](https://security.googleblog.com/2020/07/towards-native-security-defenses-for.html)
11. [Google Bug Hunters — A Deep Dive into JS Trusted Types Violations (Gmail & AppSheet)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG5xZXR5atGBUk2Agz4uFLJlRSxS-IHy1tp7W8ABruQalrz7RANKMCHkXoQ7E0bykHzYlA7Jjl4KXfJBo5A2GRdiSbQ6do-auPPwJxac54y795NK38QdR-tTC4sxdfORFAAyiY3Ids_owANqtV0Pmzpy_8U1GG-QJR2CQd0XRCTDF1uTco=)
12. [Google Research / Chrome — Trusted Types Static Analysis & Migration Evaluation](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFdg0ifYcyt0gdbCO76NufNghqaQQ2422YU0E8GtLWu4Fr-H_q52g2nI4d6FSrmf8W2OLirw6Ww2OhsSsEkAQ4EdF8U4DSUt822FnHOhzG_AvwRBOENGG_1-Q_M7KImAdUCPUKfVcXi7BFZ3rtWR7QzDPw_cflvY75ZmtobJnE=)
13. [Web Platform Status (webstatus.dev) — HTML Sanitizer API (setHTML)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHQfs5NEM7y8ooqlsmQ1rVMNnbpfLJGSGGAXZ_uD-JGDs1gsHGg6Mf8-KqlCvkY08PO320Qhat12iIXQV0vJOnPbzjGcImtL3i7uIxGg4yNZHeKqj1WVyc9iwfYrscH)
14. [GitHub — w3c/trusted-types Issues & Proposals](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHZzK2LuIgM8DEWkM4jPy4HjjM7uUiTzalkC9XgJcvRyTg0iQqgEkilVYh3K_F4mHeATwlPro-3fkpk6Z5jCFnpY1MwrYOYCtGNDIRSGf3ieQvST97R7-xiNFe_m2vKSPGsOuzYPxjvJFSGDPyW0g==)
15. [GitHub — google/safevalues](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH192bvf0s4HVCMKvewkIr4OrZrNEuBzjUGD5WrMWz0VqZQsQoH_aczIUUa_Y2OTChIauOlyG2UIIGunazyuchDNAv0v3LSYpt7sMw17Q88mz9LAkNZfGpK6l5dMNl_K0cMeO4CkgB4zGMfkELy)
16. [Can I Use — Trusted Types API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFaLFJKvtRVl1YBTBalbX5tn1KH33tVWrRgjWadOiCLZ6BU1EcntvBAZFYzdVgkCDc5Yrb7a6J8HymChwT43DJbeupXAvdY0Xf8iHKaJJiXdgP12m873oqbzbLRelWrBFQ=)
17. [Google VRP DOM XSS & Payouts Summary (GitHub)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGb0v7Gwo5ZbLWr8l3bUluAxlOwaA9kDmer7ToMhMLM90iyZphi3JGhYmCGOfc40O1nfdUuZL4Nac0Ra-go0Mpin_BMPGgA938Zldc5pJqZQeH1tMVU63pUOIRYxmMtdn1EPX4wzLLQm7AiAMCqHA==)
18. [GitHub — google/tsec](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQE_OZZOAPF00IIsWGcuElehIOsuBvM_BOqJ8fQBhAcOxukCTtOxBbydgcF0FTWTQ8ONMkLghqu13uGSxZociEgqsnvK_iLmNhre5FB3We6azSefPYI=)

조사: 2026-12-30

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
