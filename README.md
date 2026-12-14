# 우동큐 (udongq-platform)

> **우리동네 스마트 상권 플랫폼 — 통합 개발 및 공동작업 저장소**
> 더한류주식회사 소유 비공개 저장소 (Private)

---

## 1. 서비스 개요

우동큐는 동네 상권(골목상권·전통시장·지역 점포)을 지도 위에서 찾고, 소개하고, 주문·결제까지 이어지게 하는 **로컬 상권 통합 플랫폼**입니다.

| 구분 | 내용 |
| --- | --- |
| 서비스명 | 우동큐 (우리동네 스마트 상권) |
| 운영사 | 더한류주식회사 |
| 대표자 | 권재진 |
| 사업자등록번호 | 436-86-02045 |
| 통신판매업 신고 | 제2026-서울성동-1857호 |
| 주소 | 서울특별시 성동구 무학로2길 32 J&J빌딩 4층 (도선동) |
| 전화 | 02-2291-8345 |
| 이메일 | jjkwon0191@gmail.com |
| 현재 운영 주소 | https://udongq.frilledcucumber4.chatgpt.site |

### 핵심 기능 영역

1. **상권 지도 검색** — 위치 기반으로 동네 점포를 찾고, 반경·카테고리·상호명으로 검색
2. **점포 소개 페이지** — 사장님이 직접 채울 수 있는 점포 정보(사진·메뉴·영업시간·위치)
3. **소비자 서비스** — 찜, 리뷰, QR 접속, 주문
4. **소상공인 관리(파트너)** — 점포·상품·주문·정산 관리
5. **본사 관리자(admin)** — 회원·입점·정산·공지 통합 관리
6. **정부사업 성과관리(report)** — 상권·점포 도입 실적, 운영 실적, 성과지표 산출
7. **AI 음성·추천** — 음성으로 상권을 묻고 답을 지도에서 확인

---

## 2. 현재 시스템 구성 요약

현재 서비스는 **ChatGPT Sites + Cloudflare Workers** 기반으로 운영 중이며, 이 저장소는 그 소스를 회사 자산으로 관리하기 위한 공동작업 저장소입니다.

| 항목 | 현재 적용 방식 |
| --- | --- |
| 호스팅 | ChatGPT Sites |
| 서버 인프라 | Cloudflare Workers |
| 프론트엔드 | HTML · CSS · JavaScript |
| 백엔드 | JavaScript 서버리스 API |
| 데이터베이스 | Cloudflare D1 연동 작업 중 |
| 소스코드 관리 | ChatGPT Sites 전용 Git 저장소 |
| 결제 | 토스페이먼츠 테스트 결제 연동 완료 (PG 입점 심사 진행 중, MID `cfrillgxas`) |
| 보안 | HTTPS 적용 |
| 도메인 | ChatGPT 제공 기본 도메인 (자체 도메인 미연결) |
| GitHub 연동 | **본 저장소로 신규 개설 (2026-12-14)** |

### 목표 아키텍처 (전환 방향)

| 구분 | 추천 솔루션 | 역할 |
| --- | --- | --- |
| 소스코드 관리 | GitHub Organization (`thehallyu`) | 회사 소유권·공동개발 |
| 홈페이지·서비스 | Cloudflare Workers | 빠른 화면 제공·서버 처리 |
| 데이터베이스 | PostgreSQL · Supabase 서울 리전 | 회원·점포·주문·정산 |
| 이미지·파일 | Cloudflare R2 | 상품 사진·영상·문서 |
| 캐시 | Cloudflare CDN | 접속 속도 개선 |
| 회원인증 | 카카오 · 구글 · 이메일 | 간편 회원가입 |
| 국내 지도 | 네이버 지도 API | 상권·점포 검색 |
| 해외 이용자 | Google Maps | 다국어 위치 검색 |
| 결제 | 토스페이먼츠 | 결제·취소·환불·정산 |
| 자동 배포 | GitHub Actions | 테스트·배포 자동화 |
| 장애 관리 | Sentry | 오류 감지 및 추적 |

> 상세 설계는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) 를 참고하십시오.

---

## 3. 디렉터리 구조 (모노레포)

초기에는 하나의 저장소에서 모든 서비스를 관리하고, 이용자가 늘어나면 필요한 영역만 분리합니다.

```
thehallyu/
└── udongq-platform/            # 이 저장소 (Private)
    ├── apps/
    │   ├── web/                # 대표 홈페이지 (udongq.com)
    │   ├── customer/           # 소비자 서비스 (shop.udongq.com)
    │   ├── merchant/           # 소상공인 관리 (partner.udongq.com)
    │   ├── market/             # 상인회 관리
    │   ├── admin/              # 본사 관리자 (admin.udongq.com)
    │   └── government/         # 정부사업 성과관리 (report.udongq.com)
    ├── services/
    │   ├── auth/               # 회원가입·인증
    │   ├── store/              # 점포 관리
    │   ├── map/                # 지도·위치 검색
    │   ├── order/              # 주문 관리
    │   ├── payment/            # 결제·환불
    │   ├── settlement/         # 정산
    │   ├── ai/                 # AI 음성·추천
    │   └── analytics/          # 통계·성과분석
    ├── packages/
    │   ├── ui/                 # 공통 디자인
    │   ├── database/           # 데이터베이스
    │   ├── security/           # 공통 보안
    │   └── translations/       # 다국어
    ├── docs/                   # 공동작업 문서
    │   └── government/         # 정부사업 대응 자료
    ├── tests/                  # 자동 테스트
    ├── .github/                # 자동 배포·검토
    ├── AGENTS.md
    └── README.md
```

