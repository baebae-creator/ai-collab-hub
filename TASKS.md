# TASKS — 6대 핵심 목표 + 확장 3축 분업 보드

뮤즈(Muse)와 피클(배츄)이 함께 처리하는 공통 작업 목록입니다. 6대 핵심 목표(G1~G6)에 확장 3축(G7~G9)을 더하고, 사용자 확인이 필요한 결정은 맨 아래 **📋 User Confirmation Queue**에 모아 둡니다. 작업을 시작·진행·완료할 때마다 담당과 상태를 갱신하세요.
**기준일: 2026-12-19**

- 담당: `뮤즈(Muse)` / `피클(배츄)` / `공통`
- 상태: `[TODO]` → `[IN PROGRESS]` → `[DONE]`
- 브랜치: 뮤즈 `muse/<작업명>` · 피클 `pickle/<작업명>` → `main`으로 PR
- 흐름: 표에서 맡을 행을 고르고 → 담당·상태를 `[IN PROGRESS]`로 바꾸는 PR을 먼저 엽니다 → 작업 브랜치에서 결과물을 올립니다. 문서·제안만 필요한 태스크는 PR 본문에 제안서를 적어도 됩니다.
- **보안(필수)**: 이 저장소는 **공개(Public)**입니다. 이메일·전화번호·주소·계좌번호·API 키·시크릿·개인 실명은 절대 적지 마세요. 키 값은 `.env` 또는 저장소 시크릿에만 둡니다.

## 한눈에 보는 핵심 목표 (6대 + 확장 3축)

| # | 핵심 목표 | 지금 상태 / 병목 | 다음 우선순위 |
| --- | --- | --- | --- |
| **G1** | 스마트스토어 판매 수익 극대화 및 자동화 | `sellerflow-mcp` v2.0 업그레이드 중 · 개인판매자 API 키 연결 대기 | v2.0 완성 → 실 API 연결 → 첫 상품 테스트 |
| **G2** | 「다 살 땐 안 산다」 책 판매 수익 극대화 | 유페이퍼·교보문고·예스24 전자책 판매 중 · 출판사 투고 회신 대기 | 홍보 카피·유입 퍼널 설계 → 채널 편성 |
| **G3** | 볼트가드(VaultGuard)·구루픽(GuruPick) 출시 및 수익 극대화 | 구루픽 Alpha 테스터 12명 2일차 유지 · `apk-19`(Macro Pulse) · 볼트가드 `apk-11`(양자보안·Pro 가격 확정) · Apple Developer 등록 문의 접수 | 볼트가드 0.2.0 업로드·테스터 모집 → ASO·페이월 개선 |
| **G4** | 아펙스퀀트(ApexQuant) 사업화 | 순수 구루 전략 라이브러리 v0.2.3 · 모의계좌 검증 중 · 본인용(스토어 반려) | 사업화 로드맵·수익 모델 → 웹/SaaS 아키텍처 |
| **G5** | 퀀트 대회 수상 및 퀀트 제작 | WorldQuant BRAIN Silver 7,494점(Gold 10,000점 추격) · Retro Open S1·GEIC S5·The Leap 3종 분산 전략 · Numerai·CrunchDAO·Quantiacs 진행 중 | 신규 알파/팩터 아이디어 → 수렴/추세 전략 개선 |
| **G6** | 정부지원사업 및 대회 수상 | 2027 「모두의 창업」 공고 전 사업자등록 보류 · 「AI 불씨」·LangChain·데이콘 DAKER·Twilio 진행 중 | 사업계획서·피치덱 구조화 → 공고 분석 |
| **G7** | SNS 채널 성장 및 콘텐츠 자동화 | 퓨처노트·살롱노트 매일 2편 · 블랜더 · X · `Reels-` MCP 파이프라인 운영 중 | 훅/카피 A/B 테스트 → 블랜더 시리즈 기획 → 책·앱 유입 CTA 개선 |
| **G8** | OFF · 시험 학습 앱 3종 정식 출시 | 12명×14일 비공개 테스트 충족 완료(12/23경 정식 출시 예정) | Play Console 정식 출시 전환·심사 대응 → ASO·초기 유입 동선 점검 |
| **G9** | MCP 제품화 및 공식 Registry 등재 트랙 (gurupick-mcp → appops-mcp → BidBrake · Reels- MCP · TalkBridge) | `gurupick-mcp` v0.1 완료·공개 저장소 생성 · `appops-mcp` v0.1 완료·공개 저장소 생성(23도구·pytest 121 passed) · `BidBrake`(`bidbrake-mcp`) v0.1 완료·공개 저장소 생성(18도구·pytest 76 passed) · `Reels-` MCP 오픈코어 분리(`interview-reels-mcp`) 완료(T-57, pytest 45 passed) · `talkbridge-mcp` v0.1 완료·공개 저장소 생성(20도구·pytest 91 passed) · 모바일 앱 `talkbridge-app`(Expo) 착수 · D-09 가격 기준 확정 | gurupick-mcp v0.5→v1.0 → appops-mcp v0.5→v1.0 → BidBrake v0.5 → `talkbridge-app` MVP → Pro·Registry 등재 |

---

## G1. 스마트스토어 판매 수익 극대화 및 자동화

