# CHANGELOG.md — 변경 및 개발 이력

형식: [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 기반, 버전은 서비스 배포 단위(`v0.xx`)로 기록합니다.
날짜는 한국 표준시(KST) 기준입니다.

---

## [Unreleased]

### Added
- 공동작업 문서 체계 정비 중 (API 규격 확정, 디자인 토큰 목록)

### Changed
- (예정) 지도 조회를 현재 화면 범위 단위로 전환 — 목표: 초기 지도 2초 이내

---

## [저장소] 2026-12-14 — GitHub 공동작업 저장소 개설

### Added
- **GitHub 조직 `thehallyu` 개설** (무료 플랜, 개인 계정 `jjkwon0191-maker` 소유)
- **비공개 저장소 `thehallyu/udongq-platform` 생성**
  - 설명: 우동큐(우리동네 스마트 상권) 플랫폼 통합 개발 및 공동작업 저장소
  - 공개 범위: **Private**
- 문서 13종 업로드
  - `README.md`, `AGENTS.md`, `ROADMAP.md`, `TODO.md`, `CHANGELOG.md` (루트)
  - `docs/ARCHITECTURE.md`, `docs/DATABASE.md`, `docs/API.md`, `docs/DESIGN.md`, `docs/PAYMENT.md`, `docs/GOVERNMENT.md`, `docs/SECURITY.md`, `docs/DEPLOY.md`
- `docs/government/` 증빙 폴더 구조 생성
  - `README.md` + 10개 항목: 공고문(`notices`), 평가항목 대응표(`evaluation`), 기술개발 명세서(`tech-spec`), 기능 구현 현황(`feature-status`), 개발 참여·작업 이력(`contribution-log`), 성능 테스트 결과(`performance`), 개인정보 보호 점검(`privacy-check`), 실제 서비스 운영 실적(`operation-record`), 상권·점포 도입 실적(`store-record`), 성과보고서(`outcome-report`)
- `.gitignore` 추가 (환경변수·빌드 산출물·덤프 제외)

### Notes
- 이 시점의 코드는 아직 ChatGPT Sites 전용 저장소에 있으며, 소스 이관은 [ROADMAP.md](ROADMAP.md) 2단계로 진행합니다.
- 저장소는 문서만 있는 상태이며, 코드 이관 후 CI(GitHub Actions)와 Sentry 연동을 붙입니다.

---

## [v0.81] — 2026-12 (저장 완료, 배포 전)

### Added
- **회원가입** 기능 개발분 저장
- **데이터베이스** 연동 개발분 저장 (Cloudflare D1)

### Notes
- v0.80 이 공개 운영 버전이며, v0.81 은 저장된 상태로 검증 후 배포 예정입니다.
- ChatGPT Sites 전용 저장소에 버전으로 보관되어 있습니다.

---

## [v0.80] — 2026-12 (배포 확인)

### Added
- 지도 기반 상권·점포 검색 기본 기능 운영
- 위치 기반 조회, 카테고리·검색 반경 필터, 지도/위성 전환, 로드뷰 진입
- 토스페이먼츠 **테스트 결제** 연동 (테스트 키)
- HTTPS 적용

### Notes
- PG 입점 심사 진행 중 (MID `cfrillgxas`).
- 운영 주소: https://udongq.frilledcucumber4.chatgpt.site

---

## [v0.80 이전] — 초기 구축

### Added
- 서비스 기획 및 상권 데이터 확보 (지도 데이터 약 20만 건, 약 13MB 규모 파일)
- 홈페이지·지도 화면 프로토타입
- ChatGPT Sites 기반 배포 파이프라인 구성 (개발 → 테스트 → Git 저장 → 버전 생성 → Cloudflare 배포 → 공개 반영)

---

## 기록 규칙

1. 배포할 때마다 `[v0.xx]` 항목을 새로 만들고 날짜를 적습니다.
2. 분류: `Added`(추가) · `Changed`(변경) · `Fixed`(수정) · `Removed`(삭제) · `Security`(보안) · `Docs`(문서)
3. 결제·정산·개인정보 관련 변경은 `Security` 또는 별도 표시로 강조합니다.
4. 정부사업 증빙이 필요한 변경은 커밋 해시와 PR 번호를 함께 적습니다.
