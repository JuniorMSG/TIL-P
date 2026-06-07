<!-- TOC -->
* [🛠️ 프레임워크 (Frameworks)](#-프레임워크-frameworks)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. 🔴 Ruby on Rails](#1--ruby-on-rails)
    * [2. ☕ Spring Framework](#2--spring-framework)
    * [3. 📊 프레임워크 비교](#3--프레임워크-비교)
  * [프레임워크 사용 이유](#프레임워크-사용-이유)
  * [디렉토리 구조](#디렉토리-구조)
  * [프레임워크 학습 맵](#프레임워크-학습-맵)
<!-- TOC -->

# 🛠️ 프레임워크 (Frameworks)

## 학습 목표

* 주요 백엔드 프레임워크의 핵심 개념과 아키텍처 패턴 이해
* 프레임워크별 특징과 장단점을 비교 분석하여 적절한 선택 능력 배양
* 프레임워크의 내부 동작 원리와 최적화 방법 학습
* 다양한 환경과 요구사항에 맞는 프레임워크 활용 역량 개발

## 🧭 네비게이션

### 1. 🔴 Ruby on Rails

* **[Rails 개요](/backend/framework/rails/README.md)**
    * Ruby on Rails의 철학과 핵심 원칙
    * Convention over Configuration (CoC)
    * Don't Repeat Yourself (DRY)
    * Rails의 역사와 발전 과정

* **[MVC 아키텍처](/backend/framework/rails/mvc.md)**
    * Model-View-Controller 패턴 이해
    * Rails에서의 MVC 구현 방식
    * 각 컴포넌트의 역할과 상호작용
    * 요청-응답 생명주기

* **[ActiveRecord](/backend/framework/rails/active_record.md)**
    * ORM(Object-Relational Mapping)의 개념
    * ActiveRecord 패턴 이해
    * 모델과 데이터베이스 상호작용
    * 마이그레이션과 스키마 관리

* **[Rails API 개발](/backend/framework/rails/api_development.md)**
    * RESTful API 구현
    * JSON 응답 처리
    * API 버저닝과 문서화
    * API 모드 애플리케이션 구성

### 2. ☕ Spring Framework

* **[Spring 개요](/backend/framework/spring/README.md)**
    * Spring Framework의 역사와 구성
    * Spring 생태계 (Spring Boot, Spring Cloud 등)
    * 핵심 모듈과 기능
    * Spring의 설계 철학

* **[IoC와 DI](/backend/framework/spring/ioc_di.md)**
    * Inversion of Control 원리
    * Dependency Injection 패턴
    * Spring Container와 Bean 라이프사이클
    * 다양한 DI 구현 방법

* **[Spring Boot](/backend/framework/spring/spring_boot.md)**
    * 자동 구성(Auto Configuration)
    * 내장 서버와 독립 실행형 애플리케이션
    * Spring Boot Starter와 의존성 관리
    * 프로덕션 준비 기능

* **[Spring Data](/backend/framework/spring/spring_data.md)**
    * 다양한 데이터 액세스 기술 통합
    * 리포지토리 추상화
    * 쿼리 메서드와 쿼리 DSL
    * 트랜잭션 관리

### 3. 📊 프레임워크 비교

* **[Rails vs Spring](/backend/framework/comparisons/rails_vs_spring.md)**
    * 아키텍처 및 설계 철학 비교
    * 성능 및 확장성 분석
    * 생산성과 학습 곡선 비교
    * 사용 사례 및 적합한 프로젝트 유형

* **[Rails vs Python 프레임워크](/backend/framework/comparisons/rails_vs_python.md)**
    * Rails vs Django vs Flask 비교
    * 각 언어와 프레임워크의 생태계
    * 웹 개발 접근 방식 차이
    * 선택 기준과 고려사항

* **[프레임워크 선택 가이드](/backend/framework/comparisons/framework_selection_guide.md)**
    * 프로젝트 요구사항 분석
    * 팀 역량과 경험 고려
    * 기술 스택 호환성
    * 장기적 유지보수와 확장성 평가

## 프레임워크 사용 이유

* **🚀 생산성 향상**: 반복적인 작업을 위한 표준화된 방법 제공으로 비즈니스 로직에 집중
* **🏛️ 표준화된 구조**: 잘 정의된 아키텍처 패턴을 따라 코드의 일관성과 협업 용이
* **🧩 내장 기능 활용**: 보안, ORM, 템플릿 엔진, 테스트 도구 등 다양한 기능 내장
* **🌐 커뮤니티 및 생태계**: 활발한 커뮤니티와 풍부한 라이브러리/플러그인 활용
* **🔧 유지보수성 및 확장성**: 구조화된 코드로 유지보수 용이 및 확장 가능한 설계 지원

## 디렉토리 구조

```
frameWork/
├── README.md                      # 프레임워크 개요 및 네비게이션
│
├── rails/                         # Ruby on Rails 관련 자료
│   ├── README.md                  # Rails 개요
│   ├── mvc.md                     # MVC 아키텍처
│   ├── active_record.md           # ActiveRecord ORM
│   └── api_development.md         # Rails API 개발
│
├── spring/                        # Spring Framework 관련 자료
│   ├── README.md                  # Spring 개요
│   ├── ioc_di.md                  # IoC와 DI
│   ├── spring_boot.md             # Spring Boot
│   └── spring_data.md             # Spring Data
│
└── comparisons/                   # 프레임워크 비교 분석
    ├── README.md                  # 비교 개요
    ├── rails_vs_spring.md         # Rails vs Spring
    ├── rails_vs_python.md         # Rails vs Python 프레임워크
    └── framework_selection_guide.md  # 프레임워크 선택 가이드
```

## 프레임워크 학습 맵

```mermaid
graph TD
    A[프레임워크 학습] --> B[Ruby on Rails]
    A --> C[Spring Framework]
    A --> D[프레임워크 비교]
    
    B --> B1[Rails 개요]
    B --> B2[MVC 아키텍처]
    B --> B3[ActiveRecord]
    B --> B4[API 개발]
    
    C --> C1[Spring 개요]
    C --> C2[IoC와 DI]
    C --> C3[Spring Boot]
    C --> C4[Spring Data]
    
    D --> D1[Rails vs Spring]
    D --> D2[Rails vs Python 프레임워크]
    D --> D3[선택 가이드]
    
    B1 --> B1_1[CoC]
    B1 --> B1_2[DRY]
    
    B3 --> B3_1[ORM]
    B3 --> B3_2[마이그레이션]
    
    C2 --> C2_1[Bean Lifecycle]
    C2 --> C2_2[DI 유형]
    
    C3 --> C3_1[자동 구성]
    C3 --> C3_2[Starter]
    
    D3 --> D3_1[요구사항 분석]
    D3 --> D3_2[팀 역량]
    D3 --> D3_3[확장성]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D focus;
```