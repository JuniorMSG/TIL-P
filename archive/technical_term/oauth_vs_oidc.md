<!-- TOC -->
* [OAuth 2.0 vs OpenID Connect (OIDC)](#oauth-20-vs-openid-connect-oidc)
  * [OAuth 2.0 vs. OpenID Connect (OIDC) 비교](#oauth-20-vs-openid-connect-oidc-비교)
    * [🔑 핵심 차이점 및 관계 설명](#-핵심-차이점-및-관계-설명)
    * [💡 비유 (Analogy)](#-비유-analogy)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보 (이직 관련)](#도움될-만한-정보-이직-관련)
<!-- TOC -->


# OAuth 2.0 vs OpenID Connect (OIDC)

* **OAuth 2.0 (Open Authorization 2.0):** **인가 (Authorization)**를 위한 프레임워크입니다. 즉, 사용자가 특정 애플리케이션에게 자신의 리소스(예: 구글 드라이브 파일, 페이스북 친구 목록)에 **접근할 수 있는 권한을 부여**하는 방법을 정의합니다. "당신이 무엇을 할 수 있는지"에 대한 것입니다.
* **OpenID Connect (OIDC):** **인증 (Authentication)**을 위한 프로토콜입니다. OAuth 2.0 위에 구축된 **ID 레이어**로, 사용자의 **신원을 확인**하고 기본적인 프로필 정보를 얻는 표준적인 방법을 제공합니다. "당신이 누구인지"에 대한 것입니다.


## OAuth 2.0 vs. OpenID Connect (OIDC) 비교

| 구분                | OAuth 2.0                                               | OpenID Connect (OIDC)                                                                             |
|:------------------|:--------------------------------------------------------|:--------------------------------------------------------------------------------------------------|
| **주요 목적**         | **인가 (Authorization)** - 리소스 접근 권한 부여                   | **인증 (Authentication)** - 사용자 신원 확인                                                               |
| **기반**            | 독립적인 프레임워크                                              | **OAuth 2.0 위에 구축된 레이어**                                                                          |
| **핵심 결과물**        | **액세스 토큰 (Access Token)** - 리소스 접근용                     | **ID 토큰 (ID Token)** + 액세스 토큰 (Access Token)                                                      |
| **토큰 정보**         | 액세스 토큰은 주로 불투명(Opaque)하며, 리소스 서버만 이해 가능 (표준 형식 없음)      | **ID 토큰**은 **JWT (JSON Web Token)** 형식이며, 클라이언트(애플리케이션)가 사용자의 기본 정보를 파싱하여 읽을 수 있음 (표준화된 Claim 포함) |
| **주요 사용 사례**      | 타사 앱에 내 계정의 특정 기능 접근 권한 주기 (예: "앱이 내 구글 캘린더에 일정 추가 허용") | 소셜 로그인 (예: "Google 계정으로 로그인"), SSO (Single Sign-On)                                               |
| **제공 정보**         | 리소스 접근 권한 (토큰 자체는 사용자 정보 미포함)                           | 사용자 식별 정보 (ID, 이름, 이메일 등) 및 인증 사실                                                                 |
| **표준 스코프(Scope)** | `read:profile`, `write:calendar` 등 리소스 접근 범위 정의         | `openid` (필수), `profile`, `email`, `address`, `phone` 등 표준화된 사용자 정보 요청 스코프                        |
| **엔드포인트**         | Authorization Endpoint, Token Endpoint                  | Authorization Endpoint, Token Endpoint, **UserInfo Endpoint** (추가 정보 요청용)                         |

### 🔑 핵심 차이점 및 관계 설명

1. **목적의 차이:**
    * **OAuth 2.0:** "A라는 앱이 B라는 서비스에 있는 *내 데이터*에 접근해도 될까요?" (권한 위임)
    * **OIDC:** "A라는 앱에게 *내가 누구인지* 알려줘도 될까요?" (신원 확인)

2. **OIDC는 OAuth 2.0을 확장:** OIDC는 OAuth 2.0의 인가 흐름을 그대로 사용합니다. OIDC 인증 요청은 사실상 `openid` 스코프를 포함하는 OAuth 2.0 인가 요청입니다. 이 요청의 결과로 OAuth 2.0의 액세스 토큰과 *더불어* **ID 토큰**이라는 특별한 토큰을 추가로 받게 됩니다.

3. **ID 토큰의 존재:** OIDC의 가장 큰 특징은 **ID 토큰**입니다.
    * ID 토큰은 JWT 형식으로, 사용자의 식별자(Subject ID), 토큰 발급자(Issuer), 토큰 대상자(Audience), 만료 시간 등 표준화된 정보(Claims)를 담고 있습니다.
    * 클라이언트 애플리케이션은 이 ID 토큰을 검증하고 파싱하여 사용자가 성공적으로 인증되었음을 확인하고 사용자 정보를 얻을 수 있습니다.
    * 반면, OAuth 2.0의 액세스 토큰은 클라이언트가 내용을 알 필요 없이 리소스 서버(API)에 전달하기 위한 용도입니다.

4. **사용 사례:**
    * 만약 여러분의 앱이 사용자의 구글 드라이브 파일을 읽거나 써야 한다면 **OAuth 2.0**만으로 충분할 수 있습니다. (인가만 필요)
    * 만약 여러분의 앱이 "Google 계정으로 로그인" 기능을 제공하고 사용자의 이름과 이메일을 가져와 앱 내 계정을 만들거나 로그인 처리를 해야 한다면 **OIDC**를 사용해야 합니다. (인증 + 기본 정보 필요)

### 💡 비유 (Analogy)

* **OAuth 2.0:** 호텔 프론트 데스크에서 **객실 키 카드(Access Token)**를 받는 것과 같습니다. 이 키 카드는 특정 객실(Resource)에 들어갈 *권한*을 주지만, 키 카드 자체에 당신의 이름(Identity)이 적혀 있지는 않습니다. 문은 키가 유효한지만 확인합니다.
* **OIDC:** 호텔 프론트 데스크에서 **객실 키 카드(Access Token)**와 함께 당신의 **신분증 사본(ID Token)**을 받는 것과 같습니다. 키 카드는 객실 접근 권한을 주고, 신분증 사본은 당신이 누구인지(Identity)를 증명해 줍니다. 호텔 서비스(Client Application)는 이 신분증 사본을 보고 당신을 인식할 수 있습니다.

결론적으로, OIDC는 OAuth 2.0의 기능을 포함하고 그 위에 인증 계층을 추가한 것입니다. 따라서 인증(로그인) 기능이 필요하다면 OIDC를 사용하고, 단순히 다른 서비스의 리소스에 접근할 권한만 필요하다면 OAuth 2.0을 사용하면 됩니다. 현대의 "소셜 로그인"은 대부분 OIDC를 기반으로 구현됩니다.

---

### 기억해두면 좋은 영어 표현

* **Authorization:** 인가 (권한 부여)
* **Authentication:** 인증 (신원 확인)
* **Identity Layer:** ID 계층
* **Built on top of:** ~위에 구축된
* **Access Token:** 액세스 토큰
* **ID Token:** ID 토큰
* **JWT (JSON Web Token):** JSON 웹 토큰
* **Claims:** (JWT 내의) 정보 조각 (예: 사용자 ID, 이름, 이메일 등)
* **Scope:** (권한의) 범위
* **Resource Server:** 리소스 서버 (API 서버)
* **Authorization Server:** 인가 서버
* **Client Application:** 클라이언트 애플리케이션
* **Identity Provider (IdP):** ID 제공자 (OIDC에서 인가 서버 역할 + ID 정보 제공)
* **Social Login / Federated Identity:** 소셜 로그인 / 연합 ID

### 영어로 질문한다면?

* "What is the difference between OAuth 2.0 and OpenID Connect (OIDC)?"
* "How are OAuth 2.0 and OIDC related?"
* "When should I use OAuth 2.0 versus OIDC?"
* "Can you explain the roles of Access Tokens and ID Tokens in OAuth/OIDC?"
* "Is OIDC just an extension of OAuth 2.0 for authentication?"

### 도움될 만한 정보 (이직 관련)

* **현대 웹/앱 보안의 핵심:** OAuth 2.0과 OIDC는 현대적인 인증/인가 시스템의 표준으로 자리 잡았기 때문에, 백엔드 개발자로서 이 두 프로토콜의 원리와 차이점을 명확히 이해하는 것은 매우 중요합니다.
* **API 보안 및 설계:** 안전한 API를 설계하고 외부 서비스와 연동하는 데 필수적인 지식입니다. 특히 마이크로서비스 아키텍처에서는 서비스 간 인증/인가에 자주 활용됩니다.
* **면접 단골 질문:** 보안 관련 질문에서 OAuth와 OIDC의 차이점, 동작 방식, 주요 흐름(Grant Types) 등은 자주 등장하는 주제입니다. 실제 구현 경험(라이브러리 사용 경험 포함)이 있다면 더욱 좋습니다.
* **경력 어필:** 이력서나 면접에서 OAuth/OIDC 기반의 인증/인가 시스템 구축 경험, 소셜 로그인 구현 경험, 보안 토큰 처리 경험 등을 구체적으로 언급하면 좋은 평가를 받을 수 있습니다.