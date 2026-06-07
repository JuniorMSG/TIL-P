<!-- TOC -->
* [☕ Spring Framework](#-spring-framework)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. 🧠 핵심 개념](#1--핵심-개념)
    * [2. 🏛️ 아키텍처](#2--아키텍처)
    * [3. 🛠️ 핵심 모듈](#3--핵심-모듈)
    * [4. 🚀 Spring Boot](#4--spring-boot)
  * [Spring의 강점](#spring의-강점)
  * [학습 자료 구조](#학습-자료-구조)
  * [Spring 학습 맵](#spring-학습-맵)
<!-- TOC -->

# ☕ Spring Framework

## 학습 목표

* Spring Framework의 핵심 개념과 동작 원리 이해
* IoC/DI 패턴의 심층적 이해와 적용 방법 습득
* Spring Boot를 활용한 효율적인 애플리케이션 개발 능력 함양
* Spring 생태계의 다양한 모듈 활용 역량 개발
* 엔터프라이즈급 애플리케이션 아키텍처 설계 능력 강화

## 🧭 네비게이션

### 1. 🧠 핵심 개념

* **[Spring 개요](/backend/frameWork/spring/overview.md)**
    * Spring Framework의 역사와 배경
    * Spring의 철학과 설계 원칙
    * 모듈 구조와 주요 컴포넌트
    * Spring vs 다른 프레임워크

* **[IoC와 DI](/backend/frameWork/spring/ioc_di.md)**
    * 제어의 역전(Inversion of Control) 개념
    * 의존성 주입(Dependency Injection) 패턴
    * Spring Container와 Bean 라이프사이클
    * 다양한 의존성 주입 방법 (생성자, 세터, 필드)

* **[AOP](/backend/frameWork/spring/aop.md)**
    * 관점 지향 프로그래밍(Aspect-Oriented Programming)
    * 크로스 커팅 관심사(Cross-cutting Concerns)
    * Advice, Pointcut, Join Point 개념
    * AOP 구현 방법과 활용 사례

### 2. 🏛️ 아키텍처

* **[Spring MVC](/backend/frameWork/spring/spring_mvc.md)**
    * MVC 아키텍처 패턴 이해
    * DispatcherServlet 동작 원리
    * 컨트롤러, 서비스, 레포지토리 계층화
    * 요청 처리 생명주기

* **[Bean 관리](/backend/frameWork/spring/bean_management.md)**
    * Bean 정의와 스코프
    * 컴포넌트 스캔과 자동 등록
    * Java Config vs XML Config
    * Bean Lifecycle 콜백

* **[애플리케이션 컨텍스트](/backend/frameWork/spring/application_context.md)**
    * ApplicationContext 개념
    * WebApplicationContext
    * 컨텍스트 계층구조
    * Environment와 Profile

### 3. 🛠️ 핵심 모듈

* **[Spring Data](/backend/frameWork/spring/spring_data.md)**
    * 데이터 액세스 추상화
    * Spring Data JPA
    * 리포지토리 인터페이스
    * 쿼리 메서드와 커스텀 쿼리

* **[Spring Security](/backend/frameWork/spring/spring_security.md)**
    * 인증(Authentication)과 인가(Authorization)
    * 보안 필터 체인
    * 사용자 세부 서비스
    * OAuth2 및 JWT 통합

* **[Spring Transaction](/backend/frameWork/spring/spring_transaction.md)**
    * 트랜잭션 관리 개요
    * @Transactional 어노테이션
    * 프로그래밍 방식 vs 선언적 트랜잭션
    * 트랜잭션 전파(Propagation)와 격리(Isolation)

* **[Spring Testing](/backend/frameWork/spring/spring_testing.md)**
    * 단위 테스트와 통합 테스트
    * TestContext 프레임워크
    * @SpringBootTest vs @WebMvcTest
    * 테스트 더블(Mockito)

### 4. 🚀 Spring Boot

* **[Spring Boot 기초](/backend/frameWork/spring/spring_boot.md)**
    * Spring Boot의 도입 배경
    * 자동 구성(AutoConfiguration)
    * 내장 서버와 독립 실행형 애플리케이션
    * Spring Boot CLI

* **[Spring Boot Starter](/backend/frameWork/spring/spring_boot_starter.md)**
    * Starter의 개념과 장점
    * 주요 Starter 패키지
    * 의존성 관리
    * 커스텀 Starter 만들기

* **[Spring Boot Actuator](/backend/frameWork/spring/spring_boot_actuator.md)**
    * 모니터링과 메트릭
    * 헬스 체크와 인포
    * 엔드포인트 관리
    * 프로덕션 준비 기능

* **[Spring Cloud](/backend/frameWork/spring/spring_cloud.md)**
    * 마이크로서비스 아키텍처
    * 서비스 디스커버리
    * 구성 관리
    * 서킷 브레이커와 복원성 패턴

## Spring의 강점

* **🏗️ 모듈식 설계**: 필요한 모듈만 선택하여 사용 가능한 유연한 구조
* **💪 엔터프라이즈 지원**: 트랜잭션, 보안, 캐싱 등 기업용 애플리케이션 기능 제공
* **🧩 확장성**: 다양한 타사 프레임워크와의 통합 지원
* **🔧 테스트 용이성**: 테스트를 위한 기능과 도구 제공
* **🌐 대규모 커뮤니티**: 방대한 참고 자료와 활발한 생태계

## 학습 자료 구조

```
spring/
├── README.md                  # Spring 개요 및 네비게이션
├── overview.md                # Spring 소개
├── ioc_di.md                  # IoC와 DI
├── aop.md                     # AOP
├── spring_mvc.md              # Spring MVC
├── bean_management.md         # Bean 관리
├── application_context.md     # 애플리케이션 컨텍스트
├── spring_data.md             # Spring Data
├── spring_security.md         # Spring Security
├── spring_transaction.md      # Spring Transaction
├── spring_testing.md          # Spring Testing
├── spring_boot.md             # Spring Boot
├── spring_boot_starter.md     # Spring Boot Starter
├── spring_boot_actuator.md    # Spring Boot Actuator
└── spring_cloud.md            # Spring Cloud
```

## Spring 학습 맵

```mermaid
graph TD
    A[Spring Framework] --> B[핵심 개념]
    A --> C[아키텍처]
    A --> D[핵심 모듈]
    A --> E[Spring Boot]
    
    B --> B1[Spring 개요]
    B --> B2[IoC/DI]
    B --> B3[AOP]
    
    C --> C1[Spring MVC]
    C --> C2[Bean 관리]
    C --> C3[애플리케이션 컨텍스트]
    
    D --> D1[Spring Data]
    D --> D2[Spring Security]
    D --> D3[Spring Transaction]
    D --> D4[Spring Testing]
    
    E --> E1[Spring Boot 기초]
    E --> E2[Spring Boot Starter]
    E --> E3[Spring Boot Actuator]
    E --> E4[Spring Cloud]
    
    B2 --> B2_1[Bean 라이프사이클]
    B2 --> B2_2[의존성 주입 방법]
    
    D1 --> D1_1[Repository]
    D1 --> D1_2[쿼리 메서드]
    
    E1 --> E1_1[자동 구성]
    E1 --> E1_2[내장 서버]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D,E focus;
```
