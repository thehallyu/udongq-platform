# 정부사업 증빙 자료 (docs/government)

이 폴더는 정부 지원사업의 **공고 분석 → 대응표 → 증빙 → 성과보고**를 사업별로 쌓는 곳입니다.
기준·절차는 [GOVERNMENT.md](../GOVERNMENT.md) 를 먼저 읽으십시오.

---

## 폴더 구성

| 폴더 | 항목 | 하는 일 |
| --- | --- | --- |
| [`notices/`](notices/README.md) | 사업별 공고문 | 공고 원문·평가표·양식·접수번호 보관 |
| [`evaluation/`](evaluation/README.md) | 평가항목별 대응표 | 평가항목 ↔ 구현 기능 ↔ 증빙 매핑 |
| [`tech-spec/`](tech-spec/README.md) | 기술개발 명세서 | 기능 단위 기술 명세 작성 |
| [`feature-status/`](feature-status/README.md) | 기능 구현 현황 | 배포 버전 기준 구현/미구현 현황 |
| [`contribution-log/`](contribution-log/README.md) | 개발 참여·작업 이력 | GitHub 커밋·PR·릴리스 기반 기여 기록 |
| [`performance/`](performance/README.md) | 성능 테스트 결과 | 측정 방법·환경·결과 기록 |
| [`privacy-check/`](privacy-check/README.md) | 개인정보 보호 점검 | 점검표·조치 이력·사고 기록 |
| [`operation-record/`](operation-record/README.md) | 실제 서비스 운영 실적 | 가입·주문·결제·장애 등 운영 지표 |
| [`store-record/`](store-record/README.md) | 상권·점포 도입 실적 | 입점 점포 목록·상권별 집계 |
| [`outcome-report/`](outcome-report/README.md) | 성과보고서 | 사업별 최종·중간 성과 보고 |

---

## 파일 명명 규칙

```
YYYYMMDD_사업명_문서명_v1.pdf      # 제출본
YYYYMMDD_사업명_문서명_v1.xlsx     # 작업본(필요 시)
```

예: `20270115_지역상권디지털전환_사업계획서_v1.pdf`

---

## 공통 규칙

1. **증빙 없는 수치는 쓰지 않습니다.** 측정·계약·정산 기록이 있을 때만 기재합니다.
2. 수치에는 **측정 시점·방법·대상**을 함께 적습니다.
3. 개인정보는 마스킹본만 저장합니다(이름·전화·주민번호 원본 금지).
4. 제출한 문서는 덮어쓰지 않고 새 버전으로 남깁니다.
5. 각 폴더의 `README.md` 에는 **작성 양식과 현재 상태**가 들어 있습니다. 상태는 마지막 갱신일에 맞춰 고칩니다.

---

## 현재 상태 (2026-12-14)

| 폴더 | 상태 | 비고 |
| --- | --- | --- |
| notices | 비어 있음 | 1순위 공고 확보 필요 |
| evaluation | 양식만 준비 | 공고 확보 후 항목 입력 |
| tech-spec | 양식만 준비 | 기능 단위로 순차 작성 |
| feature-status | 초안 작성됨 | v0.80/v0.81 기준 |
| contribution-log | 초안 작성됨 | GitHub 개설일부터 기록 |
| performance | 양식만 준비 | 측정 전 |
| privacy-check | 점검표 준비 | 1회차 점검 예정 |
| operation-record | 양식만 준비 | 운영 수치 집계 전 |
| store-record | 양식만 준비 | 입점 실적 집계 전 |
| outcome-report | 양식만 준비 | 사업 선정 후 |
