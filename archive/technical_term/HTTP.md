<!-- TOC -->
  * [HTTP (HyperText Transfer Protocol)](#http-hypertext-transfer-protocol)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. HTTP란 무엇인가?](#1-http란-무엇인가)
      * [2. 작동 방식: 요청과 응답 (Request-Response)](#2-작동-방식-요청과-응답-request-response)
      * [3. 무상태 프로토콜 (Stateless Protocol)](#3-무상태-프로토콜-stateless-protocol)
      * [4. 주요 구성 요소](#4-주요-구성-요소)
      * [5. HTTP 버전](#5-http-버전)
      * [6. HTTPS (HTTP Secure)](#6-https-http-secure)
      * [👍 장점 (Pros) / 특징](#-장점-pros--특징)
      * [👎 단점 (Cons) / 고려사항](#-단점-cons--고려사항)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## HTTP (HyperText Transfer Protocol)

### 📚 요약 (Summary)

HTTP는 **월드 와이드 웹(WWW)에서 데이터를 주고받기 위한 기본적인 프로토콜(규약)**입니다. 주로 HTML 문서와 같은 하이퍼텍스트(링크를 통해 다른 문서로 이동할 수 있는 텍스트)를 전송하기 위해 고안되었지만, 이미지, 비디오, JSON, XML 등 거의 모든 형태의 데이터를 전송하는 데 사용됩니다.

HTTP는 **클라이언트-서버 모델**을 따르며, 클라이언트(주로 웹 브라우저)가 서버에 **요청(Request)**을 보내면, 서버는 요청을 처리하고 **응답(Response)**을 보내는 방식으로 동작합니다. 가장 큰 특징 중 하나는 **무상태(Stateless)** 프로토콜이라는 점입니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. HTTP란 무엇인가?

* **HyperText:** 문서 내에 다른 문서로 연결되는 링크(하이퍼링크)를 포함하는 텍스트를 의미합니다. 웹 페이지가 대표적인 예입니다.
* **Transfer:** 데이터를 한 곳에서 다른 곳으로 옮기는 것을 의미합니다. 클라이언트와 서버 간의 데이터 전송을 담당합니다.
* **Protocol:** 컴퓨터나 네트워크 장치 간에 통신하기 위한 규칙과 절차의 집합입니다. HTTP는 웹 브라우저와 웹 서버가 서로 이해할 수 있는 언어와 같은 역할을 합니다.

#### 2. 작동 방식: 요청과 응답 (Request-Response)

HTTP 통신은 항상 클라이언트의 요청으로 시작되고 서버의 응답으로 끝납니다.

1. **클라이언트 요청 (Client Request):** 사용자가 웹 브라우저 주소창에 URL을 입력하거나 링크를 클릭하면, 브라우저는 해당 URL의 웹 서버에 HTTP 요청 메시지를 보냅니다. 이 메시지에는 다음과 같은 정보가 포함될 수 있습니다.

* **메서드 (Method):** 서버에 요청하는 동작의 종류 (GET, POST 등).
* **경로 (Path):** 요청하는 자원의 서버 내 위치 (예: `/index.html`, `/api/users`).
* **HTTP 버전:** 사용 중인 HTTP 버전 (예: `HTTP/1.1`, `HTTP/2`).
* **헤더 (Headers):** 요청에 대한 추가 정보 (예: `Host`, `User-Agent`, `Accept`, `Content-Type`).
* **본문 (Body):** POST나 PUT 요청 시 서버로 전송할 데이터 (예: 폼 데이터, JSON).

2. **서버 처리 (Server Processing):** 웹 서버는 클라이언트의 요청 메시지를 받아 분석하고, 요청된 작업을 수행합니다 (예: HTML 파일 읽기, 데이터베이스 조회, 로직 실행).
3. **서버 응답 (Server Response):** 서버는 처리 결과를 담은 HTTP 응답 메시지를 클라이언트로 보냅니다. 이 메시지에는 다음과 같은 정보가 포함될 수 있습니다.

* **HTTP 버전:** 사용 중인 HTTP 버전.
* **상태 코드 (Status Code):** 요청 처리 결과 (예: `200 OK`, `404 Not Found`, `500 Internal Server Error`).
* **상태 메시지 (Status Message):** 상태 코드에 대한 설명 (예: `OK`, `Not Found`).
* **헤더 (Headers):** 응답에 대한 추가 정보 (예: `Content-Type`, `Content-Length`, `Set-Cookie`).
* **본문 (Body):** 클라이언트에게 전송할 실제 데이터 (예: HTML 코드, JSON 데이터, 이미지 파일).

#### 3. 무상태 프로토콜 (Stateless Protocol)

* HTTP는 **상태를 유지하지 않습니다(Stateless)**. 즉, 서버는 이전 요청이나 여러 요청 간의 관계를 기억하지 않습니다. 각 요청은 완전히 독립적으로 처리됩니다.
* **장점:** 서버 설계가 단순해지고, 특정 서버에 종속되지 않아 서버 확장(Scale-out)에 유리합니다.
* **단점:** 상태 유지가 필요한 경우(예: 로그인 상태)에는 추가적인 기술(쿠키, 세션, JWT 등)을 사용해야 합니다. 서버는 클라이언트가 보낸 쿠키나 토큰 등을 통해 사용자를 식별하고 상태를 간접적으로 관리합니다.

#### 4. 주요 구성 요소

* **메서드 (Methods):** 서버에 수행할 동작을 지정합니다.
* `GET`: 리소스 조회 (데이터 가져오기). 멱등성(Idempotent) O.
* `POST`: 데이터 전송 (새 리소스 생성 또는 데이터 처리). 멱등성 X.
* `PUT`: 리소스 대체 (전체 리소스 업데이트). 멱등성 O.
* `DELETE`: 리소스 삭제. 멱등성 O.
* `PATCH`: 리소스 부분 수정. 멱등성 X (일반적으로).
* `HEAD`: `GET`과 동일하지만 응답 본문 없이 헤더만 받음.
* `OPTIONS`: 대상 리소스에 대해 가능한 통신 옵션(메서드 등)을 확인.
* **상태 코드 (Status Codes):** 서버 응답의 결과를 나타내는 세 자리 숫자입니다.
* `1xx` (Informational): 요청을 받았으며 처리 중.
* `2xx` (Successful): 요청 성공적으로 처리됨 (예: `200 OK`, `201 Created`).
* `3xx` (Redirection): 요청 완료를 위해 추가 동작 필요 (예: `301 Moved Permanently`, `302 Found`).
* `4xx` (Client Error): 클라이언트 오류 (예: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`).
* `5xx` (Server Error): 서버 오류 (예: `500 Internal Server Error`, `503 Service Unavailable`).
* **헤더 (Headers):** 요청과 응답에 대한 부가 정보(메타데이터)를 담는 키-값 쌍입니다. (예: `Host`, `User-Agent`, `Accept`, `Content-Type`, `Authorization`, `Cookie`, `Set-Cookie`, `Cache-Control`).
* **URL/URI (Uniform Resource Locator/Identifier):** 인터넷 상의 자원(Resource) 위치를 식별하는 문자열입니다.

#### 5. HTTP 버전

* **HTTP/0.9:** 초기 버전. GET 메서드만 존재. 헤더 없음.
* **HTTP/1.0:** 메서드(POST, HEAD 등), 헤더, 상태 코드 도입. 요청마다 연결 생성/종료.
* **HTTP/1.1:** 현재 가장 널리 사용되는 버전 중 하나. 지속 연결(Persistent Connection, Keep-Alive), 파이프라이닝(Pipelining), Host 헤더 필수화, 캐싱 제어 개선.
* **HTTP/2:** 성능 향상에 중점. 바이너리 프로토콜, 다중화(Multiplexing - 하나의 TCP 연결로 여러 요청/응답 동시 처리, HOL Blocking 완화), 헤더 압축(HPACK), 서버 푸시(Server Push).
* **HTTP/3:** TCP 대신 QUIC(Quick UDP Internet Connections) 프로토콜 사용. TCP의 HOL(Head-of-Line) Blocking 문제 해결, 연결 설정 시간 단축, 향상된 혼잡 제어.

#### 6. HTTPS (HTTP Secure)

* HTTP는 기본적으로 평문(Plain Text)으로 데이터를 전송하여 보안에 취약합니다.
* HTTPS는 HTTP 통신을 **TLS(Transport Layer Security)** 또는 **SSL(Secure Sockets Layer)** 프로토콜 위에서 수행하여 데이터를 암호화하고 통신의 보안(기밀성, 무결성, 인증)을 강화한 버전입니다. 오늘날 대부분의 웹 통신은 HTTPS를 사용합니다.

#### 👍 장점 (Pros) / 특징

* **단순성:** 구조가 비교적 간단하여 구현 및 이해가 용이합니다.
* **확장성:** 헤더를 통해 커스텀 정보를 추가하는 등 확장이 용이합니다.
* **무상태(Stateless):** 서버 부하를 줄이고 확장성을 높입니다.
* **범용성:** 웹뿐만 아니라 다양한 애플리케이션 간의 통신(API)에도 널리 사용됩니다.

#### 👎 단점 (Cons) / 고려사항

* **무상태(Stateless):** 상태 유지가 필요한 경우 별도의 구현(쿠키/세션 등)이 필요합니다.
* **보안 취약성 (HTTP):** 평문 통신으로 도청(Eavesdropping) 및 데이터 변조에 취약합니다. (HTTPS 사용 필수)
* **성능 (HTTP/1.1):** 요청당 연결 생성 오버헤드(1.0), HOL Blocking 등의 성능 한계가 있습니다. (HTTP/2, HTTP/3로 개선)

### 💡 깨달은 점 (Insights)

HTTP는 웹을 지탱하는 가장 기본적인 기술입니다. 백엔드 개발자로서 HTTP의 작동 방식, 주요 메서드, 상태 코드, 헤더의 의미를 정확히 이해하는 것은 필수적입니다. 특히 RESTful API를 설계하고 구현할 때 HTTP의 특성을 잘 활용해야 합니다. 또한, 성능 개선을 위한 HTTP/2, HTTP/3의 특징과 보안을 위한 HTTPS의 중요성을 인지하고 있어야 합니다. 네트워크 통신 문제를 디버깅할 때도 HTTP
요청/응답 메시지를 분석하는 능력은 매우 중요합니다.

---

### 기억해두면 좋은 영어 표현

* **HTTP (HyperText Transfer Protocol):** 하이퍼텍스트 전송 프로토콜
* **Client-Server Model:** 클라이언트-서버 모델
* **Request / Response:** 요청 / 응답
* **Stateless:** 무상태의
* **Method (Verb):** 메서드 (GET, POST, PUT, DELETE...)
* **Status Code:** 상태 코드 (200, 404, 500...)
* **Header:** 헤더
* **Body (Payload):** 본문 (페이로드)
* **URL (Uniform Resource Locator):** URL
* **URI (Uniform Resource Identifier):** URI
* **Protocol:** 프로토콜, 규약
* **Persistent Connection (Keep-Alive):** 지속 연결
* **Multiplexing:** 다중화
* **Head-of-Line (HOL) Blocking:** HOL 블로킹 (특정 요청 지연이 후속 요청을 막는 현상)
* **HTTPS (HTTP Secure):** HTTPS (보안 HTTP)
* **TLS/SSL (Transport Layer Security / Secure Sockets Layer):** 전송 계층 보안 / 보안 소켓 계층
* **Plain Text:** 평문
* **Encryption:** 암호화
* **Idempotent:** 멱등성 (여러 번 수행해도 결과가 같은 성질)

### 영어로 질문한다면?

* "Could you explain the basics of the HTTP protocol?"
* "What is the request-response cycle in HTTP?"
* "What does it mean for HTTP to be a stateless protocol?"
* "Can you explain the common HTTP methods like GET, POST, PUT, DELETE?"
* "What are HTTP status codes used for? Can you give some examples?"
* "What's the difference between HTTP/1.1, HTTP/2, and HTTP/3?"
* "Why is HTTPS important?"

### 도움될 만한 정보

* **API 설계:** 백엔드 개발자는 주로 HTTP 기반의 API(특히 RESTful API)를 설계하고 구현합니다. HTTP 메서드와 상태 코드를 시맨틱(의미론적)하게 사용하는 것이 중요합니다.
* **웹 서버/프레임워크:** 사용하는 웹 서버(Nginx, Apache)나 웹 프레임워크(Spring, Rails, Django, Express 등)는 HTTP 요청을 받아 처리하고 응답을 생성하는 과정을 추상화해줍니다. 내부 동작을 이해하면 프레임워크를 더 잘 활용할 수 있습니다.
* **네트워크 디버깅:** 브라우저 개발자 도구의 네트워크 탭이나 `curl` 같은 명령줄 도구를 사용하여 HTTP 요청/응답을 직접 확인하고 분석하는 능력은 문제 해결에 필수적입니다.
* **보안:** HTTPS 설정, 쿠키 보안 속성(HttpOnly, Secure, SameSite), CORS(Cross-Origin Resource Sharing) 정책 등 HTTP와 관련된 보안 지식은 매우 중요합니다.
* **성능 최적화:** HTTP 버전을 활용하고, 캐싱 헤더를 적절히 사용하며, 불필요한 데이터를 줄이는 등 HTTP 레벨에서의 성능 최적화 방안을 이해하는 것이 좋습니다.