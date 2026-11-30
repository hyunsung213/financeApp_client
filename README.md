# finance_client

<!-- portfolio:features:start -->
## 월릿(financeApp) — 수기 입력 중심 가계부 앱

> 월급 비율 예산으로 오늘 쓸 수 있는 금액을 계산하고 거래·리포트·청년정책을 함께 보여 주는 가계부 앱임

20\~30대가 직접 입력하는 거래를 단일 원천으로 삼아 홈, 캘린더, 리포트가 같은 확정 거래를 다시 계산하는 가계부 앱이다. 월급(정기 수입)을 지출 대분류·저축·투자에 비율로 나누고, 다음 수입일까지 남은 날수로 오늘 권장 소비액을 구한다. 청년정책 공공 API를 서버가 동기화해 나이·지역별 추천과 캘린더 마감 알림을 제공하고, Android 금융앱 알림을 읽어 카드 승인 거래를 자동 등록한다. Flutter 앱과 Node.js(Express) REST API 서버를 팀으로 나눠 개발했다.

- **기간:** 2026.08.16 – 2026.10.09
- **형태:** 팀 프로젝트
- **내 역할:** Flutter 클라이언트 초기 구축·목업 기반 화면 개편, 백엔드 청년정책 동기화·AI 카드 문구·카테고리 커스터마이징·비율 예산 주기 모델 담당. 커밋 14/75(백엔드 10/30, 클라이언트 4/45, 전체 브랜치 기준)
- **진행 상태:** 동작하는 프로토타입
- **저장소:** [financeApp_client](https://github.com/hyunsung213/financeApp_client) (앱) · [financeApp_backend](https://github.com/hyunsung213/financeApp_backend) (백엔드)
- **이 저장소:** 앱

### 주요 기능

#### 예산 · 홈

- **비율 기반 월급 예산** — 월급을 지출 대분류 10개·저축·투자 12개 항목에 비율(합계 100%)로 배분하고 항목별 금액을 계산한다. 설정 화면에서 비율을 조정하면 합계 진행률과 미리보기를 보여 준다.
- **오늘 쓸 수 있는 돈** — 고정지출·저축·투자를 뺀 사용가능 예산에서 확정 지출(환불 반영)을 빼고 다음 수입일까지 남은 날수로 나눠 오늘 권장 소비액과 남은 금액, 소비 속도를 홈에 보여 준다. 수치는 단위 테스트로 검증한다.
- **급여 주기 자동 전환** — 실제 급여 수입이 들어오면 새 예산 주기를 만들고, 추가 수입은 현재 주기 비율대로 예산에 더한다. 미래 날짜 수입은 보류하며 사용자당 활성 주기를 1개로 제한한다.
- **최근 아쉬운 소비** — 소비 평가(좋음·보통·아쉬움)가 아쉬움인 최근 거래를 홈에 모아 보여 주고 홈 화면 설정에서 섹션 표시를 켜고 끌 수 있다.

#### 거래 입력 · 카테고리

- **수기 거래 입력** — 지출·수입·저축·투자 거래를 금액, 날짜, 상호, 메모, 카테고리, 소비 평가와 함께 직접 입력하고 수정·삭제한다. 저장하면 성공 오버레이를 띄운다.
- **환불·정산 반영** — 거래에 환불·정산·K-Pass 환급액을 누적 등록해 순지출만 예산과 리포트에 반영한다.
- **카테고리 트리·커스텀** — 시스템 대분류·중분류 트리를 쓰고 사용자가 카테고리를 추가·수정·비활성화하거나 시스템 카테고리를 사용자별로 덮어쓴다. 앱에서는 카테고리 관리·편집 화면을 제공한다.
- **고정지출 관리** — 고정지출을 등록하면 납부 예정(occurrence)이 만들어지고, 실제 거래와 연결해 납부 처리한다. 고정지출 거래는 사용가능 예산에서 이중 차감하지 않는다.

#### 자동 수집

- **금융 알림 자동 등록** — Android 알림 리스너가 허용 목록의 카드·은행·간편결제 앱 알림을 수집해 서버로 보낸다. 서버는 승인·취소·이체 등 유형, 금액, 가맹점을 정규식으로 파싱하고 가맹점 키워드로 카테고리를 추정해 카드 승인 거래를 만든다. 신뢰도가 높으면 확정, 낮으면 검토 대기로 둔다.
- **중복 알림 방지** — 알림마다 이벤트 ID를 만들고 사용자별 유니크 제약으로 같은 알림이 두 번 들어와도 거래를 한 번만 만든다.

#### 캘린더 · 리포트

- **소비 캘린더** — 날짜별 지출 사용률을 그라데이션 게이지 링으로 보여 주고 날짜를 누르면 그날 거래 목록과 추가 입력이 열린다. 저장해 둔 정책 마감일 배지도 함께 표시한다.
- **월간 리포트** — 수입·지출·저축·투자 요약, 일별 지출 추이, 카테고리별 비율을 차트(fl_chart)로 보여 주고 전월 대비 변화, 최다 지출 카테고리·날짜·주차를 인사이트로 계산한다. 월 선택 시트와 카테고리별 상세, 주차·월별 비교 화면이 있다.
- **대분류별 예산 현황** — 대분류마다 계획 금액, 사용 금액, 잔액, 사용률을 계산하고 예산을 넘긴 항목에 초과 배지를 붙인다.

#### 청년정책

- **정책 자동 동기화** — 온통청년 청년정책 API를 서버가 매일 오후 6시(KST)에 node-cron으로 전체 동기화한다. 일시 오류는 재시도하고 긴 URL·대량 적재는 나눠 저장한다.
- **AI 정책 카드 문구** — 새로 들어온 정책에만 Gemini로 카드용 요약 문구를 만들고 키가 없거나 실패하면 원문 기반 문구로 대신한다. 원문 해시가 같으면 재사용한다.
- **맞춤 추천·검색** — 프로필에 저장한 나이와 거주지역으로 맞는 정책을 추천하고, 카테고리·키워드로 전체 정책을 검색한다. 앱은 추천·전체·관심 목록과 상세 화면을 둔다.
- **관심·캘린더 등록** — 정책을 관심 목록에 담고 신청 마감일을 소비 캘린더에 등록하면 D-day 배지로 보여 준다.

#### 계정 · 설정 · 인프라

- **Supabase 인증** — 이메일 가입·로그인·비밀번호 찾기·이메일 인증을 Supabase Auth로 처리하고 앱이 액세스 토큰을 서버에 보낸다. 서버는 토큰으로 사용자를 확인하며 클라이언트가 보낸 userId는 쓰지 않는다. 처음 사용자는 온보딩에서 수입과 예산을 설정한다.
- **생체 앱 잠금** — 설정에서 앱 잠금을 켜면 기기 생체·화면잠금 인증(local_auth)을 통과해야 앱이 열린다.
- **표시 설정** — 다크 모드, 금액 표시(정확·간단), 홈 섹션 표시, 알림 권한 안내 설정을 둔다.
- **웹 데모 모드** — DEMO_MODE로 빌드하면 Dio 어댑터가 서버 응답을 브라우저 안에서 흉내 내 샘플 데이터로 모든 화면을 서버 없이 확인할 수 있다.
- **DB 접근 제어** — Supabase 마이그레이션으로 행 수준 보안 정책과 최소 권한, 카테고리 인덱스를 적용하고 운영에서는 DB TLS 인증서 검증을 요구한다.

### 구조

- 앱: Flutter(Dart 3) + Riverpod 3 + go_router, Dio로 서버 호출, fl_chart·table_calendar로 차트·달력 — 홈·캘린더·리포트·정책·마이 5탭
- Android 네이티브: Kotlin NotificationListenerService와 Room 저장소로 금융앱 알림을 수집해 MethodChannel·EventChannel로 Flutter에 전달
- 백엔드: Node.js + Express 5 + TypeScript, Zod 검증, Sequelize 6 — 거래·예산·리포트·정책·카테고리·고정지출·알림 라우터
- DB·인증: Supabase PostgreSQL(모델 13종, 마이그레이션 SQL)과 Supabase Auth JWT
- 외부 API: 온통청년 청년정책 API, Google Gemini(카드 문구 생성)
- 테스트: 서버 Jest 8개 파일, 앱 flutter_test 위젯·단위 테스트

### 기술 스택

`Flutter` · `Dart` · `Riverpod` · `go_router` · `Dio` · `Kotlin` · `Node.js` · `TypeScript` · `Express` · `Sequelize` · `PostgreSQL` · `Supabase` · `Zod` · `Jest` · `Gemini API`

<!-- portfolio:features:end -->


A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
