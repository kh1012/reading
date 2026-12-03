# 261203 Origin Private File System (OPFS) - 실제 서비스 사례

> 다시 보기 · 관점: 실제 서비스 사례 · 처음 글: 261028 Origin Private File System (OPFS) · 분야: 네트워크 · 저장 · 읽는 시간 약 6분

## 1. 지난번 핵심

`Origin Private File System (OPFS)`은 WHATWG File System Standard의 출처별 비공개 가상 파일 시스템으로, 권한 프롬프트 없이 `navigator.storage.getDirectory()`로 루트 핸들을 얻는다 [2][3][4]. IndexedDB의 `structuredClone` 직렬화 병목과 파일 내 바이트 단위 인플레이스(in-place) 수정 불가 문제를 해결하기 위해 도입되었다 [1][11]. Dedicated Web Worker 안에서 `FileSystemSyncAccessHandle`을 열면 동기식 저수준 I/O(`read`, `write`, `truncate`, `flush`, `close`)를 이벤트 루프 블로킹 없이 처리할 수 있으며, 핵심 기능은 2023년 3월부터 Chrome 86+, Firefox 111+, Safari 15.2+에서 모두 지원된다 [2][3][5].

## 2. 이번 관점: 실제 서비스 사례

프로덕션 서비스와 오픈소스 DB 엔진의 적용 사례를 보면 API 구현보다 세 가지 운영 조건이 아키텍처를 결정한다. 첫째, `FileSystemSyncAccessHandle`은 파일당 배타적 잠금만 허용하므로 다중 탭 동시 접근 시 `NoModificationAllowedError`나 DB 손상이 발생해 `SharedWorker` 또는 핸들 풀링 VFS가 필수다 [1][5]. 둘째, 서드파티 iframe 때문에 `Cross-Origin Isolation (COOP/COEP)` 헤더를 강제하기 어려운 환경에서는 `SharedArrayBuffer` 없이 동작하는 `opfs-sahpool`·`opfs-ahp`가 주류로 자리 잡았다 [1][5][6]. 셋째, AI 모델 가중치와 OLAP 분석 DB까지 OPFS를 채택하고 있으며 [7][8][10], Chrome 133의 `FileSystemObserver`와 Safari 26의 `createWritable()` 지원으로 활용 범위가 넓어졌다 [9][12]. 반면 저사양 안드로이드 기기에서는 디스크 읽기가 네트워크보다 느린 역전 현상도 확인되었다 [1].

![OPFS 다중 탭 조율과 네트워크 경주 구조](assets/261203-opfs-service-arch.svg)

## 3. 실증 사례

