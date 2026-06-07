# Persistence Context (영속성 컨텍스트) 완벽 가이드

## 🔍 Persistence Context란?

**Persistence Context(영속성 컨텍스트)**는 JPA의 핵심 개념으로, **엔티티를 영구 저장하는 환경**을 의미합니다. 데이터베이스와 애플리케이션 사이에서 엔티티의 생명주기를 관리하는 **1차 캐시
역할**을 수행합니다.

### 핵심 특징

- **엔티티 생명주기 관리**: 엔티티의 상태 변화를 추적
- **1차 캐시**: 메모리에 엔티티를 저장하여 성능 향상
- **동일성 보장**: 같은 ID의 엔티티는 항상 동일한 인스턴스 반환
- **변경 감지**: 엔티티의 변경사항을 자동으로 감지하여 DB에 반영

## 📊 엔티티 생명주기 (Entity Lifecycle)

### 4가지 상태

```java
@Service
@Transactional
public class EntityLifecycleExample {
    
    @PersistenceContext
    private EntityManager em;
    
    public void demonstrateEntityStates() {
        // 1. 비영속 상태 (New/Transient)
        User user = new User("john", "john@example.com");
        System.out.println("1. 비영속 상태: " + em.contains(user)); // false
        
        // 2. 영속 상태 (Managed)
        em.persist(user);
        System.out.println("2. 영속 상태: " + em.contains(user)); // true
        
        // 3. 준영속 상태 (Detached)
        em.detach(user);
        System.out.println("3. 준영속 상태: " + em.contains(user)); // false
        
        // 4. 삭제 상태 (Removed)
        User managedUser = em.find(User.class, user.getId());
        em.remove(managedUser);
        System.out.println("4. 삭제 상태: " + em.contains(managedUser)); // false
    }
}
```

### 상태별 특징

#### 1. 비영속 (New/Transient)

```java
// 객체만 생성된 상태, JPA와 전혀 관계없음
User user = new User("john", "john@example.com");
```

#### 2. 영속 (Managed)

```java
// 영속성 컨텍스트에 의해 관리되는 상태
em.persist(user);           // 새로운 엔티티를 영속 상태로 만듦
User foundUser = em.find(User.class, 1L); // DB에서 조회한 엔티티도 영속 상태
```

#### 3. 준영속 (Detached)

```java
em.detach(user);    // 특정 엔티티를 준영속 상태로 전환
em.clear();         // 영속성 컨텍스트를 완전히 초기화
em.close();         // 영속성 컨텍스트를 종료
```

#### 4. 삭제 (Removed)

```java
em.remove(user);    // 엔티티를 삭제 상태로 만듦
```

## 🏪 1차 캐시 (First Level Cache)

### 1차 캐시 동작 원리

```java
@Service
@Transactional
public class FirstLevelCacheDemo {
    
    @PersistenceContext
    private EntityManager em;
    
    public void cacheDemo() {
        System.out.println("=== 1차 캐시 데모 ===");
        
        // 첫 번째 조회: DB에서 조회 후 1차 캐시에 저장
        System.out.println("첫 번째 조회");
        User user1 = em.find(User.class, 1L);
        
        // 두 번째 조회: 1차 캐시에서 조회 (DB 쿼리 실행 안됨)
        System.out.println("두 번째 조회");
        User user2 = em.find(User.class, 1L);
        
        // 동일성 보장
        System.out.println("동일한 인스턴스인가? " + (user1 == user2)); // true
        System.out.println("equals 결과: " + user1.equals(user2)); // true
    }
}
```

### 1차 캐시의 구조

```
영속성 컨텍스트 (1차 캐시)
┌─────────────────────────────────┐
│  Key (ID)    │    Value (Entity) │
├─────────────────────────────────┤
│      1L      │    User@123      │
│      2L      │    User@456      │
│      3L      │    User@789      │
└─────────────────────────────────┘
```

## 🔍 변경 감지 (Dirty Checking)

### 자동 변경 감지 메커니즘

```java
@Service
@Transactional
public class DirtyCheckingExample {
    
    @PersistenceContext
    private EntityManager em;
    
    public void updateUser(Long userId, String newUsername) {
        // 1. 엔티티 조회 (영속 상태가 됨)
        User user = em.find(User.class, userId);
        
        // 2. 엔티티 수정 (별도의 update 메서드 호출 불필요)
        user.setUsername(newUsername);
        user.setEmail("new@example.com");
        
        // 3. 트랜잭션 커밋 시점에 자동으로 UPDATE 쿼리 실행
        // em.flush(); // 강제로 즉시 반영하고 싶다면
    }
}
```

### 스냅샷과 비교

```java
// JPA 내부 동작 과정
1. 엔티티 조회 시 → 스냅샷 저장
   Original: User{id=1, username="john", email="john@example.com"}

2. 엔티티 수정
   Current: User{id=1, username="john_updated", email="new@example.com"}

3. 트랜잭션 커밋 시 → 스냅샷과 현재 상태 비교
   변경 감지 → UPDATE 쿼리 자동 생성 및 실행
```

## 🔄 영속성 컨텍스트와 트랜잭션

### 트랜잭션 범위와 영속성 컨텍스트

