# MigrationGuard

### Offline Migration QA Workbench

![Version](https://img.shields.io/badge/Version-MVP_0.1-555555)
![Runtime](https://img.shields.io/badge/Runtime-Node.js-555555)
![Data](https://img.shields.io/badge/Data-Synthetic-555555)
![Mode](https://img.shields.io/badge/Mode-Offline--first-555555)

> Validate the migration.
> Control the change.
> Preserve the evidence.

A documentation-based engineering portfolio exploring
reliable migration validation, development workflow
automation, and human-controlled change management.

## Overview

MigrationGuard는 레거시 시스템 전환 과정에서
발생하는 반복 검증, 데이터 정합성 및 변경 관리
문제를 해결하기 위한 프로젝트다.

실무에서의 QA 자동화 도구 설계 경험을 바탕으로
핵심적인 문제와 해결 방식을 추출하여,
특정 업무시스템과 분리된 합성 데이터 기반
MVP를 구성했다.

현재 저장소는 전체 구현 소스를 공개하는
오픈소스 저장소가 아니라, 문제 정의,
아키텍처, 기술적 의사결정 및 검증 결과를
소개하는 엔지니어링 포트폴리오다.

## Problem Space

- Repetitive migration validation
- Data integrity and reconciliation
- Restricted development environments
- Reliability of generated changes
- Change approval and integrity verification
- Traceable verification evidence

## Core Capabilities

| Capability | MVP 0.1 |
|---|---|
| Source Analysis | 제한된 Java 어노테이션 구조 분석 |
| Route Classification | 조회 및 변경 요청 후보 분류 |
| Data Reconciliation | 합성 데이터의 다각도 비교 |
| Approval Gate | 명시적 승인 기반 변경 반영 |
| Integrity Verification | SHA-256 원본 및 수정안 검증 |
| Backup | 변경 전 파일 보존 |
| Change Export | 변경분 TXT 및 manifest 생성 |
| Evidence Reporting | 독립형 HTML 및 JSON 보고서 |

## Architecture

```mermaid
flowchart TD
    A[Synthetic Source and Data]
    A --> B[Source Scanner]
    A --> C[Data Reconciliation]
    B --> D[Route Inventory]
    C --> E[Validation Results]
    E --> F[Demo Change Proposal]
    F --> G{Explicit Approval}
    G -->|Not Approved| H[Review Only]
    G -->|Approved| I[Integrity Check]
    I --> J[Backup and Apply]
    J --> K[Revalidation]
    K --> L[Change Export]
    D --> M[Evidence Report]
    H --> M
    L --> M
```

## Verified MVP Results

합성 데이터 기반 MVP 0.1의 테스트 및
데모 실행 결과다.

| Verification | Result |
|---|---|
| Automated Node.js tests | 4 / 4 PASS |
| Discovered route candidates | 4 |
| Initial reconciliation | 4 / 6 PASS |
| Detected inconsistencies | 2 |
| Post-approval reconciliation | 6 / 6 PASS |
| Exported changed files | 1 |

재검증 환경: Node.js 22.16.0
재검증일: 2026-12-16

위 결과는 독립적인 합성 데이터 환경에서의
개념검증 결과이며, 실제 운영시스템의
마이그레이션 성공률이나 생산성 개선율이 아니다.

## Project Evolution

### Stage 1 — Problem Discovery

레거시 시스템 전환 개발 과정에서 반복적인
기능 검증과 데이터 정합성, 변경 관리 문제를 발견.

### Stage 2 — Domain-specific QA Toolkit

실무에 필요한 소스 분석, 테스트 계획,
환경별 검증 및 승인 기반 변경 관리 기능 구성.

### Stage 3 — MigrationGuard MVP

기존 설계의 핵심 개념을 독립적인
합성 데이터 기반 시제품으로 재구성.

### Stage 4 — Reusable QA Workbench

데이터베이스 검증 어댑터, 테스트 실행기,
AI 수정안 제안 및 검증 가능한 변경 관리 구조로
확장하는 것을 목표로 한다.

Stage 4는 향후 개발 방향이며 현재 구현 범위가 아니다.

## Documentation

| Document | Description |
|---|---|
| [Problem Definition](docs/problem-definition.md) | 문제 정의 및 요구사항 |
| [Architecture](docs/architecture.md) | 시스템 구성 및 데이터 흐름 |
| [Design Decisions](docs/design-decisions.md) | 기술적 판단 및 트레이드오프 |
| [Evolution](docs/evolution.md) | 프로젝트 발전 과정 |
| [Verification and Limitations](docs/verification-and-limitations.md) | 검증 결과 및 한계 |
| [Demo Evidence](evidence/demo-results.md) | 합성 데이터 기반 재현 결과 |

## Technology

- Node.js 20+
- JavaScript ES Modules
- Node.js built-in test runner
- SHA-256
- JSON
- HTML

Java Controller는 정적 분석을 위한
독립적인 예제 입력으로 사용된다.

현재 MVP는 실제 Spring 애플리케이션을
실행하거나 JDBC를 통해 DB에 접속하지 않는다.

## Design Philosophy

- Evidence before assumptions.
- Validation beyond row counts.
- Explicit approval before changes.
- Automation without removing accountability.
- Clear boundaries between verified and unverified results.

## Project Status

MVP 0.1 — Synthetic-data Proof of Concept

Not production-ready.

The full implementation is not publicly distributed.
The project name is provisional.

## AI Collaboration

AI was used to assist analysis, implementation,
documentation, and prototype development.

The project emphasizes explicit verification,
transparent limitations, and human-controlled
engineering decisions.

## Confidentiality

This portfolio contains generalized engineering
concepts and independently constructed examples.

No employer or customer source code, production data,
internal business rules, or confidential configurations
are included.

---

MigrationGuard — Engineering Case Study
