<!-- TOC -->
  * [서비스 내부 Exception vs. 외부 컨트롤러 Exception 처리](#서비스-내부-exception-vs-외부-컨트롤러-exception-처리)
    * [1. 서비스 계층 (내부)에서의 예외 처리](#1-서비스-계층-내부에서의-예외-처리)
    * [2. 컨트롤러 계층 (외부)에서의 예외 처리](#2-컨트롤러-계층-외부에서의-예외-처리)
    * [📊 요약 비교](#-요약-비교)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## 서비스 내부 Exception vs. 외부 컨트롤러 Exception 처리
서비스 계층(내부 로직)에서의 예외 처리와 컨트롤러 계층(외부 인터페이스)에서의 예외 처리는 역할과 목적이 다르며, 이를 구분하여 처리하는 것이 중요합니다.


애플리케이션 아키텍처에서 계층(Layer)을 나누는 주된 이유 중 하나는 **관심사의 분리(Separation of Concerns)**입니다. 예외 처리 역시 각 계층의 책임에 맞게 분리되어야 합니다.

* **컨트롤러 계층 (Controller Layer):** 외부(클라이언트, HTTP 요청 등)와의 상호작용을 담당합니다. 요청 파라미터 검증, 인증/인가 확인, 서비스 계층 호출, 결과(성공 또는 오류)를 적절한 형식(주로 HTTP 응답)으로 변환하여 반환하는 역할을 합니다.
* **서비스 계층 (Service Layer):** 핵심 비즈니스 로직을 수행합니다. 도메인 모델과 리포지토리(데이터 접근 계층)를 사용하여 비즈니스 규칙을 구현하고, 트랜잭션을 관리합니다. 컨트롤러나 다른 서비스에 의해 호출됩니다.

### 1. 서비스 계층 (내부)에서의 예외 처리

* **목적:**
    * 비즈니스 규칙 위반 감지 및 처리 (예: 잔액 부족, 재고 없음, 중복된 사용자 이름).
    * 데이터 무결성 검증 (예: 필수 값 누락, 잘못된 데이터 형식 - 비즈니스 관점에서).
    * 외부 시스템(DB, 다른 API 등)과의 통신 오류 처리 (필요한 경우).
    * 트랜잭션 롤백 결정.
* **처리 방식:**
    * **구체적인 비즈니스 예외 던지기 (Throw Specific Business Exceptions):** 가장 중요한 원칙입니다. 서비스 계층에서는 비즈니스 로직 수행 중 발생하는 특정 상황을 나타내는 **사용자 정의 예외(Custom Exception)**를 명시적으로 던지는 것이 좋습니다.
        * 예: `InsufficientBalanceException`, `ProductNotFoundException`, `DuplicateUsernameException`, `OrderCannotBeCancelledException` 등.
        * 이렇게 하면 예외의 원인이 명확해지고, 상위 계층(컨트롤러)에서 이 예외를 잡아 구체적인 처리를 하기가 용이해집니다.
    * **하위 계층 예외 처리 또는 변환 (Handle or Wrap Lower-Level Exceptions):** 리포지토리 계층(예: JPA, JDBC)에서 발생하는 `SQLException`이나 외부 API 호출 시 발생하는 `IOException` 등을 서비스 계층에서 직접 처리할 수 있다면 처리하고(예: 재시도), 그렇지 않다면 비즈니스 맥락에 맞는 예외(예: `DataAccessException`,
      `ExternalServiceException`)로 **감싸서(wrap)** 다시 던지는 것이 좋습니다. 이는 하위 계층의 구현 기술이 상위 계층으로 누수되는 것을 방지합니다 (캡슐화).
    * **트랜잭션 관리:** 서비스 계층의 메서드는 보통 트랜잭션 단위로 묶입니다. 예외가 발생하면 해당 트랜잭션을 롤백(Rollback) 처리해야 하는 경우가 많습니다. 대부분의 프레임워크(예: Spring의 `@Transactional`)는 RuntimeException(Unchecked Exception) 발생 시 자동으로 롤백을 수행합니다. 따라서 비즈니스 예외는 `RuntimeException`을 상속받도록
      설계하는 것이 일반적입니다.
* **피해야 할 것:**
    * HTTP 상태 코드나 HTTP 응답 형식과 관련된 처리를 해서는 안 됩니다. 서비스 계층은 웹 기술에 의존하지 않아야 합니다.
    * 모든 예외를 무시하거나 단순히 로깅만 하고 `null` 또는 빈 객체를 반환하는 것은 좋지 않습니다. 예외는 문제가 발생했음을 알리는 명확한 신호여야 합니다.

### 2. 컨트롤러 계층 (외부)에서의 예외 처리

* **목적:**
    * 서비스 계층에서 발생하여 전파된 예외를 최종적으로 처리.
    * HTTP 요청 자체의 문제 처리 (잘못된 파라미터, 지원하지 않는 메소드 등).
    * 예외 종류에 따라 적절한 **HTTP 상태 코드**와 **오류 응답 본문(Error Response Body)**을 생성하여 클라이언트에게 반환.
    * 오류 로깅 (운영 및 디버깅 목적).
* **처리 방식:**
    * **중앙 집중식 예외 처리기 사용 (Use Centralized Exception Handler):** 대부분의 웹 프레임워크는 컨트롤러 전역에서 발생하는 예외를 한 곳에서 처리할 수 있는 메커니즘을 제공합니다.
        * **Spring:** `@ControllerAdvice` 와 `@ExceptionHandler` 어노테이션을 사용.
        * **Ruby on Rails:** `rescue_from` 메소드를 `ApplicationController` 등에서 사용.
        * 이를 통해 각 컨트롤러 메소드마다 `try-catch` 블록을 반복적으로 작성하는 것을 피하고, 예외 처리 로직을 일관되게 관리할 수 있습니다.
    * **예외 매핑 (Exception Mapping):** 중앙 예외 처리기에서 특정 예외 타입별로 처리 로직을 분리합니다.
        * 서비스에서 던진 `ProductNotFoundException` -> HTTP `404 Not Found` 상태 코드와 적절한 오류 메시지 반환.
        * `InsufficientBalanceException` 또는 비즈니스 규칙 위반 예외 -> HTTP `400 Bad Request` 또는 `409 Conflict` 상태 코드와 오류 메시지 반환.
        * `AuthenticationException` / `AuthorizationException` -> HTTP `401 Unauthorized` / `403 Forbidden` 상태 코드 반환.
        * 예상치 못한 일반적인 예외 (`RuntimeException`, `Exception`) -> HTTP `500 Internal Server Error` 상태 코드와 일반적인 오류 메시지 반환 (중요: **스택 트레이스 같은 민감한 내부 정보는 절대 클라이언트에게 노출하지 말 것**).
    * **오류 응답 형식 표준화:** API 클라이언트가 오류를 일관되게 처리할 수 있도록 표준화된 오류 응답 형식을 정의하고 사용하는 것이 좋습니다. (예: `{ "timestamp": "...", "status": 404, "error": "Not Found", "message": "Product with ID 123 not found", "path": "/products/123" }`)
    * **로깅:** 클라이언트에게 반환하는 오류 메시지는 사용자 친화적이거나 API 규격에 맞게 간결해야 하지만, 서버 로그에는 문제 해결에 필요한 충분한 정보(스택 트레이스, 요청 정보 등)를 기록해야 합니다.
* **피해야 할 것:**
    * 컨트롤러에서 직접적인 비즈니스 로직 예외 처리를 수행하는 것. 예외 처리는 서비스 계층에서 발생한 예외를 '해석'하여 외부 형식으로 '변환'하는 역할에 집중해야 합니다.
    * 민감한 시스템 내부 정보(스택 트레이스, DB 오류 메시지 등)를 클라이언트에게 그대로 노출하는 것.

### 📊 요약 비교

| 구분         | 서비스 계층 (내부)                      | 컨트롤러 계층 (외부)                                 |
|:-----------|:---------------------------------|:---------------------------------------------|
| **주요 책임**  | 비즈니스 규칙 검증, 내부 상태 오류 처리, 트랜잭션 관리 | 외부 요청 처리, 서비스 예외를 HTTP 응답으로 변환, 오류 로깅        |
| **예외 종류**  | 구체적인 비즈니스 예외 (Custom Exceptions) | 서비스 예외, HTTP 요청 관련 예외, 프레임워크 예외              |
| **처리 전략**  | 명시적 예외 던지기, 하위 예외 래핑(Wrapping)   | 중앙 집중 처리(ExceptionHandler), 예외-HTTP 상태 코드 매핑 |
| **결과/출력**  | 예외 객체 (상위 계층으로 전파)               | HTTP 응답 (상태 코드, 오류 메시지 본문)                   |
| **주요 관심사** | 비즈니스 로직의 정확성, 데이터 일관성            | API 계약 준수, 클라이언트 경험, 보안, 로깅/모니터링             |
| **기술 의존성** | 비즈니스 도메인에 집중 (웹 기술과 분리)          | 웹 기술(HTTP, 프레임워크)에 의존                        |

이러한 방식으로 예외 처리를 계층별로 분리하면, 코드가 더 명확해지고, 테스트하기 쉬우며, 유지보수 및 확장이 용이한 애플리케이션을 만들 수 있습니다.

---

### 기억해두면 좋은 영어 표현

* **Service Layer Exception:** 서비스 계층 예외
* **Controller Layer Exception:** 컨트롤러 계층 예외
* **Exception Handling:** 예외 처리
* **Separation of Concerns (SoC):** 관심사의 분리
* **Business Logic:** 비즈니스 로직
* **Business Rule Violation:** 비즈니스 규칙 위반
* **Custom Exception:** 사용자 정의 예외
* **Throw Exception:** 예외를 던지다
* **Catch Exception:** 예외를 잡다
* **Wrap Exception:** 예외를 감싸다 (하위 예외를 다른 예외로 포장)
* **Propagate Exception:** 예외를 전파하다 (상위 호출자로 예외를 넘김)
* **Centralized Exception Handler:** 중앙 집중식 예외 처리기 (`@ControllerAdvice`, `rescue_from`)
* **Exception Mapping:** 예외 매핑 (특정 예외를 특정 응답으로 연결)
* **HTTP Status Code:** HTTP 상태 코드 (e.g., 404 Not Found, 500 Internal Server Error)
* **Error Response Body:** 오류 응답 본문
* **Stack Trace:** 스택 트레이스 (예외 발생 시 호출 스택 정보)
* **Transaction Rollback:** 트랜잭션 롤백
* **Checked vs. Unchecked Exception:** Checked 예외 vs. Unchecked 예외 (Java 개념)

### 영어로 질문한다면?

* "What's the difference between handling exceptions in the service layer versus the controller layer?"
* "How should business exceptions be handled in the service layer?"
* "What is the role of the controller layer in exception handling?"
* "Can you explain how to use a centralized exception handler (like `@ControllerAdvice` in Spring)?"
* "How should service layer exceptions be mapped to HTTP status codes in the controller?"
* "Should the service layer throw checked or unchecked exceptions? Why?"
* "Why is it important to separate exception handling concerns between layers?"

### 도움될 만한 정보

* **견고한 백엔드 설계:** 계층별로 명확하게 역할을 나누고 예외 처리를 적절히 분리하는 것은 견고하고 유지보수 가능한 백엔드 시스템을 구축하는 데 필수적입니다. 이는 코드의 품질을 높이고 잠재적인 버그를 줄이는 데 도움이 됩니다.
* **API 설계 관점:** 컨트롤러에서의 예외 처리는 API 사용자(클라이언트 개발자) 경험에 직접적인 영향을 미칩니다. 일관되고 예측 가능한 오류 응답은 좋은 API 설계의 중요한 요소입니다.
* **디버깅 효율성:** 명확한 예외 타입과 적절한 로깅은 문제 발생 시 원인을 신속하게 파악하고 해결하는 데 큰 도움이 됩니다. 서비스 계층의 구체적인 예외는 문제의 비즈니스 맥락을, 컨트롤러 계층의 로그는 외부 요청과의 관계를 파악하는 데 유용합니다.
* **이직 시 어필 포인트:** 아키텍처 계층에 대한 이해와 각 계층의 책임(특히 예외 처리)에 대한 명확한 설명 능력은 백엔드 개발자의 중요한 역량입니다. 실제 프로젝트에서 어떻게 예외 처리 전략을 수립하고 구현했는지 구체적인 사례를 들어 설명할 수 있다면 좋은 평가를 받을 수 있습니다. 사용자 정의 예외 설계 경험, 중앙 집중식 예외 처리 구현 경험 등은 좋은 어필 포인트가 됩니다.