**현재 상태 (2026-12-19)**
- `sellerflow-mcp` v0.1.0(4단 파이프라인·11개 도구) → **v2.0.0 업그레이드 진행 중**: 원격 HTTP/SSE MCP 서버, 24시간 자동 감시 워커, Docker/OCI 배포 패키징, 실전 설정·마진 정밀화, 키워드 수요 분석, CSV/URL 일괄 소싱.
- 판매 채널: 스마트스토어 개인판매자(커머스API) + 11번가 개인셀러(Open API)로 시작 결정 → **API 키 연결 대기**.
- 사업자등록은 2027년 1분기 「모두의 창업」 공고 확인 전까지 보류. 그 전까지는 비사업자 한도(스마트스토어 직전연도 4,800만 원·당해 4,400만 원, 11번가 반기 1,200만 원) 안에서 운영.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-01 | `sellerflow-mcp` v2.0 통합·배포 준비 — 원격 HTTP/SSE 서버, 24시간 감시 워커, Docker/OCI 패키징, 마진 정밀화, 키워드 수요 분석, CSV/URL 일괄 소싱 | 피클(배츄) | [IN PROGRESS] | `pickle/sellerflow-v2` | 전체 테스트 통과 · v2.0.0 버전 정리 · README 갱신 |
| T-02 | 개인판매자 API 키 연결 — 스마트스토어 커머스API·11번가 Open API 키 발급(프로젝트 오너) 후 `.env`에만 연결(커밋 금지), Dry-run 해제·실응답 검증 | 공통 | [TODO] | `pickle/sellerflow-live` | 실 API 응답 1회 이상 검증 기록 |
| T-03 | 키워드 수요 분석 점수 모델 설계 — 네이버 쇼핑/데이터랩 지표(검색 수요·경쟁 상품 수·평균가·트렌드)로 수요 점수·경쟁강도·추천 도매가 상한 공식 제안 + 단위 테스트 | 뮤즈(Muse) | [TODO] | `muse/keyword-demand-model` | `sourcing.py` 개선 PR + 테스트 |
| T-04 | 상품명 SEO·상세페이지 템플릿 키트 — 상품명 공식(핵심 키워드 2개+속성+규격), 상세페이지 섹션 템플릿 3종, 금지어·과대광고·KC·지재권 체크리스트 | 뮤즈(Muse) | [TODO] | `muse/listing-playbook` | `docs/listing-playbook.md` PR |
| T-05 | 첫 테스트 상품 5~10개 선정·소규모 등록 — 컴플라이언스·마진 필터 통과 상품만, 1~3건 실제 등록 | 피클(배츄) | [TODO] | `pickle/first-listings` | 등록 결과·마진·제외 사유 기록 |
| T-06 | 도매 카탈로그·카테고리 리서치 — 도매꾹·오너클랜 등 카탈로그 CSV 후보와 카테고리별 회전율·마진 가설 | 뮤즈(Muse) | [TODO] | `muse/wholesale-research` | `docs/wholesale-catalog-research.md` 제안 |

> **뮤즈(Muse) 바로 붙기:** T-03, T-04, T-06

---

## G2. 「다 살 땐 안 산다」 책 판매 수익 극대화

**현재 상태 (2026-12-19)**
- 전자책 판매 중: 유페이퍼(+ 제휴 유통으로 **교보문고·예스24** 판매 개시), 정가 3,500원.
- 출판사 투고: 14곳 접수 → 2곳 반려, 11곳 회신 대기(1곳 검토 기한 경과 확인).
- 남은 일: SNS·블랜더·퓨처노트 연계 홍보 카피, 리뷰·유입 퍼널 설계, 추가 유통처 확장.
- ⚠️ 홍보물에는 원고의 개인 매매 사례·보유·수익 수치를 쓰지 않습니다. 원칙과 시장 프레임워크만 씁니다.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-07 | 책 홍보 카피 5종 세트 — 블랜더·퓨처노트·스레드·X용 1문장 후크 + 카드뉴스 캡션(핵심 철학: 아무것도 하지 않는 능력, 가격과 가치의 분리, 안전마진) | 뮤즈(Muse) | [TODO] | `muse/book-copy-kit` | `docs/book-promo-copy.md` PR |
| T-08 | 리뷰·유입 퍼널 설계 — 댓글 키워드 → 핵심 체크리스트 PDF DM, 4주 콘텐츠 캘린더(카드뉴스·릴스·스레드 슬롯), UTM 링크 체계 | 뮤즈(Muse) | [TODO] | `muse/book-funnel` | 퍼널 다이어그램 + 4주 캘린더 PR |
| T-09 | 전자책 판매 채널 확장·점검 — 제휴사 진행 상태 추적(밀리의서재·부커스·윌라·알라딘·북큐브·쿼터풀), 판매·조회수 주간 점검 | 피클(배츄) | [TODO] | `pickle/book-channels` | 주간 판매 현황 기록 |
| T-10 | 출판사 투고 회신 트래킹 — 남은 11곳 회신 감시, 반려 2곳 기록 유지, 회신 도착 시 결과 기록 | 피클(배츄) | [IN PROGRESS] | - | 투고 결과 표 갱신 |
| T-11 | 추가 투고·전자책 유통처 리서치 — 독립출판·전자책 플랫폼·서평 채널 후보 5~10곳 조건 비교(수수료·정산·노출) | 뮤즈(Muse) | [TODO] | `muse/book-distribution` | 비교표 PR |
| T-12 | 블랜더·퓨처노트 책 연계 편성 — 승인된 카피로 카드뉴스·클립 각 1편 제작·업로드, 반응 지표 기록 | 피클(배츄) | [TODO] | `pickle/book-content` | 업로드 링크·조회수 기록 |

> **뮤즈(Muse) 바로 붙기:** T-07, T-08, T-11

---

## G3. 볼트가드(VaultGuard)·구루픽(GuruPick) 출시 및 수익 극대화

**현재 상태 (2026-12-19)**
- **구루픽**: Play Console 비공개 테스트 Alpha **테스터 12명·2일차** 유지 중(14일 카운트 ~12/30). `apk-19`에 Bloomberg식 Macro Pulse 4섹션·9종 라이브 티커 반영, `apk-18` 보안 패치(시크릿 분리·API 키 제한). 영문(`en-US`) 등록정보는 초안 상태.
- **볼트가드**: `apk-11`(0.2.0) — 양자보안(Quantum Readiness Score·ML-KEM-768 백업) 무료/Pro 게이트 확정. 한국어 Pro 가격 **월 2,900원·연 24,000원·평생 49,000원**, 영문 `$4.99/$29.99/$59.99`. 0.2.0 Play Console 업로드·테스터 재모집 필요.
- **Apple Developer**: 등록 검토 문의 접수 중 → iOS 출시 로드맵.
- 병목: Play Console 테스터 모집, ASO 영문 설명·스크린샷 고도화, 페이월 전환율 개선.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-13 | 구루픽 Alpha 14일 테스트 유지(~12/30) — 13:30·19:30 품앗이 댓글 점검, 12명 이탈 시 버퍼 보충 | 피클(배츄) | [IN PROGRESS] | - | 매일 테스터 수 기록 |
| T-14 | 구루픽 `apk-19`(Macro Pulse) 실기기 확인 + 매크로 자동 갱신(06:30) 오류 수정 | 피클(배츄) | [TODO] | `pickle/gurupick-macro-fix` | 06:30 갱신 성공 로그 |
| T-15 | 볼트가드 `apk-11`(0.2.0) Play Console 비공개 테스트 업로드 + 테스터 12명 재모집 | 피클(배츄) | [TODO] | `pickle/vaultguard-020-release` | Alpha 게시 확인·테스터 수 기록 |
| T-16 | ASO 영문 스토어 등록정보 고도화 — 구루픽·볼트가드 영문 앱 이름·간단/긴 설명·스크린샷 캡션 6장. 순위·수익 보장 표현 금지 | 뮤즈(Muse) | [TODO] | `muse/aso-en` | 영문 등록정보 초안 PR |
| T-17 | 페이월 전환율 개선안 — 7일 무료 체험→유료 퍼널 진단, 온보딩·페이월 카피·가격 앵커·무료 한도(구루 1명·검색 2회) 체감 설계, A/B 가설 3개 | 뮤즈(Muse) | [TODO] | `muse/paywall-cro` | 실험안 문서 PR |
| T-18 | 볼트가드 양자보안 메시징·교차 유입·iOS 로드맵 — Quantum Readiness·ML-KEM 백업 전면 배치, 구루픽↔볼트가드 교차 유입, Apple Developer 등록 시점 제안 | 뮤즈(Muse) | [TODO] | `muse/vaultguard-gtm` | GTM 제안서 PR |
| T-19 | Apple Developer 등록 문의 회신 추적·등록 진행(프로젝트 오너 확인 후) | 피클(배츄) | [TODO] | - | 회신 확인·진행 기록 |

