# 코틀린 제네릭과 변성 완벽 가이드

## 목차

1. [제네릭스 (Generics)](#1-제네릭스-generics)
2. [변성 (Variance)](#2-변성-variance)
3. [공변 (Covariance)](#3-공변-covariance)
4. [반공변 (Contravariance)](#4-반공변-contravariance)
5. [불공변 (Invariance)](#5-불공변-invariance)
6. [선언 지점 vs 사용 지점 변성](#6-선언-지점-vs-사용-지점-변성)
7. [함수 타입의 변성](#7-함수-타입의-변성)
8. [실전 패턴](#8-실전-패턴)
9. [요약 정리](#9-요약-정리)

---

## 1. 제네릭스 (Generics)

### 개념

**"타입을 파라미터화해서 재사용 가능한 코드 작성"**

### 기본 사용법

```kotlin
// 제네릭 없으면
class IntBox {
    private var value: Int? = null
    fun set(v: Int) {
        value = v
    }
    fun get(): Int? = value
}

class StringBox {
    private var value: String? = null
    fun set(v: String) {
        value = v
    }
    fun get(): String? = value
}
// 타입마다 클래스 만들어야 함 😰

// 제네릭 사용
class Box<T> {  // T는 타입 파라미터
    private var value: T? = null
    fun set(v: T) {
        value = v
    }
    fun get(): T? = value
}

// 하나의 클래스로 모든 타입 처리! ✅
val intBox = Box<Int>()
val stringBox = Box<String>()
val userBox = Box<User>()
```

### 제네릭의 장점

```kotlin
// 1. 타입 안전성
val box = Box<Int>()
box.set(10)
// box.set("문자열")  // ❌ 컴파일 에러

// 2. 재사용성
// 하나의 코드로 여러 타입 처리

// 3. 코드 중복 제거
// IntBox, StringBox, UserBox... 만들 필요 없음
```

### 제네릭 함수

```kotlin
// 제네릭 함수
fun <T> singletonList(item: T): List<T> {
    return listOf(item)
}

val intList = singletonList(10)        // List<Int>
val stringList = singletonList("hi")   // List<String>
val userList = singletonList(User())   // List<User>
```

### 제네릭 제약 (Type Bounds)

```kotlin
// 상한 경계 (Upper Bound)
fun <T : Number> sum(a: T, b: T): Double {
    return a.toDouble() + b.toDouble()
}

sum(10, 20)      // ✅ Int는 Number
sum(10.5, 20.3)  // ✅ Double은 Number
// sum("a", "b")  // ❌ String은 Number 아님

// 인터페이스 제약
interface Comparable<T> {
    fun compareTo(other: T): Int
}

fun <T : Comparable<T>> max(a: T, b: T): T {
    return if (a.compareTo(b) > 0) a else b
}

// 여러 제약
fun <T> process(item: T)
        where T : Animal,
              T : Serializable {
    // T는 Animal이면서 Serializable
}
```

---

## 2. 변성 (Variance)

### 개념

**"제네릭 타입 간의 상속 관계를 어떻게 할 것인가?"**

### 왜 필요한가?

```kotlin
// 기본 상속
open class Animal
class Dog : Animal()

// 당연히 가능
val animal: Animal = Dog()  // ✅

// 그런데 제네릭은?
val dogs: List<Dog> = listOf(Dog())
val animals: List<Animal> = dogs  // ❓ 가능? 불가능?

// 변성이 이 질문에 답함!
```

### 3가지 변성

| 변성      | 키워드   | 방향      | 예시                                   |
|---------|-------|---------|--------------------------------------|
| **공변**  | `out` | 자식 → 부모 | `Producer<Dog>` → `Producer<Animal>` |
| **반공변** | `in`  | 부모 → 자식 | `Consumer<Animal>` → `Consumer<Dog>` |
| **불공변** | 없음    | 변환 불가   | `Storage<Dog>` ✗ `Storage<Animal>`   |

---

## 3. 공변 (Covariance)

### 개념

**"T를 반환만 하면 자식→부모 변환 가능 (정방향)"**

### 키워드: `out`

```kotlin
interface Producer<out T> {
    fun produce(): T  // T를 반환만 (생산)
}

// 자식 → 부모 가능
val dogProducer: Producer<Dog> = object : Producer<Dog> {
    override fun produce() = Dog()
}

val animalProducer: Producer<Animal> = dogProducer  // ✅
```

### 왜 안전한가?

```kotlin
val dogProducer: Producer<Dog> = object : Producer<Dog> {
    override fun produce() = Dog()
}

val animalProducer: Producer<Animal> = dogProducer

// 사용
val animal: Animal = animalProducer.produce()
// Dog 나옴 → Animal 변수에 저장
// Dog는 Animal이니까 안전! ✅
```

### 언제 사용?

**"T를 반환만 할 때" (읽기, 조회, 생산)**

```kotlin
// 조회 (Query)
interface Reader<out T> {
    fun findById(id: Long): T?
    fun findAll(): List<T>
}

// 생산 (Producer)
interface Factory<out T> {
    fun create(): T
}

// 출력 (Output)
interface Observable<out T> {
    fun getValue(): T
}
```

### 실전 예시

```kotlin
// Kotlin 표준 라이브러리
interface List<out E> {
    fun get(index: Int): E
    fun size(): Int
    // E를 반환만 함
}

// 공변 덕분에
val dogs: List<Dog> = listOf(Dog(), Dog())
val animals: List<Animal> = dogs  // ✅

fun printAnimals(animals: List<Animal>) {
    animals.forEach { println(it) }
}

printAnimals(dogs)  // ✅ List<Dog>를 List<Animal>로
```

### 규칙

```kotlin
interface Producer<out T> {
    fun produce(): T        // ✅ 반환 위치 (out position)
    val value: T            // ✅ 읽기 전용 프로퍼티

    // fun consume(item: T) // ❌ 파라미터 위치 불가 (in position)
    // var item: T          // ❌ 쓰기 가능 프로퍼티 불가
}
```

---

## 4. 반공변 (Contravariance)

### 개념

**"T를 파라미터로만 받으면 부모→자식 변환 가능 (역방향)"**

### 키워드: `in`

```kotlin
interface Consumer<in T> {
    fun consume(item: T)  // T를 파라미터로만 (소비)
}

// 부모 → 자식 가능
val animalConsumer: Consumer<Animal> = object : Consumer<Animal> {
    override fun consume(item: Animal) {
        println("Animal 처리: ${item}")
    }
}

val dogConsumer: Consumer<Dog> = animalConsumer  // ✅
```

### 왜 안전한가?

```kotlin
val animalConsumer: Consumer<Animal> = object : Consumer<Animal> {
    override fun consume(item: Animal) {
        item.eat()  // Animal 메서드만 사용
    }
}

val dogConsumer: Consumer<Dog> = animalConsumer

// 사용
dogConsumer.consume(Dog())
// Dog 넘김 → Animal로 받음
// Dog는 Animal의 eat()을 가지고 있으니 안전! ✅
```

### 언제 사용?

**"T를 파라미터로만 받을 때" (쓰기, 저장, 소비)**

```kotlin
// 저장 (Command)
interface Writer<in T> {
    fun save(entity: T)
    fun delete(entity: T)
}

// 소비 (Consumer)
interface Handler<in T> {
    fun handle(item: T)
}

// 입력 (Input)
interface Validator<in T> {
    fun validate(item: T): Boolean
}
```

### 실전 예시

```kotlin
// Comparator
interface Comparator<in T> {
    fun compare(a: T, b: T): Int
}

val animalComparator = Comparator<Animal> { a, b ->
    a.name.compareTo(b.name)
}

// 반공변 덕분에
val dogComparator: Comparator<Dog> = animalComparator  // ✅

val dogs = listOf(Dog("바둑이"), Dog("멍멍이"))
dogs.sortedWith(dogComparator)  // ✅
```

### 규칙

```kotlin
interface Consumer<in T> {
    fun consume(item: T)    // ✅ 파라미터 위치 (in position)

    // fun produce(): T     // ❌ 반환 위치 불가 (out position)
    // val value: T         // ❌ 읽기 프로퍼티 불가
}
```

---

## 5. 불공변 (Invariance)

### 개념

**"T를 반환도 하고 파라미터로도 받으면 변환 불가"**

### 키워드: 없음

```kotlin
interface Storage<T> {  // out/in 없음
    fun get(): T        // 반환
    fun set(item: T)    // 파라미터
}

// 변환 불가
val dogStorage: Storage<Dog> = DogStorage()
// val animalStorage: Storage<Animal> = dogStorage  // ❌
```

### 왜 불가능?

```kotlin
// 만약 공변이 가능하다면
val dogStorage: Storage<Dog> = DogStorage()
val animalStorage: Storage<Animal> = dogStorage  // 가정

animalStorage.set(Cat())  // 😱 Dog Storage에 Cat 저장!
val dog: Dog = dogStorage.get()  // 💥 Cat이 나옴!

// 만약 반공변이 가능하다면
val animalStorage: Storage<Animal> = AnimalStorage()
val dogStorage: Storage<Dog> = animalStorage  // 가정

val dog: Dog = dogStorage.get()  // 😱 Cat이 나올 수도!
```

### 언제 사용?

**"T를 반환도 하고 파라미터로도 받을 때"**

```kotlin
// CRUD 전부
interface Repository<T> {
    fun findById(id: Long): T?  // 반환
    fun save(entity: T)         // 파라미터
    fun delete(entity: T)       // 파라미터
}

// 읽기/쓰기 둘 다
interface Box<T> {
    fun get(): T         // 반환
    fun set(item: T)     // 파라미터
}

// MutableList
interface MutableList<E> {
    fun get(index: Int): E      // 반환
    fun add(element: E)         // 파라미터
}
```

---

## 6. 선언 지점 vs 사용 지점 변성

### 선언 지점 변성 (Declaration-site Variance)

**"클래스 정의할 때 전체적으로 지정"**

```kotlin
// 인터페이스 선언 시 out 지정
interface Producer<out T> {  // ← 여기서 전체 지정!
    fun produce(): T
}

// 모든 곳에서 공변
val dogProducer: Producer<Dog> = ...
val animalProducer: Producer<Animal> = dogProducer  // ✅

val catProducer: Producer<Cat> = ...
val animalProducer2: Producer<Animal> = catProducer  // ✅
```

**장점:**

- 한 번만 지정하면 모든 곳에서 적용
- 사용자가 신경 쓸 필요 없음
- Kotlin 표준 라이브러리가 이 방식

```kotlin
// List는 선언 지점 변성 사용
interface List<out E> {
    fun get(index: Int): E
}

// 사용할 때 편함
fun printAnimals(animals: List<Animal>) {  // out 불필요
    animals.forEach { println(it) }
}
```

### 사용 지점 변성 (Use-site Variance)

**"사용할 때마다 구체적으로 지정"**

```kotlin
// 클래스 선언 시 지정 안 함
interface Box<T> {  // ← 키워드 없음
    fun get(): T
    fun set(item: T)
}

// 사용할 때마다 지정
fun copy(
    from: Box<out Animal>,  // ← 여기서 지정 (읽기만)
    to: Box<in Animal>      // ← 여기서 지정 (쓰기만)
) {
    val animal = from.get()  // out: 읽기만
    to.set(animal)           // in: 쓰기만
}

// 사용
val dogBox: Box<Dog> = DogBox()
val animalBox: Box<Animal> = AnimalBox()

copy(dogBox, animalBox)
```

**장점:**

- 유연함 (상황에 따라 다르게 지정 가능)
- 클래스가 out/in을 결정 안 해도 됨

**단점:**

- 매번 지정해야 함 (번거로움)

### Kotlin vs Java

```kotlin
// Kotlin (선언 지점 변성)
interface List<out E> {  // 한 번만 지정
    fun get(index: Int): E
}

fun process(list: List<Animal>) {  // 그냥 사용
    // ...
}

// Java (사용 지점 변성만)
interface List<E> {  // 지정 안 함
    E get(int index);
}

void process (List < ? extends Animal > list) {  // 매번 지정
    // ...
}
```

---

## 7. 함수 타입의 변성

### 함수는 특별하다

```kotlin
// 함수 타입: (T) -> R
// T: 파라미터 타입 (입력)
// R: 반환 타입 (출력)

val function: (Dog) -> Animal
//              ↑       ↑
//           첫번째   두번째
//          (입력)   (출력)
```

### 함수의 실제 정의

```kotlin
interface Function1<in P, out R> {
    //              ↑      ↑
    //           반공변  공변
    fun invoke(p: P): R
}

// (Dog) -> Animal 은 실제로
// Function1<Dog, Animal>
```

### 파라미터는 반공변 (in)

```kotlin
open class Animal
class Dog : Animal()

// 함수 타입
val animalHandler: (Animal) -> Unit = { animal: Animal ->
    animal.eat()  // Animal 메서드만 사용
}

// 반공변: Animal → Dog (역방향)
val dogHandler: (Dog) -> Unit = animalHandler  // ✅

// 사용
dogHandler(Dog())
// Dog 넘김 → Animal로 받음 → 안전!
```

### 반환값은 공변 (out)

```kotlin
// 함수 타입
val dogProducer: () -> Dog = { Dog() }

// 공변: Dog → Animal (정방향)
val animalProducer: () -> Animal = dogProducer  // ✅

// 사용
val animal: Animal = animalProducer()
// Dog 반환 → Animal 변수에 저장 → 안전!
```

### 함께 보면

```kotlin
// Function1<in P, out R>
interface Function1<in P, out R> {
    fun invoke(p: P): R
}

// (Animal) -> Dog 타입
val function: (Animal) -> Dog = { animal -> Dog() }
//             ↑ in      ↑ out
//           반공변     공변

// 파라미터 타입 변환 (반공변)
val f1: (Animal) -> Dog = { Dog() }
val f2: (Dog) -> Dog = f1  // ✅ Animal → Dog (역방향)

// 반환 타입 변환 (공변)
val f3: (Dog) -> Dog = { Dog() }
val f4: (Dog) -> Animal = f3  // ✅ Dog → Animal (정방향)

// 둘 다 변환
val f5: (Animal) -> Dog = { Dog() }
val f6: (Dog) -> Animal = f5  // ✅
//       ↑ 역방향   ↑ 정방향
```

---

## 8. 실전 패턴

### CQRS 패턴

```kotlin
// Query (조회) - 공변
interface QueryPort<out T : Entity> {
    fun findById(id: Long): T?
    fun findAll(): List<T>
}

// Command (저장) - 반공변
interface CommandPort<in T : Entity> {
    fun save(entity: T)
    fun delete(entity: T)
}

// 구현체 하나로 재사용
class JpaAdapter :
    QueryPort<Entity>,
    CommandPort<Entity> {

    override fun findById(id: Long): Entity? {
        return entityManager.find(Entity::class.java, id)
    }

    override fun save(entity: Entity) {
        entityManager.persist(entity)
    }

    override fun delete(entity: Entity) {
        entityManager.remove(entity)
    }
}

// 변성 덕분에 재사용
val adapter = JpaAdapter()

val userQuery: QueryPort<User> = adapter        // ✅ 공변
val productQuery: QueryPort<Product> = adapter  // ✅ 공변

val userCommand: CommandPort<User> = adapter        // ✅ 반공변
val productCommand: CommandPort<Product> = adapter  // ✅ 반공변
```

### Repository 패턴

```kotlin
// 분리 안 함 - 불공변 (타입별로 따로)
interface UserRepository {
    fun findById(id: Long): User?
    fun save(user: User)
}

interface ProductRepository {
    fun findById(id: Long): Product?
    fun save(product: Product)
}

// 분리 - 공변/반공변 (구현체 하나로 재사용)
interface Reader<out T : Entity> {
    fun findById(id: Long): T?
    fun findAll(): List<T>
}

interface Writer<in T : Entity> {
    fun save(entity: T)
    fun delete(entity: T)
}

// 구현체 하나
class JpaRepository : Reader<Entity>, Writer<Entity> {
    override fun findById(id: Long): Entity? = ...
    override fun save(entity: Entity) = ...
    override fun delete(entity: Entity) = ...
}

// 여러 타입에 재사용
val repo = JpaRepository()

val userReader: Reader<User> = repo
val productReader: Reader<Product> = repo
val orderReader: Reader<Order> = repo

val userWriter: Writer<User> = repo
val productWriter: Writer<Product> = repo
val orderWriter: Writer<Order> = repo
```

### Producer/Consumer 패턴

```kotlin
// Producer - 공변
interface EventProducer<out T : DomainEvent> {
    fun produce(): T
}

// Consumer - 반공변
interface EventConsumer<in T : DomainEvent> {
    fun consume(event: T)
}

// 구현
class KafkaProducer : EventProducer<DomainEvent> {
    override fun produce(): DomainEvent = ...
}

class KafkaConsumer : EventConsumer<DomainEvent> {
    override fun consume(event: DomainEvent) = ...
}

// 재사용
val producer = KafkaProducer()
val userEventProducer: EventProducer<UserEvent> = producer  // ✅

val consumer = KafkaConsumer()
val userEventConsumer: EventConsumer<UserEvent> = consumer  // ✅
```

---

## 9. 요약 정리

### 변성 비교표

| 특징        | 공변 (out)       | 반공변 (in)             | 불공변                     |
|-----------|----------------|----------------------|-------------------------|
| **키워드**   | `out`          | `in`                 | 없음                      |
| **T 위치**  | 반환값만           | 파라미터만                | 둘 다                     |
| **변환 방향** | 자식→부모 (정방향)    | 부모→자식 (역방향)          | 불가                      |
| **역할**    | Producer (생산)  | Consumer (소비)        | Storage (저장)            |
| **예시**    | List, Sequence | Comparator, Consumer | MutableList, Repository |
| **사용처**   | 읽기, 조회, 출력     | 쓰기, 저장, 입력           | 읽기+쓰기                   |

### 기억법

```kotlin
// out = Output = 나가는 것 = 반환 = 공변
interface Producer<out T> {
    fun produce(): T  // 나감 (out)
}

// in = Input = 들어오는 것 = 파라미터 = 반공변
interface Consumer<in T> {
    fun consume(item: T)  // 들어옴 (in)
}

// 없음 = 둘 다 = 불공변
interface Storage<T> {
    fun get(): T        // 나가고
    fun set(item: T)    // 들어오고
}
```

### 언제 무엇을 사용?

```kotlin
// 조회만 한다면 → out (공변)
interface QueryPort<out T> {
    fun findById(id: Long): T?
}

// 저장만 한다면 → in (반공변)
interface CommandPort<in T> {
    fun save(entity: T)
}

// 조회 + 저장 둘 다 → 키워드 없음 (불공변)
interface Repository<T> {
    fun findById(id: Long): T?
    fun save(entity: T)
}
```

### 전체 구조

```
┌──────────────────────────────────────┐
│  제네릭스 (Generics)                  │
├──────────────────────────────────────┤
│  목적: 타입 파라미터화, 재사용        │
│  문법: class Box<T>                  │
│  제약: <T : Animal>                  │
└──────────────────────────────────────┘
              ↓
┌──────────────────────────────────────┐
│  변성 (Variance)                     │
├──────────────────────────────────────┤
│  질문: 제네릭 타입 간 상속 관계?      │
│                                      │
│  ├─ 공변 (out)                       │
│  │  - Producer, 읽기                │
│  │  - 자식 → 부모                    │
│  │                                  │
│  ├─ 반공변 (in)                      │
│  │  - Consumer, 쓰기                │
│  │  - 부모 → 자식                    │
│  │                                  │
│  └─ 불공변                           │
│     - Storage, 읽기+쓰기             │
│     - 변환 불가                      │
└──────────────────────────────────────┘
```

### 핵심 원칙

1. **제네릭스**: 타입을 파라미터화해서 재사용
2. **공변 (out)**: 반환만 하면 자식→부모 가능
3. **반공변 (in)**: 파라미터만 받으면 부모→자식 가능
4. **불공변**: 둘 다 하면 변환 불가
5. **함수**: 파라미터는 반공변, 반환값은 공변

### 실무 적용

```kotlin
// 1. 읽기 전용이면 out
interface Reader<out T> {}

// 2. 쓰기 전용이면 in
interface Writer<in T> {}

// 3. 둘 다면 키워드 없음
interface Storage<T> {}

// 4. CQRS 패턴 활용
// Query → out
// Command → in

// 5. 재사용성 극대화
// 구현체 하나로 여러 타입 처리
```

---

## 참고 자료

- Kotlin 공식 문서: [Generics](https://kotlinlang.org/docs/generics.html)
- Effective Kotlin - Item 24: Consider variance for generic types
- Java Generics and Collections by Maurice Naftalin
