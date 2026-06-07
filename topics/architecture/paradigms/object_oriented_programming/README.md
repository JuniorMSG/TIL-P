<!-- TOC -->
* [🧩 객체 지향 프로그래밍 (Object-Oriented Programming)](#-객체-지향-프로그래밍-object-oriented-programming)
  * [개요](#개요)
  * [📚 콘텐츠 목록](#-콘텐츠-목록)
  * [OOP 핵심 개념 비교](#oop-핵심-개념-비교)
  * [OOP 적용 가이드](#oop-적용-가이드)
  * [학습 경로](#학습-경로)
  * [문서 구조](#문서-구조)
  * [해당 주제 추가 학습하기](#해당-주제-추가-학습하기)
  * [참고 자료](#참고-자료)
<!-- TOC -->

# 🧩 객체 지향 프로그래밍 (Object-Oriented Programming)

## 개요

객체 지향 프로그래밍(OOP)은 데이터와 함수를 객체라는 단위로 묶어 모듈화하는 프로그래밍 패러다임입니다. 객체는 상태(속성)와 행동(메소드)을 가지며, 이를 통해 실세계의 개념을 직관적으로 모델링할 수 있습니다.

## 📚 콘텐츠 목록

* **[핵심 개념](core_concepts.md)**
    * 클래스와 객체
    * 캡슐화
    * 상속
    * 다형성
    * 추상화

* **[설계 원칙 (SOLID)](design_principles_solid.md)**
    * 단일 책임 원칙 (Single Responsibility Principle)
    * 개방-폐쇄 원칙 (Open-Closed Principle)
    * 리스코프 치환 원칙 (Liskov Substitution Principle)
    * 인터페이스 분리 원칙 (Interface Segregation Principle)
    * 의존성 역전 원칙 (Dependency Inversion Principle)

* **[다른 패러다임과의 비교](comparison_other_paradigms.md)**
    * 절차적 프로그래밍과의 비교
    * 함수형 프로그래밍과의 비교
    * 각 패러다임의 장단점

## OOP 핵심 개념 비교

```mermaid
graph TD
    A[객체 지향 프로그래밍] --> B[캡슐화]
    A --> C[상속]
    A --> D[다형성]
    A --> E[추상화]
    
    B --> B1["데이터와 행동의<br>결합"]
    B --> B2["정보 은닉<br>접근 제어"]
    
    C --> C1["코드 재사용"]
    C --> C2["IS-A 관계<br>계층 구조"]
    
    D --> D1["인터페이스 일관성"]
    D --> D2["메서드 오버라이딩"]
    
    E --> E1["핵심 특성 모델링"]
    E --> E2["복잡성 감소"]
    
    classDef core fill:#f9f,stroke:#333,stroke-width:2px;
    class A,B,C,D,E core;
```

## OOP 적용 가이드

* **작은 시스템**: 단순한 클래스 구조로 시작하고, 필요에 따라 확장
* **중간 규모 시스템**: SOLID 원칙을 적용하여 유지보수성 높은 설계
* **대규모 시스템**: 디자인 패턴과 아키텍처 패턴을 조합하여 모듈성 확보
* **성능 중심 애플리케이션**: 상속 남용을 피하고 컴포지션 활용
* **도메인 복잡성**: 도메인 모델을 잘 반영하는 클래스 설계에 집중

## 학습 경로

1. **기본 개념 이해**: [핵심 개념](core_concepts.md)을 통해 OOP의 기초를 익힙니다.
2. **설계 원칙 습득**: [SOLID 원칙](design_principles_solid.md)을 공부하여 좋은 객체 지향 설계 방법을 학습합니다.
3. **다른 패러다임 비교**: [다른 패러다임과의 비교](comparison_other_paradigms.md)를 통해 OOP의 강점과 한계를 이해합니다.
4. **실전 적용**: 실제 코드에 OOP 원칙을 적용하고 디자인 패턴과 함께 활용합니다.

## 문서 구조

object_oriented_programming/ ├── README.md # OOP 개요 및 목차 ├── core_concepts.md # OOP 핵심 개념 ├── design_principles_solid.md # SOLID 원칙 └── comparison_other_paradigms.md # 다른 패러다임과 비교


이 디렉토리는 객체 지향 프로그래밍의 핵심 개념부터 설계 원칙, 다른 패러다임과의 비교까지 단계적으로 학습할 수 있도록 구성되어 있습니다. 각 문서는 독립적으로도 읽을 수 있지만, 순서대로 학습하면 OOP에 대한 체계적인 이해를 얻을 수 있습니다.

## 해당 주제 추가 학습하기

객체 지향 프로그래밍에 대한 이해를 더 깊게 하려면 다음과 같은 활동을 추천합니다:

1. **실습 프로젝트 구현하기**:
    - 간단한 게임(틱택토, 스네이크 게임 등) 구현
    - 도서관 관리 시스템 또는 온라인 쇼핑몰 모델링
    - 디자인 패턴을 적용한 미니 프로젝트 개발

2. **심화 주제 탐구**:
    - 객체 지향 데이터베이스
    - 객체 지향 분석 및 설계 방법론(UML)
    - 행동 주도 개발(BDD)과 OOP의 통합

3. **언어별 OOP 구현 비교**:
    - Java, C#, Python, Ruby 등 다양한 언어에서의 OOP 구현 방식 비교
    - 각 언어의 독특한 객체 지향 기능 탐구(인터페이스, 믹스인, 트레이트 등)

## 참고 자료

- "Clean Code" by Robert C. Martin
- "Head First Design Patterns" by Eric Freeman & Elisabeth Robson
- "Effective Java" by Joshua Bloch
- "Object-Oriented Analysis and Design with Applications" by Grady Booch
- [Refactoring Guru - OOP Concepts](https://refactoring.guru/oop-concepts)