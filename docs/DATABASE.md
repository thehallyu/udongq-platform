# DATABASE.md — 데이터베이스 설계 방향

기준일: 2026-12-14
문서 상태: **설계 방향 + 현황**. 실제 스키마는 코드 이관(2단계) 후 확정하며, 확정 시 이 문서를 갱신합니다.

---

## 1. 현황

| 항목 | 상태 |
| --- | --- |
| 현재 DB | Cloudflare D1 (SQLite 계열) — v0.81 에서 연동 개발 저장 |
| 데이터 규모 | 회원·점포 초기 데이터 수준 (정확한 수량 **확인 필요**) |
| 정산 데이터 | 아직 없음 (PG 심사 진행 중) |
| 백업 | 자동화 미구축 (**확인 필요**) |

> D1은 Workers와 같은 엣지에서 동작해 초기 비용·지연이 유리하지만, 동시 쓰기·복잡한 집계·정산 트랜잭션에는 제약이 있습니다.

---

## 2. 장기 운영 기준 (권장)

**PostgreSQL (Supabase, 서울 리전)** 을 장기 운영 기준으로 권장합니다.
회원·주문·정산이 확대될 때 D1의 한계가 먼저 드러나기 때문입니다.

| 항목 | Cloudflare D1 | PostgreSQL (Supabase 서울) |
| --- | --- | --- |
| 초기 비용·설정 | 매우 낮음 | 낮음 |
| Workers 연동 | 네이티브 | HTTP 드라이버/연결 풀 필요 |
| 동시 쓰기 | 제한적 | 강함 |
| 복잡한 집계·정산 | 어려움 | 강함 |
| 트랜잭션·제약 | 일부 제약 | 완전 지원 |
| 백업·복구 | 수동 위주 | 자동 백업·PITR |
| 정부사업 증빙(백업·보안) | 보완 필요 | 유리 |

### 2.1 전환 기준 (Trigger)

아래 중 **2개 이상** 해당하면 전환을 시작합니다.

1. 회원 수 1만 명 초과 또는 일 활성 사용자 1천 명 초과
2. 주문 데이터 일 1천 건 초과 (정산 집계 필요)
3. D1 쓰기 지연·동시성 오류가 주 1회 이상 발생
4. 정산·부분취소·정산서 발행 등 트랜잭션 정합성이 필요한 기능 착수
5. 정부사업 심사에서 백업·복구·접근통제 증빙 요구

### 2.2 전환 절차 (제안)

1. D1 스키마 → PostgreSQL 스키마 변환 (타입·제약 차이 정리)
2. 읽기 전용 미러링 또는 야간 배치 이관으로 데이터 이동
3. 애플리케이션 이중 쓰기 → 단일 쓰기 전환, 검증 기간 2주
4. 롤백 계획: 전환 전 D1 스냅샷 보관, 7일간 유지

---

## 3. 핵심 엔티티 개요

> 필드명은 설계안입니다. 실제 컬럼은 코드 이관 후 확정합니다.

### 3.1 회원·인증

| 엔티티 | 주요 필드 | 설명 |
| --- | --- | --- |
| `users` | `id`, `email`, `phone`, `name`, `role`, `status`, `created_at`, `deleted_at` | 통합 계정. `role`: consumer/merchant/market/admin/gov_viewer |
| `user_identities` | `id`, `user_id`, `provider`, `provider_user_id` | kakao / google / email |
| `sessions` | `id`, `user_id`, `expires_at`, `ip_hash`, `user_agent_hash` | 세션 (JWT 사용 시 생략 가능) |
| `consents` | `id`, `user_id`, `type`, `version`, `agreed_at` | 개인정보 동의 이력 (필수 보관) |

### 3.2 점포·상권

| 엔티티 | 주요 필드 | 설명 |
| --- | --- | --- |
| `stores` | `id`, `owner_user_id`, `business_no`, `name`, `category_id`, `status`, `lat`, `lng`, `address`, `phone` | 점포. `status`: draft/pending/active/paused/closed |
| `store_profiles` | `store_id`, `intro`, `hours_json`, `parking`, `tags` | 소개·영업시간 |
| `store_images` | `id`, `store_id`, `r2_key`, `sort`, `is_cover` | R2 객체 참조 |
| `categories` | `id`, `parent_id`, `name`, `slug` | 업종 분류 |
| `store_verifications` | `id`, `store_id`, `type`, `result`, `checked_at` | 사업자 검증·현장 확인 이력 |

