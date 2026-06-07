JavaScript의 정규표현식(Regular Expression)에 대해 상세히 정리해드리겠습니다.

# 정규표현식 (Regular Expression)

## 1. 기본 문법
```javascript
// 정규표현식 생성 방법
// 1. 리터럴 방식
const regex1 = /pattern/flags;

// 2. 생성자 방식
const regex2 = new RegExp('pattern', 'flags');
```

## 2. 주요 플래그 (Flags)
```javascript
// g (global): 모든 결과를 찾음
/hello/g

// i (ignore case): 대소문자 구분 안 함
/hello/i

// m (multiline): 여러 줄 매칭
/hello/m

// s (dotAll): .이 개행 문자도 포함하도록 함
/hello./s

// u (unicode): 유니코드 전체 지원
/hello/u

// y (sticky): 대상 문자열의 현재 위치부터 매칭을 시작
/hello/y
```

## 3. 기본 패턴
```javascript
// 문자열 매칭
const text = "Hello, World!";
/Hello/.test(text);  // true

// 숫자 매칭
/[0-9]/.test("123");  // true

// 문자 클래스
/[aeiou]/ // 모음
/[a-z]/   // 소문자
/[A-Z]/   // 대문자
/[0-9]/   // 숫자
/[a-zA-Z]/ // 영문자

// 자주 사용되는 문자 클래스 축약형
/\d/  // 숫자 [0-9]
/\w/  // 단어 문자 [a-zA-Z0-9_]
/\s/  // 공백 문자
/\D/  // 숫자가 아닌 문자
/\W/  // 단어 문자가 아닌 문자
/\S/  // 공백이 아닌 문자
```

## 4. 수량 지정자
```javascript
// * : 0회 이상
/he*llo/.test("hllo");      // true
/he*llo/.test("hello");     // true
/he*llo/.test("heeeello");  // true

// + : 1회 이상
/he+llo/.test("hllo");      // false
/he+llo/.test("hello");     // true
/he+llo/.test("heeeello");  // true

// ? : 0회 또는 1회
/he?llo/.test("hllo");      // true
/he?llo/.test("hello");     // true
/he?llo/.test("heello");    // false

// {n} : n회
/he{2}llo/.test("hello");   // false
/he{2}llo/.test("heello");  // true

// {n,} : n회 이상
/he{2,}llo/.test("hello");    // false
/he{2,}llo/.test("heello");   // true
/he{2,}llo/.test("heeeello"); // true

// {n,m} : n회 이상 m회 이하
/he{1,2}llo/.test("hello");   // true
/he{1,2}llo/.test("heello");  // true
/he{1,2}llo/.test("heeello"); // false
```

## 5. 실용적인 예제들

### 이메일 검증
```javascript
const emailRegex = /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;

console.log(emailRegex.test("user@example.com"));     // true
console.log(emailRegex.test("invalid.email@com"));    // false
```

### 전화번호 형식 검증 (한국)
```javascript
const phoneRegex = /^01[016789]-?\d{3,4}-?\d{4}$/;

console.log(phoneRegex.test("010-1234-5678"));     // true
console.log(phoneRegex.test("01012345678"));       // true
console.log(phoneRegex.test("02-1234-5678"));      // false
```

### 비밀번호 검증
```javascript
const passwordRegex = /^(?=.*[A-Za-z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$/;

// 최소 8자, 최소 하나의 문자, 하나의 숫자, 하나의 특수문자
console.log(passwordRegex.test("Pass@word123"));    // true
console.log(passwordRegex.test("password123"));     // false
```

### URL 검증
```javascript
const urlRegex = /^(https?:\/\/)?([\da-z\.-]+)\.([a-z\.]{2,6})([\/\w \.-]*)*\/?$/;

console.log(urlRegex.test("https://www.example.com"));        // true
console.log(urlRegex.test("http://subdomain.example.co.kr")); // true
```

## 6. 유용한 정규표현식 메소드

```javascript
const text = "Hello, hello, HELLO";

// test(): 매칭 여부 확인
/hello/i.test(text);  // true

// exec(): 매칭된 정보를 배열로 반환
/hello/i.exec(text);  // ["Hello", index: 0, input: "Hello, hello, HELLO"]

// match(): 문자열에서 매칭된 결과를 배열로 반환
text.match(/hello/gi);  // ["Hello", "hello", "HELLO"]

// replace(): 매칭된 부분을 교체
text.replace(/hello/gi, "Hi");  // "Hi, Hi, Hi"

// split(): 정규식으로 문자열 분할
"a,b;c|d".split(/[,;|]/);  // ["a", "b", "c", "d"]
```

## 7. 그룹과 참조

```javascript
// 그룹화 ()
/(hello)+/.test("hellohello");  // true

// 캡처 그룹
const regex = /(\d{4})-(\d{2})-(\d{2})/;
const date = "2025-07-20";
const matches = date.match(regex);
// matches[1] = "2025"
// matches[2] = "07"
// matches[3] = "20"

// 비캡처 그룹 (?:)
const regex2 = /(?:https?:\/\/)?([\w.-]+)/;
```

## 🌟 영어로 질문하기
- "How do I validate an email address using regex?"
- "What's the difference between `+` and `*` in regex?"
- "Can you explain capture groups in regular expressions?"

## 💡 유용한 영어 표현
- "The pattern matches..."
- "This regex validates..."
- "To capture this pattern..."
- "The expression consists of..."

## 🎯 관련 팁
1. **실무 활용**
    - 입력 유효성 검사
    - 데이터 파싱 및 추출
    - 문자열 조작 및 포맷팅

2**코드 품질**
    - 가독성 있는 정규식 작성
    - 주석 처리
    - 테스트 케이스 작성

3**주의사항**
    - 과도하게 복잡한 정규식 지양
    - 성능 고려
    - 유지보수성 고려