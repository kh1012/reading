# 261225 Fetch Priority API

> 리소스 다운로드의 상대적 긴급도를 브라우저와 HTTP 전송 계층에 힌트로 전달해 LCP 지연을 줄이는 웹 표준 · 분야: 성능(rAF · 스케줄링 · Core Web Vitals) · Baseline: Newly available(2024년 10월, Widely available 예정 2027년 4월) · 읽는 시간 약 6분

## 1. 왜 쓰는가

Google Flights는 핵심 구조와 LCP 요소에 Fetch Priority를 적용한 테스트에서 LCP를 2.6초에서 1.9초로 줄였다 [4]. WordPress 6.3은 2023년 8월부터 LCP 후보 이미지에 `fetchpriority="high"`를 자동 삽입해 Make WordPress Core 벤치마크 기준 통상 5~10%의 LCP 개선을 보고했고 [15], 그 영향으로 HTTP Archive Web Almanac 기준 모바일 LCP 이미지 채택률은 2022년 0.03%에서 2024년 15%, 2025년 약 17%로 확대됐다 [13][14]. Etsy도 상품 목록 페이지 주요 이미지 Origin Trial 실험에서 LCP를 약 4% 개선했다 [16][17].

Fetch Priority API(초기 명칭 Priority Hints)가 없던 시기에는 브라우저가 리소스 종류, 문서 내 위치, 레이아웃 결과에 의존하는 기본 휴리스틱만으로 다운로드 우선순위를 정했다 [4][16][19]. 브라우저는 초기 HTML을 파싱할 때 어떤 이미지가 뷰포트 안에서 가장 크게 그려질지 아직 계산하지 못한 상태다. 그 결과 LCP 히어로 이미지가 레이아웃 확정 전까지 Low 우선순위로 분류돼 렌더 차단 CSS·JS 뒤에 대기하는 Resource Load Delay가 반복됐다 [4][16][19].

반대로 비핵심 스크립트나 화면 하단 보조 이미지, 숨겨진 캐러셀 슬라이드가 초기 대역폭을 점유하는 상황도 개발자가 마크업 수준에서 제어하기 어려웠다. Fetch Priority API는 HTML 마크업, DOM 프로퍼티, `fetch()`, HTTP `Link` 응답 헤더에서 리소스의 상대적 긴급도(`high`·`low`·`auto`)를 힌트로 명시해 이 문제를 줄이려고 도입됐다 [1][4][7][9]. 2024년 10월 29일 Firefox 132가 합류하면서 Chrome·Edge(102, 세부 기능에 따라 101~103), Safari(17.2), Firefox(132) 전 주요 엔진에서 Baseline Newly available에 도달했다 [2][5][9][10][11].

## 2. 핵심 개념

Fetch Priority는 브라우저 내부 큐잉에서 HTTP 전송 계층까지 이어지는 표준 파이프라인의 입력값이다. 아래 도식은 힌트가 어디에서 시작해 네트워크 스트림 스케줄링으로 변환되는지 보여 준다.

![Fetch Priority 계층 파이프라인](assets/261225-priority-pipeline.svg)

핵심 인터페이스는 세 가지 계층으로 나뉜다.

- WHATWG HTML Living Standard: `fetchpriority` 콘텐츠 속성과 DOM `fetchPriority` 프로퍼티를 `HTMLImageElement`(`<img>`), `HTMLLinkElement`(`<link>`), `HTMLScriptElement`(`<script>`) 세 요소에만 정의한다 [1][7][20]. 허용 값은 `high`, `low`, `auto`다 [1][7]. 초기 초안에 있던 `<iframe>`은 내부 프레임과 하위 리소스로 우선순위가 전파되는 동작이 복잡하고 표준화 이득이 불명확해 최종 표준에서 제외됐다 [20].
- JavaScript와 HTTP 헤더: `fetch()` 및 `Request` 생성자의 `priority` 옵션(`'high'` | `'low'` | `'auto'`)으로 같은 힌트를 전달하며, HTTP `Link` 응답 헤더에서는 `fetchpriority` 매개변수로 preload 힌트에 긴급도를 결합한다 [1][4][9].
- WHATWG Fetch Standard의 `internal priority`: 모든 요청은 초기에 `null`인 `internal priority` 속성을 가진다 [6]. 초기화 단계에서 브라우저는 리소스 목적지(`destination`), 렌더 차단 여부, `fetchpriority` 힌트를 구현 의존 방식으로 조합해 이 객체를 결정한다 [6].

이 값이 네트워크 계층으로 나가면 IETF RFC 9218(Extensible Prioritization Scheme for HTTP)의 `Priority` 헤더와 `PRIORITY_UPDATE` 프레임으로 매핑된다 [3][8][12]. RFC 9218은 구현 편차가 컸던 구형 HTTP/2 트리 기반 의존성·가중치 모델을 대체하고, `0`(최고)부터 `7`(최저, 기본값 `3`)까지의 긴급도 `u`와 병렬 인터리빙 가능 여부를 나타내는 불리언 플래그 `i`를 평탄한 구조로 표현한다 [3][8][12].