- **Notion 웹 클라이언트 (WASM SQLite + OPFS)**: 서버와 거리가 먼 지역의 페이지 전환 지연을 줄여야 했으나 서드파티 스크립트와 iframe 때문에 전역 COOP/COEP 헤더 적용이 어려웠고, 다중 탭 DB 손상과 저사양 기기 디스크 지연이 과제로 남았다 [1]. 이에 WASM SQLite와 OPFS 로컬 캐시에 `SharedWorker` 단일 접근 조율, `SharedArrayBuffer` Origin Trial, WASM 비동기 로딩을 적용하고, 저사양 기기에서는 로컬 캐시 조회와 원격 네트워크 요청을 동시에 실행해 먼저 도착한 결과를 채택하는 경주(racing) 전략을 구현했다 [1]. 그 결과 2024년 7월 10일 공개 기준 전 세계 페이지 탐색 시간을 20%, 호주 28%, 중국 31%, 인도 33% 단축했다 [1].
- **SQLite Wasm · PGlite · DuckDB-Wasm (브라우저 내 DB 엔진)**: IndexedDB의 직렬화 병목과 표준 `opfs` VFS의 COOP/COEP 제약을 넘기 위해 SQLite 3.43.0은 SyncAccessHandle 풀링 기반 `opfs-sahpool`을 [5], PGlite는 `opfs-ahp`를 도입했고 [6], DuckDB-Wasm은 PR #1856으로 `opfs://` 영구 `READ_WRITE` 지원을 통합했다 [10]. RxDB 벤치마크에서 OPFS 저장소는 일반 IndexedDB 래퍼 대비 전반 3~4배, 대량 삽입·복잡한 쿼리·일괄 삭제에서 최대 15~29배 빨랐으며 [11], PGlite 16-case SQL 벤치마크(Chrome)에서 OPFS AHP는 2,101ms(M5 Pro)·3,744ms(M1 Max)를 기록해 IndexedDB(2,315ms·3,780ms)를 앞섰다 [6].
- **WebLLM · Transformers.js (브라우저 내 AI 가중치 캐싱)**: 수 GB 규모의 모델 가중치 저장에는 임의 바이트 오프셋 수정이나 잠금 제어가 불가한 Cache API 대신 OPFS가 사용된다 [7][8]. WebLLM(`@mlc-ai/web-llm`)은 `cacheBackend: "opfs"`와 `opfsAccessMode("auto" | "sync" | "async")` 옵션을 제공하며 [7], Transformers.js는 `env.customCache`와 `createWritable()` 스트림 파이핑으로 커스텀 캐시를 구성한다 [8]. 권한 프롬프트 없이 가중치를 영속화하며 Safari 26의 `createWritable()` 합류로 전 주요 브라우저 호환성이 넓어졌다 [2][7][8][12].

## 4. 코드로 확인하기

다음 코드는 Dedicated Web Worker에서 Web Locks로 다중 탭 경합을 직렬화하고, `FileSystemSyncAccessHandle`로 기존 바이트를 읽은 뒤 새 데이터를 동기 기록하는 완전한 예시다 [2][5].

```js
self.onmessage = async ({ data: { fileName, payload } }) => {
  await navigator.locks.request(`opfs-${fileName}`, async () => {
    const root = await navigator.storage.getDirectory();
    const file = await root.getFileHandle(fileName, { create: true });
    let access;
    try {
      access = await file.createSyncAccessHandle();
      const prev = new Uint8Array(access.getSize());
      access.read(prev, { at: 0 });
      const next = new TextEncoder().encode(payload);
      access.truncate(0);
      access.write(next, { at: 0 });
      access.flush();
      self.postMessage({ prevBytes: prev.byteLength, written: next.byteLength });
    } catch (err) {
      self.postMessage({ errorName: err.name });
    } finally {
      if (access) access.close();
    }
  });
};
```

- 1줄: Dedicated Web Worker가 메인 스레드로부터 `fileName`과 `payload` 메시지를 비동기로 수신한다.
- 2줄: `navigator.locks.request`로 파일별 배타적 잠금을 얻어 다중 워커·탭의 동시 열기 충돌을 막는다 [1][5].
- 3줄: `navigator.storage.getDirectory()`로 현재 출처의 OPFS 비공개 루트 핸들을 획득한다 [2].
- 4줄: 대상 파일 핸들을 열며 파일이 없으면 `{ create: true }`로 생성한다 [2].
- 5줄: `finally`에서 핸들 해제 여부를 확인하기 위해 `access` 변수를 선언한다.
- 6줄: 잠금 충돌이나 용량 초과 예외를 잡기 위해 `try` 블록을 시작한다.
- 7줄: `createSyncAccessHandle()`로 Dedicated Web Worker 전용 배타적 동기 핸들을 연다 [2][5].
- 8줄: `access.getSize()`로 현재 파일 크기를 동기 조회해 버퍼를 할당한다 [2].
- 9줄: `access.read(prev, { at: 0 })`로 오프셋 0부터 기존 바이트를 동기식으로 읽는다 [2].
- 10줄: `TextEncoder`로 기록할 문자열 `payload`를 UTF-8 바이트 배열로 변환한다.
- 11줄: `access.truncate(0)`으로 기존 길이를 0바이트로 잘라 이전 잔여 데이터를 제거한다 [2].
- 12줄: `access.write(next, { at: 0 })`로 오프셋 0부터 직렬화 없이 바이트를 동기 기록한다 [2][11].
- 13줄: `access.flush()`로 버퍼 내용을 디스크에 즉시 반영한다 [2].
- 14줄: 읽은 기존 바이트 수와 새로 기록한 바이트 수를 메인 스레드에 반환한다.
- 15줄: `NoModificationAllowedError` 또는 `QuotaExceededError`를 `catch`로 받는다 [5][13].
- 16줄: 예외 이름을 메인 스레드로 전달해 폴백 경로를 실행할 수 있게 한다.
- 17~18줄: `finally` 블록에서 `access`가 열려 있으면 반드시 `access.close()`를 호출해 잠금을 해제한다 [2].
- 19~20줄: Web Locks 콜백과 `onmessage` 핸들러 블록을 닫는다.

