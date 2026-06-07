<!-- TOC -->
  * [RESTful API 디자인 가이드라인](#restful-api-디자인-가이드라인)
    * [1. URI 설계 (자원 식별)](#1-uri-설계-자원-식별)
    * [2. HTTP 메서드 활용 (행위 정의)](#2-http-메서드-활용-행위-정의)
    * [3. 표현 (Representation) 및 상태 코드](#3-표현-representation-및-상태-코드)
    * [4. 필터링, 정렬, 페이지네이션 (Filtering, Sorting, Pagination)](#4-필터링-정렬-페이지네이션-filtering-sorting-pagination)
    * [5. 버전 관리 (Versioning)](#5-버전-관리-versioning)
    * [6. 인증 및 인가 (Authentication & Authorization)](#6-인증-및-인가-authentication--authorization)
    * [7. HATEOAS (Hypermedia as the Engine of Application State)](#7-hateoas-hypermedia-as-the-engine-of-application-state)
    * [8. 문서화 (Documentation)](#8-문서화-documentation)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## RESTful API 디자인 가이드라인

가이드라인은 API의 일관성, 예측 가능성, 사용 편의성을 높여 개발 생산성과 유지보수성을 향상시키는 데 목적이 있습니다.  
RESTful API는 REST 아키텍처 원칙을 따르는 API이지만, 실제 구현에서는 일관되고 효율적인 설계를 위해 다음과 같은 구체적인 가이드라인을 따르는 것이 좋습니다.

### 1. URI 설계 (자원 식별)

URI는 리소스(자원)를 고유하게 식별하는 데 사용됩니다. 명확하고 직관적인 URI 설계가 중요합니다.

*   **명사 사용:** URI는 리소스를 나타내므로 동사보다는 명사를 사용합니다.
    *   좋음: `/users`, `/posts/123`
    *   나쁨: `/getUsers`, `/createPost`
*   **복수 명사 사용:** 컬렉션(Collection) 리소스에는 복수 명사를 사용합니다.
    *   좋음: `/users` (모든 사용자 목록)
    *   좋음: `/users/123` (ID가 123인 특정 사용자)
    *   덜 선호됨: `/user`
*   **계층 구조 표현:** 슬래시(`/`)를 사용하여 리소스 간의 계층 관계를 나타냅니다.
    *   예: `/users/123/orders` (ID가 123인 사용자의 주문 목록)
    *   예: `/orders/456/items` (ID가 456인 주문의 항목 목록)
*   **일관된 형식 유지:**
    *   URI에는 소문자만 사용합니다.
    *   단어 사이에는 언더스코어(`_`) 대신 하이픈(`-`)을 사용합니다 (가독성 및 URI 인코딩 문제 방지).
    *   URI 끝에 슬래시(`/`)를 포함하지 않습니다.
    *   파일 확장자(예: `.json`, `.xml`)를 URI에 포함하지 않습니다. (표현 형식은 `Accept` 헤더로 지정)

### 2. HTTP 메서드 활용 (행위 정의)

리소스에 대한 행위는 HTTP 메서드(Verb)를 사용하여 명확하게 표현합니다.

*   **GET:** 리소스 조회 (Read) - 안전(Safe)하고 멱등(Idempotent)합니다.
*   **POST:** 리소스 생성 (Create) 또는 특정 리소스에 대한 하위 리소스 생성, 또는 컨트롤러 역할 (멱등하지 않음).
    *   예: `POST /users` (새 사용자 생성)
    *   예: `POST /users/123/orders` (123번 사용자의 새 주문 생성)
    *   예: `POST /alerts/1/resend` (1번 알림 재전송 - 컨트롤러 역할)
*   **PUT:** 리소스 전체 교체/수정 (Update) - 멱등합니다. 요청 본문에 리소스 전체를 포함해야 합니다.
    *   예: `PUT /users/123` (123번 사용자 정보 전체 수정)
*   **PATCH:** 리소스 부분 수정 (Update) - 멱등할 수도, 아닐 수도 있습니다 (보통 멱등하지 않게 구현). 요청 본문에 변경할 필드만 포함합니다.
    *   예: `PATCH /users/123` (123번 사용자의 이메일 주소만 변경)
*   **DELETE:** 리소스 삭제 (Delete) - 멱등합니다.
    *   예: `DELETE /users/123` (123번 사용자 삭제)

**멱등성(Idempotence):** 여러 번 요청해도 결과가 동일한 성질. GET, PUT, DELETE는 멱등해야 합니다. POST는 멱등하지 않습니다. PATCH는 구현에 따라 다릅니다.

### 3. 표현 (Representation) 및 상태 코드

클라이언트와 서버가 주고받는 데이터(표현)와 요청 처리 결과(상태 코드)를 명확하게 정의합니다.

*   **표준 미디어 타입 사용:** 주로 **JSON**을 사용합니다. 요청/응답 시 `Content-Type` 헤더와 `Accept` 헤더를 적절히 사용합니다.
*   **일관된 응답 형식:** 성공 응답과 오류 응답 모두 일관된 구조(예: JSON 형식)를 갖도록 합니다.
*   **HTTP 상태 코드 정확히 사용:** 요청 처리 결과를 나타내는 표준 HTTP 상태 코드를 명확하게 사용합니다.
    *   **2xx (Success):**
        *   `200 OK`: 요청 성공 (GET, PUT, PATCH 성공 시 주로 사용)
        *   `201 Created`: 리소스 생성 성공 (POST 성공 시, 생성된 리소스의 URI를 `Location` 헤더에 포함)
        *   `204 No Content`: 요청 성공했으나 응답 본문에 데이터 없음 (DELETE 성공 시, 또는 내용 없는 PUT/PATCH 성공 시)
    *   **4xx (Client Error):**
        *   `400 Bad Request`: 잘못된 요청 (예: 파라미터 오류, 요청 형식 오류)
        *   `401 Unauthorized`: 인증되지 않음 (로그인 필요)
        *   `403 Forbidden`: 권한 없음 (로그인은 했으나 해당 리소스 접근 권한 없음)
        *   `404 Not Found`: 요청한 리소스를 찾을 수 없음
        *   `405 Method Not Allowed`: 해당 리소스에 대해 허용되지 않은 HTTP 메서드 사용
        *   `409 Conflict`: 리소스 상태 충돌 (예: 중복된 데이터 생성 시도)
    *   **5xx (Server Error):**
        *   `500 Internal Server Error`: 서버 내부 오류
        *   `503 Service Unavailable`: 서비스 일시적 사용 불가 (점검, 과부하 등)
*   **오류 응답 상세화:** 상태 코드만으로는 부족하므로, 응답 본문에 구체적인 오류 정보(오류 코드, 메시지, 상세 내용 등)를 포함하는 것이 좋습니다.
    ```json
    {
      "error": "invalid_parameter",
      "message": "Required parameter 'email' is missing.",
      "details": "..."
    }
    ```

### 4. 필터링, 정렬, 페이지네이션 (Filtering, Sorting, Pagination)

컬렉션 리소스 조회 시 필요한 데이터만 효율적으로 가져올 수 있도록 지원합니다. 주로 쿼리 파라미터(`?`)를 사용합니다.

*   **필터링:** 특정 조건에 맞는 리소스만 조회합니다.
    *   예: `GET /users?status=active&role=admin`
*   **정렬:** 결과를 특정 필드 기준으로 정렬합니다. 정렬 방향(오름차순/내림차순) 지정 방법을 정의합니다.
    *   예: `GET /posts?sort=createdAt` (생성일 오름차순)
    *   예: `GET /posts?sort=-createdAt` (생성일 내림차순)
*   **페이지네이션:** 대량의 데이터를 페이지 단위로 나누어 반환합니다. `page`, `limit` 또는 `offset`, `limit` 방식 등을 사용합니다. 응답에 전체 개수, 다음/이전 페이지 링크 등을 포함하면 좋습니다.
    *   예: `GET /products?page=2&limit=20`

### 5. 버전 관리 (Versioning)

API 변경(특히 호환성이 깨지는 변경) 시 기존 클라이언트에 영향을 주지 않도록 버전을 관리합니다.

*   **URI 경로에 버전 포함:** 가장 직관적이고 널리 사용됩니다.
    *   예: `/v1/users`, `/v2/users`
*   **쿼리 파라미터 사용:**
    *   예: `/users?version=1`
*   **커스텀 요청 헤더 사용:**
    *   예: `X-API-VERSION: 1`
*   **Accept 헤더 사용 (미디어 타입 활용):**
    *   예: `Accept: application/vnd.example.v1+json`

URI 경로 방식이 가장 명확하고 구현이 쉬워 많이 선호됩니다.

### 6. 인증 및 인가 (Authentication & Authorization)

API 접근을 제어하고 보안을 유지합니다.

*   **HTTPS 필수 사용:** 통신 내용을 암호화하여 중간자 공격 등을 방지합니다.
*   **적절한 인증 방식 선택:** OAuth 2.0, JWT(JSON Web Token), API Key 등 상황에 맞는 인증 방식을 사용합니다.
*   **인가:** 인증된 사용자가 특정 리소스나 행위에 대한 권한이 있는지 확인합니다. (예: 일반 사용자는 다른 사용자의 정보를 수정할 수 없음)

### 7. HATEOAS (Hypermedia as the Engine of Application State)

응답에 관련된 다음 행동을 할 수 있는 링크(하이퍼미디어)를 포함시켜 클라이언트가 동적으로 API를 탐색하고 상태를 전이할 수 있도록 합니다. REST의 중요한 원칙 중 하나이지만, 실제 구현에서는 복잡성 때문에 생략되는 경우도 많습니다.

```json
// GET /users/123 응답 예시 (HATEOAS 적용)
{
  "id": 123,
  "username": "monica",
  "email": "monica@example.com",
  "links": [
    { "rel": "self", "href": "/users/123" },
    { "rel": "orders", "href": "/users/123/orders" },
    { "rel": "edit", "href": "/users/123", "method": "PUT" }
  ]
}
```

### 8. 문서화 (Documentation)

API 사용자가 API를 쉽게 이해하고 사용할 수 있도록 명확하고 상세한 문서를 제공합니다. Swagger/OpenAPI 같은 도구를 활용하면 효율적입니다.

---

### 기억해두면 좋은 영어 표현

*   **Design Guideline:** 디자인 가이드라인
*   **Naming Convention:** 이름 규칙 (URI 네이밍 규칙 등)
*   **Resource Naming:** 리소스 이름 지정
*   **Plural Noun:** 복수 명사
*   **HTTP Method / Verb:** HTTP 메서드 / 동사
*   **Idempotent / Idempotency:** 멱등성 / 멱등성
*   **Safe Method:** 안전한 메서드 (GET, HEAD, OPTIONS 등 리소스를 변경하지 않는 메서드)
*   **Representation:** 표현
*   **Media Type:** 미디어 타입 (예: `application/json`)
*   **Status Code:** 상태 코드
*   **Filtering:** 필터링
*   **Sorting:** 정렬
*   **Pagination:** 페이지네이션
*   **Versioning:** 버전 관리
*   **Authentication:** 인증 (신원 확인)
*   **Authorization:** 인가 (권한 부여/확인)
*   **HATEOAS (Hypermedia as the Engine of Application State):** 하이퍼미디어 애플리케이션 상태 엔진
*   **Documentation:** 문서화
*   **Endpoint:** 엔드포인트

### 영어로 질문한다면?

*   "What are the best practices for designing RESTful APIs?"
*   "Could you explain the common URI naming conventions for REST APIs?"
*   "How should I use HTTP methods (GET, POST, PUT, PATCH, DELETE) correctly in a REST API?"
*   "What's the recommended way to handle versioning in REST APIs?"
*   "How should I implement filtering, sorting, and pagination in a REST API?"
*   "What information should be included in error responses for a REST API?"
*   "Why is documentation important for REST APIs, and what tools can help?"

### 도움될 만한 정보

*   **API 설계 능력의 중요성:** 잘 설계된 API는 개발 생산성, 시스템 확장성, 유지보수성에 큰 영향을 미칩니다. 백엔드 개발자에게 API 설계 능력은 매우 중요한 역량입니다.
*   **협업의 기반:** API는 프론트엔드, 모바일 앱, 다른 백엔드 서비스 등 다양한 클라이언트와의 소통 창구입니다. 명확하고 일관된 API 설계는 원활한 협업의 기초가 됩니다.
*   **기술 면접 단골 주제:** REST API 설계 원칙과 실제 경험은 기술 면접에서 자주 질문되는 주제 중 하나입니다. 특정 상황에서 어떤 설계 결정을 내렸고 그 이유는 무엇인지 설명할 수 있어야 합니다.
*   **표준 준수와 실용성:** 가이드라인을 이해하는 것도 중요하지만, 실제 프로젝트 상황에 맞게 실용적인 절충안을 찾는 능력도 필요합니다. (예: HATEOAS 적용 수준 결정)