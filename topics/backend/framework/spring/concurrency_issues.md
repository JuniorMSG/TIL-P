---
created: 2026-01-15
updated: 2026-02-11
version: 2
understanding: 65%
---

스프링(Spring)에서 API가 동시에 호출될 경우 동시성 이슈가 발생할 수 있습니다.
이러한 동시성 문제는 주로 **공유 자원**(Shared Resource)을 여러 쓰레드가 동시에 접근하거나 수정할 때 발생합니다.

---

## 1. **Synchronized 키워드 사용** (자동락 — JVM이 제어)
`Synchronized` 키워드를 사용하여 메서드나 특정 블록을 동기화하면, 한 번에 하나의 쓰레드만 접근할 수 있도록 제한할 수 있습니다.

```java
public synchronized void updateSharedResource() {
    // 공유 자원을 수정하는 코드
}

// 블록 방식
synchronized (this) {
    // 블록 벗어나면 자동 해제 (예외 터져도)
}
```

**장점**: 간단히 구현 가능, 블록 벗어나면 자동 해제
**단점**: 성능 저하 가능성, 유연성 없음 (잠금 시도 후 포기 불가)

---

## 2. **ReentrantLock 사용** (수동락 — 개발자가 제어)
Java의 `java.util.concurrent.locks.ReentrantLock` 클래스를 사용하여 동기화를 처리할 수 있습니다. `ReentrantLock`은 `synchronized`보다 더 세밀한 제어가 가능합니다.

```java
import java.util.concurrent.locks.ReentrantLock;

public class SharedResource {
    private final ReentrantLock lock = new ReentrantLock();

    public void updateResource() {
        lock.lock();
        try {
            // 공유 자원을 수정하는 코드
        } finally {
            lock.unlock();  // 반드시 finally에서 해제 (안 하면 데드락)
        }
    }
}
```

**장점**: 유연한 동기화 제어 가능 (`tryLock()`, `lockInterruptibly()`, `Condition`)
**단점**: 코드 복잡도 증가, unlock 누락 시 데드락

---

## synchronized vs ReentrantLock 핵심 정리

> **본질: 자동이냐 수동이냐, 즉 제어권이 누구한테 있느냐의 차이**

| 구분 | synchronized (자동) | ReentrantLock (수동) |
|------|-------------------|---------------------|
| 제어 주체 | JVM | 개발자 |
| 해제 | 자동 (블록/메서드 벗어나면) | 수동 (`unlock()` 필수) |
| 잠금 시도 후 포기 | 불가 | `tryLock()` 가능 |
| 인터럽트 대기 | 불가 | `lockInterruptibly()` 가능 |
| DB 비유 | `SELECT FOR UPDATE` | `SELECT FOR UPDATE NOWAIT` |

같은 패턴이 반복된다:

| | 자동 (편하지만 제어권 없음) | 수동 (번거롭지만 세밀한 제어) |
|---|---|---|
| 메모리 관리 | Java GC | C malloc/free |
| 락 | synchronized | ReentrantLock |

**결론**: 단순하면 `synchronized`, 타임아웃이나 조건부 잠금이 필요하면 `ReentrantLock`

---

## 3. **@Transactional + 데이터베이스 잠금**
Spring에서 `@Transactional`을 사용하여 데이터베이스 트랜잭션을 관리하고, **낙관적 락(Optimistic Lock)** 또는 **비관적 락(Pessimistic Lock)** 을 사용하여 동시성 문제를 해결할 수 있습니다.

### 3.1 낙관적 락 (Optimistic Lock)
낙관적 락은 일반적으로 **버전 번호**를 사용하여 충돌을 감지합니다. JPA에서는 `@Version` 어노테이션으로 쉽게 구현할 수 있습니다.

```java
@Entity
public class Resource {
    @Id
    private Long id;

    @Version
    private Integer version;

    // 기타 필드 및 메서드
}
```

**장점**: 충돌이 적은 경우 성능이 좋음  
**단점**: 충돌이 많을 경우 재시도가 필요하여 성능 저하 가능

---

