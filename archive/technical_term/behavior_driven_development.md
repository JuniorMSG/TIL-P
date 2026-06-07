<!-- TOC -->

* [BDD (Behavior-Driven Development) - 행동 주도 개발](#bdd-behavior-driven-development---행동-주도-개발)
    * [📚 요약 (Summary)](#-요약-summary)
    * [💡 BDD의 핵심 원칙 및 특징](#-bdd의-핵심-원칙-및-특징)
    * [📝 Gherkin: BDD 시나리오 작성 언어](#-gherkin-bdd-시나리오-작성-언어)
    * [🔄 BDD 개발 프로세스](#-bdd-개발-프로세스)
    * [BDD vs TDD 비교](#bdd-vs-tdd-비교)
    * [✅ BDD의 장점 (Pros)](#-bdd의-장점-pros)
    * [❌ BDD의 단점 및 어려움 (Cons & Challenges)](#-bdd의-단점-및-어려움-cons--challenges)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)

<!-- TOC -->

## BDD (Behavior-Driven Development) - 행동 주도 개발

BDD는 TDD에서 파생되었지만, 좀 더 비즈니스 및 사용자 관점에 초점을 맞춘 개발 방법론입니다.

### 📚 요약 (Summary)

**BDD**는 소프트웨어 개발 프로세스에서 **개발자, QA(품질 보증 담당자), 비즈니스 분석가(BA), 프로덕트 오너(PO) 등 모든 이해관계자 간의 협업과 소통을 강조**하는 애자일 개발 방법론입니다. 시스템의 **행동(Behavior)**에 대한 **공통된 이해**를 바탕으로 개발을 진행하며, 이를 위해 **구체적인 예시(Example)**를 기반으로 한 **자연어 형식의 명세(Specification)**를
사용합니다. 이 명세는 그 자체로 문서가 되며, 자동화된 테스트 케이스로도 활용될 수 있습니다. BDD는 "소프트웨어가 *어떻게* 동작해야 하는가"에 대한 질문에 답하는 데 중점을 둡니다.

### 💡 BDD의 핵심 원칙 및 특징

1. **협업 (Collaboration):** 기술팀(개발자, QA)과 비기술팀(PO, BA, 기획자) 간의 긴밀한 소통과 협업을 통해 요구사항에 대한 오해를 줄이고 모두가 동일한 목표를 이해하도록 합니다.
2. **유비쿼터스 언어 (Ubiquitous Language):** 프로젝트 참여자 모두가 동의하고 사용하는 공통된 용어 체계를 구축하여 의사소통의 명확성을 높입니다. 도메인 주도 설계(DDD)의 개념과 유사합니다.
3. **예시 기반 명세 (Specification by Example):** 추상적인 요구사항 대신, 시스템의 구체적인 행동을 설명하는 **실제 예시**를 사용하여 요구사항을 명확히 합니다. 이 예시는 주로 **Gherkin**과 같은 특정 형식을 따릅니다.
4. **행동 중심 (Behavior Focus):** 코드의 내부 구현보다는 시스템이 외부 사용자나 다른 시스템에 **어떻게 보여야(행동해야) 하는지**에 초점을 맞춥니다.

### 📝 Gherkin: BDD 시나리오 작성 언어

BDD에서는 시스템의 행동을 설명하는 예시를 작성하기 위해 **Gherkin**이라는 간단하고 구조화된 자연어 문법을 주로 사용합니다. Gherkin 시나리오는 다음과 같은 키워드로 구성됩니다.

* **Feature:** 개발하려는 기능의 이름과 간략한 설명
* **Scenario:** 해당 기능 내의 특정 행동 예시 또는 규칙
* **Given (조건):** 시나리오 실행을 위한 **초기 상태** 또는 **사전 조건** 설정.
* **When (행위):** 사용자의 **행동**이나 특정 **이벤트** 발생.
* **Then (결과):** `When` 단계 이후에 **기대되는 결과** 또는 시스템의 상태 변화.
* **And, But (그리고, 하지만):** 여러 개의 `Given`, `When`, `Then` 절을 연결하여 가독성을 높일 때 사용.

**예시 (로그인 기능):**

```gherkin
Feature: User Login

  Scenario: Successful login with valid credentials
    Given I am on the login page
    And I have entered my username "testuser"
    And I have entered my password "password123"
    When I click the "Login" button
    Then I should be redirected to my dashboard
    And I should see a welcome message "Welcome, testuser!"

  Scenario: Failed login with invalid password
    Given I am on the login page
    And I have entered my username "testuser"
    And I have entered an invalid password "wrongpassword"
    When I click the "Login" button
    Then I should remain on the login page
    And I should see an error message "Invalid username or password"
```

### 🔄 BDD 개발 프로세스

1. **행동 논의 (Discuss Behavior):** PO, BA, QA, 개발자가 함께 모여 개발할 기능의 행동에 대해 논의하고 Gherkin 형식으로 시나리오(예시)를 작성합니다. 이 과정에서 요구사항이 명확해지고 공유됩니다.
2. **자동화된 명세 작성 (Automate Specification):** 작성된 Gherkin 시나리오를 기반으로 자동화된 테스트 코드를 작성합니다. (예: Cucumber, SpecFlow, Behave 등의 BDD 프레임워크 사용). 이 테스트는 아직 구현 코드가 없으므로 실패합니다 (TDD의 Red 단계와 유사).
3. **코드 구현 (Implement Code):** 실패하는 자동화된 테스트를 통과시키기 위해 실제 프로덕션 코드를 구현합니다 (TDD의 Green 단계와 유사).
4. **리팩토링 (Refactor):** 테스트가 통과하는 상태에서 코드 품질을 개선합니다 (TDD의 Refactor 단계와 유사).
5. 이 과정을 반복하며 기능을 완성해 나갑니다.

### BDD vs TDD 비교

| 특징         | BDD (Behavior-Driven Development)                          | TDD (Test-Driven Development)                 |
|:-----------|:-----------------------------------------------------------|:----------------------------------------------|
| **주요 초점**  | 시스템의 **행동 (Behavior)**, **비즈니스 가치**                        | 코드의 **단위 (Unit)**, **기술적 구현**                 |
| **작성 주체**  | 개발자, QA, PO, BA 등 **팀 전체**                                 | 주로 **개발자**                                    |
| **사용 언어**  | **자연어 기반** (Gherkin 등)                                     | **프로그래밍 언어** (Java, Python, Ruby 등)           |
| **테스트 수준** | 주로 **인수 테스트 (Acceptance Test)**, 통합 테스트 (Integration Test) | 주로 **단위 테스트 (Unit Test)**                     |
| **목표**     | **요구사항 명확화**, **팀 협업 증진**, **올바른 기능 구현 보장**                | **코드 설계 개선**, **회귀 오류 방지**, **테스트 가능한 코드 작성** |
| **관점**     | **외부 관점 (Outside-in)**: 사용자/비즈니스 관점에서 시작                   | **내부 관점 (Inside-out)**: 코드 단위에서 시작            |
| **문서화**    | 시나리오 자체가 **살아있는 문서 (Living Documentation)** 역할             | 테스트 코드가 코드 사용법을 보여주는 문서 역할                    |

**관계:** BDD는 TDD의 원칙(테스트 우선, Red-Green-Refactor)을 포함하며 확장한 개념으로 볼 수 있습니다. BDD는 "무엇을 테스트할 것인가?" (시스템의 행동)에 대한 정의를 명확히 하고, TDD는 "어떻게 테스트하고 구현할 것인가?" (단위 코드 수준)에 집중합니다. 두 방법론은 상호 보완적으로 함께 사용될 수 있습니다 (예: BDD로 인수 테스트를 정의하고, TDD로 단위 테스트를 작성).

### ✅ BDD의 장점 (Pros)

* **향상된 소통과 협업:** 모든 이해관계자가 참여하여 요구사항에 대한 오해를 줄입니다.
* **명확한 요구사항:** 구체적인 예시를 통해 요구사항이 명확해지고 모호함이 줄어듭니다.
* **비즈니스 가치 집중:** 실제 사용자의 행동과 비즈니스 요구사항에 초점을 맞춰 개발합니다.
* **살아있는 문서:** Gherkin 시나리오는 코드와 함께 유지보수되는 최신 문서 역할을 합니다.
* **높은 품질의 소프트웨어:** 사용자의 기대에 부합하는 기능을 개발할 가능성이 높아집니다.

### ❌ BDD의 단점 및 어려움 (Cons & Challenges)

* **강력한 협업 문화 필요:** 모든 팀원의 적극적인 참여와 협업 의지가 중요합니다.
* **좋은 시나리오 작성의 어려움:** 간결하고 명확하며 유지보수하기 좋은 시나리오를 작성하는 데 경험과 노력이 필요합니다. (UI 종속적인 시나리오 등 안티패턴 주의)
* **도구 학습 및 설정:** BDD 프레임워크(Cucumber 등) 사용법을 익히고 환경을 설정해야 합니다.
* **과도한 형식주의:** 너무 형식에 얽매이면 오히려 생산성이 저하될 수 있습니다.

---

### 기억해두면 좋은 영어 표현

* **BDD (Behavior-Driven Development):** 행동 주도 개발
* **Behavior:** 행동 (시스템이 어떻게 동작하는지)
* **Specification by Example:** 예시 기반 명세
* **Ubiquitous Language:** 유비쿼터스 언어 (팀 전체가 사용하는 공통 언어)
* **Gherkin:** 거킨 (BDD 시나리오 작성을 위한 언어)
* **Feature:** 기능
* **Scenario:** 시나리오 (구체적인 행동 예시)
* **Given / When / Then / And / But:** Gherkin 키워드
* **Acceptance Test:** 인수 테스트 (요구사항 만족 여부 확인 테스트)
* **Living Documentation:** 살아있는 문서 (코드와 함께 최신 상태를 유지하는 문서)
* **Collaboration:** 협업
* **Stakeholder:** 이해관계자 (PO, BA, Dev, QA 등)
* **Outside-in Development:** 외부 관점 개발 (사용자 인터페이스나 API에서 시작)

### 영어로 질문한다면?

* "What is Behavior-Driven Development (BDD)?"
* "How does BDD differ from TDD?"
* "Can you explain the Gherkin syntax (Given-When-Then) used in BDD?"
* "What are the main principles and benefits of BDD?"
* "How does BDD facilitate collaboration between technical and non-technical team members?"
* "What is 'Specification by Example' in the context of BDD?"

### 도움될 만한 정보

* **애자일과의 연관성:** BDD는 애자일 개발 철학, 특히 고객과의 협업, 동작하는 소프트웨어, 변화에 대한 대응을 잘 반영하는 실천법입니다.
* **팀 문화의 중요성:** BDD를 성공적으로 도입하려면 기술적인 측면뿐만 아니라, 열린 소통과 적극적인 협업을 장려하는 팀 문화가 중요합니다.
* **도구 선택:** Cucumber(Ruby, Java, JS 등), SpecFlow(.NET), Behave(Python) 등 다양한 언어와 플랫폼을 위한 BDD 프레임워크가 있습니다. 프로젝트 환경에 맞는 도구를 선택할 수 있습니다.
* **이직 시 어필 포인트:** BDD 경험은 단순히 테스트 자동화 능력을 넘어, 요구사항 분석, 팀 협업, 비즈니스 가치 중심 개발 등 더 넓은 범위의 역량을 보여줄 수 있습니다. 특히 PO, 기획자, QA 등 다양한 직군과 협업하는 환경에서 강점이 될 수 있습니다.