아래 도식은 Chromium의 `tight mode` 구간에서 기본 휴리스틱과 `fetchpriority="high"` 적용 시 이미지 다운로드 시작 시점이 어떻게 달라지는지 비교한 것이다.

![Chromium tight mode와 fetchpriority 적용 타임라인 비교](assets/261225-tight-mode-timeline.svg)

Chromium(Blink)은 초기 로딩 구간인 `tight mode` 동안 렌더 차단 CSS, 초기 스크립트, 폰트 같은 High/Medium 리소스를 먼저 처리하고 기본 Low인 이미지 요청을 제한한다 [19]. Chrome 117부터는 면적이 10,000px²를 넘는 초기 대형 이미지 최대 5개를 자동으로 Low에서 Medium으로 승격하는 휴리스틱이 추가됐지만, 단일 최우선 LCP 이미지를 CSS·폰트와 나란히 High로 올리려면 여전히 `fetchpriority="high"` 지정이 필요하다 [4][19].

## 3. 동작 원리

`fetchpriority`는 메인 HTML 파서가 막히더라도 먼저 문서를 탐색하는 `preload scanner`가 파싱 초기에 읽는다. 이후 Fetch 엔진의 `internal priority` 계산, Chromium 기준 `tight mode` 판정, HTTP/2·HTTP/3 계층의 RFC 9218 전송을 거쳐 레이아웃 확정 뒤 동적 갱신까지 이어진다 [6][8][19].

```diagram
종류: 시퀀스
[HTML 파서]
[Fetch 엔진]
[HTTP 연결]
[서버 · CDN]
== 파싱 및 우선순위 초기화 ==
HTML 파서 -> Fetch 엔진 : preload scanner로 fetchpriority 발견
Fetch 엔진 -> Fetch 엔진 : internal priority 계산(목적지 · 차단 · 힌트)
Fetch 엔진 -> HTTP 연결 : tight mode 판정 후 요청 큐잉
== RFC 9218 전송 ==
HTTP 연결 -> 서버 · CDN : Priority 헤더(u, i)로 요청 전송
서버 · CDN --> HTTP 연결 : 긴급도 순 응답 인터리빙
== 레이아웃 확정 이후 동적 갱신 ==
HTML 파서 -> Fetch 엔진 : 이미지 위치 · 면적 확정 후 승격 판단
Fetch 엔진 -> HTTP 연결 : internal priority 갱신
HTTP 연결 -> 서버 · CDN : PRIORITY_UPDATE 프레임 전송
서버 · CDN --> HTTP 연결 : 갱신된 긴급도로 잔여 스트림 전송
```

동작 순서를 스펙 근거와 함께 정리하면 네 단계다.

1. 파싱 단계: `<img>`, `<link>`, `<script>`의 `fetchpriority` 속성은 HTML 파싱과 `preload scanner` 단계에서 즉시 읽힌다 [1][7]. DOM 프로퍼티 `fetchPriority`로 설정하면 요소가 요청을 시작하기 전에 값이 반영돼야 초기 요청에 적용된다 [1][2].
2. 초기화 단계: WHATWG Fetch Standard에 따라 요청의 `internal priority`는 초기에 `null`이며, 패치 초기화 시점에 브라우저가 리소스 `destination`, 렌더 차단 상태, `fetchpriority` 값을 조합해 구현 의존 우선순위를 확정한다 [6].
3. 전송 단계: HTTP 연결 계층은 `internal priority`를 RFC 9218의 `Priority` 헤더(`u=0~7`, `i`)로 직렬화해 HTTP/2·HTTP/3 서버와 CDN에 전달한다 [3][8][12]. Chromium에서는 `tight mode`가 진행 중이면 Low 요청이 대기하고, 진행 중 요청이 줄거나 `tight mode`가 해제될 때 전송된다 [19].
4. 동적 갱신 단계: 요청 전송이 시작된 뒤 스크롤이나 레이아웃 확정으로 우선순위가 승격되면 RFC 9218의 `PRIORITY_UPDATE` 프레임이 연결 제어 스트림을 통해 서버·CDN에 전달돼 잔여 응답 스케줄링을 갱신한다 [8].

## 4. 기본 사용법

아래 코드는 브라우저 환경에서 그대로 실행할 수 있는 예시로, `fetch()`, `<img>`, `<script>`, `<link rel="preload">` 네 가지 진입점에서 우선순위를 지정하고 `PerformanceResourceTiming`을 확인한다.

