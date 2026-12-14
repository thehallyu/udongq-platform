# API.md — 서버 연동 규격 및 도메인 운영 구조

기준일: 2026-12-14
문서 상태: **설계안**. 실제 엔드포인트·필드명은 코드 이관 후 확정하며, 확정 시 이 문서를 단일 기준으로 삼습니다.

---

## 1. 도메인 운영 구조

| 주소 | 서비스 | 대상 |
| --- | --- | --- |
| `udongq.com` | 대표 홈페이지 | 전체(소개·검색 진입) |
| `map.udongq.com` | 지도 찾기 | 소비자 |
| `shop.udongq.com` | 소비자·점포 서비스 (주문·결제) | 소비자 |
| `partner.udongq.com` | 소상공인 관리 | 점포 사장님 |
| `admin.udongq.com` | 본사 관리자 | 더한류 운영팀 |
| `report.udongq.com` | 정부사업 성과관리 | 정부사업 담당·심사 대응 |
| `api.udongq.com` | 백엔드 API | 모든 프론트엔드 |
| `test.udongq.com` | 개발·검증 사이트 | 개발자·검토자 |

### 1.1 DNS 구성 (Cloudflare)

| 레코드 | 타입 | 값(설계) | 비고 |
| --- | --- | --- | --- |
| `udongq.com` | A | Workers/호스팅 지정 IP | 프록시 사용 |
| `www` | CNAME | `udongq.com` | 프록시 |
| `map` | CNAME | `map.udongq.com`(Workers 라우트) | 프록시 |
| `shop` | CNAME | `shop.udongq.com` | 프록시 |
| `partner` | CNAME | `partner.udongq.com` | 프록시 |
| `admin` | CNAME | `admin.udongq.com` | 프록시 + 접근 제한(IP 허용목록·2차 인증) |
| `report` | CNAME | `report.udongq.com` | 프록시 + 접근 제한 |
| `api` | CNAME | `api.udongq.com` | 프록시, CORS 허용 도메인 명시 |
| `test` | CNAME | `test.udongq.com` | 프록시, 검색엔진 차단(noindex) |
| `@` | MX | `smtp.google.com` (우선순위 1) | Google Workspace 메일 |
| `@` | TXT | `v=spf1 include:_spf.google.com ~all` | SPF |
| `google._domainkey` | TXT | `v=DKIM1; k=rsa; p=...` | DKIM (전체 값은 Cloudflare 레코드 참조) |
| `_dmarc` | TXT | `v=DMARC1; p=none; rua=mailto:dmarc@udongq.com` | DMARC (모니터링 후 `p=quarantine` 상향) |

> 서브도메인 CNAME 값은 호스팅 방식(Workers 라우트 vs 별도 호스트)이 확정되면 최종 지정합니다(**확인 필요**).

---

## 2. 공통 규격

| 항목 | 규칙 |
| --- | --- |
| Base URL | `https://api.udongq.com/v1` |
| 인증 | `Authorization: Bearer <access_token>` (관리자·점포는 세션 쿠키 병행 검토) |
| 형식 | JSON, UTF-8 |
| 시각 | ISO 8601 UTC (`2026-12-14T08:00:00Z`), 화면에서 KST 변환 |
| 금액 | 정수(원) |
| 페이지네이션 | `?cursor=<opaque>&limit=20` (최대 100), 응답 `{ "next_cursor": "..." }` |
| 오류 형식 | `{ "error": { "code": "STORE_NOT_FOUND", "message": "점포를 찾을 수 없습니다.", "request_id": "..." } }` |
| 요청 ID | 모든 응답 헤더 `X-Request-Id` (로그 추적용) |
| 버전 | 경로 버전(`/v1`). 하위 호환 깨질 때 `/v2` 신설 |
| 멱등성 | 결제·주문 생성은 `Idempotency-Key` 헤더 필수 |

### 2.1 상태 코드

| 코드 | 의미 |
| --- | --- |
| 200 / 201 | 성공 / 생성됨 |
| 400 | 요청 형식 오류 |
| 401 | 인증 필요·토큰 만료 |
| 403 | 권한 없음 |
| 404 | 대상 없음 |
| 409 | 상태 충돌(중복 주문, 이미 취소됨) |
| 422 | 검증 실패(필드 오류 목록 포함) |
| 429 | 요청 한도 초과 |
| 500 / 502 / 503 | 서버 오류 / 외부 연동 오류 / 점검 |

---

## 3. 엔드포인트 (설계안)

