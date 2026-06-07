# Software Architecture

소프트웨어 아키텍처, 설계 패턴, 개발 방법론에 대한 학습 자료를 정리한 디렉토리입니다.

## 목차

### 1. 프로그래밍 패러다임 (Programming Paradigms)

- **[객체 지향 프로그래밍](paradigms/object_oriented_programming/README.md)**
  - [핵심 개념](paradigms/object_oriented_programming/core_concepts.md) - 클래스, 객체, 캡슐화, 상속, 다형성, 추상화
  - [SOLID 원칙](paradigms/object_oriented_programming/design_principles_solid.md) - SRP, OCP, LSP, ISP, DIP
  - [다른 패러다임과 비교](paradigms/object_oriented_programming/comparison_other_paradigms.md)

- **[함수형 프로그래밍](paradigms/functional_programming/README.md)**
  - [순수 함수](paradigms/functional_programming/basic_concepts/pure_functions.md)
  - [불변성](paradigms/functional_programming/basic_concepts/immutability.md)
  - [일급 함수](paradigms/functional_programming/basic_concepts/first_class_functions.md)
  - [부작용 회피](paradigms/functional_programming/basic_concepts/avoiding_side_effects.md)

### 2. 아키텍처 스타일 (Architecture Styles)

- **[마이크로서비스](architecture_styles/microservices.md)** - 서비스 분리, 독립 배포, 분산 시스템
- **[이벤트 기반 아키텍처](architecture_styles/event_driven.md)** - 이벤트 생산자/소비자, Pub/Sub, 이벤트 스트리밍

### 3. 개발 방법론 (Development Methodologies)

- **[도메인 주도 설계 (DDD)](methodologies/domain_driven_design.md)** - 유비쿼터스 언어, 바운디드 컨텍스트, 애그리거트
- **[CQRS](methodologies/command_query_responsibility_segregation.md)** - 명령/쿼리 분리, 이벤트 소싱

### 4. 패턴 (Patterns)

- **[패턴 소개](patterns/introduction.md)** - 디자인 패턴의 정의, GoF, 분류

- **아키텍처 패턴**
  - [클린 아키텍처](patterns/architecture/clean_architecture.md)
  - [헥사고날 아키텍처](patterns/architecture/hexagonal.md)
  - [사가 패턴](patterns/architecture/saga_pattern.md)
  - [서버 주도 UI](patterns/architecture/server-driven_ui.md)

- **디자인 패턴**
  - [싱글톤](patterns/design/singleton.md)
  - [팩토리](patterns/design/factory.md)
  - [옵저버](patterns/design/observer.md)
  - [템플릿 메소드](patterns/design/template_method_pattern.md)

### 5. 테스팅 (Testing)

- **[단위 테스트](testing/unit_testing.md)** - 테스트 작성 원칙, 모킹, TDD
- **[통합 테스트](testing/integration_testing.md)** - E2E 테스트, 테스트 자동화

### 6. 시스템 디자인 (System Design)

- **[playbook.md](system_design/playbook.md)** - 면접 7-STEP 플레이북 (가장 먼저)
- **[cap_pacelc.md](system_design/cap_pacelc.md)** - CAP / PACELC / Polyglot
- **[consistency_models.md](system_design/consistency_models.md)** - 일관성 7가지 강도
- **[replication.md](system_design/replication.md)** - Master-Slave, 동기/비동기, Read Replica
- **[sharding.md](system_design/sharding.md)** - Partitioning vs Sharding, 도메인·키
- **[olap_oltp.md](system_design/olap_oltp.md)** - OLTP vs OLAP, CDC/Outbox/ETL, CQRS
- **[outbox_pattern.md](system_design/outbox_pattern.md)** - DB↔Kafka 원자성
- **[idempotency.md](system_design/idempotency.md)** - 멱등성, Idempotency Key
- **[saga.md](system_design/saga.md)** - 분산 트랜잭션 보상
- **[snowflake_id.md](system_design/snowflake_id.md)** - 64bit 분산 ID
- **[consistent_hashing.md](system_design/consistent_hashing.md)** - Hash Ring, vnode
- **[load_balancer.md](system_design/load_balancer.md)** - L4/L7, 알고리즘
- **[resilience_patterns.md](system_design/resilience_patterns.md)** - Retry/Timeout/Backoff/Bulkhead/Fallback
- **[circuit_breaker.md](system_design/circuit_breaker.md)** - 외부 호출 차단
- **[failover.md](system_design/failover.md)** - Failover/Failback + RTO/RPO
- **[rate_limiter.md](system_design/rate_limiter.md)** - Token Bucket, 분산 카운터
- **[fan_out.md](system_design/fan_out.md)** - Fan-out on Write/Read
- **[backfill.md](system_design/backfill.md)** - 과거 데이터 채우기
- **[c4_model.md](system_design/c4_model.md)** - C4 다이어그램 표기법 (Level 2 메인)
- **[capacity_estimation.md](system_design/capacity_estimation.md)** - QPS·저장 추정
- **[caching_layers.md](system_design/caching_layers.md)** - 캐시 계층 (CDN→Redis→DB)
- **[async_counter.md](system_design/async_counter.md)** - 비동기 카운터 패턴
- **[url_shortener.md](system_design/url_shortener.md)** - 케이스: bit.ly 설계

## 디렉토리 구조

```
architecture/
├── README.md
├── architecture_styles/
│   ├── README.md
│   ├── event_driven.md
│   └── microservices.md
├── methodologies/
│   ├── README.md
│   ├── command_query_responsibility_segregation.md
│   └── domain_driven_design.md
├── paradigms/
│   ├── functional_programming/
│   │   ├── README.md
│   │   └── basic_concepts/
│   │       ├── avoiding_side_effects.md
│   │       ├── first_class_functions.md
│   │       ├── immutability.md
│   │       └── pure_functions.md
│   └── object_oriented_programming/
│       ├── README.md
│       ├── comparison_other_paradigms.md
│       ├── core_concepts.md
│       └── design_principles_solid.md
├── patterns/
│   ├── README.md
│   ├── introduction.md
│   ├── architecture/
│   │   ├── README.md
│   │   ├── clean_architecture.md
│   │   ├── hexagonal.md
│   │   ├── saga_pattern.md
│   │   └── server-driven_ui.md
│   └── design/
│       ├── README.md
│       ├── factory.md
│       ├── observer.md
│       ├── singleton.md
│       └── template_method_pattern.md
└── testing/
    ├── README.md
    ├── integration_testing.md
    └── unit_testing.md
```

## 참고 자료

### 도서
- "Clean Architecture" by Robert C. Martin
- "Domain-Driven Design" by Eric Evans
- "Design Patterns: Elements of Reusable Object-Oriented Software" by Gang of Four
- "Building Microservices" by Sam Newman
- "Test-Driven Development: By Example" by Kent Beck

### 온라인 리소스
- [Martin Fowler's Blog](https://martinfowler.com)
- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)
- [DDD Community](https://dddcommunity.org/)