### 3.2 비관적 락 (Pessimistic Lock)
비관적 락은 데이터베이스 레벨에서 **잠금(Lock)**을 걸어 다른 트랜잭션이 해당 데이터를 수정하지 못하도록 합니다.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT r FROM Resource r WHERE r.id = :id")
Resource findByIdForUpdate(@Param("id") Long id);
```

**장점**: 충돌이 많은 경우 안전  
**단점**: 성능 저하 가능성 (잠금 유지 시간 증가)

---

## 4. **ConcurrentHashMap 또는 Thread-safe Collections 사용**
공유 자원이 컬렉션 타입이라면, `ConcurrentHashMap`과 같은 Thread-safe 컬렉션을 사용하여 동시성 문제를 방지할 수 있습니다.

```java
import java.util.concurrent.ConcurrentHashMap;

public class ThreadSafeExample {
    private final ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();

    public void updateMap(String key, String value) {
        map.put(key, value);
    }
}
```

**장점**: 구현이 간단하고 성능이 좋음  
**단점**: 특정 상황에서는 동기화가 완벽하지 않을 수 있음

---

## 5. **@Async와 비동기 처리**
Spring의 `@Async`를 사용하여 비동기 작업으로 분리하면, 동시성 문제를 완화할 수 있습니다. 하지만 이 방법은 동시성 문제를 직접 해결하기보다는 작업을 분리하여 부하를 줄이는 데 유용합니다.

```java
@Service
public class AsyncService {

    @Async
    public void processTask() {
        // 비동기 처리 로직
    }
}
```

**장점**: 성능 최적화  
**단점**: 공유 자원이 여전히 있다면 동시성 문제가 발생할 수 있음

---

## 6. **Atomic 클래스 사용**
Java의 `java.util.concurrent.atomic` 패키지를 사용하여 원자적 연산을 수행할 수 있습니다. 예를 들어, `AtomicInteger`를 사용하여 스레드 안전한 연산을 수행할 수 있습니다.

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicExample {
    private final AtomicInteger counter = new AtomicInteger();

    public void increment() {
        counter.incrementAndGet();
    }
}
```

**장점**: 간단하고 성능이 좋음  
**단점**: 복잡한 로직에는 적합하지 않음

---

## 7. **Redis 또는 분산 락 사용**
분산 환경에서 동시성 문제를 해결하려면 Redis와 같은 도구를 사용하여 **분산 락**을 구현할 수 있습니다. Spring에서는 `Redisson` 라이브러리를 사용하여 쉽게 구현 가능합니다.

```java
import org.redisson.api.RedissonClient;
import org.redisson.api.RLock;

@Service
public class DistributedLockService {

    private final RedissonClient redissonClient;

    public DistributedLockService(RedissonClient redissonClient) {
        this.redissonClient = redissonClient;
    }

    public void executeWithLock(String lockKey) {
        RLock lock = redissonClient.getLock(lockKey);
        lock.lock();
        try {
            // 공유 자원 처리 로직
        } finally {
            lock.unlock();
        }
    }
}
```

**장점**: 분산 환경에서 효과적  
**단점**: 추가적인 설정 필요

---

## 8. **Spring Batch 또는 Queue 사용**
API 호출이 많고, 하나의 작업에 대해 순차적으로 처리해야 한다면 **Spring Batch** 또는 **Message Queue(Kafka, RabbitMQ 등)**를 사용하여 작업을 비동기적으로 처리할 수 있습니다.

---

## 요약
- 단일 서버 환경: `Synchronized`, `ReentrantLock`, `ConcurrentHashMap`, `@Transactional`로 해결 가능
- 분산 환경: Redis 분산 락, 메시지 큐 사용
- 데이터베이스 연동: 낙관적/비관적 락 사용

---

### 기억해두면 좋은 영어 표현
- "Concurrency issues occur when multiple threads access shared resources simultaneously."
- "To prevent concurrency issues, synchronized blocks or locks can be used."
- "Optimistic locking detects conflicts, while pessimistic locking prevents them."

---

### 질문을 영어로 표현하면?
"How can I prevent concurrency issues when multiple API calls are made simultaneously in a Spring application?"

---

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-02-11 | 65% | synchronized를 "비관적 락"으로 연결한 직관 좋음. "자동 vs 수동, 제어권의 차이"로 본질 정리. C malloc/free 비유까지 확장. 다만 tryLock(), Condition 등 세부 API 사용 경험 없고, 실무에서 동시성 이슈를 직접 디버깅한 경험은 아직 없는 듯 |