### 3.1 인증

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/auth/kakao` | 카카오 인가코드 → 세션 발급 |
| POST | `/auth/google` | 구글 ID 토큰 검증 → 세션 발급 |
| POST | `/auth/email/request` | 인증번호·매직링크 발송 |
| POST | `/auth/email/verify` | 코드 검증 → 세션 발급 |
| POST | `/auth/refresh` | 액세스 토큰 재발급 |
| POST | `/auth/logout` | 세션 종료 |
| GET | `/me` | 내 정보 |
| DELETE | `/me` | 회원 탈퇴(개인정보 파기 절차) |

### 3.2 지도·검색

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/map/stores?bbox=sw_lat,sw_lng,ne_lat,ne_lng&zoom=&category=&q=&limit=` | **뷰포트 단위** 점포 조회 (전국 일괄 조회 금지) |
| GET | `/map/suggest?q=` | 상호 자동완성 (인덱스 조회, 300ms 목표) |
| GET | `/stores/{id}` | 점포 상세 |
| GET | `/stores/{id}/products` | 상품·메뉴 목록 |
| GET | `/regions/{code}/stats` | 상권 통계(공개 범위) |

**`/map/stores` 응답 예**

```json
{
  "items": [
    {
      "id": "st_1024",
      "name": "성수동 커피",
      "category": "cafe",
      "lat": 37.5445,
      "lng": 127.0560,
      "is_udongq": true,
      "thumb_url": "https://cdn.udongq.com/s/1024/cover.webp"
    }
  ],
  "next_cursor": null,
  "cached_at": "2026-12-14T08:00:00Z"
}
```

### 3.3 주문·결제

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/orders` | 주문 생성 (`Idempotency-Key` 필수) |
| GET | `/orders/{id}` | 주문 조회 |
| POST | `/orders/{id}/cancel` | 주문 취소 |
| POST | `/payments/confirm` | 토스페이먼츠 결제 승인 |
| POST | `/payments/{id}/cancel` | 결제 취소·부분취소 |
| POST | `/webhooks/toss` | PG 웹훅 수신 (서명 검증, 재전송 대비 멱등 처리) |

### 3.4 점포(파트너)

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/partner/stores` | 점포 등록 신청 |
| PATCH | `/partner/stores/{id}` | 점포 정보 수정 |
| POST | `/partner/stores/{id}/images` | R2 업로드 URL 발급 (서명 URL) |
| GET | `/partner/orders` | 내 점포 주문 목록 |
| GET | `/partner/settlements` | 정산 내역 |

### 3.5 관리자·정부사업

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/admin/stores?status=pending` | 입점 심사 목록 |
| POST | `/admin/stores/{id}/approve` | 입점 승인 |
| GET | `/admin/users` | 회원 목록(권한 필요) |
| GET | `/report/programs` | 정부사업 목록 |
| GET | `/report/indicators?program_id=` | 지표·실적 |
| POST | `/report/indicators` | 실적 입력(증빙 링크 포함) |

---

## 4. 성능·캐시 규격

| 대상 | 규칙 |
| --- | --- |
| `GET /map/stores` | `Cache-Control: public, max-age=600`, 뷰포트 단위 캐시 키 |
| `GET /stores/{id}` | `Cache-Control: public, max-age=300` + 태그 무효화 |
| `GET /me`, 주문·결제 | `Cache-Control: no-store` |
| 이미지 | 해시 경로 + 장기 캐시 |
| 압축 | Brotli 우선 |

---

## 5. 보안 규격

- CORS: 허용 도메인 화이트리스트(`udongq.com` 및 서브도메인, `test.udongq.com`).
- 레이트 리밋: IP·계정 단위 (`/auth/*` 분당 10회, 일반 API 분당 120회 제안).
- 입력 검증: 서버에서 스키마 검증, SQL은 파라미터 바인딩만 사용.
- 웹훅: 서명 검증 + 금액 대조 + 중복 처리 방지.
- 개인정보 응답: 마스킹(`010-****-1234`) 기본, 전체 노출은 관리자·감사 로그 기록.

---

## 6. 확인 필요 사항

1. 인증 방식 최종 선택(매직링크 vs 인증번호)과 토큰 수명
2. 지도 API 제공자 역할 분리(국내 네이버 / 해외 구글) 및 클라이언트 키 도메인 제한
3. 결제 승인 흐름(결제위젯 vs API 개별 연동) — [PAYMENT.md](PAYMENT.md)
4. 상권 코드 체계(행정동 코드 vs 자체 코드)
5. 관리자·정부사업 사이트 접근 제한 방식(IP 허용목록, VPN, 2차 인증)
