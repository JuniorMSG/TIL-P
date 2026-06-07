# 자바의 강한결합(Tight Coupling)과 느슨한 결합(Loose Coupling)

## 강한결합(Tight Coupling)

강한결합은 클래스들이 서로 직접적으로 의존하는 관계를 말합니다.

### 특징

- 한 클래스가 다른 클래스를 직접 참조
- 변경에 취약함
- 재사용성이 낮음
- 유지보수가 어려움

### 예시 코드

```java
public class OrderService {
    private MySQLDatabase database = new MySQLDatabase(); // 직접 인스턴스 생성
    
    public void createOrder(Order order) {
        database.save(order); // 특정 구현에 직접 의존
    }
}
```

## 느슨한결합(Loose Coupling)

느슨한결합은 클래스들이 인터페이스나 추상클래스를 통해 간접적으로 의존하는 관계를 말합니다.

### 특징

- 인터페이스나 추상클래스를 통한 의존
- 변경에 유연함
- 재사용성이 높음
- 유지보수가 용이함
- 테스트가 쉬움

### 예시 코드

```java
public interface Database {
    void save(Order order);
}

public class MySQLDatabase implements Database {
    @Override
    public void save(Order order) {
        // MySQL specific implementation
    }
}

public class OrderService {
    private Database database; // 인터페이스를 통한 의존
    
    public OrderService(Database database) { // 의존성 주입
        this.database = database;
    }
    
    public void createOrder(Order order) {
        database.save(order);
    }
}
```

## 느슨한결합을 구현하는 방법

1. **인터페이스 사용**

- 구체적인 구현 대신 인터페이스를 통해 의존성 정의

2. **의존성 주입(Dependency Injection)**

- 생성자 주입
- 세터 주입
- 필드 주입

3. **팩토리 패턴**

- 객체 생성을 캡슐화하여 결합도를 낮춤

4. **스프링 프레임워크 활용**

- IoC (Inversion of Control)
- DI (Dependency Injection)

## 장점 비교

| 특징      | 강한결합 | 느슨한결합    |
|---------|------|----------|
| 유연성     | 낮음   | 높음       |
| 재사용성    | 낮음   | 높음       |
| 테스트 용이성 | 어려움  | 쉬움       |
| 유지보수성   | 어려움  | 쉬움       |
| 구현 복잡도  | 단순   | 상대적으로 복잡 |

## 실무에서 느슨한결합을 사용하는 예시

```java
// 결제 시스템 예시
public interface PaymentGateway {
    boolean processPayment(Payment payment);
}

public class StripePaymentGateway implements PaymentGateway {
    @Override
    public boolean processPayment(Payment payment) {
        // Stripe 결제 처리 로직
        return true;
    }
}

public class PayPalPaymentGateway implements PaymentGateway {
    @Override
    public boolean processPayment(Payment payment) {
        // PayPal 결제 처리 로직
        return true;
    }
}

@Service
public class PaymentService {
    private final PaymentGateway paymentGateway;
    
    public PaymentService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }
    
    public boolean makePayment(Payment payment) {
        return paymentGateway.processPayment(payment);
    }
}
```

## 기억해두면 좋은 영어 표현

- "This class is tightly coupled with..." (이 클래스는 ...와 강하게 결합되어 있다)
- "We need to decouple these components" (이 컴포넌트들의 결합도를 낮출 필요가 있다)
- "Let's implement loose coupling using interfaces" (인터페이스를 사용해서 느슨한 결합을 구현하자)
- "Dependency injection helps achieve loose coupling" (의존성 주입은 느슨한 결합을 달성하는데 도움이 된다)

## 영어로 질문하는 방법

- "What are the differences between tight coupling and loose coupling in Java?"
- "How can I implement loose coupling in my Java application?"
- "What are the best practices for reducing coupling in Java code?"
- "Can you explain dependency injection and how it helps with loose coupling?"

## 이직에 도움되는 정보

1. 면접에서 자주 나오는 질문이므로 예제 코드와 함께 설명할 수 있도록 준비
2. 실제 프로젝트에서 느슨한결합을 구현한 경험을 구체적으로 설명할 수 있어야 함
3. 스프링 프레임워크의 DI 컨테이너 동작 방식 이해가 중요
4. 디자인 패턴과 연계하여 설명할 수 있으면 더욱 좋음
5. 테스트 용이성과 연관지어 설명하면 가산점