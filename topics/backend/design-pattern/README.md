# GoF 패턴 완벽 가이드! 🎯

**GoF = Gang of Four (4인방)**

## 💡 GoF란?

```
┌─────────────────────────────────────────────────────────────┐
│  GoF (Gang of Four)                                          │
└─────────────────────────────────────────────────────────────┘

누가:
├─ Erich Gamma
├─ Richard Helm
├─ Ralph Johnson
└─ John Vlissides
   (4명의 저자 = Gang of Four)

무엇:
└─ "Design Patterns: Elements of Reusable Object-Oriented Software"
   (1994년 출판)

내용:
└─ 23개의 디자인 패턴 정리
└─ 객체지향 설계의 바이블

왜 중요:
├─ 검증된 설계 패턴
├─ 공통 언어 (개발자 간 소통)
├─ 재사용 가능한 솔루션
└─ 면접 단골 질문!
```

---

## 🎯 GoF 23가지 패턴 분류

```
┌─────────────────────────────────────────────────────────────┐
│  3가지 카테고리                                               │
└─────────────────────────────────────────────────────────────┘

1. 생성 패턴 (Creational Patterns) - 5개
   └─ 객체 생성 방법

2. 구조 패턴 (Structural Patterns) - 7개
   └─ 객체 조합 방법

3. 행위 패턴 (Behavioral Patterns) - 11개
   └─ 객체 간 상호작용 방법
```

---

## 📚 1. 생성 패턴 (5개)

### 1-1. Singleton (싱글톤) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Singleton: 인스턴스를 1개만 생성                              │
└─────────────────────────────────────────────────────────────┘

문제:
DB 커넥션 풀, 설정 객체 등
→ 여러 개 만들면 낭비!

해결:
인스턴스를 1개만 생성하고 공유!

// ============================================
// 방법 1: Eager Initialization (이른 초기화)
// ============================================
public class DatabaseConnection {
    // 클래스 로딩 시 생성
    private static final DatabaseConnection INSTANCE = new DatabaseConnection();
    
    // private 생성자 (외부에서 new 불가)
    private DatabaseConnection() {
        System.out.println("DB Connection created");
    }
    
    public static DatabaseConnection getInstance() {
        return INSTANCE;
    }
    
    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}

// 사용
DatabaseConnection db1 = DatabaseConnection.getInstance();
DatabaseConnection db2 = DatabaseConnection.getInstance();

System.out.println(db1 == db2);  // true (같은 인스턴스!)

// ============================================
// 방법 2: Lazy Initialization (늦은 초기화)
// ============================================
public class DatabaseConnection {
    private static DatabaseConnection instance;
    
    private DatabaseConnection() {}
    
    // 필요할 때 생성
    public static synchronized DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}

// ============================================
// 방법 3: Enum (가장 안전) ⭐
// ============================================
public enum DatabaseConnection {
    INSTANCE;
    
    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}

// 사용
DatabaseConnection.INSTANCE.query("SELECT * FROM users");

실무 예시:
├─ Spring의 Bean (기본이 Singleton)
├─ Logger
├─ 설정 객체
└─ 캐시 매니저

장점:
✅ 메모리 절약
✅ 전역 접근

