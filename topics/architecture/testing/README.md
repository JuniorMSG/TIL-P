<!-- TOC -->
* [🧪 테스팅 (Testing)](#-테스팅-testing)
    * [개요](#개요)
    * [📚 콘텐츠 목록](#-콘텐츠-목록)
    * [테스팅 유형 비교](#테스팅-유형-비교)
    * [테스팅 전략 가이드](#테스팅-전략-가이드)
    * [학습 경로](#학습-경로)
    * [문서 구조](#문서-구조)
    * [해당 주제 추가 학습하기](#해당-주제-추가-학습하기)
    * [참고 자료](#참고-자료)
<!-- TOC -->

# 🧪 테스팅 (Testing)

## 개요

소프트웨어 테스팅은 제품 품질 보증과 결함 발견을 위한 핵심 프로세스입니다. 효과적인 테스팅 전략은 버그를 조기에 발견하고, 코드 품질을 향상시키며, 지속적인 개선과 배포를 가능하게 합니다.

## 📚 콘텐츠 목록

* **[단위 테스트](unit_testing.md)**
    * 테스트 작성 원칙
    * 모킹과 스텁
    * TDD(테스트 주도 개발)
    * 효과적인 테스트 케이스 설계

* **[통합 테스트](integration_testing.md)**
    * 컴포넌트 간 통합 테스트
    * E2E(End-to-End) 테스트
    * 테스트 자동화
    * 통합 테스트 전략

## 테스팅 유형 비교

```mermaid
graph TD
    A[테스팅] --> B[단위 테스트]
    A --> C[통합 테스트]
    A --> D[시스템 테스트]
    A --> E[인수 테스트]
    
    B --> B1["작은 코드 조각 검증"]
    B --> B2["빠른 피드백"]
    B --> B3["종속성 격리(모킹)"]
    
    C --> C1["컴포넌트 간 상호작용"]
    C --> C2["실제 종속성 사용"]
    C --> C3["경계 케이스 테스트"]
    
    D --> D1["전체 시스템 테스트"]
    D --> D2["성능/부하 테스트"]
    D --> D3["보안 테스트"]
    
    E --> E1["사용자 요구사항 충족"]
    E --> E2["비즈니스 시나리오"]
    E --> E3["사용자 관점 테스트"]
    
    classDef testing fill:#f9d5e5,stroke:#333,stroke-width:2px;
    class A,B,C,D,E testing;
```

## 테스팅 전략 가이드

* **프로젝트 규모**: 작은 프로젝트는 단위 테스트와 간단한 통합 테스트로 충분할 수 있음
* **위험도**: 고위험 시스템은 철저한 테스트 계층이 필요함
* **배포 빈도**: 지속적 배포 환경에서는 자동화된 테스트 체계 필수
* **팀 규모**: 대형 팀은 명확한 테스트 표준과 가이드라인이 중요
* **기술 스택**: 사용 기술에 맞는 테스팅 도구와 방법론 선택

## 학습 경로

1. **테스팅 기본 개념 이해**: 테스트 유형, 목적, 범위 학습
2. **단위 테스트 작성법 습득**: 테스트 프레임워크 사용법, 모킹 기법 학습
3. **TDD 사이클 적용**: 테스트-코드-리팩토링 과정 실습
4. **통합 테스트 전략 수립**: 다양한 컴포넌트 간 테스트 작성 방법 익히기
5. **테스트 자동화 구축**: CI/CD 파이프라인에 테스트 통합 학습

## 문서 구조

```
testing/
├── README.md               # 테스팅 개요
├── unit_testing.md         # 단위 테스트
└── integration_testing.md  # 통합 테스트
```




이 디렉토리는 소프트웨어 테스팅의 주요 유형과 방법론에 초점을 맞추고 있습니다. 단위 테스트와 통합 테스트에 대한 심층적인 내용을 다루며, 각 테스트 유형의 원칙, 구현 방법, 모범 사례를 설명합니다. 추후 성능 테스트, 보안 테스트 등 추가 테스팅 유형에 대한 문서가 확장될 예정입니다.

## 해당 주제 추가 학습하기

테스팅에 대한 이해를 넓히고 실무 적용 능력을 키우기 위한 활동:

1. **테스팅 도구 실습**:
    - JUnit, NUnit, Jest 등 인기 있는 테스트 프레임워크 활용
    - Mockito, Moq 등 모킹 라이브러리 사용법 익히기
    - Selenium, Cypress 등 E2E 테스팅 도구 실습

2. **심화 테스팅 개념 학습**:
    - 속성 기반 테스팅(Property Based Testing)
    - 변이 테스팅(Mutation Testing)
    - 카오스 엔지니어링(Chaos Engineering)
    - 계약 테스팅(Contract Testing)

3. **테스트 주도 프로젝트 수행**:
    - 처음부터 TDD 방식으로 작은 프로젝트 수행
    - 기존 코드베이스에 테스트 추가 및 리팩토링
    - 테스트 커버리지 분석 및 개선

## 참고 자료

- "Test-Driven Development: By Example" by Kent Beck
- "Growing Object-Oriented Software, Guided by Tests" by Steve Freeman & Nat Pryce
- "Unit Testing: Principles, Practices, and Patterns" by Vladimir Khorikov
- "Effective Software Testing" by Mauricio Aniche
- [Martin Fowler's Blog - Testing](https://martinfowler.com/tags/testing.html)
- [Google Testing Blog](https://testing.googleblog.com/)