# MVP Demo Evidence

## 1. Test Environment

- Version: MVP 0.1
- Runtime: Node.js 22.16.0
- Verification date: 2026-12-16
- Data: Synthetic fixtures only
- Verification: AI-assisted independent re-execution

## 2. Reproduction Commands

비공개 MVP 구현 환경에서
다음 명령을 실행했다.

```bash
node --test
node demo.mjs
node demo.mjs --approve-demo-fix
```

현재 공개용 포트폴리오 저장소에는
해당 실행 소스가 포함되어 있지 않으므로,
이 명령은 실행 기록을 설명하기 위한 것이다.

## 3. Route Discovery Results

| Method | Example Route | Classification |
|---|---|---|
| GET | /tickets | SMOKE_CANDIDATE |
| GET | /tickets/{id} | SMOKE_CANDIDATE |
| POST | /tickets | APPROVAL_REQUIRED |
| DELETE | /tickets/{id} | APPROVAL_REQUIRED |

가상의 Java Controller에서
네 개의 매핑 후보를 추출했다.

실제 HTTP 요청은 실행하지 않았다.

## 4. Source Data

| ID | Status | Amount |
|---|---|---|
| T001 | OPEN | 120 |
| T002 | CLOSED | 60 |
| T003 | OPEN | 40 |

## 5. Target Data Before Correction

| ID | Status | Amount |
|---|---|---|
| T001 | OPEN | 120 |
| T002 | CLOSED | 60 |
| T003 | CLOSED | 40 |

두 데이터 집합의 레코드 수와
금액 합계는 각각 3건 및 220으로 동일하다.

그러나 T003의 상태값이 일치하지 않는다.

## 6. Initial Reconciliation

| Check | Result |
|---|---|
| Record validity and unique keys | PASS |
| Record count | PASS |
| Total amount | PASS |
| Status distribution | FAIL |
| Key set | PASS |
| Per-key business fields | FAIL |

Result: 4 PASS / 2 FAIL

## 7. Approval and Change Application

승인 없이 데모를 실행한 경우:

- 수정안 검토 자료 생성
- 원본 데이터 변경 없음
- 변경 파일 내보내기 없음

명시적인 승인을 제공한 경우:

- 원본 및 수정안 해시 확인
- 변경 전 파일 백업
- 합성 데이터 수정안 반영
- 데이터 비교 재실행

현재 수정안은 사전에 정의된
데모용 변경 내용이다.

## 8. Post-approval Reconciliation

| Check | Result |
|---|---|
| Record validity and unique keys | PASS |
| Record count | PASS |
| Total amount | PASS |
| Status distribution | PASS |
| Key set | PASS |
| Per-key business fields | PASS |

Result: 6 PASS / 0 FAIL

## 9. Export Evidence

| Item | Result |
|---|---|
| Changed file | data/target.json |
| Exported file | data/target.json.txt |
| Changed files | 1 |
| Deleted files | 0 |
| Hash algorithm | SHA-256 |
| Manifest | Generated |

Exported content hash:

```text
612dc0c9d20625cc378bfe10b482f0ec996c68f7911433a46e5f42e2d28ad4b8
```

위 해시는 합성 데이터 파일의
실제 데모 실행 결과에 해당한다.

## 10. Automated Test Summary

```text
Tests:     4
Passed:    4
Failed:    0
Skipped:   0
```

## 11. Verification Boundary

이번 검증은 다음 사실을 보여준다.

- 제한된 정적 경로 분석이 동작한다.
- 데이터 건수만으로 확인할 수 없는
  상태값 불일치를 탐지한다.
- 승인 없는 수정안은 반영하지 않는다.
- 승인 후 데이터 비교를 재실행한다.
- 변경 파일과 SHA-256 manifest를 생성한다.

실제 애플리케이션의 빌드 및 HTTP 테스트,
실제 JDBC 데이터 비교, LLM 실행,
운영시스템 마이그레이션은 검증하지 않았다.

---

[Back to README](../README.md)