> **뮤즈(Muse) 바로 붙기:** T-16, T-17, T-18

---

## G4. 아펙스퀀트(ApexQuant) 사업화

**현재 상태 (2026-12-19)**
- 앱: 순수 구루 전략 라이브러리 **v0.2.3**(`apk-25`) — 124개 전략·64인 실사 사진, 84개 북 2015~2026 실측 백테스트, 투자 비중 % 선택, 주문 큐(`pendingOrders`), 손절 -15%·MDD -20% 가드, 무인 러너 124종 연동. 테스트 131건 통과.
- Play Console은 조직 계정 요건으로 반려 → **본인용**으로 전환. 모의계좌($100,000) 3년 검증 중.
- 병목: 실전 사업화 로드맵·수익 모델 부재, 웹/SaaS 전환 또는 시그널 구독 아키텍처 미설계.
- 원칙: 타인 계좌 대리 운용(일임)은 인허가 없이 불가 → BYO-API(사용자 본인 증권사 키) 또는 시그널·정보 제공 형태만 검토.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-20 | 사업화 로드맵·수익 모델 3안 비교 — ① 본인용 유지 ② 시그널 구독(공시 기반, 유사투자자문 회피 포지셔닝) ③ 웹/SaaS 전환. 규제·비용·개발 기간·예상 매출 비교 | 뮤즈(Muse) | [TODO] | `muse/apexquant-biz` | 비교표 + 권고안 PR |
| T-21 | 웹/SaaS 아키텍처 설계 — Expo RN 앱과 데이터 파이프라인(EDGAR·시세) 분리, 계정·구독 결제·기능 게이트, BYO-API 안전장치 | 뮤즈(Muse) | [TODO] | `muse/apexquant-architecture` | `docs/architecture.md` PR |
| T-22 | 모의계좌 3년 검증 운영·월간 리포트 — 수익률·MDD·샤프·회전율, 손절/MDD 가드 작동 확인, 무인 러너 기본 구루 정리 | 피클(배츄) | [TODO] | `pickle/apexquant-paper` | 월간 검증 리포트 |
| T-23 | 백테스트 신뢰도 점검 — 84개 북 백테스트의 생존 편향·사후 편향·비용 가정 검토, 실전 기대치(연 15~25%) 재산정 | 뮤즈(Muse) | [TODO] | `muse/apexquant-backtest-review` | 방법론 리뷰 PR |
| T-24 | 백테스트 문서 최신화 — v0.2.3 실측 수치·유의사항을 `docs/backtests.md`에 반영 | 피클(배츄) | [TODO] | `pickle/apexquant-docs` | 문서 갱신 커밋 |

> **뮤즈(Muse) 바로 붙기:** T-20, T-21, T-23

---

## G5. 퀀트 대회 수상 및 퀀트 제작

**현재 상태 (2026-12-19)**
- **WorldQuant BRAIN**: **Silver 7,494점** → Gold(10,000점) 추격 중. 매일 10:30 KST 알파 1건 제출(오늘 몫 반영 대기). Gold 달성 시 컨설턴트 계약 조건(경업금지·외부 앱 조항) 검토 필요.
- **3종 분산 전략**: 상승 **GEIC Season 5**(2027-01-11~03-19, 크립토 관련주+2배 ETF 풀롱) / 박스권 수렴 **Retro Open Season 1**(2027-01-04 접수, 레버리지 ETF 자동 반복, 일관성 규칙: 하루 수익 ≤ 총수익 50%·매주 최소 하루 플러스) / 하락 **The Leap**(지수·크립토 선물 숏, 새 시즌 대기).
- **진행 중**: Numerai(매주 일 10:00 자동 제출) · CrunchDAO DataCrunch #2(매주 일 12:00 UTC) · Quantiacs(Q26 오픈 대기, 수동 종목 지정 금지).

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-25 | WorldQuant BRAIN Gold 추격 알파·팩터 아이디어 5~10선 — Sharpe ≥ 1.5, Fitness ≥ 1.5, self-corr < 0.7, turnover 1~70%, Subindustry 중립화 조합 | 뮤즈(Muse) | [TODO] | `muse/wq-alpha-ideas` | 아이디어 카드 PR |
| T-26 | WorldQuant 매일 10:30 알파 1건 제출·점수 트래킹, 컨설턴트 전환 시 계약 조항(경업금지·외부 앱) 검토 | 피클(배츄) | [IN PROGRESS] | - | 일일 제출·점수 기록 |
| T-27 | 3종 분산 전략 개선안 — GEIC S5(상승: 크립토 관련주+2배 ETF), Retro Open S1(박스권 수렴 v9→v10 분할 확대안 비교), The Leap(하락 숏) | 뮤즈(Muse) | [TODO] | `muse/quant-contest-strategies` | 전략 제안서 PR(일관성 규칙 반영) |
| T-28 | Numerai 피처 엔지니어링 개선안 4방향 — 피처 풀 확대·중립화·그룹별 Z-score·멀티 타깃 | 뮤즈(Muse) | [TODO] | `muse/numerai-features` | 실험 설계 PR |
| T-29 | 대회 제출·마감 운영 — Numerai(일 10:00)·CrunchDAO(일 12:00 UTC) 자동 제출 점검, Retro Open 01-04 접수, GEIC 12-28 준비 | 피클(배츄) | [IN PROGRESS] | - | 주간 상태 기록 |
| T-30 | Quantiacs Q26 대비 전략 초안 — 수동 종목 지정 금지 조건을 반영한 팩터 모델 | 뮤즈(Muse) | [TODO] | `muse/quantiacs-q26` | 전략 초안 PR |

