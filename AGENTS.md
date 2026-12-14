# AGENTS.md — AI·직원 공동개발 규칙

이 문서는 **ChatGPT·Codex 등 AI 도구와 직원 개발자가 같은 기준으로 작업**하기 위한 규칙입니다.
AI에게 작업을 맡길 때는 이 파일과 [README.md](README.md) 를 먼저 읽게 하십시오.

---

## 0. 최우선 원칙 (Absolute rules)

1. **비밀키·개인정보를 커밋하지 않는다.**
   - 금지: API 키, 토스페이먼츠 시크릿 키, 클라이언트 시크릿, DB 접속 문자열, JWT 서명키, 실제 회원 개인정보(이름·전화·주민번호·카드정보)가 든 파일·덤프·로그
   - 모든 비밀값은 환경변수(Cloudflare Workers Secret / GitHub Actions Secret)로만 주입합니다.
   - 실수로 커밋했다면 **키를 즉시 폐기·재발급**하고 기술 책임자에게 알립니다. (이력 삭제만으로는 안전하지 않습니다.)
2. **`main` 에 직접 push 하지 않는다.** 모든 변경은 PR 을 거칩니다.
3. **운영 데이터를 개발·테스트에 쓰지 않는다.** 테스트는 더미 데이터로 합니다.
4. **확인되지 않은 수치·실적을 문서에 쓰지 않는다.** 실적·성능 수치는 측정 결과([docs/government](docs/government/README.md))에 근거가 있을 때만 기재합니다.

---

## 1. 브랜치 전략

| 브랜치 | 역할 | 규칙 |
| --- | --- | --- |
| `main` | 실제 운영 기준 코드 | 보호 브랜치. PR + 승인 1인 이상, 직접 push 금지 |
| `feature/*` | 담당자별 신규 기능 개발 | `feature/<이슈번호>-<요약>` 예: `feature/12-map-speed` |
| `fix/*` | 일반 오류 수정 | `fix/<이슈번호>-<요약>` 예: `fix/31-toss-callback` |
| `hotfix/*` | 긴급 운영 장애 수정 | `hotfix/<요약>`, 배포 후 즉시 `main` 반영 및 기록 |
| `docs/*` | 문서만 수정 | `docs/<요약>` |

- 브랜치 수명은 짧게(권장 3일 이내) 유지하고, 길어지면 `main` 을 rebase 합니다.
- 릴리스는 `CHANGELOG.md` 의 버전 번호와 태그(`v0.81`, `v0.90`)로 표시합니다.

### 배포 흐름

```
담당자 개발 → GitHub 변경 등록(PR) → 자동 테스트·보안 검사
   → 테스트 사이트(test.udongq.com) 자동 배포 → 담당자 검토
   → 대표님 또는 배포 책임자 승인 → 실서비스 반영
```

자세한 절차와 장애 복구는 [docs/DEPLOY.md](docs/DEPLOY.md).

---

## 2. 커밋 메시지 규칙

```
<type>(<scope>): <한글 요약 50자 이내>

본문(선택): 왜 바꿨는지. 무엇을 바꿨는지는 diff로 충분.
Refs: #12
```

| type | 의미 |
| --- | --- |
| `feat` | 새 기능 |
| `fix` | 오류 수정 |
| `docs` | 문서만 변경 |
| `style` | 화면·서식 변경 (로직 없음) |
| `refactor` | 리팩터링 |
| `perf` | 성능 개선 |
| `test` | 테스트 추가·수정 |
| `chore` | 설정·빌드·의존성 |
| `hotfix` | 운영 긴급 수정 |

scope 예: `map`, `auth`, `store`, `payment`, `settlement`, `admin`, `government`, `ui`, `db`.

---

## 3. AI(ChatGPT·Codex) 작업 규칙

### 3.1 작업 전

