
<!-- TOC -->
* [📝 함수형 프로그래밍 (Functional Programming)](#-함수형-프로그래밍-functional-programming)
  * [개요](#개요)
  * [📚 콘텐츠 목록](#-콘텐츠-목록)
  * [함수형 프로그래밍 비교](#함수형-프로그래밍-비교)
  * [선택 가이드](#선택-가이드)
  * [학습 경로](#학습-경로)
  * [문서 구조](#문서-구조)
  * [해당 주제 추가 학습하기](#해당-주제-추가-학습하기)
  * [참고 자료](#참고-자료)
    * [도서](#도서)
    * [온라인 강의](#온라인-강의)
    * [웹사이트 및 블로그](#웹사이트-및-블로그)
    * [오픈 소스 프로젝트](#오픈-소스-프로젝트)
<!-- TOC -->


# 📝 함수형 프로그래밍 (Functional Programming)
## 개요

함수형 프로그래밍(FP)은 프로그램을 순수 함수의 평가로 취급하고 상태 변경과 가변 데이터를 피하는 프로그래밍 패러다임입니다. 이 접근 방식은 수학적 함수에 기초하며, 부작용(side effect)을 최소화하고 선언적 코드 스타일을 장려합니다.

함수형 프로그래밍은 복잡성 관리, 병렬 처리, 코드 추론 용이성, 테스트 편의성 등의 이점으로 현대 소프트웨어 개발에서 중요성이 계속 증가하고 있습니다. 특히 다중 코어 프로세서와 분산 시스템이 일반화된 환경에서 불변 데이터와 부작용 없는 함수는 동시성 문제를 크게 단순화합니다.

## 📚 콘텐츠 목록

* **[기본 개념과 원칙](/paradigms/functional_programming/basic_concepts.md)**
    * 순수 함수(Pure Functions)
    * 불변성(Immutability)
    * 일급 함수(First-Class Functions)
    * 부작용 회피(Avoiding Side Effects)

* **[핵심 기법](/paradigms/functional_programming/core_techniques.md)**
    * 고차 함수(Higher-Order Functions)
    * 함수 합성(Function Composition)
    * 커링과 부분 적용(Currying and Partial Application)
    * 재귀(Recursion)

* **[함수형 데이터 구조](/paradigms/functional_programming/data_structures.md)**
    * 불변 리스트(Immutable Lists)
    * 트리(Trees)
    * 모나드(Monads)
    * 지연 평가 시퀀스(Lazy Sequences)

* **[실용적 함수형 프로그래밍](/paradigms/functional_programming/practical_fp.md)**
    * 다양한 언어에서의 함수형 프로그래밍
    * 기존 코드의 함수형 리팩토링
    * 오류 처리와 예외 관리
    * 성능 고려사항

## 함수형 프로그래밍 비교

```mermaid
graph TD
    A[프로그래밍 패러다임] --> B[함수형 프로그래밍]
    A --> C[명령형 프로그래밍]
    A --> D[객체지향 프로그래밍]
    
    B --> B1["상태 변이 최소화"]
    B --> B2["함수 합성 중심"]
    B --> B3["선언적 코드 스타일"]
    
    C --> C1["상태 변경 중심"]
    C --> C2["순차적 명령 실행"]
    C --> C3["'어떻게' 초점"]
    
    D --> D1["객체와 메시지 중심"]
    D --> D2["상태와 행동 캡슐화"]
    D --> D3["다형성과 상속"]
    
    classDef highlight fill:#f9d5e5,stroke:#333,stroke-width:2px;
    class B highlight;
```

## 선택 가이드

* **데이터 변환 파이프라인**: 함수형 프로그래밍은 데이터 처리, 변환, 필터링이 중심인 작업에 이상적입니다. ETL 작업, 데이터 분석 파이프라인에 적합합니다.

* **동시성 요구사항**: 불변 데이터와 부작용 없는 함수는 동시성 처리에 안전합니다. 병렬 처리가 필요한 시스템에 고려해보세요.

* **테스트 용이성**: 순수 함수는 입력과 출력만으로 테스트하기 쉽습니다. 단위 테스트가 중요한 프로젝트에 적합합니다.

* **도메인 복잡성**: 비즈니스 규칙이 복잡한 도메인에서 함수형 접근법은 개별 변환 단계를 명확히 표현하여 코드 이해도를 높입니다.

* **점진적 도입**: 기존 코드베이스에 함수형 기법을 점진적으로 도입할 수 있습니다. 특히 JavaScript, Python, Java 8+ 등은 함수형 스타일을 지원합니다.

## 학습 경로

1. **기본 개념 이해**
    * 순수 함수의 의미와 중요성 학습
    * 불변성과 부작용의 개념 습득
    * 일급 함수와 고차 함수 이해하기

2. **함수형 사고방식 개발**
    * 명령형에서 선언적 사고로 전환
    * 문제를 데이터 변환 파이프라인으로 접근
    * 재귀적 사고 패턴 연습

3. **기본 기법 마스터**
    * map, filter, reduce 등 기본 함수형 연산 활용법 익히기
    * 함수 합성을 통한 코드 구성 방법 학습
    * 커링과 부분 적용 이해하기

4. **중급 개념 탐구**
    * 모나드와 함수자(Functor) 이해
    * 지연 평가의 원리와 활용
    * 대수적 데이터 타입(Algebraic Data Types)

5. **실전 응용**
    * 실제 프로젝트에 함수형 기법 적용
    * 함수형 라이브러리/프레임워크 활용
    * 객체지향과 함수형 접근법 통합

## 문서 구조

```
functional_programming/
├── README.md                   # 함수형 프로그래밍 개요 및 네비게이션
├── basic_concepts/
│   ├── pure_functions.md       # 순수 함수의 정의와 특징
│   ├── immutability.md         # 불변성 원칙과 이점
│   ├── first_class_functions.md # 일급 함수 개념과 활용
│   └── avoiding_side_effects.md # 부작용 회피 전략
├── core_techniques/
│   ├── higher_order_functions.md # 고차 함수 개념과 예제
│   ├── function_composition.md  # 함수 합성 방법과 패턴
│   ├── currying.md             # 커링과 부분 적용 기법
│   └── recursion.md            # 재귀 패턴과 최적화
├── data_structures/
│   ├── immutable_lists.md      # 불변 리스트 구현과 활용
│   ├── trees.md                # 함수형 트리 구조
│   ├── monads.md               # 모나드 패턴 해설
│   └── lazy_sequences.md       # 지연 평가 시퀀스 구현
└── practical_fp/
    ├── languages_comparison.md # 다양한 언어의 함수형 기능 비교
    ├── refactoring_to_fp.md    # 기존 코드의 함수형 리팩토링
    ├── error_handling.md       # 함수형 오류 처리 패턴
    └── performance.md          # 성능 고려사항과 최적화
```

이 구조는 함수형 프로그래밍의 기본 개념부터 실용적 응용까지 체계적으로 다룹니다. 각 주제는 이론적 설명과 함께 실제 코드 예제를 포함하여 개념의 적용을 보여줍니다.

## 해당 주제 추가 학습하기

함수형 프로그래밍에 대한 이해를 넓히기 위한 활동:

1. **미니 프로젝트 구현**:
    * 순수 함수형 투두 리스트 애플리케이션 만들기
    * 함수형 방식으로 데이터 변환 파이프라인 구현
    * 기존 명령형/객체지향 프로그램을 함수형으로 리팩토링

2. **함수형 패턴 연습**:
    * 다양한 언어에서 map, filter, reduce 구현해보기
    * 커링을 활용한 함수 라이브러리 만들기
    * 모나드 패턴을 활용한 비동기 작업 처리

3. **고급 개념 탐구**:
    * 범주론(Category Theory)의 기본 개념 학습
    * 타입 시스템과 대수적 데이터 타입의 관계 이해
    * 함수형 반응형 프로그래밍(FRP) 실험

4. **함수형 언어 학습**:
    * Haskell이나 Clojure 같은 순수 함수형 언어 기초 배우기
    * Scala나 F# 같은 하이브리드 언어로 실용적인 애플리케이션 구현
    * JavaScript나 Python에서 함수형 스타일 연습

5. **실제 문제 해결**:
    * 함수형 접근법을 사용하여 동시성 문제 해결
    * 복잡한 비즈니스 규칙을 함수 합성으로 표현
    * 테스트 주도 개발과 함수형 프로그래밍 결합

## 참고 자료

### 도서
- "Functional Programming in JavaScript" by Luis Atencio
- "Learn You a Haskell for Great Good!" by Miran Lipovača
- "Functional Programming in Scala" by Paul Chiusano and Rúnar Bjarnason
- "Clojure for the Brave and True" by Daniel Higginbotham
- "Purely Functional Data Structures" by Chris Okasaki

### 온라인 강의
- [Functional Programming Principles in Scala](https://www.coursera.org/learn/progfun1) (Coursera)
- [Introduction to Functional Programming](https://www.edx.org/course/introduction-functional-programming-delftx-fp101x-0) (edX)
- [Functional Programming with JavaScript](https://www.pluralsight.com/courses/javascript-functional-programming-fundamentals)

### 웹사이트 및 블로그
- [Professor Frisby's Mostly Adequate Guide to Functional Programming](https://mostly-adequate.gitbook.io/mostly-adequate-guide/)
- [Functional Programming Jargon](https://github.com/hemanth/functional-programming-jargon)
- [Eric Elliott's Functional Programming Articles](https://medium.com/javascript-scene/tagged/functional-programming)
- [Haskell Wiki](https://wiki.haskell.org/Haskell)
- [Learn Rx](http://reactivex.io/learnrx/) - 함수형 반응형 프로그래밍 튜토리얼

### 오픈 소스 프로젝트
- [Lodash](https://lodash.com/) - JavaScript 함수형 유틸리티 라이브러리
- [Ramda](https://ramdajs.com/) - JavaScript를 위한 실용적 함수형 라이브러리
- [Immutable.js](https://immutable-js.com/) - JavaScript를 위한 불변 데이터 구조
- [Cats](https://typelevel.org/cats/) - Scala를 위한 함수형 프로그래밍 추상화