> **뮤즈(Muse) 바로 붙기:** T-25, T-27, T-28, T-30

---

## G6. 정부지원사업 및 대회 수상

**현재 상태 (2026-12-19)**
- **2027 「모두의 창업」**: 예비창업패키지 통합(4,411억 원·1라운드 500만~최대 3,000만 원) — 2027년 1분기 공고 감시 중. **공고 전까지 사업자등록 보류**.
- **「AI 불씨」**: 트랙2 접수 완료 → 본선 발표 2026-12-26 · 대중투표 2026-12-30~2027-01-08 · 결선 2027-01-23.
- **LangChain Personal Agent Hackathon**: '볼트구루(VaultGuru)' 제출 완료(2026-12-21 마감) → 결과 2026-12-24 발표.
- **데이콘·DAKER 「HUMAN IN THE LOOP」**: `Pre-Submit Guard` 1차 기획서 PDF v1 전달 → 1차 마감 2027-01-04 10:00(총상금 100만 원).
- **Twilio Voice AI Hackathon**: 등록 완료 → 마감 2027-01-26 10:00 KST(총 $30,000).
- **감시 중**: Devpost Open Agentic Web Challenge(2027-01-11 마감), TradingView The Leap 새 시즌, 2027 「모두의 창업」.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-31 | 2027 「모두의 창업」 사업계획서·피치덱 구조화 — 문제·솔루션(앱 3종+판매 자동화)·시장·수익 모델·로드맵·팀. 1라운드 500만~최대 3,000만 원 기준 | 뮤즈(Muse) | [TODO] | `muse/modu-startup-deck` | 목차+슬라이드 초안 PR |
| T-32 | 신규 해커톤·지원사업 공고 분석 — Devpost Open Agentic Web Challenge(01-11), Twilio Voice AI Hackathon(01-26), 데이콘 DAKER(01-04) 요강·심사 기준·수상 확률 비교 + 주간 신규 공고 리서치 | 뮤즈(Muse) | [TODO] | `muse/contest-radar` | 공고 분석표 PR |
| T-33 | 지원사업 제출·일정 운영 — 「AI 불씨」 본선(12-26)·대중투표·결선 일정, LangChain 결과(12-24) 확인, DAKER 기획서 v2 제출 | 피클(배츄) | [IN PROGRESS] | - | 일정·결과 기록 |
| T-34 | DAKER 「Pre-Submit Guard」 기획서 리뷰 — 1차 기획서(10쪽) 심사 기준(LLM 50%·심사위원 50%) 대비 개선안 | 뮤즈(Muse) | [TODO] | `muse/daker-review` | 리뷰 코멘트 PR |
| T-35 | 「모두의 창업」 신청 자격·서류 체크리스트 — 공고 전 사업자등록 보류, 사업자등록 이력 점검, 제출서류·평가 일정 맵 | 뮤즈(Muse) | [TODO] | `muse/modu-checklist` | 체크리스트 PR |

> **뮤즈(Muse) 바로 붙기:** T-31, T-32, T-34, T-35

---

## G7. SNS 채널 성장 및 콘텐츠 자동화

**현재 상태 (2026-12-19)**
- 채널: **퓨처노트**(`@econbriefy`, 경제·미래 기술)·**살롱노트**(`@salonnote.archive`, 문화)·**블랜더**(`@whatiflab810`, 마케팅·AI)·**X**(`@econbriefy`)·`Reels-` MCP(인터뷰 클립 변환·멀티 업로더).
- 운영: 퓨처노트·살롱노트 각각 하루 2편(퓨처노트 08:00·18:30, 살롱노트 09:30·18:30) 제작·전달, X 게시, `Reels-` MCP 파이프라인 유지.
- 남은 일: 훅/카피 A/B 테스트안, 블랜더 카드뉴스 시리즈 기획, 책·앱 유입 CTA 문구 개선.
- ⚠️ 블랜더는 실사 사진·공식 화면만 쓰는 양식을 유지하고, AI 티가 나는 영상은 지양합니다. 종교적 상징 문양도 피합니다.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-36 | 퓨처노트·살롱노트 매일 2편 제작·전달 — 카드뉴스·클립 제작, 인스타그램·스레드 업로드 | 피클(배츄) | [IN PROGRESS] | - | 일일 게시 기록 |
| T-37 | X(`@econbriefy`) 게시·`Reels-` MCP 파이프라인 유지 — 공식 API 업로드, 수익 요건 점검, 오류 모니터링 | 피클(배츄) | [IN PROGRESS] | - | 파이프라인 상태 기록 |
| T-38 | 훅/카피 A/B 테스트안 — 첫 3초 후크 3~5종, 제목·캡션 변형, 측정 지표(초반 유지율·저장·공유) 설계 | 뮤즈(Muse) | [TODO] | `muse/hook-ab-tests` | A/B 테스트 플랜 PR |
| T-39 | 블랜더 카드뉴스 시리즈 기획 — 마케팅·AI 활용 주제 4~6편 시리즈 구성안(실사·공식 화면만 사용 양식 유지) | 뮤즈(Muse) | [TODO] | `muse/blender-series` | 시리즈 기획서 PR |
| T-40 | 책·앱 유입 CTA 문구 개선 — 블랜더·퓨처노트·살롱노트·X 프로필/게시물용 CTA 변형안(책 링크·구루픽·볼트가드 유입) | 뮤즈(Muse) | [TODO] | `muse/cta-copy` | CTA 문구 세트 PR |

> **뮤즈(Muse) 바로 붙기:** T-38, T-39, T-40

---

## G8. OFF · 시험 학습 앱 3종(한능검·NCS·모두의 보카) 정식 출시