```js
// 1. 중요 API 데이터를 높은 우선순위로 요청한다.
const heroDataPromise = fetch("/api/hero", {
  priority: "high",
  cache: "no-store",
});

// 2. LCP 후보 <img> 요소를 생성하고 즉시 로드와 high 힌트를 부여한다.
const heroImg = document.createElement("img");
heroImg.src = "/images/hero.webp";
heroImg.alt = "메인 배너 이미지";
heroImg.loading = "eager";
heroImg.fetchPriority = "high";
document.body.prepend(heroImg);

// 3. 비핵심 분석 스크립트는 파싱 비차단과 낮은 우선순위로 추가한다.
const analyticsScript = document.createElement("script");
analyticsScript.src = "/js/analytics.js";
analyticsScript.async = true;
analyticsScript.fetchPriority = "low";
document.head.append(analyticsScript);

// 4. CSS 배경 이미지처럼 HTML 속성이 없는 자산은 preload 링크로 보완한다.
const bgPreload = document.createElement("link");
bgPreload.rel = "preload";
bgPreload.as = "image";
bgPreload.href = "/images/hero-bg.webp";
bgPreload.fetchPriority = "high";
document.head.append(bgPreload);

// 5. 리소스 타이밍에서 renderBlockingStatus를 확인한다.
heroImg.addEventListener("load", () => {
  const [entry] = performance.getEntriesByName(heroImg.currentSrc);
  console.log({
    name: entry?.name,
    renderBlockingStatus: entry?.renderBlockingStatus,
  });
});
```

줄별 동작은 다음과 같다.

- `fetch("/api/hero", { priority: "high", cache: "no-store" })`: `Request` 생성자 옵션을 통해 해당 데이터 요청의 `internal priority` 힌트를 `high`로 전달한다 [1][4][6][9].
- `heroImg.loading = "eager"`: `loading="lazy"`와 `fetchpriority="high"`는 요청 시점 의도가 충돌하므로 즉시 로딩 상태를 명시한다.
- `heroImg.fetchPriority = "high"`: `HTMLImageElement`의 DOM 프로퍼티를 설정한다 [2][7]. 속성 이름(`fetchpriority`)은 모두 소문자이고 DOM 프로퍼티(`fetchPriority`)는 카멜 케이스다 [1][2].
- `analyticsScript.async = true`와 `analyticsScript.fetchPriority = "low"`: HTML 파싱을 막지 않는 비동기 스크립트에 낮은 다운로드 긴급도를 지정해 핵심 자산과의 대역폭 경쟁을 줄인다 [1][4].
- `bgPreload`: `rel="preload"`는 발견 시점을 앞당기고 `fetchPriority = "high"`는 이미지 기본 우선순위를 끌어올린다. `as="image"`를 지정해 리소스 `destination`을 일치시킨다 [6].
- `performance.getEntriesByName(heroImg.currentSrc)`: 현재 표준 `PerformanceResourceTiming`에는 실제 적용된 우선순위를 그대로 반환하는 필드가 없어 `renderBlockingStatus` 같은 일부 상태만 확인할 수 있다.

## 5. 실무 예시

실무에서는 클라이언트 JS로 사후 변경하기보다 서버 렌더링 HTML에 `fetchpriority`를 직접 출력해야 `preload scanner`가 초기 파싱 시점에 읽을 수 있다 [1][4]. 아래 세 사례는 실제 서비스·오픈소스에서 확인된 적용 결과와 재현 코드다.

### Google Flights: LCP 요소 우선순위 상향

- 상황: 홈페이지 초기 로딩에서 핵심 구조와 LCP 요소가 다른 리소스와 대역폭을 경쟁했다 [4].
- 코드: 아래는 핵심 이미지와 숨김 캐러셀 이미지의 우선순위를 분리하는 클라이언트 재현 코드다(Google Flights의 실제 내부 소스가 아니다).

```js
function prioritizeAboveTheFold(heroSelector, secondarySelector) {
  const hero = document.querySelector(heroSelector);
  if (hero) {
    hero.loading = "eager";
    hero.fetchPriority = "high";
  }

  for (const img of document.querySelectorAll(secondarySelector)) {
    img.fetchPriority = "low";
  }
}

prioritizeAboveTheFold(".hero-banner img", ".carousel-hidden img");
```

- 결과: web.dev 사례 기준 핵심 구조와 LCP 요소에 Fetch Priority를 적용한 테스트에서 LCP가 2.6초에서 1.9초로 단축됐다 [4].
- 주의점: DOM 조회 이후에 `fetchPriority`를 바꾸면 초기 파싱 단계의 `preload scanner` 이득을 놓친다. 실서비스에서는 초기 HTML 마크업 자체에 `fetchpriority="high"`를 포함해야 한다.

### WordPress 6.3 코어: LCP 후보 자동 삽입

- 상황: 수동 최적화 없이도 대다수 페이지의 LCP 이미지가 `tight mode`에서 밀리지 않게 코어 레벨 기본값이 필요했다 [15][19].
- 코드: WordPress 6.3 코어는 서버에서 HTML에 속성을 삽입한다 [15]. 아래는 즉시 로딩 이미지 중 면적이 가장 큰 후보에 `high`, 나머지 즉시 로딩 이미지에 `low`를 부여하는 클라이언트 재현 코드다.

