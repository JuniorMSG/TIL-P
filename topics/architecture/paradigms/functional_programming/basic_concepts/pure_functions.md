<!-- TOC -->
* [[순수 함수(Pure Functions)] 심화 학습](#순수-함수pure-functions-심화-학습)
  * [📚 학습 내용 요약](#-학습-내용-요약)
  * [🔍 심층 탐구 (추가적으로 이해하면 좋을 부분)](#-심층-탐구-추가적으로-이해하면-좋을-부분)
    * [순수 함수 vs 비순수 함수의 구분](#순수-함수-vs-비순수-함수의-구분)
      * [1. 참조 투명성(Referential Transparency)](#1-참조-투명성referential-transparency)
      * [2. 상태 의존성(State Dependency)](#2-상태-의존성state-dependency)
      * [3. 관찰 가능한 부작용(Observable Side Effects)](#3-관찰-가능한-부작용observable-side-effects)
    * [순수 함수의 심층적 이점](#순수-함수의-심층적-이점)
      * [1. 수학적 함수로서의 특성](#1-수학적-함수로서의-특성)
      * [2. 지연 평가(Lazy Evaluation) 가능](#2-지연-평가lazy-evaluation-가능)
      * [3. 메모이제이션(Memoization) 용이](#3-메모이제이션memoization-용이)
      * [4. 함수 합성(Function Composition)에 최적](#4-함수-합성function-composition에-최적)
    * [일반적인 오해와 주의사항](#일반적인-오해와-주의사항)
      * [1. "모든 함수가 순수해야 한다"는 오해](#1-모든-함수가-순수해야-한다는-오해)
      * [2. 불변성과 순수 함수의 관계](#2-불변성과-순수-함수의-관계)
  * [💻 실습 코드 (개념 이해를 위한 제안)](#-실습-코드-개념-이해를-위한-제안)
    * [예제 1: 순수 함수 변환하기](#예제-1-순수-함수-변환하기)
    * [예제 2: 메모이제이션 구현하기](#예제-2-메모이제이션-구현하기)
    * [예제 3: 함수 합성(Function Composition)](#예제-3-함수-합성function-composition)
  * [📊 성능/결과 분석](#-성능결과-분석)
    * [순수 함수와 최적화](#순수-함수와-최적화)
      * [1. 메모이제이션 효과 분석](#1-메모이제이션-효과-분석)
      * [2. 함수 합성의 성능 특성](#2-함수-합성의-성능-특성)
      * [3. 불변성과 성능](#3-불변성과-성능)
      * [4. 순수 함수의 테스트 용이성](#4-순수-함수의-테스트-용이성)
  * [🔗 참고 자료](#-참고-자료)
    * [도서](#도서)
    * [온라인 자료](#온라인-자료)
    * [비디오 강의](#비디오-강의)
    * [실습 자료](#실습-자료)
  * [💡 깨달은 점](#-깨달은-점)
  * [🌟 기억해두면 좋은 영어 표현 (English Expressions)](#-기억해두면-좋은-영어-표현-english-expressions)
  * [❓ 한글 질문을 영어로 표현하기 (Phrasing the Question in English)](#-한글-질문을-영어로-표현하기-phrasing-the-question-in-english)
  * [🚀 도움될 만한 정보 (Career Advice)](#-도움될-만한-정보-career-advice)
    * [1. 기술 역량 강화](#1-기술-역량-강화)
    * [2. 면접 준비 팁](#2-면접-준비-팁)
    * [3. 관련 직무 및 분야](#3-관련-직무-및-분야)
    * [4. 역량 강화 전략](#4-역량-강화-전략)
<!-- TOC -->

# [순수 함수(Pure Functions)] 심화 학습

## 📚 학습 내용 요약

순수 함수(Pure Function)는 함수형 프로그래밍의 핵심 개념으로, 다음과 같은 두 가지 특성을 만족하는 함수를 의미합니다:

1. **동일 입력에 대한 동일 출력**: 함수는 동일한 입력값에 대해 항상 동일한 결과값을 반환합니다.
2. **부작용(Side Effect) 없음**: 함수는 외부 상태를 변경하지 않으며, 함수 외부 환경에 어떠한 영향도 주지 않습니다.

순수 함수의 이러한 특성은 코드 예측 가능성을 높이고, 테스트를 용이하게 하며, 병렬 처리와 최적화를 가능하게 합니다. 이는 함수형 프로그래밍이 제공하는 여러 이점 중 가장 기본적인 토대가 됩니다.

## 🔍 심층 탐구 (추가적으로 이해하면 좋을 부분)

### 순수 함수 vs 비순수 함수의 구분

순수 함수와 비순수 함수를 정확히 구분하기 위해서는 다음 특성들을 고려해야 합니다:

#### 1. 참조 투명성(Referential Transparency)

참조 투명성이란 프로그램의 동작을 변경하지 않고 함수 호출을 그 결괏값으로 대체할 수 있는 성질입니다.

```javascript
// 순수 함수 - 참조 투명성 만족
function add(a, b) {
    return a + b;
}

// add(2, 3)은 언제나 5로 대체 가능합니다.
```

#### 2. 상태 의존성(State Dependency)

순수 함수는 외부 변수나 상태에 의존하지 않습니다:

```javascript
// 비순수 함수 - 외부 상태(config)에 의존
let config = {taxRate: 0.1};

function calculateTax(amount) {
    return amount * config.taxRate;  // 외부 상태 config에 의존
}

// 순수 함수 버전
function calculateTaxPure(amount, taxRate) {
    return amount * taxRate;  // 필요한 모든 정보를 매개변수로 받음
}
```

#### 3. 관찰 가능한 부작용(Observable Side Effects)

순수 함수는 관찰 가능한 부작용이 없어야 합니다:

- 파일 시스템, 데이터베이스 조작
- 네트워크 요청
- 콘솔 출력
- 시스템 상태 변경
- 전역 변수 수정

```javascript
// 비순수 함수 - 콘솔 출력이라는 부작용 있음
function greet(name) {
    console.log(`Hello, ${name}!`);
    return `Hello, ${name}!`;
}

// 순수 함수 버전
function greetPure(name) {
    return `Hello, ${name}!`;  // 값만 반환, 부작용 없음
}
```

### 순수 함수의 심층적 이점

#### 1. 수학적 함수로서의 특성

순수 함수는 수학적 함수와 동일한 특성을 가집니다. 이는 대수학적 추론(algebraic reasoning)을 가능하게 하여 프로그램 동작을 수학적으로 증명할 수 있게 합니다.

#### 2. 지연 평가(Lazy Evaluation) 가능

순수 함수는 필요할 때만 계산될 수 있으며, 결과가 실제로 사용되지 않는다면 계산을 건너뛸 수 있습니다.

#### 3. 메모이제이션(Memoization) 용이

동일 입력에 항상 동일 출력을 보장하므로, 이전에 계산된 결과를 캐시하여 성능을 최적화할 수 있습니다.

#### 4. 함수 합성(Function Composition)에 최적

순수 함수는 다른 함수와 쉽게 결합될 수 있어, 작은 함수들로부터 복잡한 동작을 구성할 수 있습니다.

### 일반적인 오해와 주의사항

#### 1. "모든 함수가 순수해야 한다"는 오해

실용적인 애플리케이션에서는 부작용이 필요합니다(데이터 저장, 네트워크 요청 등). 핵심은 부작용을 최소화하고 명확하게 격리하는 것입니다.

#### 2. 불변성과 순수 함수의 관계

순수 함수는 불변 데이터와 자연스럽게 어울립니다. 만약 함수가 가변 객체를 매개변수로 받아 내부에서 변경한다면, 이는 부작용으로 간주됩니다.

```javascript
// 비순수 함수 - 매개변수 객체 변경
function addItem(cart, item) {
    cart.items.push(item);  // 원본 객체 수정
    return cart;
}

// 순수 함수 버전
function addItemPure(cart, item) {
    return {
        ...cart,
        items: [...cart.items, item]  // 새 객체 생성 및 반환
    };
}
```

## 💻 실습 코드 (개념 이해를 위한 제안)

### 예제 1: 순수 함수 변환하기

비순수 함수를 순수 함수로 변환하는 연습을 해봅시다:

```javascript
// 비순수 함수들
const currentDate = new Date();

function formatDate() {
    return currentDate.toLocaleDateString();  // 외부 변수 의존
}

function generateRandomId() {
    return Math.random().toString(36).substr(2, 9);  // 매번 다른 결과
}

function appendToLog(message) {
    console.log(message);  // 콘솔 출력 부작용
    return message;
}

// 순수 함수로 변환
function formatDatePure(date) {
    return date.toLocaleDateString();
}

function generateRandomIdPure(seed) {
    // 특정 시드로부터 결정적인 값 생성
    let hash = 0;
    for (let i = 0; i < seed.length; i++) {
        hash = ((hash << 5) - hash) + seed.charCodeAt(i);
        hash |= 0;
    }
    return Math.abs(hash).toString(36).substr(0, 9);
}

function createLogger(logFunction) {
    return function (message) {
        logFunction(message);
        return message;
    };
}

// 사용 예: const logger = createLogger(console.log);
```

### 예제 2: 메모이제이션 구현하기

순수 함수의 이점을 활용한 메모이제이션 함수를 구현해봅시다:

```javascript
// 메모이제이션 함수
function memoize(fn) {
    const cache = new Map();

    return function (...args) {
        const key = JSON.stringify(args);

        if (cache.has(key)) {
            console.log('Cache hit!');
            return cache.get(key);
        }

        const result = fn(...args);
        cache.set(key, result);
        console.log('Cache miss!');
        return result;
    };
}

// 피보나치 함수 (순수 함수)
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

// 메모이제이션 적용
const memoizedFibonacci = memoize(function (n) {
    if (n <= 1) return n;
    return memoizedFibonacci(n - 1) + memoizedFibonacci(n - 2);
});

// 테스트
console.time('Regular');
fibonacci(30);
console.timeEnd('Regular');

console.time('Memoized');
memoizedFibonacci(30);
console.timeEnd('Memoized');
```

### 예제 3: 함수 합성(Function Composition)

순수 함수들을 조합하여 복잡한 동작을 만드는 방법을 살펴봅시다:

```javascript
// 함수 합성 헬퍼
const compose = (...fns) => x => fns.reduceRight((y, f) => f(y), x);
const pipe = (...fns) => x => fns.reduce((y, f) => f(y), x);

// 순수 함수들
const double = x => x * 2;
const increment = x => x + 1;
const square = x => x * x;

// 함수 합성
const transformA = compose(square, increment, double);  // square(increment(double(x)))
const transformB = pipe(double, increment, square);     // square(increment(double(x)))

console.log(transformA(3));  // square(increment(double(3))) = square(increment(6)) = square(7) = 49
console.log(transformB(3));  // square(increment(double(3))) = square(increment(6)) = square(7) = 49
```

## 📊 성능/결과 분석

### 순수 함수와 최적화

순수 함수는 다양한 최적화 기법을 적용할 수 있습니다. 주요 성능상 이점과 트레이드오프를 살펴봅시다:

#### 1. 메모이제이션 효과 분석

피보나치 함수를 예로 들어보겠습니다:

| n  | 일반 함수 (ms) | 메모이제이션 함수 (ms) | 속도 향상    |
|----|------------|----------------|----------|
| 20 | ~5         | ~0.1           | 50배      |
| 30 | ~14,000    | ~0.2           | 70,000배  |
| 40 | 매우 오래걸림    | ~0.3           | 무한대에 가까움 |

메모이제이션의 트레이드오프:

- **장점**: 반복 계산 방지로 인한 극적인 성능 향상
- **단점**: 메모리 사용량 증가, 첫 번째 호출은 여전히 비용이 큼

#### 2. 함수 합성의 성능 특성

함수 합성은 여러 함수 호출에 따른 약간의 오버헤드를 발생시키지만, 다음과 같은 이점을 제공합니다:

- 코드 최적화 용이성: 컴파일러/인터프리터가 최적화하기 쉬움
- 인라인화(Inlining) 가능성: 작은 순수 함수들은 종종 인라인화됨
- 병렬 실행 가능성: 독립적인 부분들은 병렬로 실행될 수 있음

#### 3. 불변성과 성능

불변 데이터 구조 사용 시 고려사항:

| 측면           | 가변 데이터         | 불변 데이터         |
|--------------|----------------|----------------|
| 메모리 사용량      | 낮음 (제자리 수정)    | 높음 (새 객체 생성)   |
| 객체 생성 오버헤드   | 낮음             | 높음             |
| 가비지 컬렉션 부담   | 낮음             | 높음             |
| 참조 지역성       | 높음 (관련 데이터 근접) | 보통~낮음          |
| 병렬/동시성 안전성   | 낮음 (동기화 필요)    | 매우 높음 (락 불필요)  |
| 구조 공유 최적화 가능 | 불가능            | 가능 (영속 데이터 구조) |

#### 4. 순수 함수의 테스트 용이성

순수 함수와 비순수 함수의 테스트 비교:

| 측면        | 순수 함수            | 비순수 함수               |
|-----------|------------------|----------------------|
| 테스트 설정    | 간단 (매개변수만 제공)    | 복잡 (환경, 상태, 목 등 필요)  |
| 테스트 결정성   | 높음 (항상 같은 결과)    | 낮음 (환경에 따라 달라질 수 있음) |
| 테스트 격리성   | 높음 (다른 테스트와 독립)  | 낮음 (상태 공유로 간섭 가능)    |
| 테스트 범위    | 단순 (입출력만 확인)     | 복잡 (부작용도 확인 필요)      |
| 테스트 실행 속도 | 빠름 (설정/정리 단계 간소) | 느림 (환경 설정/정리 필요)     |

## 🔗 참고 자료

### 도서

- "Functional Programming in JavaScript" by Luis Atencio (챕터 2: 순수성, 불변성, 데이터 변환)
- "Functional-Light JavaScript" by Kyle Simpson (챕터 5: 순수 함수로 추론하기)
- "Professor Frisby's Mostly Adequate Guide to Functional Programming" (챕터 3: 순수성)

### 온라인 자료

- [MDN Web Docs: 순수 함수](https://developer.mozilla.org/en-US/docs/Glossary/Pure_function)
- [Eric Elliott의 아티클: "Master the JavaScript Interview: What is a Pure Function?"](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d7c076d8c3a0)
- [Functional Programming Jargon: Pure Functions](https://github.com/hemanth/functional-programming-jargon#pure-function)

### 비디오 강의

- [Functional Programming with JavaScript - 순수 함수 이해하기](https://egghead.io/lessons/javascript-understand-pure-functions)
- [Fun Fun Function: Pure Functions](https://www.youtube.com/watch?v=AHAONFQRmHw)

### 실습 자료

- [순수 함수 연습 문제 모음 (GitHub)](https://github.com/30-seconds/30-seconds-of-code#function)
- [Exercism.io의 함수형 프로그래밍 트랙](https://exercism.io/tracks/javascript)

## 💡 깨달은 점

순수 함수를 학습하면서 얻을 수 있는 핵심 통찰:

1. **순수 함수는 인터페이스**: 순수 함수는 입력과 출력만으로 완전히 정의되는 인터페이스입니다. 이는 함수의 사용 방법과 기대치를 명확히 합니다.

2. **복잡성 분리의 원칙**: 순수 함수는 비즈니스 로직(순수)과 부작용(비순수)을 분리하게 도와줍니다. 이런 분리는 코드를 이해하고, 테스트하고, 유지보수하기 쉽게 만듭니다.

3. **테스트 가능성의 향상**: 순수 함수는 의존성이 적고 결정적이어서 테스트하기 쉽습니다. 이는 더 견고한 코드와 더 높은 코드 신뢰도로 이어집니다.

4. **디버깅의 단순화**: 순수 함수의 문제를 디버깅할 때는 함수 내부만 살펴보면 됩니다. 외부 상태가 영향을 미치지 않으므로 디버깅 범위가 크게 축소됩니다.

5. **병렬화 가능성**: 부작용이 없는 순수 함수는 서로 독립적으로 실행될 수 있어, 멀티코어 환경에서 자연스럽게 병렬화될 수 있습니다.

6. **실용적인 균형**: 실무에서는 모든 함수를 순수하게 만들기는 어렵습니다. 핵심은 가능한 한 많은 코드를 순수 함수로 작성하고, 불가피한 부작용은 명확히 격리하는 것입니다.

7. **생각 방식의 변화**: 함수형 프로그래밍과 순수 함수는 문제 해결 방식에 대한 사고 방식을 바꿉니다. 상태 변경 대신 데이터 변환 파이프라인으로 생각하는 습관을 기르게 됩니다.

## 🌟 기억해두면 좋은 영어 표현 (English Expressions)

함수형 프로그래밍과 순수 함수에 관련된 영어 표현들:

| 영어 표현                    | 의미                                 | 예문                                                                                           |
|--------------------------|------------------------------------|----------------------------------------------------------------------------------------------|
| Pure function            | 동일 입력에 항상 동일 출력을 반환하고 부작용이 없는 함수   | "We should refactor this code to use pure functions for better testability."                 |
| Side effect              | 함수 실행으로 인한 외부 상태의 변경               | "This function has side effects because it modifies the global state."                       |
| Referential transparency | 표현식을 그 결과로 대체해도 프로그램 동작이 변하지 않는 성질 | "Pure functions exhibit referential transparency, allowing for easier reasoning about code." |
| Function composition     | 여러 함수를 조합하여 새로운 함수를 만드는 과정         | "Function composition allows us to build complex operations from simple, reusable pieces."   |
| Deterministic            | 같은 조건에서 항상 같은 결과를 내는 성질            | "Pure functions are deterministic, which makes them predictable and easy to test."           |
| Memoization              | 이전 계산 결과를 저장하여 재계산을 방지하는 최적화       | "We improved performance by applying memoization to our expensive pure functions."           |
| Idempotent               | 여러 번 적용해도 결과가 같은 성질                | "HTTP GET requests should be idempotent, similar to how pure functions work."                |
| Immutable data           | 생성 후 상태가 변하지 않는 데이터                | "Working with immutable data structures complements the use of pure functions."              |

## ❓ 한글 질문을 영어로 표현하기 (Phrasing the Question in English)

| 한글 질문                                 | 영어 질문                                                                         |
|---------------------------------------|-------------------------------------------------------------------------------|
| 순수 함수와 비순수 함수의 차이점은 무엇인가요?            | What is the difference between pure functions and impure functions?           |
| 실무에서 모든 함수를 순수 함수로 만드는 것이 가능한가요?      | Is it feasible to make all functions pure in a real-world application?        |
| 순수 함수가 테스트하기 쉬운 이유는 무엇인가요?            | Why are pure functions easier to test?                                        |
| 메모이제이션은 어떤 경우에 효과적인가요?                | In which scenarios is memoization most effective?                             |
| 비순수 함수를 순수 함수로 리팩토링하는 일반적인 패턴은 무엇인가요? | What are the common patterns for refactoring impure functions into pure ones? |
| 순수 함수와 불변성은 어떤 관계가 있나요?               | What is the relationship between pure functions and immutability?             |
| 순수 함수가 병렬 처리에 좋은 이유는 무엇인가요?           | Why are pure functions beneficial for parallel processing?                    |
| 함수형 프로그래밍에서 부작용을 어떻게 관리하나요?           | How are side effects managed in functional programming?                       |

## 🚀 도움될 만한 정보 (Career Advice)

순수 함수와 함수형 프로그래밍 지식이 커리어에 주는 가치:

### 1. 기술 역량 강화

- 현대 프론트엔드 프레임워크(React, Vue 등)는 함수형 개념과 불변성에 크게 의존합니다.
- 백엔드 개발에서도 불변성과 순수 함수는 동시성 문제 해결에 큰 도움이 됩니다.
- 데이터 처리 파이프라인을 구축할 때 함수형 접근법이 빛을 발합니다.

### 2. 면접 준비 팁

- 순수 함수의 정의와 장점을 명확히 설명할 수 있어야 합니다.
- 실제 코드에서 순수/비순수 함수를 식별하고 리팩토링하는 연습을 하세요.
- JavaScript, Python, Java 등 주 언어에서의 함수형 기능을 활용한 코드 예시를 준비하세요.
- 부작용이 필요한 상황에서 이를 어떻게 관리할지에 대한 방법론을 설명할 수 있어야 합니다.

### 3. 관련 직무 및 분야

- **프론트엔드 개발자**: React, Redux 등의 라이브러리는 함수형 패러다임을 따릅니다.
- **데이터 엔지니어**: 데이터 변환 파이프라인은 함수형 접근법과 잘 어울립니다.
- **백엔드 개발자**: 동시성 문제를 다루는 시스템 설계에 함수형 원칙이 유용합니다.
- **DevOps/인프라 엔지니어**: 인프라를 코드로 관리할 때 선언적, 함수형 접근이 유리합니다.

### 4. 역량 강화 전략

- **실습 중심**: 명령형 코드를 함수형으로 리팩토링하는 연습을 꾸준히 하세요.
- **함수형 라이브러리 활용**: Lodash, Ramda(JavaScript), Vavr(Java), Immutable.js 등의 라이브러리를 익히세요.
- **실무 적용**: 작은 규모의 함수부터 순수하게 만들고, 점진적으로 확장하세요.
- **커뮤니티 참여**: 함수형 프로그래밍 밋업, 컨퍼런스, 포럼에 참여하여 지식을 넓히세요.

순수 함수에 대한 깊이 있는 이해는 코드 품질 향상, 버그 감소, 그리고 다양한 환경에서의 적응력을 높여줍니다. 이는 결국 개발자로서의 시장 가치와 효율성을 크게 향상시키는 요소가 됩니다.