# Backend

백엔드 개발 관련 학습 자료 모음

## Directory Structure

```
backend/
├── caching/                  # 캐싱 전략 및 구현
├── database/                 # DB 인덱스, B-Tree, 파티셔닝, 샤딩
├── design_pattern/           # 디자인 패턴
├── framework/                # Spring, Rails 등 프레임워크
├── interview_concepts/       # 면접 대비 CS 개념
├── kubernetes/               # 쿠버네티스
└── software_engineering/     # 아키텍처, SOLID, 설계 원칙
```

## Contents

### 1. Database

인덱스 설계 및 DB 확장 기술

| File | Description |
|------|-------------|
| [btree_bplustree.md](database/btree_bplustree.md) | B-Tree, B+Tree 완벽 정리 |
| [01_btree_basics.md](database/01_btree_basics.md) | B-Tree 기초 개념 |
| [02_performance_cost.md](database/02_performance_cost.md) | 정렬 비용, 저장소 속도 |
| [03_index_design_guide.md](database/03_index_design_guide.md) | 인덱스 설계 실무 가이드 |
| [04_scaling_partitioning_sharding.md](database/04_scaling_partitioning_sharding.md) | 파티셔닝, 샤딩, 분산 DB |
| [index_btree_overview.md](database/index_btree_overview.md) | 인덱스 & B+Tree 개요 |

### 2. Software Engineering

아키텍처 패턴 및 설계 원칙

| File | Description |
|------|-------------|
| [SOLID.md](software_engineering/SOLID.md) | SOLID 원칙 완벽 가이드 |
| [solid_philosophy.md](software_engineering/solid_philosophy.md) | SOLID의 공학적 철학 |
| [architecture_classification.md](software_engineering/architecture_classification.md) | 아키텍처 분류 체계 |
| [architectural_patterns.md](software_engineering/architectural_patterns.md) | 아키텍처 패턴 기본 |
| [software_architecture_complete_guide.md](software_engineering/software_architecture_complete_guide.md) | 소프트웨어 개념 완전 분류 |
| [hexagonal_facade_usecase.md](software_engineering/hexagonal_facade_usecase.md) | 헥사고날 아키텍처 |
| [msa_api_aggregation.md](software_engineering/msa_api_aggregation.md) | MSA API 호출 문제 |

### 3. Interview Concepts

면접 대비 필수 CS 개념

| File | Description |
|------|-------------|
| [cors.md](interview_concepts/cors.md) | CORS |
| [cookie_vs_session.md](interview_concepts/cookie_vs_session.md) | Cookie vs Session |
| [jwt.md](interview_concepts/jwt.md) | JWT |
| [database_acid.md](interview_concepts/database_acid.md) | ACID 원칙 |
| [tcp_vs_udp.md](interview_concepts/tcp_vs_udp.md) | TCP vs UDP |
| [sync_async.md](interview_concepts/sync_async.md) | 동기 vs 비동기 |
| [os_process_thread.md](interview_concepts/os_process_thread.md) | 프로세스 vs 스레드 |
| [os_deadlock.md](interview_concepts/os_deadlock.md) | 데드락 |
| [oop_principles.md](interview_concepts/oop_principles.md) | OOP 4대 원칙 |
| [restful_api_design.md](interview_concepts/restful_api_design.md) | RESTful API 설계 |
| [call_by_value_vs_reference.md](interview_concepts/call_by_value_vs_reference.md) | Call by Value/Reference |
| [sql_injection.md](interview_concepts/sql_injection.md) | SQL Injection |

### 4. Caching

캐싱 전략 및 도구

| File | Description |
|------|-------------|
| [00_the_need_for_caching.md](caching/00_the_need_for_caching.md) | 캐싱의 필요성 |
| [01_introduction.md](caching/01_introduction.md) | 캐싱 소개 |
| [02_strategies.md](caching/02_strategies.md) | 캐싱 전략 |
| [03_implementation_details.md](caching/03_implementation_details.md) | 구현 세부사항 |
| [04_consistency.md](caching/04_consistency.md) | 일관성 |
| [05_common_issues.md](caching/05_common_issues.md) | 일반적인 이슈 |
| [06_patterns_anti_patterns.md](caching/06_patterns_anti_patterns.md) | 패턴 및 안티패턴 |
| [07_tools.md](caching/07_tools.md) | 도구 (Redis, Memcached) |
| [08_managed_caching_solutions.md](caching/08_managed_caching_solutions.md) | 관리형 솔루션 |

### 5. Framework

백엔드 프레임워크

- **[Spring](framework/spring/)** - Spring Boot, JPA, QueryDSL, Security
- **[Rails](framework/rails/)** - Ruby on Rails, ActiveRecord
- **[Comparisons](framework/comparisons/)** - 프레임워크 비교 분석

### 6. Kubernetes

- [kubernetes_basics.md](kubernetes/kubernetes_basics.md) - 쿠버네티스 기초