```js
function applyHeroPriority(images) {
  const visible = images.filter((img) => img.loading !== "lazy");
  const candidate = visible.reduce((best, img) => {
    const area = img.width * img.height;
    const bestArea = best ? best.width * best.height : 0;
    return area > bestArea ? img : best;
  }, null);

  if (candidate) {
    candidate.fetchPriority = "high";
  }
  for (const img of images) {
    if (img !== candidate && img.loading !== "lazy") {
      img.fetchPriority = "low";
    }
  }
}

applyHeroPriority([...document.querySelectorAll("img")]);
```

- 결과: Make WordPress Core 벤치마크 기준 통상 LCP가 5~10% 개선됐다 [15]. HTTP Archive Web Almanac 집계에서도 모바일 LCP 이미지의 `fetchpriority="high"` 채택률이 2022년 0.03%에서 2024년 15%, 2025년 약 17%로 증가했다 [13][14]. 비슷한 이미지 우선순위 실험을 진행한 Etsy 상품 목록 페이지에서도 LCP가 약 4% 개선됐다 [16][17].
- 주의점: 후보 판정이 어긋나 LCP가 아닌 장식 이미지에 `high`가 붙으면 오히려 핵심 이미지와 대역폭을 다툰다. 자동 삽입을 쓸 때는 실제 LCP 요소와 일치하는지 확인해야 한다.

### Next.js 16 `<Image>`: `preload`와 `fetchPriority` 분리

- 상황: 기존 `priority` prop 하나에 리소스 조기 발견(preload)과 네트워크 긴급도(fetchPriority)가 묶여 있어 세밀한 조합이 어려웠다 [18].
- 코드: Next.js 16의 공식 API 개편 방향을 반영한 컴포넌트 코드다 [18].

```js
import Image from "next/image";

export function ProductHero() {
  return (
    <Image
      src="/images/product-hero.webp"
      alt="대표 상품 이미지"
      width={1200}
      height={800}
      preload
      fetchPriority="high"
    />
  );
}
```

- 결과: Next.js 16은 `priority` prop을 deprecated 처리하고, `preload`와 `fetchPriority="high"`를 분리해 명시적으로 조합하도록 바꿨다 [18]. 지정한 `fetchPriority` 값은 생성된 `<img>`와 `<link rel="preload">` 양쪽에 자동 전달된다 [18].
- 주의점: 모든 상단 이미지에 두 prop을 동시에 붙이면 우선순위 경쟁이 발생한다. 뷰포트 LCP 후보에만 `preload`와 `fetchPriority="high"`를 조합하고 보조 이미지는 기본값이나 `low`로 둔다.

## 6. 장점 · 단점

| 장점 | 단점 |
| :--- | :--- |
| HTML 속성 한 줄(`fetchpriority="high"` / `"low"`)이나 `fetch()` 옵션만으로 별도 JS 런타임 비용 없이 LCP Resource Load Delay를 줄인다 [1][4]. | 강제 명령이 아니라 힌트여서 브라우저 내부 휴리스틱과 네트워크 혼잡 상황에 따라 무시되거나 재조정될 수 있다 [4][6]. |
| `preload scanner`가 파싱 초기에 속성을 바로 읽어 레이아웃 계산이나 CSS 파싱 완료를 기다리지 않고 긴급한 이미지를 요청한다 [4][19]. | 우선순위는 제로섬 구조이므로 여러 리소스에 `fetchpriority="high"`를 남발하면 서로 대역폭을 다투어 성능이 나빠진다 [4]. |
| 비핵심 스크립트·하단 이미지·숨김 캐러셀 슬라이드를 `fetchpriority="low"`로 낮추면 대역폭 경쟁을 완화해 핵심 자산 전송이 빨라진다 [4]. | 중간 CDN·리버스 프록시·오리진 서버가 RFC 9218 `Priority` 헤더나 `PRIORITY_UPDATE`를 지원하지 않거나 정규화·제거하면 서버 측 전송 순서 제어 효과가 사라진다 [3][8][12]. |
| WHATWG HTML·Fetch에서 IETF RFC 9218(HTTP/2·HTTP/3 `Priority` 헤더·`PRIORITY_UPDATE`)까지 계층 간 표준 파이프라인이 연결돼 있다 [6][7][8]. | 초기 로딩 경쟁이 심한 페이지에서는 효과가 크지만, DOM이 단순하고 이미 빠르게 발견·다운로드되는 페이지에서는 개선 폭이 미미하다. |
| 미지원 구형 브라우저에서도 알 수 없는 HTML 속성을 안전하게 무시하므로 점진적 향상 방식으로 위험 없이 도입할 수 있다 [1][5]. | 표준 `PerformanceResourceTiming`에 실제 요청 우선순위를 그대로 반환하는 필드가 없어(`renderBlockingStatus` 등 일부만 제공) 필드 RUM에서 직접 검증하기 까다롭다. |

## 7. 한계와 함정