단점:
❌ 테스트 어려움
❌ 멀티스레드 주의
```

### 1-2. Factory Method (팩토리 메서드) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Factory Method: 객체 생성을 서브클래스에 위임                 │
└─────────────────────────────────────────────────────────────┘

문제:
객체 생성 로직이 복잡하거나
타입에 따라 다른 객체 생성 필요

해결:
객체 생성을 전담하는 메서드!

// ============================================
// 예시: 결제 시스템
// ============================================

// 결제 인터페이스
interface Payment {
    void processPayment(BigDecimal amount);
}

// 구체적인 결제 방법들
class CreditCardPayment implements Payment {
    @Override
    public void processPayment(BigDecimal amount) {
        System.out.println("Processing credit card payment: " + amount);
    }
}

class KakaoPayPayment implements Payment {
    @Override
    public void processPayment(BigDecimal amount) {
        System.out.println("Processing KakaoPay payment: " + amount);
    }
}

class NaverPayPayment implements Payment {
    @Override
    public void processPayment(BigDecimal amount) {
        System.out.println("Processing NaverPay payment: " + amount);
    }
}

// Factory
class PaymentFactory {
    public static Payment createPayment(String type) {
        switch (type) {
            case "CREDIT_CARD":
                return new CreditCardPayment();
            case "KAKAO_PAY":
                return new KakaoPayPayment();
            case "NAVER_PAY":
                return new NaverPayPayment();
            default:
                throw new IllegalArgumentException("Unknown payment type: " + type);
        }
    }
}

// 사용
Payment payment = PaymentFactory.createPayment("KAKAO_PAY");
payment.processPayment(new BigDecimal("10000"));

// 새로운 결제 방법 추가 쉬움!
class TossPayPayment implements Payment {
    @Override
    public void processPayment(BigDecimal amount) {
        System.out.println("Processing TossPay payment: " + amount);
    }
}

실무 예시:
├─ Spring의 BeanFactory
├─ JDBC의 DriverManager
├─ 결제 시스템
└─ 알림 시스템 (Email, SMS, Push)

장점:
✅ 객체 생성 로직 캡슐화
✅ 확장 쉬움 (새로운 타입 추가)
✅ 코드 중복 제거

단점:
❌ 클래스 수 증가
```

### 1-3. Abstract Factory (추상 팩토리)

```java
┌─────────────────────────────────────────────────────────────┐
│  Abstract Factory: 관련된 객체들을 묶어서 생성                 │
└─────────────────────────────────────────────────────────────┘

문제:
관련된 여러 객체를 일관성 있게 생성

해결:
관련 객체들을 묶어서 생성하는 팩토리!

// ============================================
// 예시: UI 테마 시스템
// ============================================

// 버튼 인터페이스
interface Button {
    void render();
}

// 체크박스 인터페이스
interface Checkbox {
    void render();
}

// Windows 스타일
class WindowsButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering Windows button");
    }
}

class WindowsCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering Windows checkbox");
    }
}

// Mac 스타일
class MacButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering Mac button");
    }
}

class MacCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering Mac checkbox");
    }
}

// Abstract Factory
interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Windows Factory
class WindowsFactory implements UIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }
    
    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

// Mac Factory
class MacFactory implements UIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }
    
    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

// 사용
UIFactory factory;

if (System.getProperty("os.name").contains("Windows")) {
    factory = new WindowsFactory();
} else {
    factory = new MacFactory();
}

Button button = factory.createButton();
Checkbox checkbox = factory.createCheckbox();

button.render();
checkbox.render();

실무 예시:
├─ UI 테마 시스템
├─ DB 드라이버 (MySQL, PostgreSQL)
└─ 클라우드 프로바이더 (AWS, GCP, Azure)
```

### 1-4. Builder (빌더) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Builder: 복잡한 객체를 단계별로 생성                          │
└─────────────────────────────────────────────────────────────┘

문제:
생성자 파라미터가 너무 많음!

해결:
단계별로 객체 생성!

// ============================================
// Before (생성자 지옥)
// ============================================
public class User {
    private String name;
    private String email;
    private int age;
    private String phone;
    private String address;
    
    // 생성자 지옥!
    public User(String name, String email, int age, String phone, String address) {
        this.name = name;
        this.email = email;
        this.age = age;
        this.phone = phone;
        this.address = address;
    }
}

// 사용 (가독성 최악)
User user = new User("John", "john@example.com", 30, "010-1234-5678", "Seoul");

// ============================================
// After (Builder 패턴) ⭐
// ============================================
public class User {
    private String name;
    private String email;
    private int age;
    private String phone;
    private String address;
    
