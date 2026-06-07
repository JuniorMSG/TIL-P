<!-- TOC -->
* [마이크로서비스 아키텍처 (Microservices Architecture)](#마이크로서비스-아키텍처-microservices-architecture)
  * [1. 핵심 원칙 및 특징 (Core Principles & Characteristics)](#1-핵심-원칙-및-특징-core-principles--characteristics)
  * [2. 모놀리식 아키텍처와의 비교 (vs. Monolithic Architecture)](#2-모놀리식-아키텍처와의-비교-vs-monolithic-architecture)
  * [3. 장점 (Advantages)](#3-장점-advantages)
  * [4. 단점 및 도전 과제 (Disadvantages & Challenges)](#4-단점-및-도전-과제-disadvantages--challenges)
  * [5. 주요 사용 사례 (Common Use Cases)](#5-주요-사용-사례-common-use-cases)
  * [6. 성공적인 도입을 위한 고려사항](#6-성공적인-도입을-위한-고려사항)
* [ETC](#etc)
  * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
  * [영어로 질문한다면?](#영어로-질문한다면)
  * [도움되는 정보](#도움되는-정보)
<!-- TOC -->

# 마이크로서비스 아키텍처 (Microservices Architecture)

마이크로서비스 아키텍처는 **애플리케이션을 작고, 독립적으로 배포 가능한 서비스들의 집합**으로 구축하는 아키텍처 스타일입니다. 각 서비스는 특정 비즈니스 기능(Business Capability)을 중심으로 구현되며, 자체적인 프로세스에서 실행되고, 보통 **HTTP/REST API와 같은 가벼운 메커니즘**을 통해 통신합니다.

이는 전통적인 **모놀리식 아키텍처(Monolithic Architecture)** 와 대비되는 개념으로, 모놀리식은 애플리케이션의 모든 기능이 하나의 큰 코드베이스와 단일 배포 단위로 묶여 있는 방식입니다.

## 1. 핵심 원칙 및 특징 (Core Principles & Characteristics)

* **작고 기능 중심적인 서비스 (Small and Focused on Business Capability):** 각 마이크로서비스는 특정 비즈니스 도메인이나 기능(예: 사용자 관리, 주문 처리, 결제, 상품 목록)에 집중하며, 해당 기능에 대한 책임을 가집니다. (단일 책임 원칙 적용)
* **독립적인 배포 (Independently Deployable):** 각 서비스는 다른 서비스에 영향을 주지 않고 독립적으로 개발, 테스트, 빌드, 배포될 수 있습니다. 이를 통해 더 빠르고 빈번한 배포가 가능해집니다.
* **기술 다양성 (Technology Diversity / Polyglot):** 각 서비스는 특정 기능에 가장 적합한 기술 스택(프로그래밍 언어, 프레임워크, 데이터베이스 등)을 자유롭게 선택하여 구현할 수 있습니다. (Polyglot Programming, Polyglot Persistence)
* **분산 시스템 (Distributed System):** 전체 애플리케이션은 네트워크를 통해 통신하는 여러 서비스로 구성된 분산 시스템입니다.
* **API 기반 통신 (Communication via APIs):** 서비스들은 잘 정의된 API(주로 RESTful API 또는 gRPC, 메시지 큐 등)를 통해 서로 통신합니다. 내부 구현 세부 정보는 숨겨집니다(캡슐화).
* **분산 데이터 관리 (Decentralized Data Management):** 각 서비스는 자체적인 데이터베이스를 소유하고 관리하는 것을 선호합니다. 다른 서비스의 데이터에 직접 접근하는 대신 해당 서비스의 API를 통해 접근합니다.
* **자동화된 인프라 (Infrastructure Automation):** 독립적인 배포와 운영을 효율적으로 관리하기 위해 CI/CD(지속적 통합/지속적 배포), 컨테이너화(Docker), 오케스트레이션(Kubernetes) 등 자동화된 인프라 구축이 필수적입니다.
* **장애 격리 (Fault Isolation):** 한 서비스의 장애가 다른 서비스로 전파되는 것을 최소화하여 전체 시스템의 가용성을 높입니다. (예: 서킷 브레이커 패턴)

## 2. 모놀리식 아키텍처와의 비교 (vs. Monolithic Architecture)

| 특징          | 모놀리식 아키텍처 (Monolithic)        | 마이크로서비스 아키텍처 (Microservices)      |
|:------------|:------------------------------|:----------------------------------|
| **구조**      | 하나의 큰 코드베이스, 단일 배포 단위         | 작고 독립적인 서비스들의 집합, 개별 배포 단위        |
| **배포**      | 전체 애플리케이션을 한 번에 배포            | 각 서비스를 독립적으로 배포 가능                |
| **확장성**     | 전체 애플리케이션 단위로 확장 (비효율적일 수 있음) | 필요한 서비스만 개별적으로 확장 가능 (효율적)        |
| **기술 스택**   | 단일 기술 스택 사용 경향                | 각 서비스별 최적의 기술 스택 선택 가능 (Polyglot) |
| **개발 속도**   | 초기에는 빠를 수 있으나, 커질수록 느려짐       | 서비스별 독립 개발로 초기 복잡성 있으나, 장기적으로 빠름  |
| **장애 영향**   | 한 부분의 장애가 전체 시스템에 영향 줄 수 있음   | 한 서비스 장애가 다른 서비스에 미치는 영향 제한적      |
 *   **복잡성** | 코드베이스 내부의 복잡성 증가              | 시스템 전체(네트워크, 분산 관리)의 복잡성 증가       |
| **데이터 관리**  | 단일 데이터베이스 사용 경향               | 서비스별 데이터베이스 사용 (분산 데이터 관리)        |
| **팀 구조**    | 기능별 팀 또는 대규모 단일 팀             | 서비스별 소규모 독립 팀 (Cross-functional)  |

## 3. 장점 (Advantages)

* **독립적인 개발 및 배포 (Independent Development & Deployment):** 팀은 담당 서비스를 다른 팀과 조율 없이 독립적으로 개발하고 배포할 수 있어 개발 속도와 생산성이 향상됩니다.
* **기술 스택의 유연성 (Technology Flexibility):** 각 서비스에 가장 적합한 기술을 선택할 수 있어 혁신을 촉진하고 최신 기술 도입이 용이합니다.
* **부분적 확장성 (Scalability):** 특정 기능에 대한 부하가 증가하면 해당 서비스만 독립적으로 확장(Scale-out)할 수 있어 자원을 효율적으로 사용합니다.
* **탄력성 (Resilience):** 한 서비스의 장애가 다른 서비스로 전파되는 것을 막아(장애 격리) 전체 시스템의 안정성과 가용성을 높입니다.
* **유지보수 용이성 (Maintainability):** 각 서비스는 코드베이스가 작고 특정 기능에 집중하므로 이해하고 수정하기 쉽습니다.
* **팀 구성의 유연성 (Team Organization):** 작고 독립적인 팀(Two-pizza team)이 각 서비스를 책임지고 개발 및 운영(DevOps)할 수 있어 효율적인 협업과 빠른 의사결정이 가능합니다.

## 4. 단점 및 도전 과제 (Disadvantages & Challenges)

* **분산 시스템의 복잡성 (Distributed System Complexity):** 서비스 간 통신, 네트워크 지연, 부분 실패 처리 등 분산 시스템 고유의 복잡성을 다루어야 합니다.
* **운영 오버헤드 (Operational Overhead):** 배포, 모니터링, 로깅, 서비스 디스커버리 등 관리해야 할 서비스와 인프라가 많아 운영 복잡성이 증가합니다. 강력한 자동화와 DevOps 문화가 필수적입니다.
* **분산 트랜잭션 (Distributed Transactions):** 여러 서비스에 걸쳐 데이터 일관성을 유지하는 트랜잭션 처리가 복잡합니다. Saga 패턴, Two-Phase Commit(2PC) 등의 기법이 필요하지만 구현이 어렵습니다.
* **테스트 복잡성 증가 (Testing Complexity):** 단위 테스트는 간단하지만, 서비스 간의 상호작용을 검증하는 통합 테스트 및 종단간(End-to-End) 테스트는 더 복잡하고 어려워집니다.
* **데이터 일관성 유지 (Data Consistency):** 각 서비스가 자체 데이터를 관리하므로 서비스 간 데이터 일관성을 유지하기 어렵습니다. 결과적 일관성(Eventual Consistency) 모델을 이해하고 적용해야 하는 경우가 많습니다.
* **서비스 간 통신 비용 (Inter-service Communication Cost):** 네트워크를 통한 서비스 호출은 프로세스 내 호출보다 비용(지연 시간, 네트워크 대역폭)이 더 큽니다. 통신 방식과 데이터 직렬화 방식 선택이 중요합니다.
* **개발 문화 및 조직 구조 변화 필요 (Cultural & Organizational Shift):** 성공적인 마이크로서비스 도입을 위해서는 기술뿐만 아니라 개발팀의 문화, 조직 구조, 책임 분담 방식 등의 변화가 수반되어야 합니다.

## 5. 주요 사용 사례 (Common Use Cases)

* **대규모 복잡한 애플리케이션:** 기능이 많고 복잡하여 모놀리식으로 관리하기 어려운 시스템.
* **빠른 개발 및 배포 주기가 필요한 서비스:** 시장 변화에 빠르게 대응하고 새로운 기능을 자주 출시해야 하는 서비스.
* **다양한 기술 스택 활용이 필요한 경우:** 특정 기능에 특화된 기술(예: 머신러닝, 고성능 컴퓨팅)을 도입해야 하는 경우.
* **독립적인 확장이 중요한 서비스:** 서비스별로 부하 패턴이 매우 달라 개별적인 확장이 필요한 경우.
* **여러 팀이 협업하는 대규모 프로젝트:** 팀별로 독립적인 개발 및 배포 단위를 가지는 것이 효율적인 경우.

## 6. 성공적인 도입을 위한 고려사항

* **자동화된 CI/CD 파이프라인:** 빈번하고 안정적인 배포를 위해 필수적입니다.
* **강력한 모니터링 및 로깅:** 분산된 시스템의 상태를 파악하고 문제를 신속하게 진단하기 위해 중앙 집중식 로깅 및 분산 추적 시스템이 필요합니다.
* **서비스 디스커버리 (Service Discovery):** 동적으로 변하는 서비스의 네트워크 위치(IP 주소, 포트)를 찾을 수 있는 메커니즘이 필요합니다. (예: Eureka, Consul, Kubernetes Service)
* **API 게이트웨이 (API Gateway):** 클라이언트 요청의 단일 진입점 역할을 하며, 인증, 로깅, 라우팅, 요청 변환 등의 공통 기능을 처리합니다.
* **분산 추적 (Distributed Tracing):** 여러 서비스에 걸친 요청의 흐름을 추적하여 병목 지점이나 오류 원인을 파악하는 데 사용됩니다. (예: Jaeger, Zipkin)
* **적절한 서비스 분리 기준:** 비즈니스 도메인 경계(Bounded Context)를 기준으로 서비스를 분리하는 것이 중요합니다. 너무 작거나 너무 크게 분리하면 오히려 복잡성이 증가할 수 있습니다.
* **DevOps 문화:** 개발팀과 운영팀이 긴밀하게 협력하고 자동화 도구를 적극적으로 활용하는 문화가 정착되어야 합니다.

마이크로서비스 아키텍처는 많은 장점을 제공하지만, 그에 상응하는 복잡성과 운영 부담이 따릅니다. 따라서 무조건적인 도입보다는 프로젝트의 규모, 복잡성, 팀의 역량, 조직 문화 등을 종합적으로 고려하여 신중하게 결정해야 합니다.

---

# ETC

## 기억해두면 좋은 영어 표현

* **Microservices Architecture:** 마이크로서비스 아키텍처
* **Monolithic Architecture:** 모놀리식 아키텍처
* **Independently Deployable:** 독립적으로 배포 가능한
* **Business Capability:** 비즈니스 기능/역량
* **Technology Diversity / Polyglot:** 기술 다양성
* **Decentralized Data Management:** 분산 데이터 관리
* **Infrastructure Automation:** 인프라 자동화 (CI/CD, IaC 등)
* **Fault Isolation:** 장애 격리
* **Circuit Breaker Pattern:** 서킷 브레이커 패턴 (장애 전파 방지 패턴)
* **Scalability:** 확장성
* **Resilience:** 탄력성 (장애로부터 회복하는 능력)
* **Operational Overhead:** 운영 오버헤드/부담
* **Distributed Transaction:** 분산 트랜잭션
* **Eventual Consistency:** 결과적 일관성
* **Service Discovery:** 서비스 디스커버리
* **API Gateway:** API 게이트웨이
* **Distributed Tracing:** 분산 추적
* **Bounded Context:** (도메인 주도 설계의) 경계 컨텍스트 (서비스 분리 기준)
* **DevOps:** 데브옵스 (개발과 운영의 통합 문화/프랙티스)

## 영어로 질문한다면?

* "Can you explain the Microservices Architecture?"
* "Provide a detailed overview of Microservices, including its principles, pros, cons, and comparison with Monolithic architecture."
* "Generate Markdown content describing Microservices Architecture and the challenges involved in implementing it."

## 도움되는 정보

* **현대 백엔드 개발의 주류:** 마이크로서비스는 현재 많은 기업에서 채택하고 있는 주요 아키텍처 스타일 중 하나입니다. 특히 클라우드 네이티브 환경과 잘 맞아떨어지며, 대규모 서비스를 구축하고 운영하는 데 효과적입니다. 따라서 마이크로서비스에 대한 이해와 경험은 백엔드 개발자로서 매우 중요한 경쟁력입니다.
* **기술 스택 확장 기회:** 마이크로서비스 환경에서는 다양한 기술(컨테이너, 오케스트레이션, 메시지 큐, 다양한 DB, 모니터링 도구 등)을 접하고 활용할 기회가 많습니다. 이는 개발자로서 기술 스펙트럼을 넓히는 좋은 기회가 될 수 있습니다.
* **설계 및 운영 능력 강조:** 단순히 코딩 능력뿐만 아니라, 분산 시스템 설계, 트레이드오프 분석, 자동화된 인프라 구축 및 운영 능력 등이 중요하게 요구됩니다. 면접 시 관련 경험과 고민을 잘 어필하는 것이 중요합니다. 예를 들어, "어떤 기준으로 서비스를 분리했는지", "분산 트랜잭션 문제를 어떻게 해결했는지", "서비스 장애 시 어떻게 대응하는지" 등에 대한 질문이 나올 수 있습니다.
* **DevOps 역량:** 마이크로서비스는 DevOps 문화와 밀접하게 연관되어 있습니다. CI/CD 파이프라인 구축, 인프라 코드(IaC) 관리, 모니터링 시스템 구축 등 운영 측면의 기술과 경험도 중요하게 평가받습니다.