- 경계 사례(CSS 배경 이미지): CSS `background-image`에는 HTML 속성을 직접 붙일 수 없다. HTML `<head>`에 `<link rel="preload" as="image" href="..." fetchpriority="high">`를 따로 선언하는 우회 패턴이 필요하다.
- 경계 사례(`loading="lazy"` 충돌): `loading="lazy"`와 `fetchpriority="high"`를 같은 `<img>`에 함께 쓰면 나중에 요청한다는 지시와 최우선 요청이라는 지시가 충돌한다. LCP 이미지에는 반드시 기본값인 `eager` 로딩과 함께 써야 한다.
- 경계 사례(`<iframe>` 미지원): `<iframe>`은 최종 WHATWG HTML 표준에서 `fetchpriority` 지원이 제외됐다 [20]. 지원하더라도 문서 자체 요청에만 영향을 줄 뿐 프레임 내부 하위 리소스로 자동 전파되지 않는 구조적 한계가 있다 [20].
- 성능 및 관측: `fetchpriority="high"`를 여러 이미지와 스크립트에 중복 지정하면 상대적 우선순위가 상쇄된다. 또한 브라우저의 `PerformanceResourceTiming`에 실행 시점의 실제 우선순위 필드가 없으므로 배포 전후에는 LCP 같은 결과 지표와 개발자 도구 네트워크 기록을 함께 봐야 한다.
- 접근성: `fetchpriority`는 네트워크 전송 순서 힌트이며 DOM 트리나 시맨틱 의미, 포커스 순서를 바꾸지 않는다. 다만 이미지 자체의 `alt` 속성 같은 기본 접근성 요구사항은 별도로 유지해야 한다.
- 보안 및 가용성: 악성 클라이언트나 스크립트가 대량의 요청에 최고 긴급도(`fetchpriority="high"` 또는 `u=0`)를 지정하면 동일 연결 멀티플렉싱 풀이나 CDN 캐시-필 대역폭에서 저우선순위 핵심 자산이 지연되는 자원 고갈(DoS) 벡터가 될 수 있다.
- 개인정보: 브라우저와 버전마다 `fetchpriority`를 HTTP/2·HTTP/3 프레임(`SETTINGS`, `PRIORITY_UPDATE`, 스트림 생성 순서)으로 변환하는 타이밍과 패턴이 다르다 [21]. 이로 인해 수동적 프로토콜 핑거프린팅(봇 탐지 및 트래픽 형태 분류) 표면이 넓어진다 [21].

## 8. 다른 방법과 비교

| 방법 | 언제 | 비용 | 한계 |
| :--- | :--- | :--- | :--- |
| `<link rel="preload">` | CSS 배경 이미지나 JS 내부 참조처럼 파서가 늦게 발견하는 자산의 발견 시점을 앞당길 때 | `<head>` 선언 추가, 오남용 시 초기 대역폭 경쟁 | 기본 타입 규칙을 따르므로 이미지 preload는 `fetchpriority="high"`를 병행해야 긴급도가 올라간다. |
| `loading="lazy"` | 초기 뷰포트 밖 리소스를 뷰포트 근접 시점까지 지연 요청할 때 | 속성 추가 비용 낮음 | 얼마나 급한가가 아니라 언제 요청할지를 결정한다. 화면 진입 직전 빠르게 준비할 보조 이미지는 `fetchpriority="low"`가 더 유리할 수 있다. |
| HTTP `103 Early Hints` | 서버가 완전한 HTML 응답을 만들기 전에 `Link` 헤더로 중요 리소스 preload를 먼저 보낼 때 | 서버·CDN 지원 설정 필요 | `fetchpriority` 매개변수를 결합해야 HTML 도착 전부터 우선순위가 지정된 병렬 다운로드가 가능하다. |
| `<script async>` / `defer` | 스크립트 실행과 HTML 파싱 차단 시점을 제어할 때 | 실행 순서 의존성 검증 필요 | 다운로드 순서 자체는 제어하지 못하므로 `fetchpriority`를 조합해야 핵심 `async` 스크립트(`high`)와 분석 스크립트(`low`)를 분리할 수 있다. |
| CDN 엣지 우선순위 제어(Cloudflare Workers 등) | HTML 마크업을 수정하기 어렵거나 레거시 클라이언트를 대상으로 LCP 리소스를 조정할 때 | 엣지 워커 구성 및 운영 비용 | 클라이언트 힌트가 아니라 엣지 서버에서 RFC 9218 기반 우선순위를 덮어쓰는 보완책이다 [12]. |

아래 흐름도는 리소스 특성에 따라 지연 로딩, preload 조합, 직접 힌트 중 어느 쪽을 먼저 고를지 구분하는 기준이다.

```diagram
@align center
[리소스 요청]
[뷰포트 밖 지연 대상] 조건
  초기 화면에 없어도 되는가
[발견 시점이 늦음] 조건
  CSS 배경이나 동적 JS 참조인가
[즉시 발견됨] 조건
  이미 마크업에 존재하는가
[지연 로딩]
  loading=lazy 적용
[preload 조합]
  link preload + fetchpriority
[직접 힌트]
  img · link · script fetchpriority
리소스 요청 -> 뷰포트 밖 지연 대상 : 분류
뷰포트 밖 지연 대상 -> 지연 로딩 : 예
뷰포트 밖 지연 대상 -> 발견 시점이 늦음 : 아니오
발견 시점이 늦음 -> preload 조합 : 예
발견 시점이 늦음 -> 즉시 발견됨 : 아니오
즉시 발견됨 -> 직접 힌트 : 예
```

