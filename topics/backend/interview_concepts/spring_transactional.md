---
created: 2026-05-19
updated: 2026-05-19
version: 1
understanding: -
---

# @Transactional 동작 원리

## ✅ 한 줄 정답
**Spring AOP 프록시**가 메서드를 감싸서, 호출 시점에 `PlatformTransactionManager`로 트랜잭션을 시작하고, 정상 종료 시 commit / `RuntimeException` 발생 시 rollback 한다.

---

## 1. 동작 흐름 (AOP 프록시 기반)

```
호출자 → [프록시 빈] → 실제 빈의 메서드
              │
              ├─ before:  txManager.getTransaction()  (BEGIN)
              ├─ 메서드 실행
              ├─ after (정상):    commit()
              └─ after (예외):    rollback()
```

- Spring 빈 등록 시 `@Transactional`이 붙으면 **CGLIB / JDK Dynamic Proxy**로 감싼 빈을 컨테이너에 등록
- 외부에서 그 빈을 주입받으면 **프록시 객체**를 받음 → 메서드 호출이 프록시를 거치며 트랜잭션 처리

---

## 2. 핵심 옵션

### `readOnly = true`
- **JPA**: flush mode = MANUAL → dirty checking을 위한 스냅샷 생성 안 함 → 메모리/성능 ↑
- **DB 드라이버**: read-only 힌트 전달 (DB마다 효과 다름)
- **Replication 환경**: replica(slave)로 라우팅 가능 (AbstractRoutingDataSource 패턴)

```java
@Transactional(readOnly = true)
public Order findById(Long id) { ... }   // 조회 전용
```

### `propagation` (전파)
| 값 | 동작 |
|---|---|
| **REQUIRED** (기본) | 기존 tx 있으면 참여, 없으면 새로 시작 |
| **REQUIRES_NEW** | 기존 tx suspend → 항상 새 tx 시작 (독립 commit/rollback) |
| **NESTED** | 같은 tx 안에서 savepoint 생성 (부분 rollback 가능) |
| **SUPPORTS** | tx 있으면 참여, 없으면 non-tx로 실행 |
| **MANDATORY** | tx 없으면 예외 |
| **NEVER** | tx 있으면 예외 |
| **NOT_SUPPORTED** | tx 있으면 suspend, non-tx로 실행 |

### `isolation` (격리 수준)
- 기본값: **DB 기본값** 사용 (MySQL=REPEATABLE_READ, Postgres=READ_COMMITTED)
- 옵션: READ_UNCOMMITTED / READ_COMMITTED / REPEATABLE_READ / SERIALIZABLE

### `rollbackFor` / `noRollbackFor`
- **기본 정책**: `RuntimeException` + `Error`만 rollback
- **checked exception**은 commit됨 (놓치기 쉬움!)
- 명시 필요:
```java
@Transactional(rollbackFor = Exception.class)  // checked까지 rollback
```

### `timeout` / `isolation`
- timeout 지정 시 SQL 실행 대기시간 제한 (드라이버 지원 필요)

---

## 3. 자주 놓치는 함정 (면접 단골)

### 3.1 self-invocation (같은 클래스 내부 호출)
```java
@Service
class OrderService {
    public void outer() {
        this.inner();   // ❌ 프록시 안 거침 → @Transactional 무시!
    }

    @Transactional
    public void inner() { ... }
}
```
- **이유**: `this`는 실제 객체 참조 → 프록시 경유 X
- **해결**: 자기 자신을 빈으로 주입받거나, 별도 빈으로 분리

### 3.2 private / final 메서드
- CGLIB 프록시는 상속 기반 → `final` / `private`는 오버라이드 불가
- → @Transactional 무시됨

### 3.3 checked exception은 rollback 안 됨
```java
@Transactional
public void run() throws IOException {
    throw new IOException("…");   // ❌ commit됨!
}
```

### 3.4 try-catch로 예외 삼키기
```java
@Transactional
public void run() {
    try { riskyCall(); }
    catch (Exception e) { log.error("…", e); }   // ❌ rollback 안 됨
}
```

### 3.5 같은 tx에서 발생한 예외 잡아도 rollback-only 마킹됨
- `REQUIRED`로 참여한 inner에서 예외 → outer가 try-catch 해도 commit 시점에 `UnexpectedRollbackException`

---

## 4. 실무 활용 포인트

### 4.1 조회 메서드는 무조건 `readOnly = true`
- MSG 회사 코드리뷰 빈출 패턴 (readOnly 누락 → 습관화 필요)
- 클래스 레벨에 `@Transactional(readOnly = true)` 박고, 쓰기 메서드만 `@Transactional` 오버라이드하는 패턴 권장

```java
@Service
@Transactional(readOnly = true)
class OrderService {
    public Order findById(Long id) { ... }       // readOnly 적용

    @Transactional                                // 오버라이드
    public void create(Order order) { ... }
}
```

### 4.2 외부 API 호출 / 메시지 발행은 tx 밖에서
- tx 안에서 외부 호출하면 commit 지연 → 커넥션 점유 길어짐 → 풀 고갈 위험
- 해결: `TransactionalEventListener(phase = AFTER_COMMIT)` 또는 outbox 패턴

### 4.3 독립 commit이 필요하면 REQUIRES_NEW
- 로그 기록, 감사 이력처럼 메인 tx 결과와 무관하게 남겨야 할 때

### 4.4 트랜잭션 매니저 여러 개일 때 명시
- 다중 DataSource 환경에서 `@Transactional("orderTxManager")` 처럼 명시

---

## 5. 예상 꼬리 질문

| Q | A 요약 |
|---|---|
| 왜 AOP 프록시인가? | 비즈니스 코드에 tx 로직 분리 (관심사 분리). 메서드 진입/종료 hook 필요 |
| JDK Proxy vs CGLIB 차이? | JDK=인터페이스 기반, CGLIB=상속 기반. Spring Boot 2.x+는 CGLIB 기본 |
| readOnly=true가 정확히 뭘 하나? | JPA: flush 생략 + 스냅샷 생략. JDBC: 드라이버 힌트. Replica 라우팅 키 |
| readOnly=true에서 insert/update 하면? | JPA는 flush 안 함 → 변경 무시. JDBC는 드라이버에 따라 다름 (MySQL은 막지 않음) |
| 격리 수준 올리면 비용은? | 락 범위 ↑ → 동시성 ↓. SERIALIZABLE은 거의 쓰지 않음 |
| @Transactional 없는 메서드에서 JPA save 하면? | 자동 commit. dirty checking 안 일어남 (영속성 컨텍스트 종료) |

---

## 참고
- Spring 공식: https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html
- "토비의 스프링 3.1" 6장 AOP
- MSG 회사 코드리뷰 패턴: readOnly 누락 → 습관화 필요 (개선 중인 패턴 #1)

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-05-19 | - | 작성 직후 — 다음 대화에서 평가 |