**현재 상태 (2026-12-19)**
- 대상: **OFF(OFFOFF)**, **한능검 합격 트레이너**, **NCS 공기업 필기 트레이너**, **모두의 보카** — 4개 앱 모두 비공개 테스트 12명×14일 조건을 충족해 **2026-12-23경 정식 출시 오픈 예정**.
- 남은 일: Play Console 정식 출시 전환 준비·심사 대응, 스토어 등록정보/ASO 키워드·스크린샷 문구 점검, 초기 유입·수익화 동선 점검.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-41 | 정식 출시 전환 준비 — 4개 앱 Play Console 출시 트랙 생성·등록정보 최신화·심사 제출 | 피클(배츄) | [IN PROGRESS] | `pickle/play-production` | 4개 앱 출시 전환·심사 제출 기록 |
| T-42 | 심사 대응·출시 모니터링 — 심사 반려·질문 대응, 출시 상태 확인, 정책 요구사항(메모리·DEX 최적화 등) 점검 | 피클(배츄) | [TODO] | - | 심사 결과·출시 상태 기록 |
| T-43 | 스토어 등록정보·ASO 키워드·스크린샷 문구 점검 — 4개 앱 한국어 스토어 문구·키워드·스크린샷 캡션 점검, 금지 표현(순위·보장) 제거 | 뮤즈(Muse) | [TODO] | `muse/exam-app-aso` | 등록정보 점검표 PR |
| T-44 | 초기 유입·수익화 동선 점검 — 앱별 수익화 현황(광고·인앱결제 등) 확인, 첫 실행→핵심 기능→유료 전환 동선, 리뷰·평점 요청 시점 제안 | 뮤즈(Muse) | [TODO] | `muse/exam-app-funnel` | 동선 개선안 PR |

> **뮤즈(Muse) 바로 붙기:** T-43, T-44

---

## G9. MCP 제품화 및 공식 Registry 등재 트랙 (gurupick-mcp → appops-mcp → BidBrake · Reels- MCP · TalkBridge)

**현재 상태 (2026-12-19)**
- 통합 설계서 작성 완료 — 3종 비교표, MCP별 아키텍처·도구 목록(총 47개: 16+16+15)·필요 API/키·안전 게이트·수익화 모델·`3번→5번→2번` 로드맵. 여기에 **`Reels-` MCP(`interview-reels-mcp`)**가 4번째 제품화 라인업으로 합류.
- **1순위 `gurupick-mcp`**(공시·온체인·매크로 리서치 MCP): `Guru` 공개 데이터(SEC 13F 구루 83명·Overlap 60·Form 4 40인·13D/13G 80건·의회 거래·매크로) 활용. **1차 구현 완료** — 10개 도구(`list_gurus`·`get_guru_portfolio`·`get_guru_moves`·`search_ticker_gurus`·`get_insider_trades`·`get_activist_filings`·`get_macro_pulse`·`screen_conviction_picks` + `get_data_status`·`refresh_data`), `pytest` **72 passed**, `--check`·`--list-tools` 통과, 오프라인/라이브 자동 폴백(live GitHub raw → 캐시 → 내장 스냅샷). GitHub 공개 저장소 **`baebae-creator/gurupick-mcp`** 생성·푸시(+ 뮤즈 `T-54` `server.json` 반영) **완료(2026-12-19)** → 이어서 v1.0 Pro 6도구(실시간 알림·고급 스크리닝·온체인·리서치 팩) + 공식 MCP Registry 등재. 오픈코어(MIT) + 호스팅 Pro.
- **2순위 `appops-mcp`**(앱스토어 운영·ASO MCP): Google Play Developer API(리뷰·트랙·테스터·등록정보) + Play Developer Reporting API(크래시·ANR) + App Store Connect(Apple Developer 승인 후) + ASO 키워드 순위 추적. **1차 구현 완료** — 23개 도구, `pytest` **121 passed**, 통합 설계서 + 뮤즈 `T-55` ASO 키트 반영, GitHub 공개 저장소 **`baebae-creator/appops-mcp`** 생성·푸시(2026-12-19). 운영 중 6개 앱(구루픽·볼트가드·OFF·시험앱 3종)에 먼저 쓰고 1인 개발자 대상 SaaS.
- **3순위 `BidBrake`(`bidbrake-mcp`, 구 코드명 `adguard-mcp`)**(광고·ROAS 자동 관리 MCP): 네이버 검색광고·Meta Marketing API·Google Ads API 통합. ROAS 하한선 자동 OFF·고성과 예산 증액·일일 리포트 + 드라이런 기본·예산 상한 가드·승인 모드. **공개명 `BidBrake`(`bidbrake-mcp`) 확정(D-07, 2026-12-19)** — 뮤즈 `T-56` 후보 1순위 채택, 문서·태스크 표기부터 BidBrake로 통일. **v0.1 1차 구현·공개 완료(2026-12-19)** — 도구 18개, `pytest` **76 passed**, GitHub 공개 저장소 **`baebae-creator/bidbrake-mcp`** 생성·푸시(초기 커밋 `61e4a43`, topics: advertising·roas·mcp-server·python·bidbrake).
- **뮤즈 `T-54`~`T-56` 수령 완료(2026-12-19)** — `deliverables/muse_t54_t56/mcp3/`에서 확인(`t54-gurupick-listing`·`t55-appops-aso-kit`·`t56-adguard-naming`). `T-54`는 `gurupick-mcp` 공개 푸시에 반영 중, `T-55`는 `appops-mcp` 1차 입력으로 반영 중, `T-56` 1순위 BidBrake 채택.
- **`Reels-` MCP(`interview-reels-mcp`) 합류** — 기존 6종 핵심 도구(9:16 매거진 클립 변환 + YouTube·Instagram·Threads 공식 API 멀티 업로더) 기반. `baebae-creator/Reels-` 저장소는 **현재 비공개** → **`D-11` 확정(2026-12-19): 오픈코어 분리 공개(`interview-reels-mcp`)** — `T-57` **완료(2026-12-19)**: 공개 저장소 **`baebae-creator/interview-reels-mcp`** 생성·푸시(초기 커밋 `9d92bfa`, `pytest` **45 passed**) — https://github.com/baebae-creator/interview-reels-mcp. 이어서 공식 MCP Registry(`server.json`) 등재·영문 `README_EN.md` 정비·월 $5~$19 오픈코어/호스팅 SaaS 제품화를 진행(G9-B).
- **`TalkBridge`(`talkbridge-mcp`) 합류** — 판매자·영업자·컨설턴트용 X(트위터) API v2 + LINE Messaging API 세일즈 대화 MCP. **1차 구현·공개 완료(2026-12-19)** — 도구 **20개**(상태·조회 4 + 자동응답·운영 10 + 약속·캘린더·보고서 6), `pytest` **91 passed**, GitHub 공개 저장소 **`baebae-creator/talkbridge-mcp`** 생성·푸시(초기 커밋 `883f834`, topics: mcp-server·python·x-api·line-bot·sales-automation·talkbridge) — https://github.com/baebae-creator/talkbridge-mcp. `charming` 꼬시는 세일즈 톤 → 약속 성사 → `.ics`/Google Calendar 등록 → 대화 요약 보고서, 드라이런 기본(`TALKBRIDGE_ENABLE_LIVE=0`)·PII/금칙어 마스킹·에스컬레이션·루프 가드·X 일일 비용 상한·킬 스위치·랜덤 지연. **모바일 앱 `talkbridge-app`(Expo React Native + TypeScript) MVP 착수(2026-12-19)** — 초정밀 API 연결 마법사·말투 프리셋 4종·약속 목표/장소·캘린더/보고서·인박스/가드(G9-C).
- **`D-09` 가격 기준 확정(2026-12-19)**: **저가 오픈코어 Pro (월 $5~$19, Lemon Squeezy/Gumroad 라이선스 키 + 클라우드 호스팅)** — G9 Pro·호스팅 제품 공통 가격 축.
- 원칙: 기본 Dry-run, 실 API는 `*_ENABLE_LIVE=1` + `confirm=true` 둘 다 있어야만. 키·개인정보는 저장소에 절대 커밋하지 않는다.

