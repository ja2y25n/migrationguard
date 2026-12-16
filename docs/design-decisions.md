# Architecture & Design Decisions

본 문서는 MigrationGuard MVP의 구현 구조를
기술적 의사결정 관점에서 재구성한 회고 기록이다.

ADR에 포함된 대안과 트레이드오프는
현재 구현을 토대로 정리한 사후 분석이며,
당시 모든 대안을 실제 검토했다는 의미는 아니다.

## ADR-001. Offline-first MVP

Status: Implemented in MVP

### Context

실제 시스템에 의존하지 않고
검증 도구의 핵심 동작을 확인할 수 있는
독립적인 환경이 필요하다.

### Decision

Node.js 내장 기능과 합성 데이터를 사용하고,
외부 패키지 및 네트워크 연결에 의존하지 않는
시제품으로 구성한다.

### Alternatives

- 실제 애플리케이션에 직접 연결
- 외부 서비스를 이용한 검증
- 독립적인 합성 데이터 기반 환경

### Consequences

Positive:

- 데모 재현 환경의 단순화
- 실제 업무자료와의 분리
- 외부 서비스 연결 없이 실행 가능

Negative:

- 실제 애플리케이션의 동작 검증 불가
- 실제 DB 환경의 특성 반영 제한

## ADR-002. Multi-dimensional Data Reconciliation

Status: Implemented in MVP

### Context

원본과 이관본의 건수가 동일하더라도
데이터 값이 다를 수 있다.

### Decision

레코드 수뿐 아니라 식별자 집합,
금액 합계, 상태 분포 및 개별 업무 필드를
함께 비교한다.

### Alternatives

- 레코드 수만 비교
- 집계값 중심 비교
- 식별자별 데이터 비교와 집계 검증 병행

### Consequences

Positive:

- 건수만으로 식별하기 어려운 불일치 탐지
- 데이터 검증 결과의 구체화

Negative:

- 비교 대상의 데이터 의미를 정의해야 함
- 실제 대용량 데이터 비교를 위한
  별도의 성능 및 확장성 설계 필요

## ADR-003. Separate Proposal from Application

Status: Implemented in MVP

### Context

수정안이 생성되었다는 사실만으로
그 변경이 적절하다고 판단할 수 없다.

### Decision

변경안을 먼저 구성하고,
명시적인 승인 이후 실제 파일에 반영한다.

### Alternatives

- 변경안 자동 적용
- 검토만 지원
- 승인 기반 변경 반영

### Consequences

Positive:

- 수정안 검토 기회 제공
- 승인 없는 변경 방지

Negative:

- 추가 검토 비용
- 승인자의 판단 오류 가능성
- 실제 승인자 인증 및 이력 관리는 미구현

## ADR-004. Hash-based Change Integrity

Status: Implemented in MVP

### Context

수정안 생성과 변경 반영 사이에
원본 파일 또는 수정안 내용이 달라질 수 있다.

### Decision

원본 파일과 수정안의 SHA-256 해시를
기록하고 반영 전에 비교한다.

### Consequences

Positive:

- 원본 변경 여부 확인
- 수정안 내용의 불일치 탐지

Negative:

- 해시 일치가 코드의 정확성을 보장하지 않음
- 전자서명이나 승인자 인증을 대체하지 못함
- 동시 변경에 대한 완전한 보호 미구현

## ADR-005. Baseline-based Change Export

Status: Implemented in MVP

### Context

전체 파일을 반복적으로 내보내면
실제 변경된 파일을 식별하기 어려울 수 있다.

### Decision

기준 시점과 현재 파일의 해시를 비교하여
변경된 파일만 TXT 형식으로 내보낸다.

삭제 대상과 해시 정보는 manifest에 기록한다.

### Consequences

Positive:

- 변경 범위 확인 가능
- 파일 비교 근거 확보

Negative:

- 기준점 관리 필요
- manifest 자체의 서명 및 인증 미구현
- 실제 배포나 파일 반입을 자동화하지 않음

## ADR-006. Evidence-oriented Reporting

Status: Implemented in MVP

### Context

검증 결과는 성공 여부뿐 아니라
어떤 검사에서 확인된 결과인지를
함께 전달해야 한다.

### Decision

JSON 기반 구조화된 결과와
독립적인 HTML 보고서를 함께 생성한다.

실행되지 않은 검증 영역을 명시한다.

### Consequences

Positive:

- 사람이 확인할 수 있는 보고서
- 후속 분석에 활용 가능한 구조화 결과
- 미검증 범위의 명시

Negative:

- 중앙 보고서 저장소 미구현
- 장기간 검증 이력 비교 미구현

## Summary

| ADR | Key Decision |
|---|---|
| ADR-001 | 독립적이고 오프라인 실행 가능한 MVP |
| ADR-002 | 다각도의 데이터 정합성 검증 |
| ADR-003 | 수정안 생성과 적용의 분리 |
| ADR-004 | 변경 전후 무결성 확인 |
| ADR-005 | 기준점 기반 변경분 내보내기 |
| ADR-006 | 검증 근거 중심의 결과 보고 |

자동화의 범위를 확대하는 것뿐 아니라
자동화 과정에서 무엇을 신뢰할 수 있는지
명확하게 정의하는 것이 설계의 핵심이다.

---

[Back to README](../README.md)
