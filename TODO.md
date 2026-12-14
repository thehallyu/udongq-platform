# TODO.md — 미완료·진행 중 작업

갱신일: 2026-12-14
규칙: 완료한 항목은 `[x]` 로 바꾸고 날짜를 적은 뒤, 사용자에게 보이는 변경은 [CHANGELOG.md](CHANGELOG.md) 에도 기록합니다.
상세 논의는 GitHub Issue 로, 이 파일은 **사람이 한눈에 보는 요약**입니다.

---

## A. 최우선 (이번 달)

- [ ] **토스페이먼츠 PG 입점 심사 완료 확인** — 신청 상태·보완 요청 여부 확인 (MID `cfrillgxas`, 테스트 결제 연동 완료 상태)
- [ ] **라이브 키 전환** — 심사 승인 후 시크릿 키를 Workers Secret 으로 교체, 실결제 1건 검증 후 테스트 키로 되돌리지 않도록 환경 분리 ([docs/PAYMENT.md](docs/PAYMENT.md))
- [ ] **기존 소스·개발 이력 백업** — ChatGPT Sites 전용 저장소의 현행 소스(v0.80 배포 / v0.81 저장분)를 이 저장소로 이관 ([ROADMAP.md](ROADMAP.md) 2단계)
- [ ] **`main` 브랜치 보호 규칙 적용** — 직접 push 금지, PR 승인 1인, 상태 검사 통과 필요
- [ ] **비밀키 점검** — 이관 소스에 키·개인정보 포함 여부 확인, 발견 시 폐기·재발급 ([docs/SECURITY.md](docs/SECURITY.md))

## B. 지도·속도 (가장 중요)

- [ ] **지도 데이터 20만 건 / 13MB 구조 개선** — 전국 데이터 일괄 로딩 제거, 현재 지도 범위만 조회
  - [ ] 데이터 분할 단위 결정 (시군구 / 격자 / 반경)
  - [ ] 타일 또는 범위 API 설계 → [docs/API.md](docs/API.md) 반영
  - [ ] 초기 지도 2초 이내 실측
- [ ] **상호·위치 검색 인덱스** — 서버 응답 300ms 이내 목표
- [ ] **이미지 최적화** — WebP/AVIF, 자동 리사이징, R2 업로드 파이프라인
- [ ] **QR 접속 경량 페이지** — 1.5초 이내
- [ ] **AI 음성 UX 정리** — 마이크 표시·시작/종료음·발화 종료 후 검색 지연 최소화 (사용자 지적 사항)

## C. 데이터베이스

- [ ] **D1 현황 정리** — 현재 테이블·데이터량·제약 확인 → [docs/DATABASE.md](docs/DATABASE.md)
- [ ] **D1 → PostgreSQL(Supabase 서울) 전환 검토** — 전환 기준(데이터량·동시성·정산 필요성) 문서화 후 결정
- [ ] **백업 자동화** — 일 1회 + 복구 리허설 1회
- [ ] **마이그레이션 도구·절차 확정** — 스키마 변경은 PR + 리뷰 필수

## D. 회원·입점

- [ ] **회원가입 완성** (v0.81 개발분 검증) — 카카오·구글·이메일 인증
- [ ] **개인정보 동의·보관·파기** 화면 및 정책 반영
- [ ] **점포 입점 신청·승인** 흐름 (partner → admin)
- [ ] **사업자 정보 검증** — 사업자등록번호 확인 절차(수동/외부 API) 결정

## E. 도메인·인프라

- [ ] **`udongq.com` 도메인 취득·DNS 정리** (Cloudflare) — 아래 레코드 구성
  - [ ] `udongq.com` A 레코드, `www` CNAME
  - [ ] `map` / `shop` / `partner` / `admin` / `report` / `api` / `test` 서브도메인
  - [ ] 메일: MX(`smtp.google.com`), SPF(`v=spf1 include:_spf.google.com ~all`), DKIM(`google._domainkey`), DMARC(`v=DMARC1; p=none; rua=mailto:dmarc@udongq.com`)
  - [ ] Google 사이트 소유 확인 TXT
- [ ] **테스트·운영 환경 분리** — `test.udongq.com` 자동 배포 경로
- [ ] **GitHub Actions** — 테스트·빌드·배포 워크플로 작성 (`.github/workflows/`)
- [ ] **Sentry 연동** — 오류 수집·알림 채널

## F. 정부사업

- [ ] **1순위 공고 선정** — 공고문 원문을 `docs/government/notices/` 에 보관
- [ ] **평가항목별 대응표 작성** — 공고 평가표 ↔ 구현 기능 매핑 (미구현 항목 명시)
- [ ] **기능 구현 현황 표 최신화** — 배포 버전 기준
- [ ] **개발 참여·작업 이력 자동 산출** — GitHub 커밋/PR 기록 기반
- [ ] **성능·운영 실적 측정 체계** — 측정 주기·지표 정의

## G. 문서

- [ ] API 규격 확정 시 [docs/API.md](docs/API.md) 실제 엔드포인트로 교체 (현재는 설계안)
- [ ] 디자인 토큰·컴포넌트 목록 [docs/DESIGN.md](docs/DESIGN.md) 채우기
- [ ] 결제 정책(수수료·정산 주기·환불 기준) 확정 후 [docs/PAYMENT.md](docs/PAYMENT.md) 갱신
- [ ] 외주 개발자 접근 승인 절차 문서화 ([docs/SECURITY.md](docs/SECURITY.md))

---

## 보류·확인 필요

- [ ] ChatGPT Sites 호스팅에서 Cloudflare 직접 배포로 이전할 시점 (로그인·호스팅 전용 기능 의존)
- [ ] 상인회(market) 앱 필요 범위 확정
- [ ] 다국어 지원 1차 언어 (영어·일본어·중국어 우선순위)

---

## 최근 완료

- [x] 2026-12-14 GitHub 조직 `thehallyu` 개설 (무료 플랜)
- [x] 2026-12-14 비공개 저장소 `udongq-platform` 개설 및 설명 등록
- [x] 2026-12-14 문서 체계 13종 + `docs/government/` 업로드