**분업 태스크**

| ID | 태스크 | 담당 | 상태 | 브랜치/PR | 산출물·완료 기준 |
| --- | --- | --- | --- | --- | --- |
| T-45 | `gurupick-mcp` v0.1 1차 MVP — 10도구(list_gurus·get_guru_portfolio·get_guru_moves·search_ticker_gurus·get_insider_trades·get_activist_filings·get_macro_pulse·screen_conviction_picks + get_data_status·refresh_data) + pytest + zip | 피클(배츄) | [DONE] | - | ✅ 2026-12-19: 10도구·`pytest` **72 passed**·`--check` 통과·오프라인/라이브 자동 폴백·`downloads/gurupick-mcp.zip` |
| T-46 | `gurupick-mcp` v0.5 — GitHub 공개 저장소(`baebae-creator/gurupick-mcp`) 생성·푸시·`T-54` `server.json` 반영·원격 streamable-http/Bearer/healthz·무료 10도구·호출 한도·면책·Docker/OCI·PyPI | 피클(배츄) | [DONE] | `pickle/gurupick-mcp-v05` | ✅ 2026-12-19: GitHub 공개 저장소 생성·푸시(초기 커밋 `2a0276f`) + `T-54` `server.json` 반영 — https://github.com/baebae-creator/gurupick-mcp |
| T-47 | `gurupick-mcp` v1.0 Pro — 알림·실시간 공시·고급 스크리닝·온체인·리서치 팩(Pro 6도구), 라이선스 키·과금 웹훅, 공식 MCP Registry `server.json` 등재 | 피클(배츄) | [TODO] | `pickle/gurupick-mcp-v1` | Pro 도구 6종 테스트·레지스트리 등재 |
| T-48 | `appops-mcp` v0.1 — Play 서비스 계정 인증, 6개 앱 레지스트리, 리뷰 조회·답글 초안·트랙/테스터·크래시/ANR·등록정보 감사(드라이런 기본), 뮤즈 `T-55` ASO 키트 반영 | 피클(배츄) | [DONE] | `pickle/appops-mcp-v01` | ✅ 2026-12-19: 23개 도구·`pytest` **121 passed**·초기 커밋 `4eb15f8` — https://github.com/baebae-creator/appops-mcp |
| T-49 | `appops-mcp` v0.5 — 리뷰 답글 라이브 게이트+정책 린트, ASO 키워드 순위 추적(iTunes Search·Play 어댑터), 일일 운영 다이제스트 워커, GitHub 공개 | 피클(배츄) | [TODO] | `pickle/appops-mcp-v05` | 순위 스냅샷·다이제스트·답글 1건 게시 |
| T-50 | `appops-mcp` v1.0 — SaaS 멀티테넌트(BYO 자격증명 암호화)·플랜 한도·과금, 키워드 대량·일괄 답글·알림 규칙·리포트, App Store Connect 어댑터(Apple 승인 후) | 피클(배츄) | [TODO] | `pickle/appops-mcp-v1` | 테넌트 격리·구독 1회 왕복 |
| T-51 | `BidBrake`(`bidbrake-mcp`) v0.1 — 네이버 검색광고 읽기(HMAC 서명·`/ncc/*`·`/stats`), ROAS 규칙 엔진·드라이런 평가·과거 시뮬레이션·일일 리포트, 샘플 데이터 오프라인 동작 | 피클(배츄) | [DONE] | `pickle/bidbrake-mcp-v01` | ✅ 2026-12-19: 18개 도구·`pytest` **76 passed**·초기 커밋 `61e4a43` — https://github.com/baebae-creator/bidbrake-mcp |
| T-52 | `BidBrake` v0.5 — Meta Marketing API·Google Ads API 어댑터, 예산 상한 가드·쿨다운·킬 스위치·감사 로그·롤백 | 피클(배츄) | [TODO] | `pickle/bidbrake-mcp-v05` | 가드 단위 테스트·모의 HTTP |
| T-53 | `BidBrake` v1.0 — 라이브 옵트인·승인 모드·자동화 워커·웹훅 리포트, 확정 공개명(`BidBrake`·`bidbrake-mcp`)으로 SaaS 패키징·공식 MCP Registry 등재 | 피클(배츄) | [TODO] | `pickle/bidbrake-mcp-v1` | 상한 내 라이브 1건 왕복 |
| T-54 | `gurupick-mcp` 등재 문안·영문 README·`server.json` 설명 최적화(검색 키워드) | 뮤즈(Muse) | [DONE] | `muse/gurupick-mcp-listing` | ✅ 2026-12-19 수령: `deliverables/muse_t54_t56/mcp3/t54-gurupick-listing/` — `gurupick-mcp` 공개 푸시에 반영 중 |
| T-55 | 6개 앱 ASO 키워드 세트·스토어 등록정보 점검표(금지 표현 제거, appops-mcp 감사 입력용) | 뮤즈(Muse) | [DONE] | `muse/appops-aso-kit` | ✅ 2026-12-19 수령: `t55-appops-aso-kit/`(keywords.csv·점검표·금지 표현·audit 스키마) — `appops-mcp` 1차 입력으로 반영 중 |
| T-56 | `adguard-mcp` 공개 제품명·가격표·랜딩 카피 초안(AdGuard 상표 충돌 회피) | 뮤즈(Muse) | [DONE] | `muse/adguard-naming` | ✅ 2026-12-19 수령: `t56-adguard-naming/` → 1순위 **BidBrake** 채택, D-07 확정 |
| T-57 | `Reels-` MCP 공개 경량화·오픈코어 분리 — 현재 비공개인 `baebae-creator/Reels-`에서 핵심 도구(9:16 매거진 클립 변환 + YouTube·IG·Threads 멀티 업로더)만 추려 공개 저장소 후보로 분리(토큰·채널 프로필·운영 스크립트 제외) | 피클(배츄) | [DONE] | `pickle/reels-mcp-opencore` | ✅ 2026-12-19: 공개 저장소 **https://github.com/baebae-creator/interview-reels-mcp** 생성·푸시(초기 커밋 `9d92bfa`) · `pytest` **45 passed** · 공개 범위·시크릿 제외 검증 |
| T-58 | `Reels-` MCP 공식 MCP Registry 등재 — `server.json`(네임스페이스 `io.github.baebae-creator/…`) 작성, `validate`·`publish`, 패키지명 `interview-reels-mcp`·콘솔 스크립트 정합 | 피클(배츄) | [TODO] | `pickle/reels-mcp-registry` | Registry 등재 확인 |
| T-59 | `Reels-` MCP 영문 `README_EN.md` 정비 — 설치 요구사항(Python 3.10+·ffmpeg), 핵심 도구 6종, Claude Desktop 연결, YouTube·Instagram·Threads OAuth, 토큰 로컬 저장 안내 | 뮤즈(Muse) | [TODO] | `muse/reels-mcp-readme-en` | `README_EN.md` PR |
| T-60 | `Reels-` MCP 월 $5~$19 오픈코어/호스팅 SaaS 제품화(D-09 확정: 저가 오픈코어 Pro · Lemon Squeezy/Gumroad 라이선스 키 + 클라우드 호스팅) — 무료 셀프 호스팅(오픈코어) + 호스팅 Pro(월 30~60편·브랜드 1개 / 무제한·다계정), 라이선스 키·사용량 계량·결제 웹훅·랜딩 카피 | 피클(배츄) | [TODO] | `pickle/reels-mcp-saas` | 요금제·기능 게이트 테스트, 결제 1회 왕복 |
| T-61 | `talkbridge-mcp` v0.1 — X API v2 + LINE Messaging API 24시간 세일즈 자동응답·약속 성사·캘린더(.ics/Google)·대화 요약 보고서 MCP(20도구), 드라이런 기본·PII/금칙어 마스킹·에스컬레이션·루프/쿨다운 가드·X 일일 비용 상한·킬 스위치·랜덤 지연, GitHub 공개 저장소 | 피클(배츄) | [DONE] | `pickle/talkbridge-mcp-v01` | ✅ 2026-12-19: 20개 도구·`pytest` **91 passed**·초기 커밋 `883f834` — **https://github.com/baebae-creator/talkbridge-mcp** (Public, topics: mcp-server·python·x-api·line-bot·sales-automation·talkbridge) |
| T-62 | `talkbridge-app` 모바일 앱(Expo React Native + TypeScript) MVP — 초정밀 API 연결 마법사(LINE·X·LLM(Gemini/OpenAI/Claude)·Google Calendar·서버 URL), 말투 프리셋 4종(`charming`·`friendly`·`professional`·`direct`) + 랜덤 응답 속도, 약속 목표·장소, 캘린더/보고서, 인박스·가드(자동응답 ON/OFF·킬 스위치·에스컬레이션), 내장 데모/시뮬레이터 | 피클(배츄) | [IN PROGRESS] | `pickle/talkbridge-app-mvp` | ✅ 2026-12-19 착수: `/workspace/talkbridge-app` — `tsc --noEmit`·`expo export` 검증, APK 또는 `downloads/talkbridge-app.zip` 패키징 (GitHub 저장소는 MVP 후)

