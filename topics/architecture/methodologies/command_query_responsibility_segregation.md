<!-- TOC -->
* [CQRS (Command Query Responsibility Segregation)](#cqrs-command-query-responsibility-segregation)
  * [1. 핵심 아이디어 (Core Idea)](#1-핵심-아이디어-core-idea)
  * [2. 주요 구성 요소 (Key Components)](#2-주요-구성-요소-key-components)
  * [3. 데이터 동기화 (Data Synchronization)](#3-데이터-동기화-data-synchronization)
  * [4. 장점 (Advantages)](#4-장점-advantages)
  * [5. 단점 및 고려사항 (Disadvantages & Considerations)](#5-단점-및-고려사항-disadvantages--considerations)
  * [6. CQRS와 이벤트 소싱 (CQRS and Event Sourcing)](#6-cqrs와-이벤트-소싱-cqrs-and-event-sourcing)
  * [7. 언제 CQRS를 고려해야 하는가?](#7-언제-cqrs를-고려해야-하는가)
* [ETC](#etc)
  * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
  * [영어로 질문한다면?](#영어로-질문한다면)
  * [도움되는 정보](#도움되는-정보)
<!-- TOC -->

# CQRS (Command Query Responsibility Segregation)

CQRS는 시스템에서 **상태를 변경하는 책임(Command)** 과 **상태를 조회하는 책임(Query)** 을 **명확하게 분리**하는 아키텍처 패턴입니다. Greg Young에 의해 널리 알려졌으며, Bertrand Meyer의 CQS(Command-Query Separation) 원칙에서 영감을 받았습니다.

CQS는 객체의 메서드를 상태를 변경하는 **Command** (void 반환)와 상태를 변경하지 않고 값을 반환하는 **Query** 로 분리해야 한다는 원칙입니다. CQRS는 이 아이디어를 아키텍처 수준으로 확장하여, **데이터를 업데이트하는 모델(Write Model)** 과 **데이터를 읽는 모델(Read Model)** 을 분리하는 것을 핵심으로 합니다.

## 1. 핵심 아이디어 (Core Idea)

전통적인 CRUD(Create, Read, Update, Delete) 기반 시스템에서는 보통 단일 모델(예: ORM 엔티티)을 사용하여 데이터 조회와 변경 작업을 모두 처리합니다. 하지만 데이터 조회 요구사항과 변경 요구사항은 종종 매우 다릅니다.

* **변경 (Command):** 데이터 일관성, 유효성 검증, 복잡한 비즈니스 로직 처리가 중요합니다. 정규화된 데이터 모델이 유리할 수 있습니다.
* **조회 (Query):** 빠른 응답 속도, 다양한 조건의 검색, 화면 표시에 최적화된 데이터 구조(비정규화된 뷰)가 중요합니다.

CQRS는 이 두 가지 책임을 위한 모델을 분리함으로써, 각 책임에 최적화된 설계와 기술을 적용할 수 있도록 합니다.

## 2. 주요 구성 요소 (Key Components)

* **Command:** 시스템의 상태 변경을 **의도**하는 객체입니다. 명령형 이름(예: `CreateOrderCommand`, `UpdateUserAddressCommand`)을 가지며, 보통 데이터를 반환하지 않습니다 (void 또는 작업 ID 정도만 반환). Command는 비즈니스 로직을 수행하고 데이터를 변경합니다.
* **Command Handler:** 특정 Command를 받아 처리하는 로직을 담당합니다. Command에 담긴 데이터를 검증하고, 도메인 모델(Write Model)을 통해 비즈니스 로직을 실행하며, 변경된 상태를 영속화합니다.
* **Query:** 시스템의 상태를 **조회**하기 위한 요청 객체입니다. 시스템 상태를 변경하지 않습니다. 조회 조건과 필요한 데이터 필드를 명시합니다 (예: `GetOrderByIdQuery`, `FindProductsByCategoryQuery`).
* **Query Handler:** 특정 Query를 받아 처리하는 로직을 담당합니다. Read Model을 사용하여 최적화된 방식으로 데이터를 조회하고, 주로 DTO(Data Transfer Object) 형태로 결과를 반환합니다. Query Handler는 복잡한 도메인 로직을 거치지 않고 바로 데이터 저장소에 접근하는 경우가 많습니다.
* **Write Model / Data Store:** Command 처리에 사용되는 모델과 데이터 저장소입니다. 데이터 일관성과 트랜잭션 처리에 최적화되어 있으며, 종종 정규화된 형태를 가집니다. (예: 관계형 데이터베이스)
* **Read Model / Data Store:** Query 처리에 사용되는 모델과 데이터 저장소입니다. 특정 조회 요구사항에 맞게 비정규화되거나 미리 계산된(Materialized) 뷰 형태를 가질 수 있으며, 읽기 성능에 최적화되어 있습니다. (예: NoSQL 데이터베이스, 검색 엔진(Elasticsearch), 캐시, RDB의 뷰 테이블 등)

```
+---------+      +-----------------+      +----------------+      +-----------------+
| Client  | ---> |     Command     | ---> | Command Handler| ---> |   Write Model   |
+---------+      +-----------------+      +----------------+      | (Domain Logic)  |
                                                                  | + Write DB      |
                                                                  +--------+--------+
                                                                           |
+---------+      +-----------------+      +----------------+      +--------+--------+ <---+ (Data Sync: e.g., Events)
| Client  | <--- |       DTO       | <--- |  Query Handler | <--- |    Read Model   |
+---------+      +-----------------+      +----------------+      | (Optimized View)|
                                                                  | + Read DB       |
                                                                  +-----------------+
```

*(위는 CQRS의 기본적인 데이터 흐름을 나타내는 다이어그램입니다. Write Model의 변경 사항이 Read Model로 동기화되는 메커니즘이 필요합니다.)*

## 3. 데이터 동기화 (Data Synchronization)

Write Model과 Read Model을 분리할 경우, Write Model에서 발생한 변경 사항을 Read Model에 반영하는 메커니즘이 필요합니다. 주로 다음과 같은 방식이 사용됩니다.

* **이벤트 기반 동기화 (Event-Driven Synchronization):** Write Model에서 상태 변경이 성공하면 도메인 이벤트(Domain Event)를 발행합니다. 이벤트 핸들러가 이 이벤트를 구독하여 Read Model을 업데이트합니다. 이 방식은 시스템 간의 결합도를 낮추고 확장성을 높이지만, **결과적 일관성(Eventual Consistency)** 을 가집니다. 즉, Write Model 변경
  후 Read Model에 반영되기까지 약간의 지연이 발생할 수 있습니다.
* **동기식 업데이트 (Synchronous Update):** Command Handler가 Write Model과 Read Model을 **하나의 트랜잭션** 내에서 함께 업데이트합니다. 구현이 비교적 간단하고 데이터 일관성을 즉시 보장할 수 있지만, Write 작업의 성능에 영향을 줄 수 있고 Write Model과 Read Model 간의 결합도가 높아집니다.
* **배치 처리 (Batch Processing):** 주기적으로 Write Model의 변경 사항을 읽어 Read Model에 반영하는 방식입니다. 실시간성이 중요하지 않은 경우 사용할 수 있습니다.

## 4. 장점 (Advantages)

* **독립적인 확장성 (Independent Scalability):** 읽기 작업과 쓰기 작업의 부하가 다른 경우가 많습니다. CQRS를 사용하면 읽기/쓰기 경로를 독립적으로 확장(Scale-out)할 수 있어 자원을 효율적으로 관리할 수 있습니다.
* **성능 최적화 (Performance Optimization):** Read Model을 특정 쿼리에 맞게 고도로 최적화(예: 비정규화, 캐싱, 특수 인덱싱)하여 읽기 성능을 극대화할 수 있습니다. Write Model은 쓰기 및 일관성 유지에 집중할 수 있습니다.
* **모델 단순화 (Simplified Models):** 각 모델(Write/Read)이 단일 책임(변경 또는 조회)에 집중하므로, 각 모델의 복잡성이 줄어들 수 있습니다. Write Model은 복잡한 비즈니스 규칙과 불변성 유지에, Read Model은 효율적인 데이터 표시에 집중합니다.
* **기술 선택의 유연성 (Technology Flexibility):** Write Model과 Read Model에 각각 가장 적합한 데이터 저장 기술을 선택하여 사용할 수 있습니다. (예: Write - RDBMS, Read - NoSQL/Search Engine)
* **보안 강화:** Command와 Query에 대해 서로 다른 보안 요구사항을 적용하기 용이합니다.

## 5. 단점 및 고려사항 (Disadvantages & Considerations)

* **복잡성 증가 (Increased Complexity):** 가장 큰 단점입니다. 모델이 분리되고, 데이터 동기화 메커니즘이 추가되면서 시스템 전체의 구조가 복잡해집니다. 간단한 CRUD 애플리케이션에는 과도한 설계(Over-engineering)일 수 있습니다.
* **결과적 일관성 (Eventual Consistency):** 이벤트 기반 동기화를 사용할 경우, Write Model과 Read Model 간의 데이터 불일치가 일시적으로 발생할 수 있습니다. UI/UX 설계 시 이를 고려해야 하며, 사용자에게 오래된 데이터가 표시될 수 있음을 인지해야 합니다.
* **개발 비용 증가:** 분리된 모델, 핸들러, 데이터 저장소, 동기화 로직 등을 개발하고 관리하는 데 더 많은 노력이 필요합니다.
* **인프라 관리 부담:** 여러 데이터 저장소를 사용하거나 이벤트 브로커 등을 도입하면 인프라 관리 복잡성이 증가합니다.

## 6. CQRS와 이벤트 소싱 (CQRS and Event Sourcing)

CQRS는 종종 **이벤트 소싱(Event Sourcing, ES)** 패턴과 함께 사용되지만, **두 패턴은 서로 독립적**입니다.

* **이벤트 소싱:** 데이터의 **현재 상태**를 저장하는 대신, 상태를 변경시킨 **모든 이벤트의 순차 목록**을 저장하는 방식입니다. 현재 상태는 이 이벤트들을 처음부터 재생(Replay)하여 계산합니다.
* **CQRS + ES:** 이벤트 소싱을 Write Model로 사용하는 경우, Command는 새로운 이벤트를 생성하여 이벤트 스토어에 저장합니다. 이벤트 핸들러는 이 이벤트를 구독하여 Read Model(Query용 데이터 저장소)을 구축하고 업데이트합니다. 이 조합은 강력한 감사 추적(Audit Trail), 특정 시점 복구 등의 장점을 제공하지만, 시스템 복잡성이 매우 높아집니다.

## 7. 언제 CQRS를 고려해야 하는가?

* **읽기/쓰기 부하 불균형:** 읽기 작업이 쓰기 작업보다 훨씬 많거나(또는 그 반대), 성능 요구사항이 크게 다른 경우.
* **복잡한 도메인 로직:** 쓰기 경로에 복잡한 비즈니스 규칙, 유효성 검증, 협업 로직이 포함된 경우.
* **다양한 조회 요구사항:** 여러 화면이나 API에서 동일한 데이터를 서로 다른 형태나 조건으로 자주 조회해야 하는 경우.
* **성능이 매우 중요한 조회:** 특정 쿼리의 성능을 극단적으로 최적화해야 하는 경우.
* **협업 환경:** 여러 팀이 동일한 데이터에 대해 작업하지만, 일부는 데이터 생성/수정에, 다른 일부는 데이터 소비/분석에 집중하는 경우.

CQRS는 강력한 패턴이지만, 그 복잡성 때문에 모든 시스템에 적합한 것은 아닙니다. 도입하기 전에 시스템의 요구사항과 복잡성, 팀의 역량 등을 신중하게 고려해야 합니다.

---

# ETC

## 기억해두면 좋은 영어 표현

* **CQRS (Command Query Responsibility Segregation):** 커맨드 쿼리 책임 분리
* **Command:** 커맨드 (상태 변경 의도)
* **Query:** 쿼리 (상태 조회 요청)
* **Command Handler:** 커맨드 핸들러
* **Query Handler:** 쿼리 핸들러
* **Write Model:** 쓰기 모델 (상태 변경 로직 처리)
* **Read Model:** 읽기 모델 (조회 최적화 뷰)
* **Data Synchronization:** 데이터 동기화
* **Eventual Consistency:** 결과적 일관성
* **Event Sourcing (ES):** 이벤트 소싱
* **DTO (Data Transfer Object):** 데이터 전송 객체
* **Scalability:** 확장성
* **Performance Optimization:** 성능 최적화
* **Complexity:** 복잡성

## 영어로 질문한다면?

* "Can you explain the CQRS pattern?"
* "Provide an overview of Command Query Responsibility Segregation, including its components, benefits, and drawbacks."
* "Generate Markdown content detailing CQRS and how it differs from traditional CRUD approaches."
* "How does CQRS relate to Event Sourcing?"
* "When should I consider using the CQRS pattern?"

## 도움되는 정보

* **고성능/대규모 시스템 설계:** CQRS는 특히 높은 트래픽을 처리해야 하거나 복잡한 도메인을 가진 시스템에서 성능과 확장성을 개선하기 위한 고급 아키텍처 패턴 중 하나입니다. 이러한 시스템 설계 경험은 백엔드 개발자로서 높은 가치를 인정받습니다.
* **트레이드오프 이해:** CQRS를 성공적으로 적용하려면 성능, 확장성, 일관성, 복잡성 간의 트레이드오프를 깊이 이해하고 상황에 맞는 결정을 내리는 능력이 중요합니다. 면접 시 CQRS를 도입한 이유, 특히 결과적 일관성을 어떻게 처리했는지 등을 설명할 수 있다면 좋은 평가를 받을 수 있습니다.
* **기술 스택 확장:** CQRS를 구현하면서 다양한 데이터 저장소(RDBMS, NoSQL, Search Engine), 메시지 큐/이벤트 브로커(Kafka, RabbitMQ 등)를 경험할 기회가 생겨 기술 스택을 넓힐 수 있습니다.
* **DDD와의 연관성:** CQRS는 DDD의 전술적 패턴(특히 애그리거트, 도메인 이벤트)과 잘 어울립니다. 복잡한 도메인을 모델링하고 이를 기술적으로 구현하는 능력을 함께 보여줄 수 있습니다.
* **주의점:** CQRS는 '만능 해결책'이 아니며, 잘못 적용하면 오히려 시스템을 불필요하게 복잡하게 만들 수 있습니다. 도입의 필요성을 명확히 파악하고, 점진적으로 적용하는 방안도 고려해볼 수 있습니다. (예: 시스템의 특정 부분에만 CQRS 적용)