    // private 생성자
    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
        this.phone = builder.phone;
        this.address = builder.address;
    }
    
    // Builder 클래스
    public static class Builder {
        private String name;
        private String email;
        private int age;
        private String phone;
        private String address;
        
        public Builder name(String name) {
            this.name = name;
            return this;
        }
        
        public Builder email(String email) {
            this.email = email;
            return this;
        }
        
        public Builder age(int age) {
            this.age = age;
            return this;
        }
        
        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }
        
        public Builder address(String address) {
            this.address = address;
            return this;
        }
        
        public User build() {
            // 유효성 검사
            if (name == null || email == null) {
                throw new IllegalStateException("Name and email are required");
            }
            return new User(this);
        }
    }
}

// 사용 (가독성 좋음!)
User user = new User.Builder()
    .name("John")
    .email("john@example.com")
    .age(30)
    .phone("010-1234-5678")
    .address("Seoul")
    .build();

// 일부만 설정 가능!
User simpleUser = new User.Builder()
    .name("Jane")
    .email("jane@example.com")
    .build();

실무 예시:
├─ Lombok의 @Builder
├─ StringBuilder
├─ HTTP 클라이언트 (OkHttp, RestTemplate)
└─ SQL 쿼리 빌더

장점:
✅ 가독성 좋음
✅ 불변 객체 생성
✅ 유효성 검사 가능

단점:
❌ 코드 양 증가
```

### 1-5. Prototype (프로토타입)

```java
┌─────────────────────────────────────────────────────────────┐
│  Prototype: 기존 객체를 복사해서 새 객체 생성                  │
└─────────────────────────────────────────────────────────────┘

문제:
객체 생성 비용이 비쌈 (DB 조회, 네트워크 등)

해결:
기존 객체를 복사!

public class Product implements Cloneable {
    private String name;
    private BigDecimal price;
    private List<String> tags;
    
    public Product(String name, BigDecimal price) {
        this.name = name;
        this.price = price;
        this.tags = new ArrayList<>();
    }
    
    @Override
    public Product clone() {
        try {
            Product cloned = (Product) super.clone();
            // Deep copy (깊은 복사)
            cloned.tags = new ArrayList<>(this.tags);
            return cloned;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}

// 사용
Product original = new Product("Laptop", new BigDecimal("1000000"));
original.getTags().add("Electronics");
original.getTags().add("Computer");

// 복사 (빠름!)
Product copy = original.clone();
copy.setName("Gaming Laptop");
copy.setPrice(new BigDecimal("1500000"));

실무 예시:
├─ 캐시된 객체 복사
├─ 프로토타입 기반 객체 생성
└─ 게임 오브젝트 복제
```

---

## 📚 2. 구조 패턴 (7개)

### 2-1. Adapter (어댑터) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Adapter: 호환되지 않는 인터페이스를 연결                      │
└─────────────────────────────────────────────────────────────┘

문제:
기존 코드와 새 라이브러리가 호환 안 됨

해결:
중간에 어댑터를 둬서 변환!

// ============================================
// 예시: 결제 시스템 통합
// ============================================

// 우리 시스템의 인터페이스
interface PaymentProcessor {
    void pay(String orderId, BigDecimal amount);
}

// 외부 라이브러리 (호환 안 됨)
class TossPaymentSDK {
    public void processPayment(String orderNumber, int amountInWon) {
        System.out.println("TossPay: Processing " + amountInWon + " won for order " + orderNumber);
    }
}

// Adapter (어댑터)
class TossPaymentAdapter implements PaymentProcessor {
    private TossPaymentSDK tossPaymentSDK;
    
    public TossPaymentAdapter() {
        this.tossPaymentSDK = new TossPaymentSDK();
    }
    
    @Override
    public void pay(String orderId, BigDecimal amount) {
        // BigDecimal → int 변환
        int amountInWon = amount.intValue();
        
        // 우리 인터페이스 → TossPay 인터페이스 변환
        tossPaymentSDK.processPayment(orderId, amountInWon);
    }
}

// 사용
PaymentProcessor payment = new TossPaymentAdapter();
payment.pay("ORDER-123", new BigDecimal("10000"));

실무 예시:
├─ 외부 API 통합
├─ 레거시 시스템 연동
├─ Spring의 HandlerAdapter
└─ JDBC Driver

장점:
✅ 기존 코드 수정 없이 통합
✅ 재사용성

단점:
❌ 복잡도 증가
```

### 2-2. Decorator (데코레이터) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Decorator: 객체에 동적으로 기능 추가                          │
└─────────────────────────────────────────────────────────────┘

문제:
상속으로 기능 추가 → 클래스 폭발!

해결:
런타임에 기능을 동적으로 추가!

// ============================================
// 예시: 커피 주문 시스템
// ============================================

// 기본 인터페이스
interface Coffee {
    String getDescription();
    BigDecimal getCost();
}

// 기본 커피
class Espresso implements Coffee {
    @Override
    public String getDescription() {
        return "Espresso";
    }
    
    @Override
    public BigDecimal getCost() {
        return new BigDecimal("2000");
    }
}

// Decorator (추상 클래스)
abstract class CoffeeDecorator implements Coffee {
    protected Coffee coffee;
    
    public CoffeeDecorator(Coffee coffee) {
        this.coffee = coffee;
    }
}

// 우유 추가
class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription() + ", Milk";
    }
    