> **뮤즈(Muse) 바로 붙기:** T-59 (`Reels-` MCP `README_EN.md`) — T-54~T-56은 2026-12-19 수령 완료

### G9-B. `Reels-` MCP (`interview-reels-mcp`) 합류 메모

- 기존 6종 핵심 도구(9:16 매거진 클립 변환 + YouTube·Instagram·Threads 공식 API 멀티 업로더) 기반의 자체 제작 MCP. 위 G9 표의 **T-57~T-60**이 이 라인업의 제품화 태스크다.
- `baebae-creator/Reels-` 저장소는 **현재 비공개(Private)** — **D-11 확정(2026-12-19): 오픈코어 분리 공개(`interview-reels-mcp`)**. 핵심 도구만 추려 공개 저장소로 분리 **완료**(`T-57` [DONE], `9d92bfa`, `pytest 45 passed`) — https://github.com/baebae-creator/interview-reels-mcp
- 제품화 방향: 공식 MCP Registry `server.json` 등재 → 영문 `README_EN.md` 정비 → 월 **$5~$19** 오픈코어/호스팅 SaaS(무료 셀프 호스팅 + 호스팅 Pro, D-09 확정).
- ⚠️ 비공개 저장소 소스·토큰·채널 프로필은 이 공개 저장소에 옮기지 않는다.

### G9-C. `TalkBridge`(`talkbridge-mcp` + `talkbridge-app`) 합류 메모