### 3.3 상품·주문

| 엔티티 | 주요 필드 | 설명 |
| --- | --- | --- |
| `products` | `id`, `store_id`, `name`, `price`, `status`, `stock` | 상품·메뉴 |
| `orders` | `id`, `user_id`, `store_id`, `total_amount`, `status`, `created_at` | `status`: created/paid/preparing/ready/completed/canceled/refunded |
| `order_items` | `id`, `order_id`, `product_id`, `name_snapshot`, `price_snapshot`, `qty` | 주문 시점 값 보존 |
| `payments` | `id`, `order_id`, `provider`, `payment_key`, `method`, `amount`, `status`, `approved_at` | 토스페이먼츠 결제 |
| `refunds` | `id`, `payment_id`, `amount`, `reason`, `status`, `requested_at` | 취소·환불 |
| `settlements` | `id`, `store_id`, `period_start`, `period_end`, `gross`, `fee`, `net`, `status`, `paid_at` | 정산 |

### 3.4 상권 분석·성과

| 엔티티 | 주요 필드 | 설명 |
| --- | --- | --- |
| `region_stats` | `region_code`, `date`, `stores`, `visits`, `orders` | 상권 단위 일별 집계 |
| `store_stats` | `store_id`, `date`, `views`, `orders`, `revenue` | 점포 단위 일별 집계 |
| `gov_programs` | `id`, `name`, `agency`, `period`, `requirements_json` | 정부사업 마스터 |
| `gov_indicators` | `id`, `program_id`, `name`, `target`, `actual`, `unit`, `measured_at` | 성과지표 |
| `audit_logs` | `id`, `actor_id`, `action`, `target_type`, `target_id`, `at`, `ip_hash` | 관리자·정산·개인정보 조회 이력 |

---

## 4. 규칙

1. **금액은 정수(원)** 로 저장합니다. 부동소수점 금지.
2. **시각은 UTC** 로 저장하고 화면에서 KST로 변환합니다.
3. **삭제는 소프트 삭제**(`deleted_at`)를 기본으로 하고, 개인정보는 파기 정책에 따라 실제 삭제합니다.
4. **스냅샷 보존**: 주문·결제는 주문 시점의 상품명·가격을 별도 컬럼에 보존합니다.
5. **개인정보 컬럼 분리**: 주민번호는 저장하지 않습니다. 카드정보는 저장하지 않고 PG 결제키만 보관합니다.
6. **인덱스 기본값**: `stores(category_id, status)`, `stores(lat, lng)` 공간 인덱스, `orders(user_id, created_at)`, `payments(status, approved_at)`.
7. **마이그레이션**: 스키마 변경은 파일로 남기고 PR 리뷰 필수, 운영 반영 전 백업.

---

## 5. 백업·보존

| 대상 | 주기 | 보존 | 복구 목표(RTO/RPO) |
| --- | --- | --- | --- |
| DB 전체 | 일 1회 | 30일 | RTO 4시간 / RPO 24시간 (제안) |
| 결제·정산 | 일 1회 + 월말 스냅샷 | 5년 | 법정 보존 기간 고려 |
| R2 객체 | 버전 관리 | 90일 | - |
| 감사 로그 | 일 1회 | 3년 | - |

> 보존 기간은 전자상거래법·개인정보보호법 요구와 함께 최종 확정합니다(**확인 필요**).

---

## 6. 확인 필요 사항

1. D1 현재 테이블 목록·행 수·제약 (v0.81 기준 덤프 필요)
2. 회원가입 시 수집 항목 확정 (최소 수집 원칙)
3. 정산 주기(T+1/T+3/주간) 및 수수료율
4. 위치 데이터 저장 방식 (좌표 + 행정동 코드 체계)
5. 상권 데이터 원본 출처·갱신 주기·이용 라이선스