    @Override
    public BigDecimal getCost() {
        return coffee.getCost().add(new BigDecimal("500"));
    }
}

// 휘핑크림 추가
class WhipDecorator extends CoffeeDecorator {
    public WhipDecorator(Coffee coffee) {
        super(coffee);
    }
    
    @Override
    public String getDescription() {
        return coffee.getDescription() + ", Whip";
    }
    
    @Override
    public BigDecimal getCost() {
        return coffee.getCost().add(new BigDecimal("700"));
    }
}

// 사용 (동적으로 기능 추가!)
Coffee coffee = new Espresso();
System.out.println(coffee.getDescription() + " = " + coffee.getCost());
// Espresso = 2000

coffee = new MilkDecorator(coffee);
System.out.println(coffee.getDescription() + " = " + coffee.getCost());
// Espresso, Milk = 2500

coffee = new WhipDecorator(coffee);
System.out.println(coffee.getDescription() + " = " + coffee.getCost());
// Espresso, Milk, Whip = 3200

실무 예시:
├─ Java의 InputStream (BufferedInputStream, GZIPInputStream)
├─ Spring의 @Transactional (AOP)
├─ HTTP 미들웨어
└─ 로깅, 캐싱 추가

장점:
✅ 런타임에 기능 추가
✅ 단일 책임 원칙
✅ 유연함

단점:
❌ 작은 객체 많아짐
❌ 복잡도 증가
```

### 2-3. Proxy (프록시) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Proxy: 객체에 대한 접근 제어                                  │
└─────────────────────────────────────────────────────────────┘

문제:
객체 접근 시 추가 작업 필요 (로깅, 권한 체크 등)

해결:
대리자(Proxy)를 통해 접근!

// ============================================
// 예시: 이미지 로딩 (지연 로딩)
// ============================================

interface Image {
    void display();
}

// 실제 이미지 (무거움)
class RealImage implements Image {
    private String filename;
    
    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();  // 무거운 작업!
    }
    
    private void loadFromDisk() {
        System.out.println("Loading image from disk: " + filename);
        // 시간 걸리는 작업...
    }
    
    @Override
    public void display() {
        System.out.println("Displaying image: " + filename);
    }
}

// Proxy (대리자)
class ImageProxy implements Image {
    private String filename;
    private RealImage realImage;
    
    public ImageProxy(String filename) {
        this.filename = filename;
        // 아직 로딩하지 않음!
    }
    
    @Override
    public void display() {
        // 필요할 때만 로딩! (Lazy Loading)
        if (realImage == null) {
            realImage = new RealImage(filename);
        }
        realImage.display();
    }
}

// 사용
Image image = new ImageProxy("photo.jpg");
// 아직 로딩 안 됨!

image.display();  // 이때 로딩!
// Loading image from disk: photo.jpg
// Displaying image: photo.jpg

image.display();  // 이미 로딩됨, 빠름!
// Displaying image: photo.jpg

실무 예시:
├─ JPA의 Lazy Loading
├─ Spring AOP
├─ 원격 프록시 (RMI)
└─ 보안 프록시 (권한 체크)

장점:
✅ 지연 로딩
✅ 접근 제어
✅ 로깅, 캐싱 추가

단점:
❌ 복잡도 증가
```