`fetchpriority`를 고르지 않는 경우는 두 가지다. 첫째, 뷰포트 밖의 대용량 이미지처럼 네트워크 요청 자체를 아예 뒤로 미뤄야 할 때는 `fetchpriority="low"` 대신 `loading="lazy"`를 쓴다. 둘째, 초기 로딩 리소스 수가 적고 대역폭 경쟁이 없는 단순한 페이지에서는 `high`·`low` 지정의 실측 이득이 미미하므로 브라우저 기본 휴리스틱(`auto`)을 그대로 둔다.

## 9. 대비와 새로운 시도

HTTP/2 환경에서 구형 의존성 트리를 대체해 RFC 9218 `Priority` 헤더와 `PRIORITY_UPDATE` 프레임을 브라우저와 CDN 전반으로 확산 적용하는 작업이 이어지고 있다 [3][8][12]. Cloudflare 등 주요 CDN은 HTTP/3 확장 우선순위 지원에 더해 엣지 커스터마이징 경로를 제공한다 [12].

프레임워크 계층에서는 React 19의 선언적 리소스 프리로딩 API와 Next.js 16의 `preload`·`fetchPriority` 분리처럼, SSR과 스트리밍 환경에서 HTML `<head>` preload와 `fetchpriority`를 자동으로 연동하는 방향이 자리 잡고 있다 [18].

반면 HTML의 `<img>`·`<link>`·`<script>` 바깥 영역, 특히 CSS `background-image`에서의 우선순위 표현은 아직 표준 문법으로 합의되지 않았다. WICG와 WHATWG 논의에서 아키텍처 복잡성 이슈가 이어지고 있으며 현재는 `Link` 헤더나 `preload` 조합이 사실상 표준 우회책으로 쓰인다. 2024년 10월 Firefox 132 합류로 Baseline Newly available에 진입한 이후에는 브라우저 간 기본 휴리스틱 차이(예: Chrome 117의 초기 대형 이미지 5개 Medium 승격)를 줄이면서 HTTP/3·CDN까지 힌트 정합성을 높이는 단계가 진행 중이다 [2][5][9][19]. 2026년 12월 기준 Widely available 전환은 30개월 경과 시점인 2027년 4월로 예정돼 있다.

## 10. 다른 사람에게 설명하기

Fetch Priority API(`fetchpriority`)는 `<img>`·`<link>`·`<script>`와 `fetch()`, HTTP `Link` 헤더에서 리소스 다운로드의 상대적 긴급도를 `high`·`low`·`auto` 힌트로 전달해 브라우저의 초기 휴리스틱과 `tight mode` 지연을 보완하는 웹 표준이다 [1][4][6][19]. 브라우저는 이 힌트를 Fetch 명세의 `internal priority`로 계산한 뒤 RFC 9218의 `Priority` 헤더와 `PRIORITY_UPDATE` 프레임으로 HTTP/2·HTTP/3 서버와 CDN에 전달한다 [3][6][8][12]. 다만 강제 명령이 아니라 제로섬 힌트이고 `loading="lazy"`와 충돌하므로, LCP 후보에만 제한적으로 적용하고 실제 로딩 지표로 효과를 확인해야 한다.

스스로 확인할 질문:

1. `loading="lazy"`와 `fetchpriority="high"`를 같은 `<img>`에 동시에 붙이면 어떤 의도 충돌이 생기는가?
2. Chrome 117이 초기 대형 이미지 최대 5개를 자동으로 Medium으로 승격하는데도 단일 최우선 LCP 이미지에 `fetchpriority="high"`를 써야 하는 이유는 무엇인가?
3. 마크업에 `fetchpriority="high"`를 정확히 넣었는데도 서버 측 전송 순서 제어 효과가 사라질 수 있는 네트워크 계층 원인은 무엇인가?

## 핵심 낱말

- `fetchpriority` — 리소스 요청의 상대적 긴급도를 high·low·auto로 브라우저에 알리는 HTML 속성(DOM은 fetchPriority)
- `preload scanner` — 메인 HTML 파서가 블로킹되더라도 문서 앞뒤를 미리 훑어 CSS·JS·이미지를 선제 발견하는 브라우저 스캐너
- `tight mode` — 초기 로딩 때 Chromium이 Low 우선순위 리소스 요청을 억제하고 High·Medium 핵심 자산에 대역폭을 집중하는 구간
- `internal priority` — WHATWG Fetch 명세가 각 요청에 부여해 큐잉·소켓 스케줄링에 쓰는 구현 의존 우선순위 상태
- `RFC 9218` — HTTP/2의 복잡한 의존성 트리를 대체해 긴급도(u=0~7)와 점진 전송(i)으로 우선순위를 표현하는 IETF 표준
- `PRIORITY_UPDATE` — 요청 전송 이후에도 제어 스트림으로 HTTP/2·HTTP/3 스트림의 우선순위를 동적으로 바꿀 수 있는 프레임
- `LCP` — 뷰포트에서 가장 큰 콘텐츠 요소가 렌더링되는 시점을 재는 Core Web Vitals 핵심 로딩 지표
- `renderBlockingStatus` — PerformanceResourceTiming에서 리소스가 렌더링을 차단했는지 알려주는 속성(우선순위 자체 필드는 부재)

