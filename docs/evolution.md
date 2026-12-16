# Project Evolution

From Domain-specific QA Toolkit
to MigrationGuard

## 1. Origin

프로젝트의 출발점은 레거시 시스템을
전환하는 과정에서 경험한 반복적인 검증과
변경 관리 문제였다.

개별 기능을 구현하는 작업뿐 아니라
검증 범위와 방법을 관리하는 데에도
상당한 개발 노력이 필요했다.

## 2. Stage 1 — Domain-specific QA Toolkit

실제 개발 과정에서 필요한
검증 작업을 지원하기 위해
업무 특화 QA 도구를 구성했다.

주요 기능 범주는 다음과 같다.

- 소스 구조 및 검증 후보 분석
- 빌드 및 브라우저 테스트 실행 연계
- 외부 시스템 Mock 검증
- 규칙 및 AI 기반 오류 분석
- 수정안 검토 및 승인
- 변경 파일 관리
- 환경별 데이터 검증 및 결과 보고

도구에 기능이 존재한다는 것과
실제 업무환경에서 해당 기능의 검증이
완료되었다는 것은 구분한다.

## 3. Stage 2 — Generalization

기존 도구의 설계 관점에서
특정 업무에 종속되지 않는
핵심적인 문제를 추출했다.

| Domain-specific Concern | Generalized Concept |
|---|---|
| 업무별 URL 분석 | Route Discovery |
| 업무 데이터 비교 | Data Reconciliation |
| 자동화 수정안 | Controlled Change Proposal |
| 수정 승인 | Approval Gate |
| 변경 파일 비교 | Baseline-based Export |
| 결과 보고 | Evidence Reporting |

기존 업무 소스와 데이터,
업무 규칙 및 내부 설정을 공개하지 않고
독립적인 환경에서 핵심 동작을
검증하는 것을 목표로 했다.

## 4. Stage 3 — MigrationGuard MVP 0.1

합성 데이터와 독립적으로 구성된
Java 소스 예제를 사용하는
Node.js 기반 MVP를 마련했다.

기존 업무용 도구의 모든 기능을
재현하기보다 데이터 비교와
승인 기반 변경 관리에 범위를 집중했다.

```mermaid
flowchart LR
    A[Workplace QA Experience]
    A --> B[Extract General Problems]
    B --> C[Independent Synthetic MVP]
    C --> D[Verify Core Mechanisms]
    D --> E[Future Extensions]
```

## 5. Evolution Matrix

| Capability | Earlier Toolkit | MVP 0.1 |
|---|---|---|
| Source Analysis | Domain-specific | Limited fixture analysis |
| Test Execution | Build/browser adapters | Not implemented |
| Database Checks | JDBC-based structure | JSON comparison |
| AI Proposals | Local AI integration | Predefined demo proposal |
| Approval | Review and application | Explicit demo approval |
| Change Export | TXT ZIP workflow | TXT and manifest |
| Reporting | HTML/JSON/Excel | HTML/JSON |

MVP는 기존 도구의 전체 기능을
포괄하는 완성 제품이 아니다.

## 6. Roadmap

### Phase 1 — Independent Test Application

- 독립적인 Spring 샘플 애플리케이션
- 보다 정확한 Java 소스 분석
- 반복 가능한 통합 테스트

### Phase 2 — Database Adapters

- 읽기 전용 JDBC 비교 어댑터
- 원본 및 대상 데이터 매핑 명세
- 독립적인 테스트 DB 환경

### Phase 3 — Verification Adapters

- Maven/JUnit 연동
- Playwright 회귀 테스트
- 검사 상태 및 증거 관리

### Phase 4 — Controlled AI Assistance

- 로컬 LLM 수정안 제안
- 검토 가능한 변경 비교
- 영속적인 승인 이력 및 변경 관리

### Phase 5 — Trusted Evidence

- 서명된 manifest
- 독립적인 파일 무결성 검증
- 반복 측정을 통한 자동화 효과 평가

모든 Phase는 향후 개발 목표다.

## 7. AI Collaboration & Contribution

이 프로젝트는 AI의 지원을 활용하여
분석, 설계 검토, 구현 및 문서화를 진행한
개발 경험을 기반으로 한다.

업무 과정에서 제기한 문제와 요구사항,
AI가 제안하거나 생성한 구현,
실제 검증 결과를 구분하여 설명한다.

MVP 0.1은 AI 협업 과정에서 제작한
초기 시제품으로, 단독 수작업 개발이나
독립적인 전체 시스템 구현을 주장하지 않는다.

---

[Back to README](../README.md)