---

## 📚 3. 행위 패턴 (11개 중 주요 5개)

### 3-1. Strategy (전략) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Strategy: 알고리즘을 동적으로 교체                            │
└─────────────────────────────────────────────────────────────┐

문제:
조건문으로 알고리즘 선택 → 복잡!

해결:
알고리즘을 객체로 캡슐화!

// ============================================
// 예시: 할인 정책
// ============================================

// 전략 인터페이스
interface DiscountStrategy {
    BigDecimal calculateDiscount(BigDecimal price);
}

// 구체적인 전략들
class NoDiscountStrategy implements DiscountStrategy {
    @Override
    public BigDecimal calculateDiscount(BigDecimal price) {
        return BigDecimal.ZERO;
    }
}

class PercentDiscountStrategy implements DiscountStrategy {
    private int percent;
    
    public PercentDiscountStrategy(int percent) {
        this.percent = percent;
    }
    
    @Override
    public BigDecimal calculateDiscount(BigDecimal price) {
        return price.multiply(new BigDecimal(percent))
                   .divide(new BigDecimal(100));
    }
}

class FixedDiscountStrategy implements DiscountStrategy {
    private BigDecimal amount;
    
    public FixedDiscountStrategy(BigDecimal amount) {
        this.amount = amount;
    }
    
    @Override
    public BigDecimal calculateDiscount(BigDecimal price) {
        return amount;
    }
}

// Context
class ShoppingCart {
    private DiscountStrategy discountStrategy;
    
    public void setDiscountStrategy(DiscountStrategy strategy) {
        this.discountStrategy = strategy;
    }
    
    public BigDecimal calculateTotal(BigDecimal price) {
        BigDecimal discount = discountStrategy.calculateDiscount(price);
        return price.subtract(discount);
    }
}

// 사용 (동적으로 전략 변경!)
ShoppingCart cart = new ShoppingCart();
BigDecimal price = new BigDecimal("10000");

// 할인 없음
cart.setDiscountStrategy(new NoDiscountStrategy());
System.out.println(cart.calculateTotal(price));  // 10000

// 10% 할인
cart.setDiscountStrategy(new PercentDiscountStrategy(10));
System.out.println(cart.calculateTotal(price));  // 9000

// 2000원 할인
cart.setDiscountStrategy(new FixedDiscountStrategy(new BigDecimal("2000")));
System.out.println(cart.calculateTotal(price));  // 8000

실무 예시:
├─ 정렬 알고리즘 (Comparator)
├─ 결제 방법
├─ 압축 알고리즘
└─ 인증 방법

장점:
✅ 알고리즘 교체 쉬움
✅ 조건문 제거
✅ 확장 쉬움

