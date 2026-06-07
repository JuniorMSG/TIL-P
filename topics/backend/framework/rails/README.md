<!-- TOC -->
* [🔴 Ruby on Rails](#-ruby-on-rails)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. 🧠 핵심 개념](#1--핵심-개념)
    * [2. 🏛️ 아키텍처](#2--아키텍처)
    * [3. 🛢️ 데이터 액세스](#3--데이터-액세스)
    * [4. 🌐 API 개발](#4--api-개발)
  * [Rails의 강점](#rails의-강점)
  * [학습 자료 구조](#학습-자료-구조)
  * [Rails 학습 맵](#rails-학습-맵)
<!-- TOC -->

# 🔴 Ruby on Rails

## 학습 목표

* Ruby on Rails 프레임워크의 핵심 철학과 설계 원칙 이해
* MVC 패턴 기반의 웹 애플리케이션 개발 역량 함양
* ActiveRecord ORM을 활용한 데이터베이스 상호작용 마스터
* RESTful API 설계 및 개발 능력 향상
* Rails의 규약과 최적화된 개발 워크플로우 활용

## 🧭 네비게이션

### 1. 🧠 핵심 개념

* **[Rails 철학](/backend/frameWork/rails/philosophy.md)**
    * Convention over Configuration(CoC)
    * Don't Repeat Yourself(DRY)
    * Fat Models, Skinny Controllers
    * Rails Way와 관용적인 코드 작성법

* **[Rails 환경 설정](/backend/frameWork/rails/setup.md)**
    * Rails 설치 및 초기 설정
    * 번들러(Bundler)와 의존성 관리
    * 개발/테스트/프로덕션 환경 구성
    * 설정 파일 구조와 관리

* **[라우팅 시스템](/backend/frameWork/rails/routing.md)**
    * RESTful 라우팅
    * 리소스 기반 라우팅
    * 중첩 리소스와 컬렉션/멤버 라우트
    * 커스텀 라우트 정의

### 2. 🏛️ 아키텍처

* **[MVC 아키텍처](/backend/frameWork/rails/mvc.md)**
    * 모델 (Model) - 데이터와 비즈니스 로직
    * 뷰 (View) - 사용자 인터페이스
    * 컨트롤러 (Controller) - 요청 처리
    * Rails에서의 MVC 구현 방식

* **[Rails 요청 생명주기](/backend/frameWork/rails/request_lifecycle.md)**
    * HTTP 요청부터 응답까지의 흐름
    * 라우팅, 미들웨어, 컨트롤러 액션
    * 렌더링 과정
    * 필터와 콜백의 실행 순서

* **[액션 컨트롤러](/backend/frameWork/rails/action_controller.md)**
    * 컨트롤러 클래스와 액션 메서드
    * 파라미터 처리 (Strong Parameters)
    * 필터 (before_action, after_action)
    * 리다이렉트와 렌더링

### 3. 🛢️ 데이터 액세스

* **[Active Record](/backend/frameWork/rails/active_record.md)**
    * ORM(Object-Relational Mapping) 개념
    * 모델 정의와 관계 설정
    * CRUD 작업과 쿼리 인터페이스
    * 콜백과 유효성 검사

* **[마이그레이션](/backend/frameWork/rails/migrations.md)**
    * 스키마 변경 관리
    * 마이그레이션 작성 및 실행
    * 롤백과 버전 관리
    * 데이터 시딩(Seeding)

* **[관계 (Associations)](/backend/frameWork/rails/associations.md)**
    * has_many, belongs_to, has_one
    * 다대다 관계와 has_many :through
    * 다형성 관계 (Polymorphic)
    * 자기 참조 관계 (Self-referential)

### 4. 🌐 API 개발

* **[Rails API 개발](/backend/frameWork/rails/api_development.md)**
    * API 전용 애플리케이션 구성
    * JSON 응답 처리와 직렬화
    * 인증과 권한 부여
    * API 버저닝과 문서화

* **[API 보안](/backend/frameWork/rails/api_security.md)**
    * 토큰 기반 인증
    * CORS 설정
    * 속도 제한(Rate Limiting)
    * API 키 관리

* **[GraphQL with Rails](/backend/frameWork/rails/graphql.md)**
    * GraphQL 기본 개념
    * Rails에서 GraphQL 설정
    * 쿼리와 뮤테이션 구현
    * GraphQL API 최적화

## Rails의 강점

* **⚡ 빠른 개발 속도**: 규약과 자동화를 통한 생산성 극대화
* **🧩 풍부한 생태계**: 다양한 젬(Gem)과 플러그인으로 확장성 제공
* **🔄 풀스택 프레임워크**: 프론트엔드부터 백엔드까지 통합 솔루션
* **👥 활발한 커뮤니티**: 문제 해결 리소스와 지원이 풍부
* **📊 견고한 아키텍처**: MVC 패턴을 충실히 구현한 구조

## 학습 자료 구조

```
rails/
├── README.md                  # Rails 개요 및 네비게이션
├── philosophy.md              # Rails 철학과 원칙
├── setup.md                   # 환경 설정
├── routing.md                 # 라우팅 시스템
├── mvc.md                     # MVC 아키텍처
├── request_lifecycle.md       # 요청 생명주기
├── action_controller.md       # 액션 컨트롤러
├── active_record.md           # Active Record ORM
├── migrations.md              # 마이그레이션
├── associations.md            # 관계 설정
├── api_development.md         # API 개발
├── api_security.md            # API 보안
└── graphql.md                 # GraphQL 통합
```

## Rails 학습 맵

```mermaid
graph TD
    A[Ruby on Rails] --> B[핵심 개념]
    A --> C[아키텍처]
    A --> D[데이터 액세스]
    A --> E[API 개발]
    
    B --> B1[Rails 철학]
    B --> B2[환경 설정]
    B --> B3[라우팅 시스템]
    
    C --> C1[MVC 구조]
    C --> C2[요청 생명주기]
    C --> C3[액션 컨트롤러]
    
    D --> D1[Active Record]
    D --> D2[마이그레이션]
    D --> D3[관계 설정]
    
    E --> E1[API 개발 기초]
    E --> E2[API 보안]
    E --> E3[GraphQL]
    
    B1 --> B1_1[CoC]
    B1 --> B1_2[DRY]
    
    D1 --> D1_1[ORM 개념]
    D1 --> D1_2[CRUD 작업]
    D1 --> D1_3[콜백]
    
    E1 --> E1_1[JSON 응답]
    E1 --> E1_2[버저닝]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D,E focus;
```
