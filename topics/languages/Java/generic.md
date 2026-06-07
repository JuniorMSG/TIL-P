<!-- TOC -->
* [Java의 제네릭 (Generics)](#java의-제네릭-generics)
  * [1. 제네릭의 기본 개념](#1-제네릭의-기본-개념)
    * [1.1 정의](#11-정의)
    * [1.2 기본 문법](#12-기본-문법)
  * [2. 제네릭 타입 매개변수](#2-제네릭-타입-매개변수)
    * [2.1 일반적인 타입 매개변수 명명 규칙](#21-일반적인-타입-매개변수-명명-규칙)
    * [2.2 다중 타입 매개변수](#22-다중-타입-매개변수)
  * [3. 제네릭 메서드](#3-제네릭-메서드)
    * [3.1 기본 문법](#31-기본-문법)
    * [3.2 타입 추론](#32-타입-추론)
  * [4. 제한된 타입 매개변수](#4-제한된-타입-매개변수)
    * [4.1 상한 경계](#41-상한-경계)
    * [4.2 다중 경계](#42-다중-경계)
  * [5. 와일드카드](#5-와일드카드)
    * [5.1 상한 와일드카드](#51-상한-와일드카드)
    * [5.2 하한 와일드카드](#52-하한-와일드카드)
    * [5.3 무제한 와일드카드](#53-무제한-와일드카드)
  * [6. 제네릭의 타입 소거](#6-제네릭의-타입-소거)
    * [6.1 타입 소거의 개념](#61-타입-소거의-개념)
    * [6.2 제네릭 제약사항](#62-제네릭-제약사항)
  * [7. 실제 활용 예제](#7-실제-활용-예제)
    * [7.1 제네릭 DAO 패턴](#71-제네릭-dao-패턴)
    * [7.2 제네릭 빌더 패턴](#72-제네릭-빌더-패턴)
<!-- TOC -->

# Java의 제네릭 (Generics)

## 1. 제네릭의 기본 개념

### 1.1 정의
- 클래스나 메서드에서 사용할 내부 데이터 타입을 컴파일 시에 지정하는 방법
- 타입 안정성을 보장하고 불필요한 타입 캐스팅을 줄임

### 1.2 기본 문법
```java
// 제네릭 클래스
public class Box<T> {
    private T content;
    
    public void set(T content) {
        this.content = content;
    }
    
    public T get() {
        return content;
    }
}

// 사용 예시
Box<String> stringBox = new Box<>();
stringBox.set("Hello Generic");
String content = stringBox.get(); // 캐스팅 불필요
```

## 2. 제네릭 타입 매개변수

### 2.1 일반적인 타입 매개변수 명명 규칙
```java
// 주로 사용되는 타입 매개변수 명명 규칙
T - Type
E - Element
K - Key
V - Value
N - Number
```

### 2.2 다중 타입 매개변수
```java
public class Pair<K, V> {
    private K key;
    private V value;
    
    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }
    
    public K getKey() { return key; }
    public V getValue() { return value; }
}

// 사용 예시
Pair<String, Integer> pair = new Pair<>("Age", 25);
```

## 3. 제네릭 메서드

### 3.1 기본 문법
```java
public class Util {
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }
    
    // 사용 예시
    public static void main(String[] args) {
        Integer[] numbers = {1, 2, 3};
        String[] strings = {"Hello", "World"};
        
        printArray(numbers); // 1 2 3
        printArray(strings); // Hello World
    }
}
```

### 3.2 타입 추론
```java
public class TypeInference {
    public static <T> List<T> createList(T... elements) {
        return Arrays.asList(elements);
    }
    
    // 타입 추론 사용
    List<String> strings = createList("a", "b", "c");
    // 명시적 타입 지정
    List<Integer> numbers = TypeInference.<Integer>createList(1, 2, 3);
}
```

## 4. 제한된 타입 매개변수

### 4.1 상한 경계
```java
// Number 또는 그 하위 클래스만 허용
public class NumericBox<T extends Number> {
    private T number;
    
    public double square() {
        return number.doubleValue() * number.doubleValue();
    }
}

// 사용 예시
NumericBox<Integer> intBox = new NumericBox<>();    // 가능
NumericBox<Double> doubleBox = new NumericBox<>();  // 가능
// NumericBox<String> stringBox = new NumericBox<>(); // 컴파일 에러
```

### 4.2 다중 경계
```java
public class MultipleBounder<T extends Number & Comparable<T>> {
    private T value;
    
    public boolean isGreaterThan(T other) {
        return value.compareTo(other) > 0;
    }
}
```

## 5. 와일드카드

### 5.1 상한 와일드카드
```java
// Number의 하위 클래스만 허용
public void processNumbers(List<? extends Number> numbers) {
    for (Number number : numbers) {
        System.out.println(number.doubleValue());
    }
}

// 사용 예시
List<Integer> integers = Arrays.asList(1, 2, 3);
List<Double> doubles = Arrays.asList(1.1, 2.2, 3.3);
processNumbers(integers); // 가능
processNumbers(doubles);  // 가능
```

### 5.2 하한 와일드카드
```java
// Integer의 상위 클래스만 허용
public void addNumbers(List<? super Integer> list) {
    list.add(1);
    list.add(2);
    // list.add(1.1); // 컴파일 에러
}

// 사용 예시
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();
addNumbers(numbers); // 가능
addNumbers(objects); // 가능
```

### 5.3 무제한 와일드카드
```java
public void printList(List<?> list) {
    for (Object item : list) {
        System.out.println(item);
    }
}
```

## 6. 제네릭의 타입 소거

### 6.1 타입 소거의 개념
```java
// 컴파일 전
public class Box<T> {
    private T content;
    public T get() { return content; }
}

// 컴파일 후 (타입 소거)
public class Box {
    private Object content;
    public Object get() { return content; }
}
```

### 6.2 제네릭 제약사항
```java
public class Constraints<T> {
    // 제네릭 타입의 정적 필드 선언 불가
    // private static T instance; // 컴파일 에러
    
    // 제네릭 타입의 배열 생성 불가
    // private T[] array = new T[10]; // 컴파일 에러
    
    // 대신 이렇게 우회 가능
    private T[] array;
    @SuppressWarnings("unchecked")
    public Constraints(Class<T> clazz, int size) {
        array = (T[]) Array.newInstance(clazz, size);
    }
}
```

## 7. 실제 활용 예제

### 7.1 제네릭 DAO 패턴
```java
public interface GenericDao<T, ID> {
    T findById(ID id);
    List<T> findAll();
    void save(T entity);
    void delete(ID id);
}

public class UserDao implements GenericDao<User, Long> {
    @Override
    public User findById(Long id) {
        // 구현
        return null;
    }
    
    @Override
    public List<User> findAll() {
        // 구현
        return null;
    }
}
```

### 7.2 제네릭 빌더 패턴
```java
public class GenericBuilder<T> {
    private final Supplier<T> instantiator;
    private final List<Consumer<T>> modifiers = new ArrayList<>();
    
    public GenericBuilder(Supplier<T> instantiator) {
        this.instantiator = instantiator;
    }
    
    public <V> GenericBuilder<T> with(BiConsumer<T, V> consumer, V value) {
        modifiers.add(instance -> consumer.accept(instance, value));
        return this;
    }
    
    public T build() {
        T value = instantiator.get();
        modifiers.forEach(modifier -> modifier.accept(value));
        return value;
    }
}

// 사용 예시
User user = new GenericBuilder<>(User::new)
    .with(User::setName, "John")
    .with(User::setAge, 30)
    .build();
```

제네릭은 Java의 타입 안정성을 높이고 재사용 가능한 코드를 작성하는데 매우 중요한 기능, 특히 컬렉션 프레임워크와 함께 사용될 때 그 진가를 발휘하며, 현대 Java 프로그래밍에서는 필수적인 요소