단점:
❌ 클래스 수 증가
```

### 3-2. Observer (옵저버) ⭐⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Observer: 객체 상태 변화를 구독자들에게 알림                  │
└─────────────────────────────────────────────────────────────┘

문제:
객체 상태 변화를 여러 곳에 알려야 함

해결:
구독 패턴!

// ============================================
// 예시: 주문 상태 알림
// ============================================

// Observer 인터페이스
interface OrderObserver {
    void update(Order order);
}

// 구체적인 Observer들
class EmailNotifier implements OrderObserver {
    @Override
    public void update(Order order) {
        System.out.println("Sending email: Order " + order.getId() + " status changed to " + order.getStatus());
    }
}

class SMSNotifier implements OrderObserver {
    @Override
    public void update(Order order) {
        System.out.println("Sending SMS: Order " + order.getId() + " status changed to " + order.getStatus());
    }
}

class PushNotifier implements OrderObserver {
    @Override
    public void update(Order order) {
        System.out.println("Sending push: Order " + order.getId() + " status changed to " + order.getStatus());
    }
}

// Subject (주체)
class Order {
    private Long id;
    private String status;
    private List<OrderObserver> observers = new ArrayList<>();
    
    public void addObserver(OrderObserver observer) {
        observers.add(observer);
    }
    
    public void removeObserver(OrderObserver observer) {
        observers.remove(observer);
    }
    
    public void setStatus(String status) {
        this.status = status;
        notifyObservers();  // 상태 변경 시 알림!
    }
    
    private void notifyObservers() {
        for (OrderObserver observer : observers) {
            observer.update(this);
        }
    }
}

// 사용
Order order = new Order(1L);

// 구독자 등록
order.addObserver(new EmailNotifier());
order.addObserver(new SMSNotifier());
order.addObserver(new PushNotifier());

// 상태 변경 → 모든 구독자에게 알림!
order.setStatus("PAID");
// Sending email: Order 1 status changed to PAID
// Sending SMS: Order 1 status changed to PAID
// Sending push: Order 1 status changed to PAID

실무 예시:
├─ 이벤트 리스너
├─ Spring의 ApplicationEvent
├─ RxJava, Reactive Streams
└─ MVC의 Model-View 관계

장점:
✅ 느슨한 결합
✅ 동적으로 구독자 추가/제거
✅ 확장 쉬움

단점:
❌ 메모리 누수 주의
❌ 순서 보장 안 됨
```

### 3-3. Template Method (템플릿 메서드) ⭐⭐

```java
┌─────────────────────────────────────────────────────────────┐
│  Template Method: 알고리즘 구조는 고정, 세부는 서브클래스      │
└─────────────────────────────────────────────────────────────┘

문제:
비슷한 알고리즘이 여러 개

해결:
공통 부분은 상위 클래스, 다른 부분만 서브클래스!

// ============================================
// 예시: 데이터 처리 파이프라인
// ============================================

abstract class DataProcessor {
    
    // Template Method (알고리즘 구조 정의)
    public final void process() {
        readData();
        processData();
        writeData();
    }
    
    // 공통 로직
    private void readData() {
        System.out.println("Reading data...");
    }
    
    // 서브클래스에서 구현
    protected abstract void processData();
    
    // 공통 로직
    private void writeData() {
        System.out.println("Writing data...");
    }
}

// CSV 처리
class CSVDataProcessor extends DataProcessor {
    @Override
    protected void processData() {
        System.out.println("Processing CSV data");
    }
}

// JSON 처리
class JSONDataProcessor extends DataProcessor {
    @Override
    protected void processData() {
        System.out.println("Processing JSON data");
    }
}

// 사용
DataProcessor csvProcessor = new CSVDataProcessor();
csvProcessor.process();
// Reading data...
// Processing CSV data
// Writing data...

DataProcessor jsonProcessor = new JSONDataProcessor();
jsonProcessor.process();
// Reading data...
// Processing JSON data
// Writing data...

실무 예시:
├─ Spring의 JdbcTemplate
├─ Servlet의 service() 메서드
├─ JUnit의 setUp/tearDown
└─ HTTP 요청 처리

장점:
✅ 코드 재사용
✅ 알고리즘 구조 통제

단점:
❌ 상속 필요 (유연성 감소)
```

---

## 📝 최종 정리

