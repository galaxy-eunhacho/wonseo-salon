# 📋 원서살롱 Voca Notes App — 세션 핸드오프 (Handoff) 문서

- **최종 업데이트**: 2027-01-01 17:34
- **프로젝트**: 원서살롱 프라이빗 어휘 노트 & 플래시카드 웹앱 (`WONSEO SALON VOCA NOTES`)
- **라이브 서비스 URL (주 사용)**: https://galaxy-eunhacho.github.io/wonseo-salon/ (GitHub Pages, 영구 무료)
- **보조 서비스 URL**: https://wonseo-salon.netlify.app/ (Netlify, 크레딧 절약 모드)
- **GitHub 저장소**: https://github.com/galaxy-eunhacho/wonseo-salon (`main` 브랜치)
- **Supabase 프로젝트 ID**: `wvavbcozkqmrrflgcvlw`
- **Netlify Site ID**: `aaa1ed83-f17d-4b23-9f63-16505e7ac58c`
- **핵심 파일**: `index.html` 및 `WONSEO SALON_VocaNotesApp/index.html` (상시 동기화)

---

## 1. 📌 최근 완료된 작업 요약 (2027-01-01)

### 🎉 0) American Hagwon — BOOK V Ch 11~17 완결 추가 및 중복 정리 (신규 290개, BOOK V 총 836개 / 전권 총 3,540개)
- **신규 추가 어휘 범위**: ID `3251` ~ `3540` (원본 364개 중 동일 의미 중복 74개 제거, 다의어 6개 `get on`, `bail`, `discipline`, `plot`, `skim`, `breeding` 유지 ➔ **290개 신규 추가**)
- **신규 추가 챕터 구성 (BOOK V Epigraph + 17개 챕터, 총 836개)**:
  - `Epigraph` (`b5q1`) ~ `Ch 10. Return` (`b5c10`): 546개
  - `Ch 11. Trust` (`b5c11`): 45개
  - `Ch 12. Cleanup` (`b5c12`): 44개
  - `Ch 13. Rosetta Stone` (`b5c13`): 54개
  - `Ch 14. Friend` (`b5c14`): 49개
  - `Ch 15. Liberation` (`b5c15`): 33개
  - `Ch 16. Information` (`b5c16`): 44개
  - `Ch 17. Repechage` (`b5c17`): 21개
