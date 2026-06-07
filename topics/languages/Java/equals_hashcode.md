# == vs equals() & hashCode()

> Java 기본기 면접 단골. 참조 비교 vs 값 비교, 그리고 hashCode 계약.

---

## == vs equals()

| | == | equals() |
|--|-----|----------|
| **비교 대상** | 참조 (메모리 주소) | 값 (내용) |
| **기본 타입** | 값 비교 | 사용 불가 (primitive) |
| **참조 타입** | 같은 객체인지 | 같은 값인지 (오버라이드 시) |

```java
// 기본 타입 (primitive)
int a = 5;
int b = 5;
System.out.println(a == b);  // true (값 비교)

// 참조 타입 (Reference)
String s1 = new String("hello");
String s2 = new String("hello");
System.out.println(s1 == s2);      // false (다른 객체)
System.out.println(s1.equals(s2)); // true  (같은 값)

// String Pool 리터럴
String s3 = "hello";
String s4 = "hello";
System.out.println(s3 == s4);      // true (Pool에서 같은 객체)
```

---

## equals() 오버라이드

Object의 기본 equals()는 `==`과 동일 (참조 비교).
값 비교를 하려면 오버라이드해야 함.

```java
public class User {
    private String id;
    private String name;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        User user = (User) o;
        return Objects.equals(id, user.id);  // id가 같으면 같은 유저
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);  // equals와 일관되게
    }
}
```

---

## hashCode() 계약

**equals()를 오버라이드하면 hashCode()도 반드시 오버라이드해야 함.**

규칙:
1. `a.equals(b) == true` → `a.hashCode() == b.hashCode()` (필수)
2. `a.hashCode() == b.hashCode()` → `a.equals(b)`가 true일 필요는 없음 (해시 충돌 가능)

### 왜 함께 오버라이드?

```java
// hashCode를 오버라이드하지 않으면
Set<User> set = new HashSet<>();
User u1 = new User("001", "MSG");
User u2 = new User("001", "MSG");

set.add(u1);
set.add(u2);

// equals는 true인데 hashCode가 다르면
// HashSet은 다른 버킷에 저장 → 중복 허용됨!
System.out.println(set.size());  // 2 (기대: 1)
```

→ HashMap, HashSet 등 해시 기반 컬렉션이 제대로 동작하려면 hashCode 일관성이 필수

---

## Kotlin에서는?

```kotlin
// data class가 equals, hashCode, toString 자동 생성
data class User(
    val id: String,
    val name: String
)

val u1 = User("001", "MSG")
val u2 = User("001", "MSG")
println(u1 == u2)   // true (equals 호출, 구조적 동등성)
println(u1 === u2)  // false (참조 비교)
```

Kotlin에서:
- `==` → `equals()` 호출 (값 비교)
- `===` → 참조 비교 (Java의 `==`)

---

## 면접 포인트

- `==`은 참조 비교, `equals()`는 값 비교 (오버라이드 시)
- String Pool 리터럴은 `==`으로도 true (같은 객체)
- equals() 오버라이드 시 **hashCode()도 반드시 함께** 오버라이드
- HashMap/HashSet이 올바르게 동작하려면 hashCode 계약 준수 필요