## 5. 실무에서 걸리는 곳

- **경계 사례**: `createSyncAccessHandle()`은 Dedicated Web Worker 전용이며 `close()` 누락이나 Safari 탭 강제 종료 시 워커 정리 지연으로 `NoModificationAllowedError`가 남을 수 있다 [2][5]. OPFS는 IndexedDB·Cache API와 Storage Standard 풀을 공유해 Chrome은 디스크의 약 60%, Firefox는 기본 약 10%(persistent 시 최대 50%), Safari는 일반 출처 약 20%를 허용하며 초과 시 `QuotaExceededError`가 발생한다 [13]. `navigator.storage.persist()`가 없으면 디스크 부족 시 임의 삭제될 수 있고, Safari는 PWA가 아닌 일반 출처에서 7일간 상호작용이 없으면 ITP 정책으로 데이터를 비운다 [13]. 또한 저사양 안드로이드 기기에서는 디스크 읽기가 네트워크보다 느려질 수 있으며 [1], `FileSystemObserver`는 Chrome 133+만 지원한다 [9].
- **측정 방법**: PGlite·RxDB 벤치마크처럼 동일 워크로드 소요 시간을 메모리·IndexedDB·OPFS별로 비교 측정하고 [6][11], 로컬 OPFS 조회 시간과 원격 API 응답 시간을 함께 기록해 지연 역전 여부를 판별한다 [1].
- **디버깅 순서**: ① Dedicated Web Worker 내부 호출인지 확인 [2] → ② `NoModificationAllowedError` 시 `close()` 누락과 `SharedWorker`·`navigator.locks` 조율 점검 [1][5] → ③ COOP/COEP 실패 시 `opfs-sahpool`·`opfs-ahp`로 전환 [5][6] → ④ `QuotaExceededError`·유실 시 `navigator.storage.persist()`와 Safari 7일 ITP 조건 확인 [13] → ⑤ 저사양 기기 경주 폴백 및 미지원 브라우저 알림 폴백 적용 [1][9].

## 6. 다른 사람에게 설명하기

OPFS는 출처별 비공개 샌드박스 파일 시스템을 제공해 `FileSystemSyncAccessHandle`로 직렬화 없는 바이트 I/O를 수행하며, Notion은 이를 WASM SQLite와 결합해 전 세계 탐색 시간을 20%(인도 33%) 단축했다 [1][2]. 실무에서는 배타적 잠금 충돌을 막기 위해 `SharedWorker`나 `opfs-sahpool` 같은 단일 접근·핸들 풀링 구조를 구성해야 하며, COOP/COEP 제약을 피하는 VFS가 주류로 자리 잡았다 [1][5][6]. 또한 브라우저별 저장소 할당량, Safari ITP 7일 삭제 정책, 저사양 기기의 디스크 지연 역전에 대비해 영구 저장 요청과 네트워크 경주 폴백을 함께 설계해야 한다 [1][13].

