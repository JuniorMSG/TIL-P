<!-- TOC -->
  * [마이크로서비스 아키텍처 (Microservices Architecture - MSA)](#마이크로서비스-아키텍처-microservices-architecture---msa)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. 주요 특징](#1-주요-특징)
      * [2. 장점 (Pros) - 모놀리식 대비](#2-장점-pros---모놀리식-대비)
      * [3. 단점 (Cons) - 모놀리식 대비](#3-단점-cons---모놀리식-대비)
      * [4. 언제 사용될까?](#4-언제-사용될까)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## 마이크로서비스 아키텍처 (Microservices Architecture - MSA)

모놀리식 아키텍처의 한계를 극복하기 위해 등장한 현대적인 애플리케이션 설계 방식 중 하나입니다.

### 📚 요약 (Summary)

**마이크로서비스 아키텍처(MSA)**는 **하나의 큰 애플리케이션을 여러 개의 작고 독립적인 서비스들의 집합으로 나누어 구축하는 아키텍처 스타일**입니다. 각 서비스는 특정 비즈니스 기능(Business Capability)에 초점을 맞추고, 자체 프로세스에서 실행되며, 일반적으로 HTTP/REST API와 같은 가벼운 프로토콜을 통해 통신합니다.

핵심은 각 서비스가 **독립적으로 개발, 테스트, 배포, 확장**될 수 있다는 점입니다. 이는 변화에 대한 빠른 대응, 기술 다양성 확보, 장애 격리 등의 이점을 제공하지만, 분산 시스템 관리의 복잡성이라는 단점도 가집니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. 주요 특징

* **서비스 단위 분할 (Service Decomposition):** 애플리케이션을 비즈니스 기능(예: 사용자 관리, 상품 관리, 주문 관리, 결제 관리)을 기준으로 작고 응집력 있는 서비스들로 분할합니다.
* **독립적인 배포 (Independent Deployment):** 각 마이크로서비스는 다른 서비스에 영향을 주지 않고 독립적으로 빌드, 테스트, 배포될 수 있습니다. 이를 통해 더 빠르고 빈번한 배포가 가능해집니다.
* **기술 다양성 (Technology Heterogeneity):** 각 서비스는 특정 기능에 가장 적합한 프로그래밍 언어, 프레임워크, 데이터베이스 기술을 자유롭게 선택하여 구현할 수 있습니다. (Polyglot Programming, Polyglot Persistence)
* **분산 시스템 (Distributed System):** 서비스들은 네트워크를 통해 서로 통신합니다 (주로 REST API, gRPC, 메시지 큐 등 사용). 이는 네트워크 지연, 장애 가능성 등 분산 시스템의 복잡성을 내포합니다.
* **독립적인 데이터 관리 (Decentralized Data Management):** 각 서비스는 자체적인 데이터베이스를 소유하고 관리하는 것을 선호합니다. 다른 서비스는 해당 서비스의 API를 통해서만 데이터에 접근해야 합니다. (Database per Service 패턴)
* **자동화된 인프라 (Infrastructure Automation):** 독립적인 배포와 운영을 효율적으로 관리하기 위해 CI/CD 파이프라인, 컨테이너화(Docker), 오케스트레이션(Kubernetes), 모니터링 등의 자동화된 인프라 구축이 매우 중요합니다.
* **장애 격리 (Fault Isolation):** 한 서비스에 장애가 발생하더라도 해당 서비스의 기능만 영향을 받고, 전체 시스템의 장애로 확산될 가능성이 낮습니다. (단, 서비스 간 의존성 설계에 따라 영향 범위는 달라질 수 있음)
* **조직 구조 반영 (Conway's Law):** 서비스 경계는 종종 조직의 팀 구조와 일치합니다. 작은 규모의 자율적인 팀이 각 서비스를 책임지고 개발/운영하는 방식에 적합합니다.

#### 2. 장점 (Pros) - 모놀리식 대비

* **높은 확장성 (High Scalability):** 특정 서비스에 부하가 집중될 경우, 해당 서비스만 독립적으로 확장(Scale-out)할 수 있어 자원을 효율적으로 사용할 수 있습니다.
* **기술 유연성 및 혁신 (Technology Flexibility & Innovation):** 각 서비스별로 최신 기술이나 다른 기술 스택을 도입하기 용이합니다. 전체 시스템에 영향을 주지 않고 새로운 시도를 할 수 있습니다.
* **빠르고 빈번한 배포 (Faster & Frequent Deployment):** 서비스 단위로 독립적인 배포가 가능하므로, 기능 개선이나 버그 수정 사항을 더 빠르게 사용자에게 전달할 수 있습니다 (CI/CD).
* **향상된 장애 격리 (Improved Fault Isolation):** 특정 서비스의 장애가 전체 시스템의 중단으로 이어질 가능성을 줄여 시스템의 전반적인 가용성(Availability)과 복원력(Resilience)을 높입니다.
* **팀 자율성 및 생산성 향상 (Team Autonomy & Productivity):** 작은 규모의 팀이 특정 서비스에 대한 소유권을 가지고 독립적으로 개발 및 운영할 수 있어 책임감이 명확해지고 개발 속도를 높일 수 있습니다.
* **코드베이스 관리 용이 (Easier Codebase Management):** 각 서비스의 코드베이스는 상대적으로 작고 특정 기능에 집중되어 있어 이해하고 유지보수하기가 더 쉽습니다.

#### 3. 단점 (Cons) - 모놀리식 대비

* **분산 시스템의 복잡성 (Complexity of Distributed Systems):**
* **네트워크 통신:** 서비스 간 통신 시 네트워크 지연(latency) 및 실패 가능성을 고려해야 합니다.
* **분산 트랜잭션:** 여러 서비스에 걸쳐 데이터 일관성을 유지하는 것이 매우 어렵습니다 (Saga 패턴 등 복잡한 패턴 필요).
* **최종 일관성 (Eventual Consistency):** 실시간 데이터 일관성을 보장하기 어려워, 최종적으로 데이터가 일관성을 가지는 모델을 수용해야 할 수 있습니다.
* **운영 오버헤드 증가 (Increased Operational Overhead):** 관리해야 할 서비스, 데이터베이스, 배포 파이프라인, 서버 인스턴스 등이 크게 늘어나 운영 및 모니터링의 복잡성이 증가합니다. (DevOps 문화 및 자동화 도구 필수)
* **테스트 복잡성 증가 (Increased Testing Complexity):** 개별 서비스 테스트는 간단할 수 있지만, 여러 서비스가 상호작용하는 시나리오에 대한 통합 테스트 및 종단간 테스트는 훨씬 복잡해집니다.
* **배포 전략 복잡성 (Complex Deployment Strategies):** 서비스 간 의존성을 고려한 배포 순서, 버전 관리, 블루/그린 배포, 카나리 배포 등 더 정교한 배포 전략이 필요합니다.
* **데이터 관리 복잡성 (Complex Data Management):** 서비스별로 데이터베이스가 분리되면서 여러 데이터 소스에 걸친 쿼리나 데이터 통합이 어려워집니다.
* **개발 환경 설정 복잡성 (Complex Development Setup):** 로컬 개발 환경에서 여러 서비스를 동시에 실행하고 테스트하기 위한 설정이 복잡할 수 있습니다.

#### 4. 언제 사용될까?

* **대규모의 복잡한 애플리케이션:** 기능이 매우 많고 복잡하여 모놀리식으로 관리하기 어려운 시스템.
* **높은 확장성 및 가용성이 요구되는 서비스:** 특정 기능에 대한 트래픽 변동이 크거나, 서비스 중단에 민감한 경우.
* **빠른 개발 속도와 빈번한 배포가 중요한 경우:** 시장 변화에 빠르게 대응해야 하는 비즈니스 환경.
* **다양한 기술 스택을 활용하고자 하는 경우:** 각 기능에 최적화된 기술을 사용하고 싶을 때.
* **조직 구조가 여러 개의 작은 자율 팀으로 구성되어 있거나 구성하려는 경우.**

### 💡 깨달은 점 (Insights)

마이크로서비스 아키텍처는 모놀리식의 단점을 해결하기 위한 강력한 대안이지만, **'은탄환(Silver Bullet)'은 아닙니다.** MSA는 그 자체로 분산 시스템이라는 내재적 복잡성을 가지고 있으며, 이를 효과적으로 관리하기 위해서는 **높은 수준의 기술 역량, 성숙한 DevOps 문화, 그리고 강력한 자동화 인프라**가 필수적입니다.

섣불리 MSA를 도입하면 오히려 개발 및 운영 비용만 증가시키고 관리의 어려움에 직면할 수 있습니다. 따라서 애플리케이션의 특성, 팀의 역량, 조직 문화 등을 종합적으로 고려하여 신중하게 도입을 결정해야 합니다. 종종 **모놀리식으로 시작하여 필요에 따라 점진적으로 마이크로서비스로 전환**하는 전략(예: Strangler Fig Pattern)이 권장되기도 합니다.

---

### 기억해두면 좋은 영어 표현

* **Microservices Architecture (MSA):** 마이크로서비스 아키텍처
* **Service Decomposition:** 서비스 분해
* **Business Capability:** 비즈니스 기능/역량
* **Independent Deployment:** 독립적인 배포
* **Technology Heterogeneity:** 기술 다양성
* **Polyglot Programming / Persistence:** 다양한 언어 사용 / 다양한 데이터 저장소 사용
* **Distributed System:** 분산 시스템
* **Decentralized Data Management:** 분산된 데이터 관리
* **Database per Service:** 서비스당 데이터베이스 패턴
* **Infrastructure Automation:** 인프라 자동화 (CI/CD, IaC 등)
* **Fault Isolation / Resilience:** 장애 격리 / 회복 탄력성
* **Operational Overhead:** 운영 오버헤드/부담
* **Distributed Transaction:** 분산 트랜잭션
* **Eventual Consistency:** 최종 일관성
* **Saga Pattern:** 사가 패턴 (분산 트랜잭션 처리 기법 중 하나)
* **API Gateway:** API 게이트웨이 (MSA의 일반적인 구성 요소)
* **Service Discovery:** 서비스 검색 (MSA의 일반적인 구성 요소)

### 영어로 질문한다면?

* "What is Microservices Architecture (MSA)?"
* "Can you explain the key principles and characteristics of Microservices?"
* "What are the benefits and drawbacks of using Microservices compared to a Monolithic architecture?"
* "What are some common challenges when implementing Microservices?"
* "When is it appropriate to adopt a Microservices Architecture?"
* "How do concepts like API Gateway, Service Discovery, and Decentralized Data Management fit into MSA?"

### 도움될 만한 정보

* **MSA는 트렌드인가?** MSA는 한때 매우 유행했지만, 최근에는 그 복잡성 때문에 모든 상황에 적합하지 않다는 인식이 확산되고 있습니다. "Majestic Monolith"나 "Modular Monolith"와 같이 잘 설계된 모놀리식의 가치도 재조명받고 있습니다. 중요한 것은 상황에 맞는 최적의 아키텍처를 선택하는 것입니다.
* **DevOps의 중요성:** MSA를 성공적으로 운영하기 위해서는 개발(Dev)과 운영(Ops)이 긴밀하게 협력하는 DevOps 문화와 자동화 도구 활용 능력이 필수적입니다.
* **이직 관련:** MSA 설계, 개발, 운영 경험은 많은 현대적인 기술 기업에서 높이 평가하는 역량입니다. 특히 분산 시스템의 문제를 이해하고 해결한 경험(예: 분산 트랜잭션 처리, 서비스 간 통신 최적화, 모니터링 시스템 구축 등)은 강력한 경쟁력이 될 수 있습니다. 면접 시 MSA의 장단점과 실제 경험을 구체적으로 설명할 수 있도록 준비하는 것이 좋습니다.