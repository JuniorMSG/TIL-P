# Abstract Class vs Interface

> OOP 면접 단골. 상속(is-a) vs 구현(can-do) 관점.

---

## 비교 표

| | Abstract Class | Interface |
|--|---------------|-----------|
| **관계** | is-a (~ 이다) | can-do (~ 할 수 있다) |
| **상속/구현** | 단일 상속만 가능 | 다중 구현 가능 |
| **상태 (필드)** | 인스턴스 변수 가능 | 상수(static final)만 |
| **생성자** | 있음 | 없음 |
| **메서드** | 추상 + 일반 메서드 | 추상 + default 메서드 (Java 8+) |
| **접근 제어자** | 모든 접근 제어자 | public만 (기본) |

---

## 코드 예시

### Abstract Class (is-a)

```java
// "동물이다" → 공통 상태와 행위를 가짐
abstract class Animal {
    protected String name;    // 상태(필드) 가능
    protected int age;

    public Animal(String name) {  // 생성자 가능
        this.name = name;
    }

    // 공통 구현
    public void breathe() {
        System.out.println(name + "이 숨을 쉰다");
    }

    // 하위 클래스가 각자 구현
    abstract void makeSound();
}

class Dog extends Animal {
    public Dog(String name) { super(name); }

    @Override
    void makeSound() { System.out.println("멍멍"); }
}

class Cat extends Animal {
    public Cat(String name) { super(name); }

    @Override
    void makeSound() { System.out.println("야옹"); }
}
```

### Interface (can-do)

```java
// "수영할 수 있다", "날 수 있다" → 능력/기능 부여
interface Swimmable {
    void swim();
}

interface Flyable {
    void fly();
}

// 오리: 동물이다 + 수영할 수 있다 + 날 수 있다
class Duck extends Animal implements Swimmable, Flyable {
    public Duck(String name) { super(name); }

    @Override void makeSound() { System.out.println("꽥꽥"); }
    @Override public void swim() { System.out.println("수영 중"); }
    @Override public void fly() { System.out.println("날기 중"); }
}

// 개: 동물이다 + 수영할 수 있다
class Dog extends Animal implements Swimmable {
    public Dog(String name) { super(name); }

    @Override void makeSound() { System.out.println("멍멍"); }
    @Override public void swim() { System.out.println("개헤엄"); }
}
```

---

## 언제 무엇을 쓸까?

### Abstract Class를 쓰는 경우
- 관련 클래스들 간에 **공통 코드**를 공유하고 싶을 때
- **공통 상태(필드)**가 필요할 때
- `protected`, `private` 등 **접근 제어**가 필요할 때

### Interface를 쓰는 경우
- 관련 없는 클래스들에게 **공통 기능**을 부여할 때
- **다중 구현**이 필요할 때
- **타입을 정의**하고 구현은 자유롭게 할 때

---

## Java 8+ default 메서드

```java
interface Loggable {
    // default 메서드: 구현체 제공 가능
    default void log(String message) {
        System.out.println("[LOG] " + message);
    }
}

class UserService implements Loggable {
    // log() 구현 안 해도 됨 (default 사용)
}
```

→ 인터페이스도 구현을 가질 수 있게 됨. 하지만 **상태(필드)는 여전히 불가**.

---

## Kotlin에서의 차이

```kotlin
// Abstract Class
abstract class Animal(val name: String) {
    abstract fun makeSound()
    fun breathe() = println("$name 숨쉬는 중")
}

// Interface (프로퍼티 선언은 가능하나 상태 저장은 불가)
interface Swimmable {
    fun swim()
    fun canSwim(): Boolean = true  // default 메서드
}

class Duck(name: String) : Animal(name), Swimmable {
    override fun makeSound() = println("꽥꽥")
    override fun swim() = println("수영 중")
}
```

---

## 면접 포인트

- Abstract Class = **is-a** (상속), Interface = **can-do** (구현)
- 추상 클래스는 **상태(필드) + 공통 구현** 공유
- 인터페이스는 **다중 구현** 가능, 계약만 정의
- Java 8+ default 메서드로 인터페이스도 구현 제공 가능하지만 상태는 불가
- 실무에서는 **인터페이스 우선**, 공통 상태가 필요하면 추상 클래스 사용
