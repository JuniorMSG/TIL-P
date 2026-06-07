<!-- TOC -->
  * [RPC vs REST 비교](#rpc-vs-rest-비교)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 비교 (In-depth Comparison)](#-심층-비교-in-depth-comparison)
    * [🤔 언제 무엇을 선택해야 할까? (When to Choose Which?)](#-언제-무엇을-선택해야-할까-when-to-choose-which)
    * [💡 주요 차이점 요약 (Key Takeaways)](#-주요-차이점-요약-key-takeaways)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## RPC vs REST 비교
RPC와 REST는 클라이언트와 서버 또는 분산 시스템의 서비스 간 통신을 위한 두 가지 주요 접근 방식입니다. 각각 다른 철학과 장단점을 가지고 있어 사용 사례에 따라 선택이 달라집니다.

### 📚 요약 (Summary)

* **RPC (Remote Procedure Call):** 원격 서버에 있는 함수(프로시저)를 마치 로컬 함수처럼 호출하는 방식입니다. **동작(Action) 중심**의 패러다임입니다. 클라이언트는 특정 함수 이름과 필요한 인자를 서버에 보내고, 서버는 해당 함수를 실행한 뒤 결과를 반환합니다.
* **REST (Representational State Transfer):** 웹(HTTP)의 아키텍처 원칙을 기반으로 하며, **자원(Resource) 중심**의 패러다임입니다. 모든 것을 고유한 URI를 가진 자원으로 간주하고, 표준 HTTP 메서드(GET, POST, PUT, DELETE 등)를 사용하여 해당 자원의 상태를 전송(조회, 생성, 수정, 삭제)하는 방식입니다.

### 🔍 심층 비교 (In-depth Comparison)

| 특징 (Feature)          | RPC (Remote Procedure Call)                                       | REST (Representational State Transfer)                       |
|:----------------------|:------------------------------------------------------------------|:-------------------------------------------------------------|
| **패러다임 (Paradigm)**   | **동작(Action) 중심** (함수 호출)                                         | **자원(Resource) 중심** (자원 상태 전송)                               |
| **주요 초점 (Focus)**     | 원격 함수/프로시저 실행                                                     | 자원의 표현(Representation)과 상태(State) 관리                         |
| **인터페이스 (Interface)** | 함수 시그니처 (예: `getUser(userId)`, `createOrder(orderData)`)          | 표준 HTTP 메서드 + URI (예: `GET /users/{userId}`, `POST /orders`) |
| **프로토콜 (Protocol)**   | 다양함 (TCP, UDP, HTTP 등). gRPC는 HTTP/2 기반.                          | 주로 HTTP/HTTPS 사용                                             |
| **데이터 형식 (Format)**   | 다양함 (Protocol Buffers, JSON, XML, MessagePack 등). Binary 형식이 효율적. | 주로 JSON, XML 등 텍스트 기반 형식이지만, 다른 형식도 가능.                      |
| **결합도 (Coupling)**    | 클라이언트-서버 간 **강한 결합** 가능성 (함수 시그니처 의존)                             | 클라이언트-서버 간 **느슨한 결합** (표준 인터페이스 사용)                          |
| **상태 관리 (State)**     | 상태 유지(Stateful) 또는 무상태(Stateless) 가능                              | **무상태(Stateless)** 원칙                                        |
| **캐싱 (Caching)**      | 프로토콜/구현에 따라 다름. 내장 캐싱 메커니즘 부족.                                    | HTTP 표준 캐싱 메커니즘 활용 가능 (GET 요청 등)                             |
| **표준화 (Standard)**    | 특정 구현(gRPC, Thrift 등)에 따른 표준 존재. 범용 표준 부족.                        | HTTP 표준을 따르지만, REST 자체는 아키텍처 스타일 (명확한 강제 규약 부족)              |
| **가독성/디버깅**           | 데이터 형식이 Binary일 경우 어려울 수 있음.                                      | 텍스트 기반(JSON/XML)일 경우 상대적으로 용이.                               |
| **성능 (Performance)**  | Binary 형식(예: Protobuf) 사용 시 일반적으로 **더 빠르고 효율적**.                  | 텍스트 기반 형식과 HTTP 헤더 오버헤드로 인해 상대적으로 느릴 수 있음.                   |
| **대표 구현 (Examples)**  | gRPC, Apache Thrift, JSON-RPC                                     | 대부분의 웹 API (Twitter API, GitHub API 등)                       |

### 🤔 언제 무엇을 선택해야 할까? (When to Choose Which?)

**RPC (특히 gRPC 같은 현대적 구현)가 적합한 경우:**

1. **내부 마이크로서비스 간 통신:** 서비스 간의 성능이 중요하고, 명확한 계약(Contract) 기반의 통신이 필요할 때. gRPC는 Protobuf를 사용하여 강력한 타입 체크와 효율적인 직렬화를 제공합니다.
2. **성능이 매우 중요한 경우:** 낮은 지연 시간(Latency)과 높은 처리량(Throughput)이 요구될 때. Binary 프로토콜과 HTTP/2의 스트리밍 기능 등이 유리합니다.
3. **네트워크 대역폭 사용량이 중요한 경우:** 모바일 클라이언트나 IoT 환경 등에서 데이터 전송량을 최소화해야 할 때.
4. **복잡한 액션/명령:** 단순 CRUD(Create, Read, Update, Delete)를 넘어 복잡한 비즈니스 로직이나 명령을 수행하는 API에 적합할 수 있습니다.

**REST가 적합한 경우:**

1. **공개 API (Public APIs):** 외부 개발자나 파트너에게 제공하는 API. 표준 HTTP를 사용하므로 이해하기 쉽고 접근성이 좋습니다. 브라우저 클라이언트에서도 쉽게 사용 가능합니다.
2. **자원 중심의 서비스:** 명확한 자원(사용자, 게시물, 상품 등)이 있고, 이에 대한 CRUD 작업이 주를 이루는 경우.
3. **느슨한 결합이 중요한 경우:** 클라이언트와 서버가 독립적으로 진화해야 할 때. 표준 인터페이스 덕분에 서버 구현이 변경되어도 클라이언트에 미치는 영향이 적습니다.
4. **웹 인프라 활용:** HTTP 캐싱, 로드 밸런서, 방화벽 등 기존 웹 인프라를 최대한 활용하고 싶을 때.
5. **단순성 및 개발 용이성:** 많은 언어와 프레임워크에서 HTTP 클라이언트 라이브러리를 기본적으로 지원하므로 개발이 비교적 쉽습니다.

### 💡 주요 차이점 요약 (Key Takeaways)

* **관점의 차이:** RPC는 '무엇을 할 것인가'(동사)에 초점을 맞추고, REST는 '어떤 자원을 다룰 것인가'(명사)에 초점을 맞춥니다.
* **인터페이스:** RPC는 사용자 정의 함수 호출 형태, REST는 표준 HTTP 메서드와 URI 조합 형태입니다.
* **성능 vs 범용성:** RPC(특히 gRPC)는 성능과 효율성에 강점이 있고, REST는 표준 HTTP 기반의 범용성과 접근성에 강점이 있습니다.
* **결합도:** RPC는 강한 결합 경향, REST는 느슨한 결합 경향이 있습니다.

최근에는 두 방식의 장점을 결합하려는 시도도 있습니다. 예를 들어, RESTful API 위에 gRPC-Gateway를 두어 내부적으로는 gRPC를 사용하면서 외부에는 RESTful 인터페이스를 제공하는 방식 등이 있습니다.

---

### 기억해두면 좋은 영어 표현

* **RPC (Remote Procedure Call):** 원격 프로시저 호출
* **REST (Representational State Transfer):** 표현 상태 전송
* **Action-oriented / Verb-oriented:** 동작 중심 / 동사 중심
* **Resource-oriented / Noun-oriented:** 자원 중심 / 명사 중심
* **Procedure / Function Call:** 프로시저 / 함수 호출
* **Resource Manipulation:** 자원 조작
* **Interface Definition Language (IDL):** 인터페이스 정의 언어 (예: Protocol Buffers `.proto`)
* **Contract:** 계약 (API 명세)
* **Coupling (Tight vs. Loose):** 결합도 (강한 결합 vs. 느슨한 결합)
* **Stateless / Stateful:** 무상태 / 상태 유지
* **Serialization / Deserialization:** 직렬화 / 역직렬화
* **Payload:** 페이로드 (전송되는 데이터 본문)
* **Latency:** 지연 시간
* **Throughput:** 처리량
* **Microservices Communication:** 마이크로서비스 간 통신
* **Public API:** 공개 API

### 영어로 질문한다면?

* "What are the main differences between RPC and REST?"
* "When should I choose RPC (like gRPC) over REST, and vice versa?"
* "Can you compare the performance characteristics of RPC and REST?"
* "How does coupling differ between RPC and REST architectures?"
* "Explain the core paradigms: action-oriented (RPC) vs. resource-oriented (REST)."
* "What are the typical use cases for RPC and REST?"

### 도움될 만한 정보

* **API 설계 선택의 중요성:** 어떤 통신 방식을 선택하느냐는 시스템 전체의 아키텍처, 성능, 확장성, 개발 생산성에 큰 영향을 미칩니다. 각 방식의 철학과 장단점을 이해하는 것이 중요합니다.
* **마이크로서비스 아키텍처:** MSA 환경에서는 서비스 간 통신 방식 선택이 매우 중요합니다. 내부 통신에는 gRPC 같은 RPC 방식이, 외부 공개 API에는 REST 방식이 흔히 사용됩니다.
* **기술 트렌드:** gRPC는 클라우드 네이티브 환경과 마이크로서비스의 부상과 함께 점점 더 많이 채택되고 있습니다. 하지만 REST 역시 여전히 웹 API의 표준으로 널리 사용되고 있습니다. 두 기술 모두 이해하고 상황에 맞게 사용할 수 있는 능력이 요구됩니다.
* **면접 질문:** RPC와 REST의 차이점, 장단점, 사용 사례는 백엔드 개발자 기술 면접에서 자주 등장하는 주제입니다. 자신의 경험과 함께 각 기술을 선택한 이유를 설명할 수 있어야 합니다.