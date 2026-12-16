# System Architecture

MigrationGuard MVP 0.1

## 1. Architecture Overview

현재 MVP는 Node.js 기반의 독립적인
마이그레이션 검증 개념증명 프로그램이다.

외부 패키지, 데이터베이스 연결,
실행 중인 Java 서버 없이
합성 데이터와 정적 소스 예제를 활용한다.

```mermaid
flowchart TD
    subgraph Input
        A[Java Controller Fixture]
        B[Legacy JSON]
        C[Target JSON]
    end

    subgraph Analysis
        D[Route Discovery]
        E[Reconciliation Engine]
        F[Baseline Manifest]
    end

    subgraph Change_Control
        G[Demo Proposal]
        H[Approval Gate]
        I[Hash Verification]
        J[Backup and Apply]
    end

    subgraph Evidence
        K[Revalidation]
        L[Changed File Export]
        M[JSON Report]
        N[HTML Report]
    end

    A --> D
    B --> E
    C --> E
    C --> F
    E --> G
    G --> H
    H --> I
    I --> J
    J --> K
    F --> L
    K --> L
    D --> M
    E --> M
    K --> M
    L --> M
    M --> N
```

위 구성은 실제 MVP의 기능적 책임을
논리적인 모듈로 표현한 것이다.

각 모듈이 별도의 프로세스나
독립 서비스로 구현되어 있다는
의미는 아니다.

## 2. Physical Implementation

| Component | Responsibility |
|---|---|
| guard.mjs | 경로 분석, 데이터 비교, 해시, 승인 및 내보내기 |
| demo.mjs | 합성 데이터 기반 실행 및 보고서 생성 |
| demo/ | 독립 Java Controller와 JSON 예제 |
| test/ | Node.js 자동화 테스트 |
| evidence/ | 데모 실행 결과 |

## 3. Logical Components

### 3.1. Route Discovery

Java 소스의 제한된 매핑 어노테이션을
정규표현식으로 분석한다.

조회 요청은 smoke-test 후보로,
변경 가능성이 있는 요청은 승인 필요
후보로 분류한다.

실제 HTTP 요청을 실행하지 않으며,
완전한 Java 문법 파서도 아니다.

### 3.2. Reconciliation Engine

원본 및 이관 대상의 JSON 데이터를
동일한 검증 기준으로 비교한다.

비교 기준은 다음 여섯 가지다.

| ID | Validation |
|---|---|
| DATA-01 | 데이터 유효성 및 키 고유성 |
| DATA-02 | 전체 레코드 수 |
| DATA-03 | 금액 합계 |
| DATA-04 | 상태값 분포 |
| DATA-05 | 식별자 집합 |
| DATA-06 | 식별자별 업무 필드 |

레코드 수와 집계값의 비교뿐 아니라
개별 데이터 값의 일치 여부를 확인한다.

### 3.3. Change Proposal

데모에 정의된 수정 내용을
승인 대기 상태의 변경안으로 구성한다.

변경 전후 내용 및 원본과 수정안의
SHA-256 해시를 함께 기록한다.

현재 MVP의 수정안은 사전에 정의된
데모 수정안이며 AI가 생성하지 않는다.

### 3.4. Approval Gate

명시적인 승인값이 제공된 경우에만
변경 반영을 진행하도록 구성했다.

다음 조건을 확인한다.

- 명시적인 승인 여부
- 수정안 내용과 후보 해시의 일치 여부
- 현재 원본 파일과 기존 해시의 일치 여부
- 대상 파일 경로의 기본적인 유효성

원본 파일을 백업한 후
승인된 변경 내용을 반영한다.

현재 승인은 CLI 실행 인자와
내부 boolean 값에 기반한다.

실제 승인자 인증이나 영속적인
승인 권한 관리 시스템은 아니다.

### 3.5. Change Export

기준 시점의 파일 해시와
변경 이후의 파일 해시를 비교한다.

변경된 파일은 TXT 형식으로 내보내고,
삭제된 파일은 manifest에 기록한다.

원래의 상대경로와 SHA-256 정보를
변경 결과에 포함한다.

현재 MVP는 TXT 파일과 manifest를
생성하며 ZIP 파일을 생성하지 않는다.

### 3.6. Evidence Reporting

실행된 검증 항목, 변경 전후 결과,
내보내기 정보 및 미실행 항목을
JSON과 HTML 형식으로 기록한다.

HTML 보고서는 네트워크 연결 없이
브라우저에서 열람할 수 있다.

## 4. Change State Model

```mermaid
stateDiagram-v2
    [*] --> Staged
    Staged --> ReviewOnly: No approval
    Staged --> Checking: Explicit approval
    Checking --> Rejected: Hash mismatch
    Checking --> BackedUp: Checks passed
    BackedUp --> Applied
    Applied --> Revalidated
    Revalidated --> Exported
    ReviewOnly --> [*]
    Rejected --> [*]
    Exported --> [*]
```

위 상태 모델은 코드의 실행 흐름을
일반화한 개념도다.

실제 상태 머신 프레임워크나
영속 상태 저장소는 사용하지 않는다.

## 5. Execution Boundary

매 실행 시 합성 예제를 별도의
작업 디렉토리로 복사한다.

데모 수정은 복사된 작업공간에서
이루어지며 원본 예제를 변경하지 않는다.

실제 업무 프로젝트를 대상으로 하는
사용은 현재 MVP의 범위에서 제외한다.

## 6. Future Architecture

향후 확장 가능한 구조는 다음과 같다.

- Java Parser Adapter
- JDBC Reconciliation Adapter
- Maven/JUnit Test Adapter
- Playwright Test Adapter
- Local LLM Proposal Adapter
- Persistent Approval History
- Signed Evidence Manifest

이 구성은 로드맵이며,
현재 구현된 컴포넌트가 아니다.

---

[Back to README](../README.md)