```java
@Service
public class TransactionScopeExample {
    
    @PersistenceContext
    private EntityManager em;
    
    @Transactional
    public void transactionMethod() {
        // 트랜잭션 시작 → 영속성 컨텍스트 생성
        
        User user = new User("john", "john@example.com");
        em.persist(user); // 영속 상태
        
        user.setUsername("john_updated"); // 변경 감지
        
        // 트랜잭션 커밋 → 영속성 컨텍스트 플러시 → 영속성 컨텍스트 종료
    }
    
    // 트랜잭션 없는 메서드
    public void nonTransactionalMethod() {
        User user = em.find(User.class, 1L); // 조회 후 즉시 준영속 상태
        user.setUsername("updated"); // 변경 감지 안됨
    }
}
```

### OSIV (Open Session In View) 패턴

```java
// application.yml
spring:
  jpa:
    open-in-view: true  # 기본값 (View까지 영속성 컨텍스트 유지)

@Controller
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findUser(id); // Service에서 조회
        
        // View에서도 지연 로딩 가능 (OSIV 덕분)
        model.addAttribute("user", user);
        model.addAttribute("orders", user.getOrders()); // 지연 로딩 동작
        
        return "user-detail";
    }
}
```

## ⚡ 영속성 컨텍스트 관리 방법

### 1. flush() - 강제 동기화

```java
@Transactional
public void flushExample() {
    User user = new User("john", "john@example.com");
    em.persist(user);
    
    // 아직 DB에 INSERT 쿼리 실행 안됨
    
    em.flush(); // 강제로 DB에 동기화 (트랜잭션은 유지)
    
    // 이제 DB에서 조회 가능
    User foundUser = em.createQuery("SELECT u FROM User u WHERE u.username = 'john'", User.class)
                      .getSingleResult();
}
```

### 2. clear() - 영속성 컨텍스트 초기화

```java
@Transactional
public void clearExample() {
    User user1 = em.find(User.class, 1L); // 1차 캐시에 저장
    User user2 = em.find(User.class, 2L); // 1차 캐시에 저장
    
    em.clear(); // 영속성 컨텍스트 완전 초기화
    
    User user3 = em.find(User.class, 1L); // 다시 DB에서 조회
    System.out.println(user1 == user3); // false (다른 인스턴스)
}
```

### 3. detach() - 특정 엔티티만 분리

```java
@Transactional
public void detachExample() {
    User user = em.find(User.class, 1L); // 영속 상태
    
    user.setUsername("updated"); // 변경 감지 대상
    
    em.detach(user); // 준영속 상태로 전환
    
    user.setEmail("new@example.com"); // 변경 감지 안됨
    
    // 트랜잭션 커밋 시 username 변경사항만 DB에 반영됨
}
```

### 4. merge() - 준영속 엔티티 병합

```java
@Transactional
public User mergeExample(User detachedUser) {
    // detachedUser는 준영속 상태
    
    User managedUser = em.merge(detachedUser);
    
    // managedUser는 영속 상태
    // detachedUser는 여전히 준영속 상태
    
    return managedUser; // 영속 상태의 엔티티 반환
}
```

## 🔧 실무 활용 패턴

### 1. 배치 처리에서의 영속성 컨텍스트 관리

```java
@Service
@Transactional
public class BatchService {
    
    @PersistenceContext
    private EntityManager em;
    
    public void processBatchUsers(List<User> users) {
        int batchSize = 100;
        
        for (int i = 0; i < users.size(); i++) {
            User user = users.get(i);
            em.persist(user);
            
            // 배치 크기마다 플러시하고 클리어
            if (i % batchSize == 0) {
                em.flush();
                em.clear(); // 메모리 절약
            }
        }
    }
}
```

### 2. 읽기 전용 트랜잭션 최적화

```java
@Service
@Transactional(readOnly = true)
public class ReadOnlyService {
    
    @PersistenceContext
    private EntityManager em;
    
    public List<UserDto> findAllUserDtos() {
        // 읽기 전용이므로 변경 감지 스냅샷 생성 안함
        return em.createQuery("SELECT new UserDto(u.id, u.username) FROM User u", UserDto.class)
                .getResultList();
    }
}
```

### 3. 영속성 컨텍스트 생명주기 확인

```java
@Component
public class PersistenceContextLifecycleLogger {
    
    @EventListener
    public void handleTransactionBegin(TransactionBeginEvent event) {
        System.out.println("트랜잭션 시작 - 영속성 컨텍스트 생성");
    }
    
    @EventListener
    public void handleTransactionCommit(TransactionCommitEvent event) {
        System.out.println("트랜잭션 커밋 - 영속성 컨텍스트 플러시 및 종료");
    }
}
```

## 🌟 기억해두면 좋은 영어 표현

| 한국어      | 영어                  |
|----------|---------------------|
| 영속성 컨텍스트 | Persistence Context |
| 1차 캐시    | First Level Cache   |
| 변경 감지    | Dirty Checking      |
| 영속 상태    | Managed State       |
| 준영속 상태   | Detached State      |
| 비영속 상태   | Transient State     |
| 삭제 상태    | Removed State       |
| 동일성 보장   | Identity Guarantee  |
| 스냅샷      | Snapshot            |
| 플러시      | Flush               |

## 🎯 영어로 질문하기

**한국어**: "영속성 컨텍스트에서 1차 캐시는 어떻게 동작하나요?"
**영어**: "How does the first-level cache work in the persistence context?"

**한국어**: "변경 감지는 언제 발생하나요?"
**영어**: "When does dirty checking occur?"

**한국어**: "준영속 상태의 엔티티를 다시 영속 상태로 만들 수 있나요?"
**영어**: "Can we make a detached entity managed again?"