1. 멀티 탭 환경에서 여러 탭이 같은 OPFS 파일에 `createSyncAccessHandle()`을 직접 호출하면 어떤 오류가 발생하며, Notion과 `opfs-sahpool`은 이를 각각 어떻게 회피하는가?
2. `SharedArrayBuffer` 기반 표준 `opfs` VFS 대신 `opfs-sahpool`이나 `opfs-ahp`를 선택해야 하는 배포 조건은 무엇인가?
3. 저사양 안드로이드 기기에서 로컬 OPFS 캐시가 원격 네트워크 요청보다 느릴 때 사용자 지연을 막는 요청 처리 구조는 무엇인가?

## 핵심 낱말

- `Origin Private File System (OPFS)` — 웹 출처별로 격리되어 OS 탐색기에 노출되지 않는 브라우저 내 고성능 가상 파일 시스템
- `FileSystemSyncAccessHandle` — Dedicated Web Worker 안에서 OPFS 파일의 동기식 읽기·쓰기·플러시를 수행하는 배타적 잠금 핸들
- `opfs-sahpool` — COOP/COEP나 SharedArrayBuffer 없이 SyncAccessHandle 풀링으로 동작하는 SQLite Wasm 고속 OPFS VFS
- `SharedWorker` — 여러 브라우저 탭이 하나의 OPFS 파일이나 SQLite 연결을 안전하게 공유하도록 조율하는 백그라운드 워커
- `Cross-Origin Isolation (COOP/COEP)` — COOP·COEP 응답 헤더로 활성화되며 SharedArrayBuffer 기반 멀티스레드 Wasm·OPFS 브리지에 요구되는 보안 상태
- `FileSystemObserver` — 폴링 없이 OPFS나 로컬 파일의 생성·수정·삭제 이벤트를 비동기 콜백으로 감지하는 API (Chrome 133+)
- `NoModificationAllowedError` — 이미 열린 SyncAccessHandle이나 쓰기 스트림과 잠금이 충돌할 때 발생하는 예외
- `StorageQuota / QuotaExceededError` — 브라우저 Storage Standard가 출처별로 허용한 디스크 용량 한도와 이를 초과해 쓰기 시 발생하는 예외

## 참고 자료

1. [How we sped up Notion in the browser with WASM SQLite (Notion Engineering, 2024-07-10)](https://www.notion.so/blog/how-we-sped-up-notion-in-the-browser-with-wasm-sqlite)
2. [Origin private file system - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
3. [The origin private file system | web.dev](https://web.dev/articles/origin-private-file-system)
4. [File System Standard | WHATWG](https://fs.spec.whatwg.org/)
5. [SQLite Wasm: Persistent Storage Options (opfs & opfs-sahpool)](https://sqlite.org/wasm/doc/trunk/persistence.md)
6. [PGlite Benchmarks (OPFS AHP vs IndexedDB)](https://pglite.dev/benchmarks)
7. [WebLLM (@mlc-ai/web-llm) GitHub Repository](https://github.com/mlc-ai/web-llm)
8. [Hugging Face Transformers.js GitHub Repository](https://github.com/huggingface/transformers.js)
9. [The File System Observer API | Chrome for Developers](https://developer.chrome.com/blog/file-system-observer)
10. [Add OPFS (Origin Private File System) Support - DuckDB-Wasm PR #1856](https://github.com/duckdb/duckdb-wasm/pull/1856)
11. [OPFS vs IndexedDB vs LocalStorage Benchmarks | RxDB](https://rxdb.info/opfs.html)
12. [The File System Access API with Origin Private File System | WebKit Blog](https://webkit.org/blog/12257/the-file-system-access-api-with-origin-private-file-system/)
13. [Storage quotas and eviction criteria - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)

조사: 2026-12-03

## 내 리뷰

(읽고 느낀 점 · 궁금한 것을 적는다. 질문은 Q. 로 시작)