```markdown
┌─────────────────────────────────────────────────────────────┐
│  GoF 23가지 패턴 요약                                          │
└─────────────────────────────────────────────────────────────┘

## GoF란?

4명의 저자 (Gang of Four)
23개의 디자인 패턴 정리 (1994년)

## 3가지 분류

### 1. 생성 패턴 (5개)
- Singleton ⭐⭐⭐: 인스턴스 1개만
- Factory Method ⭐⭐⭐: 객체 생성 위임
- Abstract Factory: 관련 객체 묶어서 생성
- Builder ⭐⭐⭐: 복잡한 객체 단계별 생성
- Prototype: 객체 복사

### 2. 구조 패턴 (7개)
- Adapter ⭐⭐⭐: 인터페이스 변환
- Decorator ⭐⭐⭐: 동적으로 기능 추가
- Proxy ⭐⭐⭐: 접근 제어
- Facade: 복잡한 시스템 단순화
- Bridge: 추상화와 구현 분리
- Composite: 트리 구조
- Flyweight: 메모리 절약

### 3. 행위 패턴 (11개)
- Strategy ⭐⭐⭐: 알고리즘 교체
- Observer ⭐⭐⭐: 상태 변화 알림
- Template Method ⭐⭐: 알고리즘 구조 정의
- Command: 요청을 객체로
- Iterator: 순차 접근
- State: 상태에 따른 행위 변경
- Chain of Responsibility: 책임 연쇄
- Mediator: 중재자
- Memento: 상태 저장/복원
- Visitor: 연산 분리
- Interpreter: 문법 해석

## 실무에서 자주 쓰는 패턴 ⭐⭐⭐

1. Singleton (Spring Bean)
2. Factory Method (객체 생성)
3. Builder (복잡한 객체)
4. Adapter (외부 API 통합)
5. Decorator (기능 추가)
6. Proxy (AOP, Lazy Loading)
7. Strategy (알고리즘 교체)
8. Observer (이벤트)

## 면접 단골 질문

- Singleton 패턴 설명하세요
- Factory vs Builder 차이는?
- Decorator vs Proxy 차이는?
- Strategy 패턴 예시는?
```

---

## 🎯 기억해두면 좋은 영어 표현

- **"GoF stands for Gang of Four"** - GoF는 4인방을 의미합니다
- **"There are 23 design patterns in GoF"** - GoF에는 23개의 디자인 패턴이 있습니다
- **"Patterns are divided into three categories"** - 패턴은 3가지 카테고리로 나뉩니다
- **"Singleton ensures only one instance"** - 싱글톤은 하나의 인스턴스만 보장합니다
- **"Factory Method delegates object creation"** - 팩토리 메서드는 객체 생성을 위임합니다
- **"Builder pattern is useful for complex objects"** - 빌더 패턴은 복잡한 객체에 유용합니다

## 💬 영어로 질문하기

- "What is the GoF design pattern?"
- "Can you explain the Singleton pattern?"
- "What's the difference between Factory and Builder?"
- "When should I use the Strategy pattern?"
- "What are the most commonly used patterns?"

## 💼 이직에 도움되는 정보

### 면접 답변

**질문**: "GoF 디자인 패턴에 대해 설명해주세요"

**✅ 완벽한 답변**:
```
"GoF는 Gang of Four의 약자로,
4명의 저자가 1994년에 정리한
23개의 디자인 패턴입니다.

3가지 카테고리:
1. 생성 패턴 (5개): 객체 생성
2. 구조 패턴 (7개): 객체 조합
3. 행위 패턴 (11개): 객체 상호작용

실무에서 자주 쓰는 패턴:

1. Singleton
   - 인스턴스 1개만 생성
   - 예: Spring Bean, Logger

2. Factory Method
   - 객체 생성 위임
   - 예: 결제 시스템 (카카오페이, 네이버페이)

3. Builder
   - 복잡한 객체 단계별 생성
   - 예: Lombok @Builder

4. Strategy
   - 알고리즘 동적 교체
   - 예: 할인 정책

5. Observer
   - 상태 변화 알림
   - 예: 이벤트 리스너

실제 프로젝트에서는
여러 패턴을 조합해서 사용합니다."
```

**핵심**: GoF = 23개 패턴, 3가지 카테고리! 🎯

이제 GoF 패턴을 완벽하게 이해하셨네요! 🚀