- 이 파일과 [README.md](README.md), 해당 영역 문서(`ARCHITECTURE`/`DATABASE`/`API`/`DESIGN`/`PAYMENT`)를 먼저 읽습니다.
- [TODO.md](TODO.md) 에서 같은 작업이 이미 진행 중인지 확인합니다.
- 요청 범위를 벗어난 리팩터링·파일 이동을 하지 않습니다. 필요하면 먼저 제안합니다.

### 3.2 작업 중

- 한 번에 하나의 목적. 기능 변경과 문서 변경은 같은 PR 에 담되 커밋은 나눕니다.
- 기존 코드 스타일·폴더 규칙을 따릅니다. 새 라이브러리 추가는 기술 책임자 승인 후.
- **추측 금지**: 확인되지 않은 API 응답 형식·테이블 컬럼·외부 서비스 사양은 "확인 필요"로 남기고 구현하지 않습니다.
- 테스트 없이 결제·정산·개인정보 관련 코드를 바꾸지 않습니다.

### 3.3 작업 후 (필수 보고 형식)

```
1. 무엇을 바꿨는가 (파일 목록)
2. 왜 바꿨는가
3. 검증 방법과 결과 (테스트·수동 확인)
4. 남은 위험 / 확인 필요 사항
5. 갱신한 문서 (없으면 "없음")
```

### 3.4 AI가 하면 안 되는 일

- 비밀키·토큰을 코드, 문서, 예시, 로그에 남기기
- 실제 운영 DB 에 쓰기·삭제 쿼리 실행
- 결제 취소·환불·정산 로직을 검증 없이 배포
- `main` 직접 push, 강제 push(`--force`), 이력 재작성
- 근거 없는 실적·성능 수치를 정부사업 문서에 기입

---

## 4. 문서 갱신 규칙

| 바뀐 것 | 반드시 갱신할 문서 |
| --- | --- |
| 시스템 구성·외부 서비스 도입 | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| 테이블·컬럼·인덱스 | [docs/DATABASE.md](docs/DATABASE.md) |
| API 경로·요청/응답 형식 | [docs/API.md](docs/API.md) |
| 색·타이포·컴포넌트 규칙 | [docs/DESIGN.md](docs/DESIGN.md) |
| 결제·취소·환불·정산 정책 | [docs/PAYMENT.md](docs/PAYMENT.md) |
| 권한·개인정보 처리 | [docs/SECURITY.md](docs/SECURITY.md) |
| 배포·복구 절차 | [docs/DEPLOY.md](docs/DEPLOY.md) |
| 기능 완료·버전 배포 | [CHANGELOG.md](CHANGELOG.md), [TODO.md](TODO.md) |
| 정부사업 요건·증빙 | [docs/GOVERNMENT.md](docs/GOVERNMENT.md), `docs/government/` |

문서는 **짧고 검색 가능하게** 씁니다. 결정 사항은 "결정 / 이유 / 날짜" 형태로 남깁니다.

---

## 5. 검토·승인 (PR 규칙)

- PR 제목은 커밋 규칙과 동일한 형식.
- PR 본문에는 ① 변경 요약 ② 검증 방법 ③ 영향 범위(회원/결제/정산/개인정보 여부) ④ 스크린샷(화면 변경 시).
- 다음 영역은 **기술 책임자 + 대표 승인** 필요:
  - 결제·환불·정산 로직
  - 회원 개인정보 수집·보관 항목 변경
  - 운영 DB 스키마 변경(마이그레이션)
  - 외부 API 키·권한 범위 변경
- 검토자는 "동작 확인"이 아니라 "요구사항 충족 + 부작용 없음"을 기준으로 봅니다.

---

## 6. 이슈·작업 관리

- 작업 단위는 GitHub Issue 로 만듭니다. 제목 예: `[지도] 현재 화면 범위만 조회하도록 개선`
- 라벨: `area:map`, `area:auth`, `area:payment`, `area:admin`, `area:gov`, `type:feature`, `type:bug`, `type:docs`, `prio:high`
- 진행 상태는 Issue + [TODO.md](TODO.md) 를 함께 갱신합니다. (TODO.md 는 사람이 읽는 요약, Issue 는 상세)
