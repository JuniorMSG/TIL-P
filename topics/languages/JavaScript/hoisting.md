# Hoisting (호이스팅)

JavaScript에서 변수와 함수 선언이 스코프 최상단으로 끌어올려지는 동작.

## 개념

```javascript
// 실제 코드
console.log(x); // undefined (에러 아님!)
var x = 5;

// JS 엔진이 해석하는 방식
var x;           // 선언이 최상단으로 이동
console.log(x);  // undefined
x = 5;           // 할당은 원래 위치
```

## var vs let/const

| 키워드 | 호이스팅 | 초기화 | TDZ |
|--------|----------|--------|-----|
| `var` | O | undefined로 초기화 | X |
| `let` | O | 초기화 안 됨 | O |
| `const` | O | 초기화 안 됨 | O |

### TDZ (Temporal Dead Zone)

```javascript
// let/const는 TDZ 때문에 에러 발생
console.log(y); // ReferenceError!
let y = 10;
```

## 함수 호이스팅

### 함수 선언문 - 완전히 호이스팅

```javascript
sayHello(); // "Hello!" (동작함)

function sayHello() {
  console.log("Hello!");
}
```

### 함수 표현식 - 변수만 호이스팅

```javascript
sayHi(); // TypeError: sayHi is not a function

var sayHi = function() {
  console.log("Hi!");
};
```

## 실무 팁

1. **var 대신 let/const 사용** - TDZ로 버그 방지
2. **함수는 사용 전에 선언** - 가독성 향상
3. **변수는 스코프 최상단에 선언** - 명시적으로 관리

## 참고

- [MDN - Hoisting](https://developer.mozilla.org/ko/docs/Glossary/Hoisting)