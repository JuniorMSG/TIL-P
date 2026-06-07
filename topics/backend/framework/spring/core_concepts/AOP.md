# Spring AOP (Aspect-Oriented Programming)

> 관점 지향 프로그래밍. 여러 기능을 **가로지르는(cross-cutting)** 공통 관심사를 분리하는 프로그래밍 패러다임.

---

## 핵심 개념

### Cross-Cutting Concerns (횡단 관심사)

```
                    로깅   보안   트랜잭션   성능측정
                     │     │       │        │
UserService     ─────┼─────┼───────┼────────┼─────
OrderService    ─────┼─────┼───────┼────────┼─────
PaymentService  ─────┼─────┼───────┼────────┼─────
                     │     │       │        │
                  여러 서비스를 가로지르는 공통 관심사
```

→ 이걸 각 서비스마다 직접 구현하면 **코드 중복**, AOP로 분리하면 **한 곳에서 관리**

---

## AOP 용어

| 용어 | 설명 | 비유 |
|------|------|------|
| **Aspect** | 횡단 관심사를 모듈화한 것 | "로깅 담당 모듈" |
| **Advice** | 실제 실행되는 코드 (언제 실행할지) | "메서드 실행 전에 로그 찍기" |
| **Join Point** | Advice가 적용될 수 있는 지점 | "모든 메서드 호출 지점" |
| **Pointcut** | Join Point 중 실제 적용할 대상 선택 | "Service 클래스의 메서드만" |
| **Target** | AOP가 적용되는 실제 객체 | "UserService" |
| **Proxy** | AOP가 적용된 프록시 객체 | "UserService를 감싼 래퍼" |

---

## Advice 종류

```java
@Aspect
@Component
public class LoggingAspect {

    // 메서드 실행 전
    @Before("execution(* com.example.service.*.*(..))")
    public void beforeLog(JoinPoint jp) {
        log.info("호출: {}", jp.getSignature().getName());
    }

    // 메서드 실행 후 (정상 완료)
    @AfterReturning("execution(* com.example.service.*.*(..))")
    public void afterLog(JoinPoint jp) {
        log.info("완료: {}", jp.getSignature().getName());
    }

    // 예외 발생 시
    @AfterThrowing(value = "execution(* com.example.service.*.*(..))", throwing = "ex")
    public void errorLog(JoinPoint jp, Exception ex) {
        log.error("에러: {} - {}", jp.getSignature().getName(), ex.getMessage());
    }

    // 메서드 실행 전후 모두 (가장 강력)
    @Around("execution(* com.example.service.*.*(..))")
    public Object aroundLog(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = pjp.proceed();  // 실제 메서드 실행
        long elapsed = System.currentTimeMillis() - start;
        log.info("{} 실행시간: {}ms", pjp.getSignature().getName(), elapsed);
        return result;
    }
}
```

---

## 실무에서 흔한 AOP 활용

### 1. @Transactional (가장 대표적)

```java
@Transactional  // ← 이것 자체가 AOP!
public void createOrder(Order order) {
    orderRepository.save(order);
    paymentService.pay(order);
    // 예외 발생 시 자동 롤백 (AOP가 처리)
}
```

→ `@Transactional`은 프록시 패턴으로 메서드 전후에 트랜잭션 begin/commit/rollback을 처리

### 2. 실행 시간 측정

```java
@Around("@annotation(TimeTrace)")
public Object timeTrace(ProceedingJoinPoint pjp) throws Throwable {
    StopWatch sw = new StopWatch();
    sw.start();
    Object result = pjp.proceed();
    sw.stop();
    log.info("{}: {}ms", pjp.getSignature(), sw.getTotalTimeMillis());
    return result;
}
```

### 3. 권한 체크

```java
@Before("@annotation(RequireAdmin)")
public void checkAdmin() {
    if (!SecurityContext.isAdmin()) {
        throw new AccessDeniedException("관리자만 접근 가능");
    }
}
```

---

## AOP 동작 방식 (프록시)

```
[클라이언트] → [프록시 객체] → [실제 객체]
                  │
           AOP 로직 실행
           (트랜잭션, 로깅 등)
```

Spring AOP는 **프록시 패턴** 기반:
- JDK Dynamic Proxy: 인터페이스 기반
- CGLIB Proxy: 클래스 기반 (Spring Boot 기본)

### 주의: 내부 호출 시 프록시 우회

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder() {
        // ...
        this.sendNotification();  // ← 프록시를 타지 않음!
    }

    @Transactional(propagation = REQUIRES_NEW)
    public void sendNotification() {
        // 이 트랜잭션 설정이 무시됨
    }
}
```

→ `this.메서드()`는 프록시가 아닌 실제 객체를 호출하므로 AOP가 적용되지 않음
→ **해결**: 별도 클래스로 분리하거나, self-injection 사용

---

## 면접 포인트

- AOP는 **횡단 관심사**를 분리하는 프로그래밍 패러다임
- "여러 기능을 가로지르는" 공통 로직 (로깅, 트랜잭션, 보안)을 한 곳에서 관리
- **`@Transactional`이 대표적인 AOP** (프록시로 begin/commit/rollback 처리)
- Spring AOP는 **프록시 기반** → 같은 클래스 내부 호출 시 AOP 적용 안 됨
