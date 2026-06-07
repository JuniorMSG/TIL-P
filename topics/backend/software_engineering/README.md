<!-- TOC -->

* [🏗️ 소프트웨어 아키텍처 (Software Architecture)](#-소프트웨어-아키텍처-software-architecture)
    * [학습 목표](#학습-목표)
    * [🧭 네비게이션](#-네비게이션)
        * [Phase 1. 🎯 기초 다지기 (Foundation)](#phase-1--기초-다지기-foundation)
        * [Phase 2. 🎨 디자인 패턴 (Design Patterns)](#phase-2--디자인-패턴-design-patterns)
        * [Phase 3. 🏛️ 아키텍처 스타일 (Architecture Styles)](#phase-3--아키텍처-스타일-architecture-styles)
        * [Phase 4. 🌐 아키텍처 패턴 (Architecture Patterns)](#phase-4--아키텍처-패턴-architecture-patterns)
        * [Phase 5. 🚀 고급 주제 (Advanced Topics)](#phase-5--고급-주제-advanced-topics)
    * [디렉토리 구조](#디렉토리-구조)
    * [아키텍처 학습 맵](#아키텍처-학습-맵)

<!-- TOC -->

# 🏗️ 소프트웨어 아키텍처 (Software Architecture)

## 학습 목표

* 소프트웨어 아키텍처의 기본 개념과 설계 원칙을 이해하고 실무에 적용
* 다양한 디자인 패턴을 학습하고 적절한 상황에서 활용할 수 있는 능력 배양
* 계층형, Clean Architecture 등 주요 아키텍처 스타일의 특징과 적용 방법 습득
* Monolithic부터 Microservices까지 다양한 아키텍처 패턴 이해
* 확장 가능하고 유지보수 가능한 시스템 설계 및 아키텍처 의사결정 역량 강화

## 🧭 네비게이션

### Phase 1. 🎯 기초 다지기 (Foundation)

* **[1-1. 아키텍처 기본 개념](/architecture/01_foundation/01_basic_concepts.md)** (Week 1-2)
    * 소프트웨어 아키텍처란 무엇인가?
    * 좋은 아키텍처의 특징
    * 관심사의 분리 (Separation of Concerns)
    * 실습: 현재 프로젝트 아키텍처 분석

* **[1-2. SOLID 원칙](/architecture/01_foundation/02_solid_principles.md)** (Week 3-4)
    * SRP (Single Responsibility Principle) - 단일 책임 원칙
    * OCP (Open-Closed Principle) - 개방-폐쇄 원칙
    * LSP (Liskov Substitution Principle) - 리스코프 치환 원칙
    * ISP (Interface Segregation Principle) - 인터페이스 분리 원칙
    * DIP (Dependency Inversion Principle) - 의존성 역전 원칙
    * 실습: SOLID 적용 리팩토링

* **[1-3. 기타 설계 원칙](/architecture/01_foundation/03_other_principles.md)** (Week 5-6)
    * DRY (Don't Repeat Yourself)
    * KISS (Keep It Simple, Stupid)
    * YAGNI (You Aren't Gonna Need It)
    * 실습: 코드 중복 제거 및 단순화

* **[1-4. UML & 다이어그램](/architecture/01_foundation/04_uml_diagrams.md)** (Week 7-8)
    * 클래스 다이어그램 (Class Diagram)
    * 시퀀스 다이어그램 (Sequence Diagram)
    * 컴포넌트 다이어그램 (Component Diagram)
    * 실습: Mermaid/PlantUML로 시스템 다이어그램 작성

### Phase 2. 🎨 디자인 패턴 (Design Patterns)

* **[2-1. 생성 패턴](/architecture/02_design_patterns/01_creational_patterns.md)** (Week 9-12)
    * Factory Pattern - 객체 생성 캡슐화
    * Abstract Factory Pattern - 관련 객체 군 생성
    * Builder Pattern - 복잡한 객체 단계별 생성
    * Singleton Pattern - 단일 인스턴스 보장
    * Prototype Pattern - 객체 복제
    * 실습: 각 패턴별 실전 예제 구현

* **[2-2. 구조 패턴](/architecture/02_design_patterns/02_structural_patterns.md)** (Week 13-16)
    * Adapter Pattern - 인터페이스 호환성
    * Decorator Pattern - 동적 기능 추가
    * Proxy Pattern - 접근 제어
    * Facade Pattern - 복잡한 시스템 단순화
    * Composite Pattern - 트리 구조 표현
    * 실습: 레거시 시스템 통합

* **[2-3. 행위 패턴](/architecture/02_design_patterns/03_behavioral_patterns.md)** (Week 17-20)
    * Strategy Pattern - 알고리즘 캡슐화
    * Observer Pattern - 이벤트 구독
    * Command Pattern - 요청 객체화
    * Template Method Pattern - 알고리즘 골격 정의
    * State Pattern - 상태 기반 행위 변경
    * Chain of Responsibility Pattern - 요청 처리 체인
    * 실습: 복잡한 비즈니스 로직 구현

* **[2-4. 실전 프로젝트](/architecture/02_design_patterns/04_practical_project.md)** (Week 21-24)
    * 여러 패턴을 조합한 미니 프로젝트
    * 패턴 선택 기준과 트레이드오프
    * 코드 리뷰 및 개선
    * 실습: 전자상거래 시스템 설계

### Phase 3. 🏛️ 아키텍처 스타일 (Architecture Styles)

* **[3-1. Layered Architecture](/architecture/03_architecture_styles/01_layered_architecture.md)** (Month 7)
    * 계층형 아키텍처의 개념과 원리
    * Presentation, Business, Data Access Layer
    * 각 계층의 책임과 통신 방법
    * 장단점 및 적용 사례
    * 실습: 3-Tier 웹 애플리케이션 구현

* **[3-2. MVC / MVVM](/architecture/03_architecture_styles/02_mvc_mvvm.md)** (Month 8)
    * MVC (Model-View-Controller) 패턴
    * MVVM (Model-View-ViewModel) 패턴
    * MVP (Model-View-Presenter) 패턴
    * 각 패턴의 차이점과 적용 시나리오
    * 실습: Spring MVC 프로젝트

* **[3-3. Clean Architecture](/architecture/03_architecture_styles/03_clean_architecture.md)** (Month 9)
    * Uncle Bob의 Clean Architecture
    * 의존성 규칙 (Dependency Rule)
    * Use Case 중심 설계
    * Entity, Use Case, Interface Adapter, Framework
    * 실습: Clean Architecture 기반 프로젝트

* **[3-4. Hexagonal Architecture & DDD](/architecture/03_architecture_styles/04_hexagonal_ddd.md)** (Month 10)
    * Hexagonal Architecture (Ports & Adapters)
    * Domain-Driven Design 기초
    * Bounded Context와 Aggregate
    * 도메인 모델링 전략
    * 실습: DDD 기반 주문 시스템 설계

### Phase 4. 🌐 아키텍처 패턴 (Architecture Patterns)

* **[4-1. Monolithic Architecture](/architecture/04_architecture_patterns/01_monolithic.md)** (Month 11-12)
    * Monolithic 아키텍처의 이해
    * 모듈화 전략과 패키지 구조
    * Modular Monolith 접근법
    * 장단점 및 언제 사용할 것인가
    * 실습: 모놀리식 애플리케이션 설계

* **[4-2. Microservices Architecture](/architecture/04_architecture_patterns/02_microservices.md)** (Month 13-14)
    * 마이크로서비스의 개념과 특징
    * 서비스 분리 전략 (Domain-Driven)
    * API Gateway, Service Discovery
    * Service Mesh와 통신 패턴
    * 실습: 간단한 마이크로서비스 구축

* **[4-3. Event-Driven Architecture](/architecture/04_architecture_patterns/03_event_driven.md)** (Month 15-16)
    * 이벤트 기반 아키텍처의 원리
    * Message Queue (Kafka, RabbitMQ)
    * Event Sourcing 패턴
    * Saga 패턴으로 분산 트랜잭션 처리
    * 실습: 이벤트 기반 주문 시스템

* **[4-4. CQRS & Serverless](/architecture/04_architecture_patterns/04_cqrs_serverless.md)** (Month 17-18)
    * CQRS (Command Query Responsibility Segregation)
    * Read/Write 모델 분리
    * Serverless Architecture 개념
    * AWS Lambda, Cloud Functions
    * 실습: CQRS 패턴 적용

### Phase 5. 🚀 고급 주제 (Advanced Topics)

* **[5-1. 성능 최적화](/architecture/05_advanced/01_performance_optimization.md)**
    * 캐싱 전략 (Redis, CDN)
    * 데이터베이스 최적화 (인덱싱, 쿼리 튜닝)
    * 비동기 처리와 병렬 처리
    * 부하 테스트 및 프로파일링
    * 실습: 성능 병목 지점 분석 및 개선

* **[5-2. 보안 아키텍처](/architecture/05_advanced/02_security_architecture.md)**
    * 인증/인가 (OAuth 2.0, JWT, OIDC)
    * API 보안 (Rate Limiting, API Key)
    * 보안 취약점 대응 (OWASP Top 10)
    * 데이터 암호화 및 보안 통신
    * 실습: 보안 아키텍처 설계

* **[5-3. 확장성 & 가용성](/architecture/05_advanced/03_scalability_availability.md)**
    * 수평 확장 vs 수직 확장
    * 로드 밸런싱 전략
    * Circuit Breaker 패턴
    * Retry, Fallback, Timeout 전략
    * 실습: 고가용성 시스템 설계

* **[5-4. 클라우드 아키텍처](/architecture/05_advanced/04_cloud_architecture.md)**
    * AWS/GCP/Azure 아키텍처 패턴
    * 컨테이너 오케스트레이션 (Kubernetes)
    * CI/CD 파이프라인 구축
    * Infrastructure as Code (Terraform)
    * 실습: 클라우드 네이티브 애플리케이션

* **[5-5. 아키텍처 의사결정](/architecture/05_advanced/05_architecture_decisions.md)**
    * ADR (Architecture Decision Records) 작성법
    * 트레이드오프 분석 방법
    * 기술 스택 선정 기준
    * 아키텍처 리뷰 프로세스
    * 실습: ADR 문서 작성

## 디렉토리 구조

```
architecture/
├── README.md                              # 아키텍처 개요 및 네비게이션
│
├── 01_foundation/                         # Phase 1: 기초 다지기
│   ├── README.md
│   ├── 01_basic_concepts.md               # 아키텍처 기본 개념
│   ├── 02_solid_principles.md             # SOLID 원칙
│   ├── 03_other_principles.md             # DRY, KISS, YAGNI
│   └── 04_uml_diagrams.md                 # UML & 다이어그램
│
├── 02_design_patterns/                    # Phase 2: 디자인 패턴
│   ├── README.md
│   ├── 01_creational_patterns.md          # 생성 패턴
│   ├── 02_structural_patterns.md          # 구조 패턴
│   ├── 03_behavioral_patterns.md          # 행위 패턴
│   └── 04_practical_project.md            # 실전 프로젝트
│
├── 03_architecture_styles/                # Phase 3: 아키텍처 스타일
│   ├── README.md
│   ├── 01_layered_architecture.md         # 계층형 아키텍처
│   ├── 02_mvc_mvvm.md                     # MVC/MVVM
│   ├── 03_clean_architecture.md           # Clean Architecture
│   └── 04_hexagonal_ddd.md                # Hexagonal & DDD
│
├── 04_architecture_patterns/              # Phase 4: 아키텍처 패턴
│   ├── README.md
│   ├── 01_monolithic.md                   # Monolithic
│   ├── 02_microservices.md                # Microservices
│   ├── 03_event_driven.md                 # Event-Driven
│   └── 04_cqrs_serverless.md              # CQRS & Serverless
│
└── 05_advanced/                           # Phase 5: 고급 주제
    ├── README.md
    ├── 01_performance_optimization.md     # 성능 최적화
    ├── 02_security_architecture.md        # 보안 아키텍처
    ├── 03_scalability_availability.md     # 확장성 & 가용성
    ├── 04_cloud_architecture.md           # 클라우드 아키텍처
    └── 05_architecture_decisions.md       # 아키텍처 의사결정
```

## 아키텍처 학습 맵

```mermaid
graph TD
    A[Software Architecture] --> B[Phase 1: Foundation]
    A --> C[Phase 2: Design Patterns]
    A --> D[Phase 3: Architecture Styles]
    A --> E[Phase 4: Architecture Patterns]
    A --> F[Phase 5: Advanced Topics]
    
    B --> B1[1-1. 기본 개념<br/>01_basic_concepts.md]
    B --> B2[1-2. SOLID 원칙<br/>02_solid_principles.md]
    B --> B3[1-3. 기타 설계 원칙<br/>03_other_principles.md]
    B --> B4[1-4. UML & 다이어그램<br/>04_uml_diagrams.md]
    
    C --> C1[2-1. 생성 패턴<br/>01_creational_patterns.md]
    C --> C2[2-2. 구조 패턴<br/>02_structural_patterns.md]
    C --> C3[2-3. 행위 패턴<br/>03_behavioral_patterns.md]
    C --> C4[2-4. 실전 프로젝트<br/>04_practical_project.md]
    
    D --> D1[3-1. Layered Architecture<br/>01_layered_architecture.md]
    D --> D2[3-2. MVC/MVVM<br/>02_mvc_mvvm.md]
    D --> D3[3-3. Clean Architecture<br/>03_clean_architecture.md]
    D --> D4[3-4. Hexagonal & DDD<br/>04_hexagonal_ddd.md]
    
    E --> E1[4-1. Monolithic<br/>01_monolithic.md]
    E --> E2[4-2. Microservices<br/>02_microservices.md]
    E --> E3[4-3. Event-Driven<br/>03_event_driven.md]
    E --> E4[4-4. CQRS & Serverless<br/>04_cqrs_serverless.md]
    
    F --> F1[5-1. 성능 최적화<br/>01_performance_optimization.md]
    F --> F2[5-2. 보안 아키텍처<br/>02_security_architecture.md]
    F --> F3[5-3. 확장성 & 가용성<br/>03_scalability_availability.md]
    F --> F4[5-4. 클라우드 아키텍처<br/>04_cloud_architecture.md]
    F --> F5[5-5. 아키텍처 의사결정<br/>05_architecture_decisions.md]
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> C1
    
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> D1
    
    D1 --> D2
    D2 --> D3
    D3 --> D4
    D4 --> E1
    
    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> F1
    
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> F5
    
    classDef phase1 fill:#ff6b6b,stroke:#c92a2a,color:#fff;
    classDef phase2 fill:#ffd93d,stroke:#f77f00,color:#000;
    classDef phase3 fill:#4ecdc4,stroke:#0a9396,color:#fff;
    classDef phase4 fill:#95e1d3,stroke:#38b000,color:#000;
    classDef phase5 fill:#a8dadc,stroke:#457b9d,color:#000;
    
    class B,B1,B2,B3,B4 phase1;
    class C,C1,C2,C3,C4 phase2;
    class D,D1,D2,D3,D4 phase3;
    class E,E1,E2,E3,E4 phase4;
    class F,F1,F2,F3,F4,F5 phase5;
```

---

## 📖 학습 가이드

### 실습 프로젝트 아이디어

```
Phase 1: 간단한 CRUD 애플리케이션 리팩토링
Phase 2: 전자상거래 주문 시스템
Phase 3: 블로그 플랫폼 (Clean Architecture)
Phase 4: 마이크로서비스 기반 배달 앱
Phase 5: 대용량 트래픽 처리 시스템
```

---

## 💡 추천 학습 자료

### 📚 필독서

```
기초:
- Clean Code (Robert C. Martin)
- Refactoring (Martin Fowler)

디자인 패턴:
- Design Patterns (GoF)
- Head First Design Patterns

아키텍처:
- Clean Architecture (Robert C. Martin)
- Patterns of Enterprise Application Architecture (Martin Fowler)
- Domain-Driven Design (Eric Evans)
- Building Microservices (Sam Newman)
```

### 🌐 온라인 리소스

```
- refactoring.guru (디자인 패턴)
- martinfowler.com (아키텍처 패턴)
- microservices.io (마이크로서비스)
- 12factor.net (클라우드 네이티브)
```