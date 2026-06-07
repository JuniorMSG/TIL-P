<!-- TOC -->
  * [JWT (JSON Web Token)](#jwt-json-web-token)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. JWT 구조](#1-jwt-구조)
      * [2. JWT 작동 방식 (주로 인증 시나리오)](#2-jwt-작동-방식-주로-인증-시나리오)
      * [3. 주요 특징](#3-주요-특징)
      * [👍 장점 (Pros)](#-장점-pros)
      * [👎 단점 (Cons) / 고려사항](#-단점-cons--고려사항)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## JWT (JSON Web Token)

### 📚 요약 (Summary)

JWT(JSON Web Token, 발음: jot)는 웹 표준(RFC 7519)으로서, 두 개체 사이에서 **JSON 객체를 사용하여 가볍고 자가 수용적인(self-contained) 방식으로 정보를 안전하게 전달**하기 위한 컴팩트한 토큰 형식입니다. 주로 다음 두 가지 목적으로 사용됩니다:

1. **인증 (Authentication):** 사용자가 로그인하면 서버는 JWT를 생성하여 사용자에게 전달합니다. 이후 사용자는 요청 시마다 이 토큰을 함께 보내 서버가 사용자를 식별하도록 합니다. 서버는 세션을 유지할 필요가 없어 **무상태(Stateless)** 아키텍처 구현에 유리합니다.
2. **정보 교환 (Information Exchange):** 두 개체 간에 정보를 안전하게 전달하는 데 사용됩니다. 토큰의 서명(Signature)을 통해 정보의 **무결성(Integrity)**과 **진위(Authenticity - 선택적)**를 보장할 수 있습니다.

JWT는 `.`으로 구분되는 세 부분으로 구성됩니다: **Header (헤더)**, **Payload (페이로드)**, **Signature (서명)**.

`xxxxx.yyyyy.zzzzz`

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. JWT 구조

JWT는 마침표(`.`)를 기준으로 세 부분으로 나뉩니다.

* **Header (헤더):**
    * 토큰의 유형(일반적으로 `JWT`)과 사용된 서명 알고리즘(예: `HS256`, `RS256`)을 지정하는 JSON 객체입니다.
    * 이 JSON 객체를 **Base64Url**로 인코딩한 문자열입니다.
  ```json
  {
    "alg": "HS256", // 서명 알고리즘 (HMAC SHA256)
    "typ": "JWT"   // 토큰 타입 (JSON Web Token)
  }
  ```
    * 인코딩 예: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

* **Payload (페이로드):**
    * 토큰에 담을 실제 정보 조각인 **클레임(Claim)**을 포함하는 JSON 객체입니다. 클레임은 전달하려는 사용자 정보(예: 사용자 ID, 이름, 역할)나 토큰 자체에 대한 메타데이터(예: 만료 시간) 등을 나타냅니다.
    * 클레임의 종류:
        * **등록된 클레임 (Registered Claims):** 필수는 아니지만 권장되는 미리 정의된 클레임 집합입니다. (예: `iss` - 발급자, `sub` - 제목(사용자 식별자), `aud` - 대상자, `exp` - 만료 시간, `nbf` - Not Before(토큰 활성 날짜), `iat` - 발급 시간, `jti` - JWT ID)
        * **공개 클레임 (Public Claims):** 충돌을 방지하기 위해 URI 형식으로 이름을 정의하는 클레임입니다.
        * **비공개 클레임 (Private Claims):** 클라이언트와 서버 간에 협의된 사용자 정의 클레임입니다. (이름 충돌에 주의해야 함)
    * 이 JSON 객체 역시 **Base64Url**로 인코딩됩니다. **중요:** 페이로드는 단순히 인코딩된 것이지 암호화된 것이 아닙니다. 따라서 민감한 정보(예: 비밀번호)를 직접 담아서는 안 됩니다.
  ```json
  {
    "sub": "user123", // 사용자 ID
    "name": "홍길동",
    "role": "admin",
    "exp": 1678886400 // 만료 시간 (Unix Timestamp)
  }
  ```
    * 인코딩 예: `eyJzdWIiOiJ1c2VyMTIzIiwibmFtZSI6Iu minuscule홍길동 minusculeIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNjc4ODg2NDAwfQ`

* **Signature (서명):**
    * 토큰의 **무결성**을 검증하고, 비밀 키를 사용하는 경우(HMAC) 토큰 발급자를 확인하는 데 사용됩니다.
    * 생성 방법:
        1. Base64Url로 인코딩된 헤더와 페이로드를 점(`.`)으로 연결합니다. (`encodedHeader + "." + encodedPayload`)
        2. 이 문자열을 헤더에 지정된 알고리즘(`alg`)과 **비밀 키(Secret Key - HMAC의 경우)** 또는 **개인 키(Private Key - RSA/ECDSA의 경우)**를 사용하여 해싱(Hashing) 또는 서명(Signing)합니다.
        3. 결과 바이너리를 Base64Url로 인코딩합니다.
    * **HMAC (예: HS256):** 서버는 비밀 키를 안전하게 보관하고, 이 키를 사용하여 서명을 생성하고 검증합니다. 클라이언트는 이 키를 알 필요가 없습니다.
    * **RSA/ECDSA (예: RS256, ES256):** 공개 키/개인 키 쌍을 사용합니다. 서버는 개인 키로 서명하고, 클라이언트(또는 다른 서비스)는 공개 키를 사용하여 서명을 검증할 수 있습니다. 이는 발신자의 진위 여부를 확인하는 데 더 강력합니다.
    * 서명 예: `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk` (사용된 키와 데이터에 따라 달라짐)

#### 2. JWT 작동 방식 (주로 인증 시나리오)

1. **사용자 로그인:** 사용자가 아이디/비밀번호 등으로 로그인을 시도합니다.
2. **서버 검증 및 토큰 발급:** 서버는 사용자 정보를 검증하고, 인증이 성공하면 사용자의 식별 정보(예: ID, 역할)와 만료 시간 등을 담은 Payload로 JWT를 생성합니다. 서버는 비밀 키 또는 개인 키로 토큰에 서명합니다.
3. **클라이언트 토큰 저장:** 서버는 생성된 JWT를 클라이언트(웹 브라우저, 모바일 앱 등)에게 전달합니다. 클라이언트는 이 토큰을 안전한 곳(예: 로컬 스토리지, 세션 스토리지, 쿠키, 메모리)에 저장합니다.
4. **요청 시 토큰 전송:** 클라이언트는 보호된 리소스(API 등)에 접근할 때마다 HTTP `Authorization` 헤더에 `Bearer <token>` 형식으로 JWT를 포함하여 서버에 요청을 보냅니다.
5. **서버 토큰 검증:** 서버는 요청 헤더에서 JWT를 추출합니다.
    * **서명 검증:** 서버는 자신이 가지고 있는 비밀 키(HMAC) 또는 공개 키(RSA/ECDSA)를 사용하여 토큰의 서명이 유효한지 확인합니다. 이를 통해 토큰이 위변조되지 않았음을 보장합니다.
    * **클레임 검증:** 서명이 유효하면, 서버는 Payload의 클레임(특히 `exp` - 만료 시간, `iss` - 발급자, `aud` - 대상자 등)이 유효한지 확인합니다.
6. **요청 처리:** 모든 검증이 성공하면, 서버는 Payload의 클레임(예: 사용자 ID)을 신뢰하고 해당 사용자에 대한 요청을 처리합니다.

#### 3. 주요 특징

* **자가 수용적 (Self-contained):** 토큰 자체에 필요한 모든 정보(사용자 식별 정보, 권한 등)를 담고 있으므로, 서버는 별도의 저장소(예: 세션 저장소)를 참조할 필요가 없습니다.
* **무상태 (Stateless):** 서버는 클라이언트의 상태를 저장할 필요가 없습니다. 각 요청은 토큰을 통해 독립적으로 인증/인가됩니다. 이는 서버 확장성(Scalability)에 큰 장점을 제공합니다.
* **JSON 기반:** 데이터 구조가 JSON이므로 사람이 읽고 이해하기 쉬우며, 다양한 프로그래밍 언어에서 파싱하기 용이합니다.
* **서명 기반 무결성:** Signature를 통해 토큰 데이터가 중간에 변경되지 않았음을 보장합니다.

#### 👍 장점 (Pros)

* **무상태 및 확장성:** 서버 측 세션 저장소가 필요 없어 서버 부하를 줄이고 수평 확장에 용이합니다.
* **분리된 시스템 간 용이성:** 도메인이나 플랫폼이 다른 서비스 간(예: 웹, 모바일 앱, 다른 마이크로서비스) 인증 정보 전달에 편리합니다. (CORS 문제 처리 용이)
* **표준 기반:** RFC 7519 표준이므로 다양한 언어와 플랫폼에서 라이브러리가 지원됩니다.
* **모바일 친화적:** 쿠키를 사용하기 어려운 모바일 환경에서도 잘 작동합니다.

#### 👎 단점 (Cons) / 고려사항

* **토큰 탈취 위험:** 토큰이 탈취되면 공격자가 해당 사용자인 것처럼 행세할 수 있습니다. 따라서 **HTTPS를 반드시 사용**하여 전송 중 탈취를 막아야 합니다.
* **만료 전 토큰 폐기 어려움:** 일단 발급된 토큰은 만료 시간 전까지 유효합니다. 특정 사용자를 강제로 로그아웃시키거나 권한을 변경하기 어렵습니다. (이를 해결하기 위해 별도의 블랙리스트 관리나 Refresh Token 전략 사용)
* **Payload 정보 노출:** Payload는 Base64Url 인코딩만 되어 있을 뿐 암호화된 것이 아니므로, 누구나 디코딩하여 내용을 볼 수 있습니다. 민감 정보(비밀번호, 개인 식별 정보 등)를 담지 않아야 합니다.
* **토큰 길이:** Payload에 많은 정보를 담으면 토큰 길이가 길어져 네트워크 요청 오버헤드가 증가할 수 있습니다.
* **Secret/Private Key 관리:** 서명에 사용되는 비밀 키 또는 개인 키는 절대 외부에 노출되어서는 안 됩니다. 안전하게 관리하는 것이 매우 중요합니다.

### 💡 깨달은 점 (Insights)

JWT는 현대적인 인증/인가 방식, 특히 마이크로서비스 아키텍처나 SPA(Single Page Application) 환경에서 매우 유용하고 널리 쓰이는 기술입니다. 무상태(Stateless)라는 강력한 이점을 제공하지만, 그에 따른 보안 고려사항(토큰 탈취, 폐기 문제, 키 관리)을 충분히 인지하고 대처 방안(HTTPS, 짧은 만료 시간 + Refresh Token, 안전한 키 관리)을 마련하는 것이 중요합니다. 백엔드
개발자로서 JWT의 구조와 작동 방식을 이해하고 안전하게 사용하는 방법을 아는 것은 필수 역량 중 하나입니다.

---

### 기억해두면 좋은 영어 표현

* **JWT (JSON Web Token):** 제이슨 웹 토큰
* **Token:** 토큰
* **Header:** 헤더
* **Payload:** 페이로드
* **Signature:** 서명
* **Claim:** 클레임 (토큰에 담긴 정보 조각)
* **Registered Claim:** 등록된 클레임 (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`)
* **Public Claim:** 공개 클레임
* **Private Claim:** 비공개 클레임
* **Base64Url Encoding:** Base64Url 인코딩
* **Algorithm (alg):** 알고리즘 (`HS256`, `RS256`)
* **HMAC:** 해시 기반 메시지 인증 코드
* **RSA / ECDSA:** (공개 키 암호화 알고리즘)
* **Secret Key:** 비밀 키 (HMAC용)
* **Private Key / Public Key:** 개인 키 / 공개 키 (RSA/ECDSA용)
* **Authentication:** 인증 (사용자 신원 확인)
* **Authorization:** 인가 (사용자 권한 부여)
* **Stateless:** 무상태의
* **Self-contained:** 자가 수용적인
* **Integrity:** 무결성 (데이터가 위변조되지 않았음)
* **Authenticity:** 진위성 (데이터 발신자가 맞는지 확인)
* **Bearer Token:** 베어러 토큰 (토큰 소지자에게 권한을 부여하는 방식)
* **Expiration (exp):** 만료 시간
* **Refresh Token:** 리프레시 토큰 (새로운 Access Token 발급용)

### 영어로 질문한다면?

* "Could you explain what a JSON Web Token (JWT) is?"
* "What is the structure of a JWT (Header, Payload, Signature)?"
* "How does JWT authentication work?"
* "What are the pros and cons of using JWT?"
* "What are JWT claims and what are some common registered claims?"
* "How is the signature in a JWT created and verified?"
* "What are the security considerations when using JWT?"

### 도움될 만한 정보

* **API 보안:** 백엔드 개발자는 API 엔드포인트를 보호하기 위해 JWT와 같은 인증/인가 메커니즘을 구현하는 경우가 많습니다. JWT의 원리를 이해하면 안전한 API를 구축하는 데 도움이 됩니다.
* **마이크로서비스:** 마이크로서비스 환경에서는 서비스 간 통신 시 인증/인가 정보를 전달하기 위해 JWT가 자주 사용됩니다.
* **프레임워크 지원:** 대부분의 주요 백엔드 프레임워크(Spring Security, Passport.js, Django REST framework 등)는 JWT 생선, 검증, 통합을 위한 라이브러리나 기능을 제공합니다. 사용법을 익혀두면 좋습니다.
* **OAuth 2.0과의 관계:** JWT는 OAuth 2.0 프레임워크 내에서 Access Token이나 ID Token의 형식으로 사용될 수 있습니다. OAuth 2.0과 함께 이해하면 더욱 좋습니다.
* **보안 지식:** JWT를 안전하게 사용하기 위한 보안 모범 사례(HTTPS, 키 관리, 알고리즘 선택, 만료 시간 설정 등)를 숙지하는 것은 매우 중요하며, 이직 시에도 긍정적으로 평가받을 수 있습니다.