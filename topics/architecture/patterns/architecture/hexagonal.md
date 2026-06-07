<!-- TOC -->
* [헥사고날 아키텍처 (Hexagonal Architecture / Ports and Adapters)](#헥사고날-아키텍처-hexagonal-architecture--ports-and-adapters)
  * [1. 핵심 목표 (Core Goals)](#1-핵심-목표-core-goals)
  * [2. 주요 구성 요소 (Key Components)](#2-주요-구성-요소-key-components)
  * [3. 작동 방식 (How it Works)](#3-작동-방식-how-it-works)
  * [4. 장점 (Advantages)](#4-장점-advantages)
  * [5. 단점 (Disadvantages)](#5-단점-disadvantages)
  * [6. 다른 아키텍처와의 관계 (Relation to Other Architectures)](#6-다른-아키텍처와의-관계-relation-to-other-architectures)
* [ETC](#etc)
  * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
  * [영어로 질문한다면?](#영어로-질문한다면)
  * [도움되는 정보](#도움되는-정보)
<!-- TOC -->

# 헥사고날 아키텍처 (Hexagonal Architecture / Ports and Adapters)

헥사고날 아키텍처는 **애플리케이션의 핵심 비즈니스 로직(도메인)** 을 **외부 요인(UI, 데이터베이스, 외부 API, 테스트 등)** 으로부터 **분리(격리)** 하는 것을 목표로 하는 소프트웨어 아키텍처 패턴입니다. Alistair Cockburn에 의해 처음 소개되었으며, "Ports and Adapters"라는 이름으로도 잘 알려져 있습니다.

이 아키텍처의 핵심 아이디어는 애플리케이션 코어(내부)가 외부 세계(외부)의 구체적인 기술에 의존하지 않도록 설계하는 것입니다. 대신, **포트(Port)** 라는 추상화된 인터페이스를 통해 외부와 상호작용하고, **어댑터(Adapter)** 가 이 포트와 외부 기술을 연결하는 역할을 합니다.

## 1. 핵심 목표 (Core Goals)

* **비즈니스 로직의 독립성:** 애플리케이션의 핵심 로직이 UI, 데이터베이스, 프레임워크 등 외부 기술 변화에 영향을 받지 않도록 합니다.
* **테스트 용이성:** 외부 시스템(DB, 외부 API 등) 없이도 애플리케이션 코어를 독립적으로 테스트할 수 있도록 합니다.
* **유연성 및 교체 가능성:** 외부 기술(예: 데이터베이스 변경, UI 프레임워크 교체)을 비교적 쉽게 변경하거나 추가할 수 있도록 합니다.

## 2. 주요 구성 요소 (Key Components)

헥사고날 아키텍처는 크게 **내부(Inside)** 와 **외부(Outside)** 로 나뉘며, 이 둘을 연결하는 **포트(Ports)** 와 **어댑터(Adapters)** 로 구성됩니다. "헥사고날(육각형)"이라는 이름은 시각적인 표현일 뿐, 포트의 개수와는 직접적인 관련이 없습니다. 중요한 것은 내부와 외부의 분리입니다.

* **Inside (애플리케이션 코어 / 도메인):**
    * 애플리케이션의 **핵심 비즈니스 로직**과 **도메인 모델**이 위치하는 영역입니다.
    * 이 영역은 **외부 세계의 어떤 구체적인 기술에도 의존하지 않습니다.** (예: 특정 DB 프레임워크, 웹 프레임워크 API 사용 금지). 순수한 비즈니스 규칙과 로직으로 구성됩니다.
    * 종종 **애플리케이션 서비스(Application Services) / 유스케이스(Use Cases)** 를 포함하여 비즈니스 흐름을 조정합니다.

* **Ports (포트):**
    * 내부(애플리케이션 코어)와 외부(어댑터) 사이의 **인터페이스(계약)** 입니다. 내부 로직이 외부와 어떻게 상호작용할지를 정의합니다.
    * **Driving Ports (or Input Ports):** 외부 액터(사용자, 다른 시스템)가 애플리케이션 코어를 **호출**하기 위한 인터페이스입니다. 보통 유스케이스 인터페이스나 서비스 인터페이스 형태로 정의됩니다. 애플리케이션이 제공하는 기능을 정의합니다.
    * **Driven Ports (or Output Ports):** 애플리케이션 코어가 **외부 시스템(DB, 메시지 큐, 외부 API 등)에 의존**하는 기능을 사용하기 위한 인터페이스입니다. 예를 들어, 데이터를 저장하거나 조회하는 리포지토리(Repository) 인터페이스, 알림을 보내는 서비스 인터페이스 등이 해당됩니다. 애플리케이션이 필요로 하는 외부 기능을 정의합니다.

* **Adapters (어댑터):**
    * **포트 인터페이스를 구현**하여 내부 로직과 외부 세계를 **연결**하는 구체적인 구현체입니다. 특정 기술에 대한 의존성을 가집니다.
    * **Driving Adapters (or Input Adapters):** 외부 세계의 요청을 받아 **Driving Port**를 통해 애플리케이션 코어를 호출합니다. 예를 들어, 웹 컨트롤러(HTTP 요청 처리), CLI 핸들러, GUI 이벤트 핸들러, 자동화된 테스트 스크립트 등이 있습니다.
    * **Driven Adapters (or Output Adapters):** **Driven Port** 인터페이스를 구현하여 실제 외부 시스템과 상호작용합니다. 예를 들어, JPA/JDBC를 사용한 데이터베이스 리포지토리 구현체, REST API 클라이언트 구현체, SMTP 이메일 발송기 구현체 등이 있습니다.

```
+-----------------------------------------------------+
| Outside (Infrastructure, UI, Tests, External Systems)|
|                                                     |
|  +-----------------+   Driving   +---------------+  |
|  | Driving Adapter | ----------> | Driving Port  |  |
|  | (e.g., Web Ctrl)|             | (Use Case IF) |  |
|  +-----------------+             +-----+---------+  |
|                                        |            |
|                                        V            |
|  +-------------------------------------+---------+  |
|  |          Inside (Application Core)            |  |
|  |                                               |  |
|  |       +-------------------------------+       |  |
|  |       | Domain Model & Business Logic |       |  |
|  |       +-------------------------------+       |  |
|  |                                               |  |
|  +------------------^----------------------------+  |
|                     |                               |
|                     | Calls                         |
|  +------------------+--+             +-------------+  |
|  |  Driven Port       | <---------- | Driven      |  |
|  |  (e.g., Repo IF)   |  Implements | Adapter     |  |
|  +-------------------+             | (e.g., JPA  |  |
|                                    |  Repo Impl) |  |
|                                    +-------------+  |
|                                                     |
+-----------------------------------------------------+
       <------------------ Dependency Flow -------------->
```

*(위는 헥사고날 아키텍처의 구조와 의존성 흐름을 나타내는 다이어그램입니다. **핵심은 의존성이 항상 외부에서 내부로 향한다는 것**입니다.)*

## 3. 작동 방식 (How it Works)

1. **외부 요청 수신:** Driving Adapter(예: 웹 컨트롤러)가 외부(예: 사용자 HTTP 요청)로부터 요청을 받습니다.
2. **내부 로직 호출:** Driving Adapter는 요청 데이터를 내부 로직이 이해할 수 있는 형태로 변환하고, 해당 Driving Port(예: 유스케이스 인터페이스)를 통해 애플리케이션 코어의 로직을 호출합니다.
3. **비즈니스 로직 실행:** 애플리케이션 코어는 비즈니스 규칙에 따라 로직을 실행합니다.
4. **외부 시스템 접근 (필요시):** 만약 로직 실행 중 외부 시스템(예: 데이터베이스) 접근이 필요하면, 애플리케이션 코어는 Driven Port(예: 리포지토리 인터페이스)를 호출합니다.
5. **외부 시스템 상호작용:** 해당 Driven Port를 구현한 Driven Adapter(예: JPA 리포지토리 구현체)가 실제로 외부 시스템과 상호작용하여 데이터를 가져오거나 저장합니다.
6. **결과 반환:** 로직 실행 결과를 다시 Driving Adapter를 통해 외부로 전달합니다.

**핵심은 애플리케이션 코어가 Driving Adapter나 Driven Adapter의 구체적인 구현에 대해 전혀 알지 못하며, 오직 포트(인터페이스)에만 의존한다는 점입니다.** (의존성 역전 원칙 - Dependency Inversion Principle)

## 4. 장점 (Advantages)

* **향상된 테스트 용이성 (Improved Testability):** 애플리케이션 코어는 외부 의존성(DB, UI 등) 없이 순수한 로직만으로 테스트할 수 있습니다. Driven Port에 대해 Mock이나 Stub 객체를 사용하여 테스트를 쉽게 작성할 수 있습니다.
* **기술 독립성 (Technology Independence):** UI 프레임워크, 데이터베이스, 메시징 시스템 등 외부 기술을 변경해도 애플리케이션 코어에는 영향을 주지 않습니다. 해당 기술에 맞는 어댑터만 교체하면 됩니다.
* **유연성 및 확장성 (Flexibility & Extensibility):** 새로운 외부 시스템 연동이나 새로운 입력 채널(예: 모바일 앱 API 추가)이 필요할 때, 새로운 어댑터를 추가하는 방식으로 쉽게 확장할 수 있습니다.
* **비즈니스 로직 집중 (Focus on Business Logic):** 개발자는 인프라스트럭처나 외부 기술의 세부 사항보다는 핵심 비즈니스 로직 구현에 더 집중할 수 있습니다.
* **명확한 경계 (Clear Boundaries):** 애플리케이션의 핵심 로직과 외부 인프라 간의 경계가 명확해져 코드 구조를 이해하기 쉽고 유지보수가 용이해집니다.

## 5. 단점 (Disadvantages)

* **초기 복잡성 증가 (Increased Initial Complexity):** 간단한 애플리케이션의 경우, 포트와 어댑터를 정의하고 구현하는 것이 과도한 설계(Over-engineering)가 될 수 있습니다. 초기 설정 및 구조화에 더 많은 노력이 필요합니다.
* **코드량 증가 (More Code / Indirection):** 인터페이스(포트)와 구현체(어댑터)를 분리하면서 클래스나 파일 수가 늘어날 수 있으며, 호출 단계가 추가될 수 있습니다.
* **러닝 커브 (Learning Curve):** 개발팀이 헥사고날 아키텍처 개념과 의존성 규칙에 익숙하지 않다면 학습 곡선이 존재할 수 있습니다.

## 6. 다른 아키텍처와의 관계 (Relation to Other Architectures)

* **계층형 아키텍처 (Layered Architecture):** 헥사고날 아키텍처는 계층형 아키텍처의 변형으로 볼 수 있지만, 의존성 방향을 엄격하게 내부로 향하도록 강제하고(의존성 역전), 외부와의 분리를 더 강조한다는 차이가 있습니다.
* **클린 아키텍처 (Clean Architecture):** 로버트 C. 마틴(밥 아저씨)이 제안한 클린 아키텍처와 매우 유사한 목표와 구조를 가집니다. 둘 다 핵심 비즈니스 로직을 외부 의존성으로부터 보호하고 테스트 용이성을 높이는 것을 목표로 합니다. 헥사고날 아키텍처는 클린 아키텍처의 '원칙'을 구현하는 구체적인 '패턴' 중 하나로 간주될 수 있습니다.
* **어니언 아키텍처 (Onion Architecture):** 제프리 팔레르모가 제안한 어니언 아키텍처 역시 헥사고날, 클린 아키텍처와 유사한 개념으로, 애플리케이션 코어(도메인 모델)를 중심으로 의존성이 내부로 향하는 계층 구조를 강조합니다.

헥사고날 아키텍처는 특히 **도메인 주도 설계(Domain-Driven Design, DDD)** 와 함께 사용될 때 강력한 시너지를 발휘하며, 복잡하고 변화 가능성이 높은 비즈니스 로직을 가진 시스템을 구축하는 데 유용합니다.

---

# ETC

## 기억해두면 좋은 영어 표현

* **Hexagonal Architecture:** 헥사고날 아키텍처
* **Ports and Adapters Pattern:** 포트와 어댑터 패턴
* **Inside / Application Core / Domain:** 내부 / 애플리케이션 코어 / 도메인
* **Outside / Infrastructure:** 외부 / 인프라스트럭처
* **Port:** 포트 (내부와 외부 간의 인터페이스)
* **Adapter:** 어댑터 (포트 인터페이스의 구체적인 구현체)
* **Driving Port / Input Port:** 드라이빙 포트 / 입력 포트 (외부에서 내부를 호출하는 인터페이스)
* **Driven Port / Output Port:** 드리븐 포트 / 출력 포트 (내부에서 외부를 호출하는 인터페이스)
* **Driving Adapter / Input Adapter:** 드라이빙 어댑터 / 입력 어댑터 (외부 요청을 받아 내부 호출)
* **Driven Adapter / Output Adapter:** 드리븐 어댑터 / 출력 어댑터 (외부 시스템과 실제 상호작용)
* **Dependency Inversion Principle (DIP):** 의존성 역전 원칙
* **Decoupling / Isolation:** 분리 / 격리
* **Testability:** 테스트 용이성
* **Technology Agnostic:** 기술에 구애받지 않는

## 영어로 질문한다면?

* "Can you explain Hexagonal Architecture (or the Ports and Adapters pattern)?"
* "Provide a guide on Hexagonal Architecture, including its components, benefits, and drawbacks."
* "Generate Markdown content detailing the Hexagonal Architecture and how it promotes testability and technology independence."
* "How does Hexagonal Architecture compare to Layered or Clean Architecture?"

## 도움되는 정보

* **도메인 주도 설계(DDD)와의 시너지:** 헥사고날 아키텍처는 DDD의 핵심인 도메인 모델을 외부 기술로부터 보호하고 순수하게 유지하는 데 매우 효과적입니다. 복잡한 비즈니스 로직을 다루는 시스템을 개발한다면 DDD와 함께 헥사고날 아키텍처를 고려해볼 가치가 높습니다.
* **테스트 주도 개발(TDD) 촉진:** 핵심 로직을 외부 의존성 없이 테스트하기 쉬워지므로 TDD를 적용하기 좋은 환경을 제공합니다. 이는 코드 품질과 안정성을 높이는 데 기여합니다.
* **설계 능력 어필:** 헥사고날 아키텍처를 이해하고 적용할 수 있다는 것은 단순히 코딩 능력을 넘어 소프트웨어 설계 원칙(특히 SOLID의 DIP)에 대한 깊은 이해를 보여주는 좋은 지표가 될 수 있습니다. 면접 시 관련 경험이나 적용 사례를 설명하면 좋은 평가를 받을 수 있습니다.
* **유지보수성과 장기적 관점:** 초기 구현 복잡성은 있지만, 장기적으로 시스템의 유지보수성과 확장성을 크게 향상시킬 수 있습니다. 기술 변화에 유연하게 대응하고 비즈니스 로직을 안정적으로 관리해야 하는 프로젝트에 적합합니다.