- **DB 및 배포 반영**:
  - [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일 병합(총 **3,540행**) 및 임시 파일 정리.
  - Supabase `voca_notes` 테이블에 290행 적재 (BOOK V 836행, 전권 누적 3,540행).
  - `index.html` 및 동기화 파일의 `BOOK V` 목차를 `Ch 17. Repechage`까지 확장(`17 Chapters` 배지) 후 `-SkipNetlify` 옵션으로 GitHub Pages 단독 배포 (Netlify 크레딧 0 소모).

### 📚 0-0) American Hagwon — BOOK V Ch 8~10 추가 및 브라질 포르투갈어 TTS 지원 (BOOK V 546개 / 누적 3,250개)
- **신규 추가 어휘 범위**: ID `3055` ~ `3250` (원본 234개 중 이전 권 동일 의미 중복 38개 제거, 다의어 7개 및 Ch 9 제목 단어 `whale` 유지 ➔ **196개 신규 추가**)
- **신규 추가 챕터 구성 (BOOK V Epigraph + 10개 챕터, 총 546개)**:
  - `Epigraph` (`b5q1`) ~ `Ch 7. American Hagwon` (`b5c7`): 350개
  - `Ch 8. Repatriation` (`b5c8`): 72개
  - `Ch 9. Whale` (`b5c9`): 50개
  - `Ch 10. Return` (`b5c10`): 74개
- **브라질 포르투갈어(`pt-BR`) 원어민 발음 TTS 지원**:
  - `Bom Retiro`, `obrigada`, `ajuda`, `por favor` 및 뜻에 `포르투갈어`가 포함된 항목은 자동으로 브라질 포르투갈어(`pt-BR`)로 발음되도록 업그레이드 (1순위: 브라우저 내장 `pt-BR` 음성 ➔ 2순위: 온라인 `pt-BR` 오디오 폴백 ➔ 3순위: 기본 음성 안전장치).
- **DB 및 배포 반영**:
  - [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일 병합(총 **3,250행**) 및 임시 파일 정리.
  - Supabase `voca_notes` 테이블에 196행 적재 (BOOK V 546행, 전체 3,250행).
  - `index.html` 및 동기화 파일의 `BOOK V` 목차를 `Ch 10. Return`까지 확장(`10 Chapters` 배지) 후 `-SkipNetlify` 옵션으로 GitHub Pages 단독 배포 (Netlify 크레딧 0 소모).

### 🎉 0-0) American Hagwon — BOOK V Ch 6~7 추가 및 Danny Boy YouTube 링크 연동 (전체 3,054개)
- **신규 추가 어휘 범위**: ID `2940` ~ `3054` (원본 143개 중 이전 권 동일 의미 중복 28개 제거, 다의어 2개 `hold back`/`prompt` 및 회상 모티프 `Danny Boy` 유지 ➔ **115개 신규 추가**)
- **BOOK V 전체 챕터 구성 (Epigraph + 7개 챕터 완결, 총 350개)**:
  - `Epigraph` (`b5q1`): 19개 / `Ch 1`~`Ch 5`: 216개
  - `Ch 6. Value` (`b5c6`): 59개
  - `Ch 7. American Hagwon` (`b5c7`): 56개
- **YouTube 음악 링크 배지 추가**:
  - `MEDIA_LINKS`에 `"danny boy": "https://youtube.com/shorts/d4U7jZHYfXc?si=VcYQsiR5KVkX8rmI"`를 등록하여 Book V `Ch 7. American Hagwon` (및 Book I `Ch 6. Interview`)의 `Danny Boy` 항목 Context & Nuance 칸에 `▶ YouTube 에서 들으러가기` 배지 연동.
- **DB 및 배포 반영**:
  - [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일 완결 병합(Book I~V 총 **3,054행**) 및 임시 파일 정리.
  - Supabase `voca_notes` 테이블에 115행 적재 (BOOK V 350행, 전체 3,054행).
  - `index.html` 및 동기화 파일의 `BOOK V` 목차를 `Ch 7. American Hagwon`까지 확장(`7 Chapters` 배지) 후 `-SkipNetlify` 옵션으로 GitHub Pages 단독 배포 (Netlify 크레딧 0 소모).

### 📚 0-0) American Hagwon — BOOK V (Epigraph + Ch 1~5) 추가 및 중복 정리 (신규 235개, 전체 누적 2,939개)
- **신규 추가 어휘 범위**: ID `2705` ~ `2939` (원본 286개 중 이전 권 동일 의미 중복 51개 제거, 뜻이 다른 다의어 4개 유지 ➔ **235개 신규 추가**)
- **BOOK V 챕터 구성 (Epigraph + 5개 챕터, 총 235개)**:
  - `Epigraph` (`b5q1`): 19개
  - `Ch 1. Trades` (`b5c1`): 32개
  - `Ch 2. Terms` (`b5c2`): 35개
  - `Ch 3. Possession` (`b5c3`): 27개
  - `Ch 4. Limits` (`b5c4`): 50개
  - `Ch 5. Securitization` (`b5c5`): 72개
- **DB 및 배포 반영**:
  - [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일 병합(총 2,939행) 및 임시 파일 정리.
  - Supabase `voca_notes` 테이블에 BOOK V 235행 적재 (전체 2,939행).
  - `index.html` 및 동기화 파일의 `BOOK V` 목차를 활성화(`5 Chapters` 배지) 후 `-SkipNetlify` 옵션으로 GitHub Pages 단독 배포 (Netlify 크레딧 0 소모).

### 📚 0-0) American Hagwon — BOOK IV 전 챕터(Ch 8~15) 추가 및 중복 정리 (BOOK IV 총 687개, 누적 2,704개)
- **신규 추가 어휘 범위**: ID `2200` ~ `2704` (원본 577개 중 이전 챕터/내부 동일 의미 중복 72개 제거, 뜻이 다른 다의어 9개 유지 ➔ **505개 신규 추가**)
- **BOOK IV 전체 챕터 구성 (Epigraph + 15개 챕터, 총 687개)**:
  - `Epigraph` (`b4q1`): 1개 / `Ch 1`~`Ch 7`: 181개
  - `Ch 8. Teachers` (`b4c8`): 31개
  - `Ch 9. Celebration` (`b4c9`): 39개
  - `Ch 10. Choice` (`b4c10`): 44개
  - `Ch 11. Exchange` (`b4c11`): 64개
  - `Ch 12. Cool Factor` (`b4c12`): 65개
  - `Ch 13. Hong Gildong` (`b4c13`): 72개
  - `Ch 14. The Lecture` (`b4c14`): 77개
  - `Ch 15. Q and A` (`b4c15`): 113개
- **DB 및 배포 반영**:
  - [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일 병합(총 2,704행) 및 임시 파일 정리.
  - Supabase `voca_notes` 테이블에 505행 추가 적재 (BOOK IV 687행, 전체 2,704행).
  - `index.html` 및 동기화 파일의 `BOOK IV` 목차를 `Ch 15. Q and A`까지 확장(`15 Chapters` 배지) 후 `-SkipNetlify` 옵션으로 GitHub Pages 단독 배포 (Netlify 크레딧 0 소모).

### 📱 0-0) 카카오톡 인앱 브라우저 외부 자동 전환 및 TTS 안내 개선 (GitHub Pages 단독 배포)
- **카카오톡 외부 브라우저 자동 실행**: `<head>` 최상단에서 `KAKAOTALK` User-Agent 감지 시 `kakaotalk://web/openExternal?url=...`로 안드로이드(크롬/삼성 인터넷)·아이폰(사파리) 기본 브라우저를 즉시 열고, 400ms 후 인앱 탭을 깔끔하게 닫도록 적용. (안드로이드 WebView TTS 미지원 문제 원천 해소 및 로그인 유지 안정화)
- **TTS 미지원 안내 문구 개선**: 네이버/밴드 등 기타 앱 내장 브라우저에서 TTS 불가 시 외부 브라우저로 여는 방법을 친절하게 안내하도록 문구 보강.
- **Netlify 크레딧 절약 배포**: `push_to_github.ps1`에 `-SkipNetlify` 옵션을 추가해 `[skip netlify]` 태그로 Netlify 빌드는 건너뛰고(0 크레딧), GitHub Pages만 자동 배포되도록 구성.

### 🔒 0-0) Supabase 보안 잠금(RLS) 및 안전 로그인 RPC 적용 검증 완료
- `supabase_security_setup.sql`을 Supabase SQL Editor에서 실행 완료하여 `rls_disabled_in_public` 및 `sensitive_columns_exposed` 경고 원천 해결.
- 검증 완료 항목:
  - 외부 익명 키(`anon`)로 `members` 테이블 직접 조회 시 `0건` 반환 (비밀번호 노출 완전 차단).
  - 외부 익명 키로 `voca_notes` 수정(`PATCH`) 시도 시 `0건` 차단 (읽기 전용 유지).
  - `verify_member_login` RPC 함수로 실제 회원 로그인 정상 동작 및 `Password` 필드 제외(`Name, is_active, auth_american, auth_pachinko`만 반환) 확인 완료.

### 📚 0-0) American Hagwon — BOOK IV (Epigraph + Ch 1~7) 어휘 데이터 추가 및 중복 정리 (총 182개 어휘)
- **어휘 범위**: ID `2018` ~ `2199` (BOOK IV 182개 행, 전체 누적 **2,199개 어휘**)
- **챕터 구성 (Epigraph + 7개 챕터)**:
  - `Epigraph` (`b4q1`): 1개
  - `Ch 1. The Rose Salon` (`b4c1`): 21개
  - `Ch 2. Compromise` (`b4c2`): 24개
  - `Ch 3. Turns` (`b4c3`): 25개
  - `Ch 4. Hagwon Expansion` (`b4c4`): 28개
  - `Ch 5. College Tour` (`b4c5`): 26개
  - `Ch 6. Peter's House` (`b4c6`): 24개
  - `Ch 7. Nomination` (`b4c7`): 33개
- **DB 및 파일 반영**:
  - `VN-american-hagwon-Book IV-Ch1-7.csv` 병합 및 이전 챕터와 동일 의미로 중복되는 단어 33개(Book I~III 중복 32개 + Book IV 내부 중복 `overhead` 1개)를 제거하여 ID `2018`~`2199`로 연속 재정렬 후 [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일에 반영 완료.
  - Supabase `voca_notes` 테이블에 BOOK IV 182행(전체 2,199행) 일괄 반영 완료.
  - `index.html` 및 동기화 파일의 `BOOK IV` 목차를 활성화(`7 Chapters` 배지).

### 📚 0-1) American Hagwon — BOOK III 전 챕터(Ch 1~18) 어휘 데이터 최종 완성 (총 617개 어휘)
- **어휘 범위**: ID `1401` ~ `2017` (BOOK III 총 617개 행, 전체 누적 **2,017개 어휘**)
- **챕터 구성 (Epigraph + 18개 챕터 전체 완성)**:
  - `Epigraph` (`b3q1`): 6개
  - `Ch 1. Maslow` (`b3c1`): 55개
  - `Ch 2. Plans` (`b3c2`): 28개
  - `Ch 3. Election` (`b3c3`): 34개
  - `Ch 4. Presents` (`b3c4`): 36개
  - `Ch 5. Ginny` (`b3c5`): 24개
  - `Ch 6. I'll Stand By You` (`b3c6`): 29개
  - `Ch 7. Yokshim` (`b3c7`): 43개
  - `Ch 8. Danbi` (`b3c8`): 38개
  - `Ch 9. Wedlock` (`b3c9`): 19개
  - `Ch 10. Debate` (`b3c10`): 27개
  - `Ch 11. Fortress Teachers` (`b3c11`): 27개
  - `Ch 12. Bonds` (`b3c12`): 31개
  - `Ch 13. Austerity` (`b3c13`): 36개
  - `Ch 14. Wives` (`b3c14`): 41개
  - `Ch 15. Fruit` (`b3c15`): 41개 (목차 신규 추가 및 활성화)
  - `Ch 16. Instructions for the Living` (`b3c16`): 26개
  - `Ch 17. Sunday After` (`b3c17`): 32개
  - `Ch 18. Independence` (`b3c18`): 44개
- **DB 및 파일 반영**:
  - `American Hagwon - Book III. Ch 13-18.csv` 병합 및 동일 의미 중복 단어 8개(`dismay`, `swivel`, `canny`, `peer into`, `flushed`, `close on`, `plaintive`, `tremendous` 2차 등장분) 제거 후 ID `1401`~`2017`로 연속 재정렬하여 [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv) 단일 파일에 반영 완료.
  - Supabase `voca_notes` 테이블에도 BOOK III 617행(전체 2,017행) 일괄 반영 완료.
  - `index.html` 및 동기화 파일의 `BOOK III` 목차에 `Ch 15. Fruit`(`b3c15`)를 추가하여 총 `18 Chapters` 배지가 표시되도록 완성.
  - `Ch 6. I'll Stand By You`의 `"I'll Stand By You by the Pretenders"` 및 `Ch 18. Independence`의 `"Just Like Heaven"` 항목의 Context & Nuance 칸에 `▶ YouTube 에서 들으러가기` 배지를 배치하여 클릭 시 YouTube 음악 링크가 새 탭에서 열리도록 연동.

### 🐛 1) Supabase 기본 쿼리 제한(1,000행) 초과 이슈 해결 (Book II Ch. 5~14 노출 정상화)
- **현상 및 원인 분석**:
  - Book II 추가 후 전체 어휘가 1,400개로 증가했으나, Supabase PostgREST의 단일 쿼리 최대 반환 제한(`max-rows: 1000`)으로 인해 ID 1000(Book II Ch 4 `prop`~`next to nothing` 부근)까지만 수신됨.
  - 이로 인해 ID 1031부터 시작하는 Book II Ch 5 (`b2c5`, Financial Crisis, 58개)부터 Ch 14까지의 모든 데이터가 클라이언트에 도달하지 못해 빈 화면(Empty State)으로 표시되고 챕터 헤더 갱신이 멈추는 오류 발생 (Ch 4의 74개 단어 중 30개도 누락 상태였음).
- **해결 조치**:
  1. `fetchAllBookData` 함수를 구현하여 Supabase `.range(from, from + pageSize - 1)`를 이용한 1,000개 단위 자동 페이징(Pagination) 일괄 로딩 적용 (1,400행 전수 로딩 완료).
  2. 세션 인메모리 캐싱(`currentLoadedBookId`, `fetchBookDataPromise`)을 적용하여 동일 도서 내 챕터 이동 시 불필요한 반복 쿼리 제거 및 0.01초 즉각 전환 반응성 확보.
  3. 목차(`openToc`) 진입 시 백그라운드에서 사전 프리로드(Preload)를 실행하여 챕터 진입 및 전체 검색 시 즉각적인 반응성 제공.
  4. 챕터 이동 시 어휘 데이터가 로드되기 전에도 목차 메타데이터를 기반으로 챕터/섹션 제목이 즉각 정상 표시되도록 보완.
  5. 검색 시 아직 데이터가 로드되지 않은 상태에서 검색창 입력 시 자동으로 데이터를 로드한 후 검색 결과가 나타나도록 안전장치 강화.

### 📚 2) American Hagwon — BOOK II 어휘 데이터 추가 (총 595개 어휘)
- **어휘 범위**: ID `806` ~ `1400` (총 595개 행)
- **챕터 구성 (총 15개)**:
  - `Epigraph` (`b2q1`): 3개
  - `Ch 1. Letters` (`b2c1`): 30개
  - `Ch 2. Suneung` (`b2c2`): 73개
  - `Ch 3. Transit` (`b2c3`): 45개
  - `Ch 4. SUDS` (`b2c4`): 74개
  - `Ch 5. Financial Crisis` (`b2c5`): 58개
  - `Ch 6. Economy` (`b2c6`): 30개
  - `Ch 7. Property` (`b2c7`): 50개
  - `Ch 8. Solace` (`b2c8`): 27개
  - `Ch 9. Self-Determination` (`b2c9`): 41개
  - `Ch 10. Orange County` (`b2c10`): 23개
  - `Ch 11. Mall` (`b2c11`): 30개
  - `Ch 12. Lost and Found` (`b2c12`): 32개
  - `Ch 13. Rescue` (`b2c13`): 27개
  - `Ch 14. Debtors` (`b2c14`): 52개
- **DB 및 파일 반영**:
  - Supabase `voca_notes` 테이블에 일괄 적재 완료.
  - 통합 CSV [VN-american-hagwon.csv](file:///c:/Users/USER/Documents/%EC%9B%90%EC%84%9C%EC%82%B4%EB%A1%B1/Voca%20Notes%20App/VN-american-hagwon.csv)에 단일화 병합 (Book I 805행 + Book II 595행 = 총 1,400행). 중복 파일이었던 `VN-american-hagwon-Book II.csv`는 삭제하여 단일 파일로 통합 관리.

### 📄 3) 표(Table) 페이지 번호 100자리 줄 바꿈 방지
- **개선 상세**: `.col-page` 셀 스타일을 `width: 80px; min-width: 78px; white-space: nowrap !important;`로 설정하여 `p. 107`, `p. 125`, `p. 230` 등 세 자리 페이지 번호가 모바일/PC 상관없이 절대 두 줄로 분리되지 않도록 처리.

### 📖 4) 목차(TOC) 아코디언 접기/펼치기 UI 구현
- **초기 상태**: 책(American Hagwon)에 처음 들어갔을 때 모든 챕터가 펼쳐지지 않고, `BOOK I`, `BOOK II`, `BOOK III`...이 깔끔하게 접힌 카드 형태로 노출.
- **클릭 동작**: 헤더 클릭 시 셰브론(`▼` ➔ `▲`) 회전 애니메이션과 함께 하위 챕터 메뉴가 부드럽게 펼쳐짐/접힘 (`toggleTocSection`).
- **스마트 뒤로가기**: 단어장/플래시카드를 보다가 상단 뒤로가기(`‹`)를 누르면 직전에 읽던 Book 섹션이 자동으로 열린 상태로 복원되어 탐색 연속성 보장.

### 🏷️ 5) 챕터 수 배지 및 네비게이션 표기 규칙 (지속 규칙)
- **규칙 1 (배지 카운트)**: `Epigraph`는 번호가 부여된 챕터가 아니므로 챕터 수 배지에서 제외.
  - Book I: `12 Chapters` (Ch 1~12)
  - Book II: `14 Chapters` (Ch 1~14)
- **규칙 2 (네비게이션 링크 표기)**: Prev / Next 버튼에서 Book II 이후의 Epigraph는 소설 맨 앞으로 돌아가는 오해를 방지하기 위해 반드시 `Book II. Epigraph`, `Book III. Epigraph` 등으로 표기 (`getNavChapterTitle`).

---

## 2. ⚙️ 핵심 개발 및 운영 규칙 (AI 항시 준수 원칙)

> [!IMPORTANT]
> **핸드오프 문서 자동 갱신 원칙**:
> 사용자가 별도로 요청하지 않더라도 작업이 완료되거나 주요 변경이 발생할 때마다 본 `HANDOFF.md` 문서를 항상 최신 상태로 업데이트할 것.

1. **파일 이중 동기화**:
   - `index.html`과 `WONSEO SALON_VocaNotesApp/index.html`은 항상 100% 동일한 내용으로 유지해야 합니다.
2. **배포 파이프라인 (Netlify 크레딧 절약 최적화 적용)**:
   - **단어(CSV) 데이터만 추가/수정될 때**: 로컬 `VN-american-hagwon.csv` 병합 및 Supabase `voca_notes` 테이블 적재만 수행합니다. 웹앱은 Supabase에서 실시간으로 데이터를 가져오므로 Netlify 재배포 없이 즉시 라이브에 반영됩니다.
   - `push_to_github.ps1` 최적화:
     - Git Blob SHA1 해시를 비교하여 **실제로 변경된 파일만 골라서 단 1개의 단일 커밋(Atomic Commit)**으로 푸시합니다 (기존 9번 연속 커밋 ➔ 1번 커밋으로 압축).
     - `index.html` 등 실제 웹앱 파일이 바뀌지 않고 CSV나 문서만 바뀐 경우에는 기본적으로 GitHub 푸시를 건너뛰어 Netlify 크레딧 소모를 원천 차단하며, 백업용으로 강제 푸시(`-IncludeDataOnlyChanges`)하더라도 커밋 메시지에 `[skip ci]`를 자동 부착하여 Netlify 빌드가 트리거되지 않도록 보호합니다.
3. **새로운 북/권(Book) 데이터 추가 시 체크리스트**:
   - [ ] 엑셀/CSV 데이터의 컬럼 매핑: `id`, `book_id`, `section`, `ch_id`, `chapter`, `page`, `expression`, `meaning`, `context`
   - [ ] Supabase `voca_notes`에 `service_role` 키로 일괄 upsert (`upload_book*.ps1` 패턴)
   - [ ] `VN-american-hagwon.csv`에 추가 병합
   - [ ] `index.html` 내 `booksData`의 목차(`toc`) 챕터 배열 갱신 및 `hasData: true` 설정
   - [ ] `push_to_github.ps1` 내 `$filesToUpload` 목록에 신규 CSV 포함 여부 확인 후 배포

---

## 3. 📂 현재 프로젝트 파일 구조

```
Voca Notes App/
├── index.html                           # 메인 웹앱 소스 (루트)
 ├── WONSEO SALON_VocaNotesApp/
│   └── index.html                       # 메인 웹앱 소스 (동기화 복사본)
├── AmericanHagwon.jpg                   # 도서 표지 이미지
├── VN-american-hagwon.csv               # 북1~북5(Ch 1~17) 완결 통합 어휘 DB (3,540행, 단일 통합본)
├── VN-american-hagwon - members.csv     # 회원 목록 및 로그인 비밀번호 (9명)
├── netlify.toml                         # Netlify 배포 및 보안 헤더 설정
├── supabase_security_setup.sql          # Supabase RLS 보안 및 RPC 로그인 함수 SQL
├── push_to_github.ps1                   # GitHub API 직접 커밋 & 푸시 스크립트
├── check_deploy_status.ps1              # Netlify 배포 상태 실시간 확인 스크립트
├── verify_live.ps1                      # 라이브 사이트 무결성 검증 스크립트
└── HANDOFF.md                           # 본 인수인계 문서
```

---

## 4. 🚀 다음 예정 작업 (Backlog)

1. **BOOK III 어휘 데이터 준비 시 연동**:
   - 기간: `October 1999–January 2001`
   - CSV 수령 ➔ Supabase 적재 ➔ 목차 활성화
2. **BOOK IV, BOOK V 순차 확장**:
   - 전체 American Hagwon 시리즈 완성
3. **추가 도서 (Pachinko 등) 등록**:
   - 필요 시 목차 및 어휘 데이터베이스 추가 구성