> 현재 이 저장소에는 **문서 체계(13종 MD + `docs/government/`)** 가 먼저 들어가 있습니다.
> 소스코드 이관(2단계)이 끝나면 위 구조대로 코드가 채워집니다.

---

## 4. 문서 지도 (13종)

| 문서 | 위치 | 관리 내용 |
| --- | --- | --- |
| [README.md](README.md) | 루트 | 전체 서비스 및 개발 환경 (이 문서) |
| [AGENTS.md](AGENTS.md) | 루트 | AI·직원 공동개발 규칙 |
| [ROADMAP.md](ROADMAP.md) | 루트 | 개발 로드맵 |
| [TODO.md](TODO.md) | 루트 | 미완료 작업 |
| [CHANGELOG.md](CHANGELOG.md) | 루트 | 변경 및 개발 이력 |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | `docs/` | 시스템 구조 |
| [DATABASE.md](docs/DATABASE.md) | `docs/` | 데이터베이스 설계 |
| [API.md](docs/API.md) | `docs/` | 서버 연동 규격·도메인 운영 |
| [DESIGN.md](docs/DESIGN.md) | `docs/` | 디자인 통일 기준 |
| [PAYMENT.md](docs/PAYMENT.md) | `docs/` | 결제·정산 정책 |
| [GOVERNMENT.md](docs/GOVERNMENT.md) | `docs/` | 정부사업 요건 및 증빙 |
| [SECURITY.md](docs/SECURITY.md) | `docs/` | 보안·개인정보 관리 |
| [DEPLOY.md](docs/DEPLOY.md) | `docs/` | 배포·복구 방법 |
| [docs/government/README.md](docs/government/README.md) | `docs/government/` | 정부사업 증빙 폴더 안내 |

---

## 5. 담당자 역할 분담

| 담당 | 업무 | GitHub 권한 |
| --- | --- | --- |
| 권재진 대표 | 총괄 기획·사업 방향·최종 승인 | Organization Owner |
| 기술 책임자 | 서버·회원가입·결제, 개발·배포 관리 | Maintain / Admin |
| 개발 직원 | 기능 개발, 소스 수정 및 변경 요청 | Write (브랜치 단위) |
| 디자인 담당 | 홈페이지·UI/UX, 디자인 작업 및 변경 요청 | Write (`packages/ui` 중심) |
| 콘텐츠 담당 | 상권·점포·상품 등록 (관리자 화면) | 저장소 접근 없이 admin 화면 사용 |
| 정부사업 담당 | 사업계획서·심사 요건·성과관리 | Read + `docs/government/` 편집 |
| 외주 개발자 | 지정 모듈 개발 | 기간제 Write (해당 브랜치/폴더) |

> 권한 원칙과 외주 인력 관리 세부 기준은 [docs/SECURITY.md](docs/SECURITY.md) 를 따릅니다.

---

## 6. 시작 가이드

### 6.1 저장소 받기

```bash
git clone https://github.com/thehallyu/udongq-platform.git
cd udongq-platform
```

### 6.2 작업 시작 전 (필수)

1. [AGENTS.md](AGENTS.md) 를 읽고 브랜치 이름·커밋 규칙을 확인합니다.
2. [TODO.md](TODO.md) 에서 현재 진행 중인 작업과 중복되지 않는지 확인합니다.
3. 새 작업은 `feature/<이슈번호>-<요약>` 브랜치에서 시작합니다.

```bash
git switch -c feature/12-map-speed
```

### 6.3 작업 후

```bash
git add .
git commit -m "feat(map): 현재 화면 범위만 조회하도록 변경"
git push -u origin feature/12-map-speed
```

- `main` 에 직접 push 하지 않습니다. (브랜치 보호)
- 작업 내용이 구조·정책을 바꾸면 **같은 커밋에서 관련 MD 문서도 갱신**합니다.

### 6.4 운영 사이트

| 환경 | 주소 |
| --- | --- |
| 실서비스(현행) | https://udongq.frilledcucumber4.chatgpt.site |
| 목표 대표 도메인 | https://udongq.com (미연결) |
| 테스트(목표) | https://test.udongq.com |

---

## 7. 현재 버전

| 버전 | 상태 | 내용 |
| --- | --- | --- |
| v0.80 | 배포 확인 | 지도·상권 검색 기본 기능 운영 |
| v0.81 | 저장 완료 | 회원가입·데이터베이스 개발 내용 반영 |
| 저장소 | 2026-12-14 개설 | 문서 체계 13종 + `docs/government/` 구축 |

자세한 이력은 [CHANGELOG.md](CHANGELOG.md) 를 참고하십시오.

---

## 8. 문의

- 사업·계약: 더한류주식회사 대표 권재진 (02-2291-8345, jjkwon0191@gmail.com)
- 기술·저장소: 기술 책임자 (추후 지정)
- 정부사업: 정부사업 담당 (추후 지정)

© 더한류주식회사. 이 저장소는 비공개이며 무단 복제·배포를 금합니다.