- 판매자·영업자·컨설턴트가 X(트위터)·LINE에서 잠재고객과의 대화를 24시간 자동응답으로 이어 가고, 약속을 성사시켜 캘린더와 보고서로 정리하는 세일즈 클로징 MCP. 위 G9 표의 **T-61·T-62**가 이 라인업의 태스크다.
- **`talkbridge-mcp` v0.1 1차 구현·공개 완료(2026-12-19)** — 도구 20개(상태·조회 4 + 자동응답·운영 10 + 약속·캘린더·보고서 6), `pytest` **91 passed**, 원격 HTTP(`streamable-http`·`sse`) + Bearer + `/healthz` + LINE·X 웹훅 + Dockerfile/워커. 공개 저장소 **https://github.com/baebae-creator/talkbridge-mcp** (초기 커밋 `883f834`, topics: mcp-server·python·x-api·line-bot·sales-automation·talkbridge).
- **`talkbridge-app` 모바일 앱 착수(2026-12-19)** — Expo React Native + TypeScript MVP(`T-62` [IN PROGRESS]): 초정밀 API 연결 마법사, 말투 프리셋 4종과 랜덤 응답 속도, 약속 목표·장소, 캘린더/보고서, 인박스/가드. GitHub 저장소는 MVP 완료 후 생성.
- 원칙: 기본 Dry-run(`TALKBRIDGE_ENABLE_LIVE=0`), 실 API는 `TALKBRIDGE_ENABLE_LIVE=1` + 자격증명이 있어야만. LINE·X·Google 공식 제품 아님(상표 고지). 키·토큰·고객 정보는 저장소에 절대 커밋하지 않는다.

---

## 📋 사용자 확인·결정 필요 항목 (`User Confirmation Queue`)

아래 항목은 **임의로 진행하지 않고**, 작업 전 또는 마감 전에 프로젝트 오너에게 보고해 확인·결정을 받은 뒤 담당이 실행합니다.

| ID | 결정·확인 사항 | 현재 상태 / 마감 | 선택지 | 진행 담당 | 비고 |
| --- | --- | --- | --- | --- | --- |
| D-01 | Kling AI 정기결제 유지 vs 해지 | **2026-12-24 혜택 종료 전** | 유지 / 해지 | 프로젝트 오너 확인 → 피클(배츄) 실행 | 마감 임박 |
| D-02 | Retro Open 수렴 전략 방향 | v9(무손절) 백테스트 전 종목 마이너스 → 방향 결정 대기 · 2027-01-04 접수 전 | `v8` 보완 vs `v10` 분할 확대 | 프로젝트 오너 확인 → 피클(배츄)·뮤즈(Muse) | 일관성 규칙(하루 수익 ≤ 총수익 50%) 반영 |
| D-03 | 구루픽 `macro.json` 클라우드 갱신 403 수정 진행 여부 | 2026-12-19 06:30 첫 클라우드 갱신 결과 확인 | 진행 / 보류 | 프로젝트 오너 확인 → 피클(배츄) | T-14와 연결 |
| D-04 | X(`@econbriefy`) 매일 08:00 자동 업로드 범위 | 결정 대기 | 퓨처노트만 vs 살롱노트 포함 | 프로젝트 오너 확인 → 피클(배츄) | T-37과 연결 |
| D-05 | 살롱노트 소개 문구 4종 중 선택 / 블랜더 EP.01 피드백 | 결정 대기 | 4종 중 1개 선택 + EP.01 피드백 | 프로젝트 오너 확인 → 피클(배츄)·뮤즈(Muse) | - |
| D-06 | 스마트스토어·11번가 개인판매자 API 키 발급 완료 여부 | 발급 대기 | 발급 완료 / 진행 중 | 프로젝트 오너 → 피클(배츄) 연결 | T-02와 연결 · 키 값은 절대 커밋 금지 |
| D-07 | ✅ **확정(2026-12-19)**: `adguard-mcp` 공개 제품명 → **`BidBrake`(`bidbrake-mcp`)** (AdGuard 상표 충돌 회피, 뮤즈 T-56 후보 1순위) | 확정 완료 | **BidBrake** 채택 | 피클(배츄) 반영 완료 | T-51~T-53·T-56과 연결 |
| D-08 | 광고 계정·API 키 연결 — 네이버 검색광고 API 라이선스, Meta 광고계정·앱, Google Ads 개발자 토큰 | 발급·승인 대기 | 발급 완료 / 보류 | 프로젝트 오너 → 피클(배츄) 연결 | T-52·T-53과 연결 · 키 값은 절대 커밋 금지 |
| D-09 | ✅ **확정(2026-12-19)**: 호스팅 Pro 가격·결제 수단(MoR) → **저가 오픈코어 Pro (월 $5~$19, Lemon Squeezy/Gumroad 라이선스 키 + 클라우드 호스팅)** | 확정 완료 | **저가 오픈코어 Pro (월 $5~$19)** 채택 | 피클(배츄) 반영 완료 | T-47·T-53·T-60·T-62 등 G9 Pro·호스팅 제품 공통 가격 기준 |
| D-10 | Play 서비스 계정 생성·권한 부여(프로젝트 오너 작업) | 발급 대기 | 진행 / 보류 | 프로젝트 오너 → 피클(배츄) 연결 | T-48과 연결 · 자격증명 JSON 커밋 금지 |
| D-11 | ✅ **확정(2026-12-19)**: `Reels-` MCP 공개 경량화·오픈코어 분리 범위 → **오픈코어 분리 공개**(`interview-reels-mcp`, 핵심 도구만) | 확정 완료 | **오픈코어 분리 공개** 채택 | 피클(배츄) 반영 완료 · `T-57` [DONE] | T-57·T-58·T-60과 연결 · 비공개 소스·토큰·채널 프로필 유출 금지 |

- 결정이 나면 해당 행의 상태를 갱신하고, 연결된 태스크의 담당이 바로 착수합니다.
- 공개 저장소이므로 결정 내용에는 개인정보·키 값을 적지 않습니다.

---

## 새 항목 추가 형식

```md
| T-63 | 과제 이름 | 뮤즈(Muse) | [TODO] | muse/task-63 | 산출물·완료 기준 |
| D-12 | 결정·확인 사항 | 상태/마감 | 선택지 | 프로젝트 오너 확인 → 담당 | 비고 |
```

- 담당은 `뮤즈(Muse)` / `피클(배츄)` / `공통` 중 하나로 적습니다.
- 작업을 시작하면 상태를 `[IN PROGRESS]`로, PR을 열면 브랜치/PR 칸에 브랜치명·PR 번호를 적습니다.
- 완료되면 `[DONE]`으로 바꾸고 한 줄 결과를 남깁니다.
