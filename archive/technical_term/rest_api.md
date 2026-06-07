<!-- TOC -->
  * [REST API (Representational State Transfer Application Programming Interface)](#rest-api-representational-state-transfer-application-programming-interface)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. REST란 무엇인가? (What is REST?)](#1-rest란-무엇인가-what-is-rest)
      * [2. REST의 6가지 제약 조건 (Six Constraints of REST)](#2-rest의-6가지-제약-조건-six-constraints-of-rest)
      * [3. REST API의 구성 요소 (Components of a REST API)](#3-rest-api의-구성-요소-components-of-a-rest-api)
      * [4. REST API 설계 원칙 (Design Principles - Best Practices)](#4-rest-api-설계-원칙-design-principles---best-practices)
    * [5. 장점 (Pros)](#5-장점-pros)
    * [6. 단점 (Cons)](#6-단점-cons)
    * [💡 RESTful API](#-restful-api)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## REST API (Representational State Transfer Application Programming Interface)
현대 웹 서비스 및 분산 시스템 아키텍처에서 매우 중요한 개념입니다.

### 📚 요약 (Summary)

**REST(Representational State Transfer)**는 **분산 하이퍼미디어 시스템(예: 월드 와이드 웹)을 위한 아키텍처 스타일(제약 조건의 집합)**입니다. **REST API**는 이러한 REST 아키텍처 스타일의 제약 조건을 준수하여 설계된 **애플리케이션 프로그래밍 인터페이스(API)**를 의미합니다.

쉽게 말해, 웹(HTTP)의 장점을 최대한 활용하여 **자원(Resource)**을 **이름(URI)으로 구분**하고, 해당 자원의 상태(정보)를 **주고받는(HTTP Method + Payload)** 방식의 통신 규칙(인터페이스)이라고 할 수 있습니다. 클라이언트와 서버가 서로 통신하기 위한 표준화된 방법을 제공하며, 특히 웹 서비스 개발에 널리 사용됩니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. REST란 무엇인가? (What is REST?)

REST는 2000년 로이 필딩(Roy Fielding)의 박사 학위 논문에서 처음 소개되었습니다. 그는 월드 와이드 웹(WWW)이 어떻게 성공적으로 확장될 수 있었는지 분석하고, 웹의 우수한 아키텍처적 특징들을 모아 REST라는 아키텍처 스타일을 정의했습니다. REST는 특정 기술이나 표준이 아니라, **아키텍처를 설계할 때 따라야 하는 제약 조건들의 집합**입니다.

#### 2. REST의 6가지 제약 조건 (Six Constraints of REST)

REST 아키텍처 스타일을 따르기 위해서는 다음 6가지 제약 조건을 만족해야 합니다.

1. **클라이언트-서버 구조 (Client-Server):** 클라이언트와 서버가 서로 독립적으로 분리되어야 합니다. 클라이언트는 사용자 인터페이스(UI)에 집중하고, 서버는 자원 관리에 집중합니다. 이 분리를 통해 각자의 역할에 집중하고 독립적으로 발전할 수 있습니다.
2. **무상태성 (Stateless):** 서버는 클라이언트의 상태(Context)를 저장하지 않습니다. 각 요청은 서버가 요청을 이해하고 처리하는 데 필요한 모든 정보를 포함해야 합니다. 이를 통해 서버는 단순해지고 가시성(Visibility)과 신뢰성(Reliability), 확장성(Scalability)을 확보할 수 있습니다. (필요한 경우 상태 정보는 클라이언트가 저장하고 요청 시 함께 전달합니다.)
3. **캐시 가능 (Cacheable):** 클라이언트는 서버 응답을 캐시할 수 있어야 합니다. HTTP의 캐싱 기능을 그대로 적용하며, 서버는 응답에 캐시 가능 여부와 캐시 기간 등을 명시해야 합니다. 이를 통해 성능을 개선하고 서버 부하를 줄일 수 있습니다.
4. **균일한 인터페이스 (Uniform Interface):** 클라이언트와 서버 간의 상호작용을 위한 일관된 인터페이스를 가져야 합니다. 이는 REST를 다른 네트워크 아키텍처와 구별하는 핵심 특징이며, 4가지 하위 제약 조건으로 구성됩니다.

* **자원의 식별 (Identification of resources):** 자원은 URI(Uniform Resource Identifier)를 통해 고유하게 식별되어야 합니다.
* **표현을 통한 자원 조작 (Manipulation of resources through representations):** 클라이언트가 받은 자원의 표현(예: JSON, XML)과 메타데이터만으로 자원을 충분히 이해하고 조작할 수 있어야 합니다.
* **자기 서술적 메시지 (Self-descriptive messages):** 각 메시지(요청/응답)는 그 자체로 완전한 정보를 포함해야 합니다. (예: 어떤 메서드를 사용해야 하는지, 어떤 미디어 타입을 사용하는지 등)
* **HATEOAS (Hypermedia as the Engine of Application State):** 애플리케이션의 상태는 하이퍼미디어(링크)를 통해 전이되어야 합니다. 즉, 응답 메시지에 관련된 다음 행동을 할 수 있는 URI 링크를 포함하여 클라이언트가 동적으로 상호작용할 수 있도록 해야 합니다. (실제로는 엄격하게 지켜지지 않는 경우가 많습니다.)

5. **계층형 시스템 (Layered System):** 클라이언트는 최종 서버에 직접 연결되는지, 중간의 프록시나 게이트웨이 서버를 거치는지 알 수 없어야 합니다. 각 계층은 자신에게 할당된 기능만 수행하며, 이를 통해 시스템 구조의 유연성과 확장성을 높일 수 있습니다. (예: 로드 밸런서, 보안 게이트웨이 추가 등)
6. **주문형 코드 (Code-On-Demand, Optional):** 서버가 클라이언트에 실행 가능한 코드를 전송하여 클라이언트 기능을 확장할 수 있습니다. (예: JavaScript). 필수는 아닌 선택적 제약 조건입니다.

#### 3. REST API의 구성 요소 (Components of a REST API)

REST API는 주로 다음 세 가지 요소로 구성됩니다.

1. **자원 (Resource):** API가 제공하는 정보 또는 대상입니다. 웹 상의 모든 것을 자원으로 간주할 수 있습니다. (예: 사용자 정보, 게시글, 상품) 자원은 고유한 **URI(Uniform Resource Identifier)**로 식별됩니다. URI는 명사를 사용하는 것이 일반적입니다.

* 예: `/users`, `/users/123`, `/posts`, `/products/456`

2. **행위 (Verb):** 자원에 대해 수행할 작업을 나타냅니다. **HTTP Method**를 사용합니다.

* **GET:** 자원 조회 (Read)
* **POST:** 자원 생성 (Create)
* **PUT:** 자원 전체 수정 (Update)
* **PATCH:** 자원 일부 수정 (Update)
* **DELETE:** 자원 삭제 (Delete)

3. **표현 (Representation):** 자원의 현재 상태 또는 특정 시점의 상태를 나타냅니다. 클라이언트와 서버가 주고받는 데이터 형식입니다. 주로 **JSON(JavaScript Object Notation)** 형식이 사용되며, XML, TEXT, HTML 등 다른 형식도 사용될 수 있습니다. HTTP 헤더의 `Content-Type`과 `Accept`를 통해 표현 형식을 명시합니다.

#### 4. REST API 설계 원칙 (Design Principles - Best Practices)

* URI는 자원을 표현하는 데 집중하고, 행위는 HTTP Method로 표현합니다. (예: `GET /users/123` (O), `GET /getUser?id=123` (X))
* URI에는 명사를 사용하고, 복수형을 사용하는 것이 일반적입니다. (예: `/users`, `/posts`)
* 슬래시(`/`)는 계층 관계를 나타내는 데 사용합니다. (예: `/users/123/orders`)
* URI 마지막에는 슬래시(`/`)를 포함하지 않습니다. (예: `/users` (O), `/users/` (X))
* URI에는 하이픈(`-`)을 사용하고, 언더스코어(`_`)는 가급적 사용하지 않습니다.
* URI는 소문자를 사용합니다.
* 파일 확장자는 URI에 포함하지 않습니다. (표현 형식은 `Accept` 헤더로 지정)
* 응답에는 적절한 HTTP 상태 코드(Status Code)를 사용합니다. (예: `200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`)

### 5. 장점 (Pros)

* **단순성 및 가독성:** HTTP 프로토콜을 기반으로 하므로 이해하기 쉽고 구현이 비교적 간단합니다. URI와 HTTP Method를 통해 의도를 명확하게 파악할 수 있습니다.
* **플랫폼 및 언어 독립성:** 특정 기술이나 플랫폼에 종속되지 않습니다. HTTP를 지원하는 거의 모든 언어와 플랫폼에서 사용할 수 있습니다.
* **확장성 (Scalability):** Stateless 특성과 계층형 구조 덕분에 서버 확장이 용이합니다.
* **재사용성 및 상호운용성:** 균일한 인터페이스를 통해 다양한 클라이언트(웹, 모바일 앱, 다른 서버 등)가 동일한 API를 쉽게 사용할 수 있습니다.
* **웹 인프라 활용:** HTTP의 캐싱, 보안(HTTPS), 로드 밸런싱 등 기존 웹 인프라를 그대로 활용할 수 있습니다.

### 6. 단점 (Cons)

* **표준 부재:** REST는 아키텍처 스타일일 뿐, 명확한 표준 규격이 없습니다. 이로 인해 설계 방식이 다양할 수 있으며, HATEOAS와 같은 일부 제약 조건을 엄격하게 지키지 않는 경우가 많습니다.
* **HTTP Method의 한계:** 사용할 수 있는 HTTP Method가 제한적입니다. (GET, POST, PUT, PATCH, DELETE 등)
* **Over-fetching / Under-fetching:** 클라이언트가 필요한 데이터보다 많거나 적은 데이터를 받는 경우가 발생할 수 있습니다. (GraphQL과 같은 기술이 이를 해결하기 위해 등장)
* **상태 관리의 어려움 (Stateless):** 서버가 상태를 관리하지 않으므로, 상태 관리가 필요한 경우 클라이언트 측 또는 별도의 시스템(토큰, 세션 등)에서 처리해야 합니다.

### 💡 RESTful API

REST의 원칙과 제약 조건을 잘 준수하여 설계된 API를 **RESTful API**라고 부릅니다. "RESTful하다"는 것은 REST 아키텍처 스타일의 설계 철학을 잘 따르고 있다는 의미입니다.

---

### 기억해두면 좋은 영어 표현

* **REST (Representational State Transfer):** 표현 상태 전송
* **API (Application Programming Interface):** 애플리케이션 프로그래밍 인터페이스
* **Resource:** 자원
* **URI (Uniform Resource Identifier):** 통합 자원 식별자
* **HTTP Method / Verb:** HTTP 메서드 / 동사 (GET, POST, PUT, PATCH, DELETE)
* **Representation:** 표현 (자원의 상태를 나타내는 데이터 형식, 예: JSON, XML)
* **Stateless:** 무상태성
* **Cacheable:** 캐시 가능
* **Client-Server:** 클라이언트-서버 구조
* **Layered System:** 계층형 시스템
* **Uniform Interface:** 균일한 인터페이스
* **HATEOAS (Hypermedia as the Engine of Application State):** 하이퍼미디어 애플리케이션 상태 엔진
* **Payload:** 페이로드 (요청/응답 본문에 담기는 데이터)
* **Endpoint:** 엔드포인트 (API가 서비스되는 특정 URI)
* **Status Code:** 상태 코드 (HTTP 응답 코드, 예: 200, 404, 500)
* **Idempotent:** 멱등성 (여러 번 요청해도 결과가 같은 성질, GET, PUT, DELETE 등)

### 영어로 질문한다면?

* "What is a REST API?"
* "Can you explain the principles (constraints) of REST architecture?"
* "What are the key components of a REST API (Resource, Verb, Representation)?"
* "What does it mean for an API to be 'RESTful'?"
* "What are the advantages and disadvantages of using REST APIs?"
* "Could you explain the difference between PUT and PATCH in REST?"
* "What is HATEOAS and why is it important in REST?"

### 도움될 만한 정보

* **백엔드 개발의 핵심:** 현대 웹 서비스 개발에서 REST API 설계 및 구현 능력은 백엔드 개발자의 핵심 역량 중 하나입니다. 클라이언트(프론트엔드, 모바일 앱 등)와 서버 간의 통신 인터페이스를 만드는 주된 방법입니다.
* **API 설계 능력:** 비즈니스 로직을 이해하고 이를 명확하고 일관성 있으며 사용하기 쉬운 REST API로 설계하는 능력이 중요합니다. 이는 다른 개발자(클라이언트 개발자, API 사용자)와의 협업 효율성에 큰 영향을 미칩니다.
* **프레임워크 활용:** 대부분의 웹 프레임워크(Spring, Rails, Django, Node.js/Express 등)는 REST API 개발을 위한 강력한 기능과 도구를 제공합니다. 사용하는 프레임워크에서 REST API를 효과적으로 구축하는 방법을 익히는 것이 중요합니다.
* **API 문서화:** 잘 설계된 API만큼이나 중요한 것이 명확한 문서입니다. API 사용법, 요청/응답 형식, 인증 방법 등을 설명하는 문서를 작성하는 능력(예: Swagger/OpenAPI 사용)도 중요하게 평가됩니다.
* **API 보안:** API 엔드포인트를 안전하게 보호하는 방법(인증, 인가, 입력값 검증, HTTPS 등)에 대한 이해와 구현 경험이 필수적입니다.