## 참고 자료

1. [MDN — HTML attribute: fetchpriority / Fetch Priority API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGbrZ3hWCkxhUBwb1CB0A0rkZwMyYmbSucvaOdq2uMpC5hjGy8sCVnIX2UN2b4bUwqJyw0nawk4P36o2imwpxxiQ2p5gW8vJBOVXlkYNJBFRHFkiwGHc0J65bHZ0kBJCF11MwsZkylEp-eLTjxvdrxZlRD3AWJqO0UxxGHI_07xIJf4SB6i01-q)
2. [MDN — HTMLImageElement: fetchPriority property (Baseline Oct 2024)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFrr5MwKeYcPnQxA7SGpFW89XX-GuO0jBXmWKj8cHcpwq-Bz8rbLlFfOL0lYvX2m3-_v2zxL7C-NdClsgIOYOvaniaF4lPY0GJZYTfv1b1S5J5dMXRpO0xt-F_1jTTDn4t8T_UU9ZUTZnM7hGdeVSjea1Z-XYZ2IAymvM0MkeduNT1wifaf)
3. [MDN — HTTP Priority header (RFC 9218)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHynQQuB8r2F_Uq_KURKSs5se4alGFoNw8XHnu9qsu3aFfNuBBuBURvRGVdpn7IyGjSv2H5YN5EqPCBBuTV5TEIUQfc73eAojaxPSOjjX8_ECszLrllb8yN1FCT_s8tm1ZvXWcAe-rlUHkqgjeFShEJiP13Y9-7mxBt0Rw87SieklKc)
4. [web.dev — Optimize resource loading with the Fetch Priority API](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGxmAgIfU6fu-gY71dmwYtpl3s_oK1hFgGuQ0N5R5ZxLq-4rtU1H0WsEyzHLDJfo4PpaKEzY7XRQiNzRWj6qYBl8sNJ0vot3NDgzBXwys2bczk8LcGcYlA335RVaBc=)
5. [web.dev — New to the web platform in October 2024](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG0BpKrP3shdGGudq42ej-hf6avMvzjL9qHIuG9lFSM96O4FYxgHp_yoyYg7DauBci3BctNbfnXkchXQE8E4TtUkzKjLGTGoeBJUY3B0tm4uvEUDm2uK_vdEZ2saihyxA==)
6. [WHATWG — Fetch Standard (internal priority)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH7a9LxFN5FYSU0SjCCTziIblZ_uc3f9bshFUewUgt1UhPVj80JwZ0UPlxxgOGHdYAZR4GoL7rzkpu3VFu-_-pLY1jKEEPspmHrL9_EcNUcAsI9ww==)
7. [WHATWG — HTML Living Standard (HTMLImageElement fetchpriority)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFd551CdDPPys5-3WfIPu4HlkepA32V4VcpIu7NN1qomHXsQ6g4NH7Z4oSKuJI-xt8R2aw5xSvQUxCinfjvsbEbPR7obo-t35pd0MCDkfxK5uzOta9EJlOzKhZYXvXL0FBvX03nK1yc5SDwWr8ZzDT5fHk=)
8. [IETF — RFC 9218: Extensible Prioritization Scheme for HTTP](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFBIUFc3MmV51KEvwvlU-j6YWFP91S5W83uJpu4gAElXnv_KzfXXX5vw3YPLJP2aXiyD0myl_7a_JYDRlhOEHRGtKxQJIcfQVN6BPr46Me--ps4YEMBRqXhQTNMb2g=)
9. [Mozilla — Firefox 132 Release Notes (fetchpriority)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHGAOOrXHxYFp6x3fZx19Ll4RGu_5YtNiDLfH_sqRP_IVvfBXek45dCvEbwngZ4_WLk6XOa6-2y1Bxo7aph2cgfv3tYEeLXEvgrdYjQkmPHhmLqzOw3L-LybjMMug=)
10. [WebKit — WebKit Features in Safari 17.2](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEtSy6NZvLIUYcloNmNchTi7kaPq4GDBlxeD22r4DJqK0l51zHH01MSTdAHtefe3cxVw6EaV3xHEIP91dw2VhLGql6NERCKpHVEJEavOYGP92X0BfLHf1lWvL9CcLmy_3gC_gGqwGTEBtP80Tz5wutGnN-s)
11. [Can I use — fetchpriority](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEtWlsoOKN-9XtdZBATUBBjVVQL2iXQJCMoaLabdaKBy2YXDq5WJf36rhrKb8X6Ve9EmP6FzXe_ogaegHJvwcW5x8q1A1QyusH92m2EezzIl4UE5t52BFk0xelrDrDRaa2y0g==)
12. [Cloudflare — HTTP/3 Extensible Priorities (RFC 9218)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHh6wUi1QM4F9MPIxlYcVRqXy4-n5FRFFre2PR50qdaBTFGsI7lDKZ_tvJDfuL48qj8ln1bgE72Rtvxrvjhd6yvH5K1RbVyVcTRsu4_Wf4CkV6KLNNe8Unj0UEvxg6HY7ffhIT9wJNBDrU83cbjL1XrfctrEz39ZsttFJESzgHt)
13. [HTTP Archive — Web Almanac 2024 (fetchpriority adoption)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGDvb8urp7ejqzUjVM3AeCl_15GBB44uaR7-y9B56F1FDUfoX9nOftB6V-EUUQ58gOSQnhKUKIk6jNMT7ZgOH0LDCaTm4V9qhV6kw6zTL4dK_M2XuNagnOspady9FqwfzHGvXyT-pVfRPo=)
14. [Bright Harbour Media — Web Almanac 2025 fetchpriority 요약](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFBu5Zm9kwBLMvJfwdJmoprKBtWnpaygLk2_rrfgH6lb91YQaQ1Fpe6caQkHibBbRn80Xca-Qyew4923qsHov9QxLSHPqME5nbf5rb2danOSN8dDCWjoidQkH4AXi7c_8dO1U8ZHqo=)
15. [Make WordPress Core — WordPress 6.3 Image Performance Enhancements](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFCTkIIrZy1yEVmTpWpbpPhr02i6Mrvym4WsiHflBaWz-m7hKusSZh-Q8YjUj1H_fGAsG7SIQDplxs7q_BiWtsmdFu7YnVVQo97QtnItd8Dv-xvOonKSlKt-fgqfigOXhSRSLE79BX_9n9buXJi21K9Vwr9HiYuf9gr-NS5yfInRx3hPCahE-y5NQBqeDzFLTRa)
16. [Etsy Engineering — Priority Hints 실험](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEtL6oUs6HuK7BTLNQUdYXXTOniz-sU-HES7kQS_Y0HBaaqgKrhmVksW6R-QKvA3N8xV1A0IInuc6Uh0lMdfaSArENJMaBKqfZ1ySC33vg6HzQDM6ZNMJ0lVtt6huPjf9brFhQggE8LnX3hOCbNELq9crEYfrlXHNbHMd3ieU6ZURn0OGWBP8U=)
17. [The New Stack — Etsy Priority Hints 4% LCP 개선 보도](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFO9f8XSaR9cLqVSj6jyhLhF4wIgxWwjvFGH5xc2I_9ha6rCyjKYF2ViAnBHzoIboONGcvdKl-gKOIH8E_Q5MStv7UR-1cNHG4C1upnQLRTRn5lQ0WHLzGbDWbfBelJhq9JUERsR1Ap6BVy1eC8AGyGpua7Wm_W6R-Y9sjUIRdQnPJih-QrkOQnaPrg)
18. [Next.js Docs — next/image (priority deprecated, preload & fetchPriority)](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGKSzzj3OAmhRZtQwFjUJBDSvzS6K64BbRKNm6Ctc-OBZqe-bgr5tbkk2nzvzdowzD1SWkCIoZjsAJbNzFYrTvPXothSYSM3QdOhLroqLkwapCajAekIwRcHzvu84t8OOvcnnJ3Q0fKzgawX_C1lTuU)
19. [DebugBear — Chrome Tight Mode와 이미지 우선순위 휴리스틱](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEBsquCjT81fKImjC6IypRQU70ciDBAqO0575ZuPtMls0vvgZRQO6lz4U2-th9yJy4hI8c2AmZ0CsgOj8ha_kYSD5kDpUhABMlmMZgjc50aOhI1ZnNn6Zz6jF7fr0TmZxEhMwISd-KrBPbyfL0M6GUlPJPYG3_tgU=)
20. [MDN — fetchpriority와 HTMLIFrameElement 스펙 제외 참고](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEBXJCVTocbieXYoGUlfz5cZiDSqPTdwdjvsBgLvvF0NcHp7mXLLKU1R80vEGGQzPFJXOweIjyk9nNWIDfWlJx5zC2ZkP_dmBJSrPKvHDxoowjtomtC07NLI4M6RfBS-KZNxsRFcxCrIzlQ)
21. [Scrapfly — HTTP/2·HTTP/3 우선순위 프레임과 프로토콜 핑거프린팅](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFu3Q-__fRbnqU7PqWQuUQ09sy_rjaOe0PrKj1L2ze9PPEttaNDWkS8wl0wMNJQsDOuermzObUvRwMMNETMchVXDmnQRQYFkEkaTbyu7qBd615dQaI2OpJmK9gy90KwH8dU-ivomfp9-3UNWCNpYc6z6liLgco=)

조사: 2026-12-25

## 내 리뷰
(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
