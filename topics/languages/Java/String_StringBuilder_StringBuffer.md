# String vs StringBuilder vs StringBuffer

> 면접 기본기. 불변 vs 가변, 스레드 안전성 차이.

---

## 비교 표

| | String | StringBuilder | StringBuffer |
|--|--------|--------------|-------------|
| **가변성** | 불변 (immutable) | 가변 (mutable) | 가변 (mutable) |
| **스레드 안전** | O (불변이니까) | X | O (synchronized) |
| **성능** | 문자열 변경 시 느림 | 빠름 | StringBuilder보다 느림 |
| **사용 상황** | 변경 없는 문자열 | 단일 스레드 문자열 조작 | 멀티스레드 문자열 조작 |

---

## String이 불변인 이유

```java
String a = "hello";
a = a + " world";  // "hello"가 변하는 게 아니라 새 객체 "hello world" 생성
```

```
[String Pool]
  "hello"       ← 원본 그대로 남아있음
  "hello world" ← 새로 생성된 객체

a → "hello world"  (참조만 변경)
```

### 문자열 연결 시 문제

```java
// 나쁜 예: 매번 새 String 객체 생성
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i;  // 1000개의 String 객체 생성 → GC 부담
}

// 좋은 예: StringBuilder 사용
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);  // 내부 배열에 추가, 객체 1개
}
String result = sb.toString();
```

---

## String Pool

```java
String a = "hello";     // String Pool에 생성
String b = "hello";     // Pool에서 같은 객체 재사용
String c = new String("hello");  // Heap에 새 객체 생성

System.out.println(a == b);     // true  (같은 Pool 객체)
System.out.println(a == c);     // false (다른 객체)
System.out.println(a.equals(c)); // true  (값은 같음)
```

---

## StringBuilder vs StringBuffer

```java
// StringBuilder - 동기화 없음 (빠름)
StringBuilder sb = new StringBuilder();
sb.append("hello");

// StringBuffer - synchronized (스레드 안전, 느림)
StringBuffer sbf = new StringBuffer();
sbf.append("hello");
```

> 실무에서는 대부분 **StringBuilder** 사용. 멀티스레드 환경에서 문자열을 공유하는 경우가 드물기 때문.

---

## 면접 포인트

- String은 **불변(immutable)** → `+` 연산 시 새 객체 생성
- StringBuilder는 **가변(mutable)** → 같은 객체 내부에서 변경
- StringBuffer는 StringBuilder + **synchronized** (스레드 안전)
- 반복 문자열 연결 시 StringBuilder 사용이 성능상 유리
- String Pool로 같은 리터럴은 **메모리 재사용**
