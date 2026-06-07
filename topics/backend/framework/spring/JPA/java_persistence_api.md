# JPA (Java Persistence API) 완벽 가이드

## 🔍 JPA란?

JPA는 **Java Persistence API**의 줄임말로, 자바 플랫폼에서 관계형 데이터베이스와 객체 간의 매핑을 처리하는 **ORM(Object-Relational Mapping) 표준 명세**입니다.

### 핵심 개념

- **명세(Specification)**: JPA는 구현체가 아닌 표준 인터페이스
- **ORM**: 객체와 관계형 데이터베이스 간의 패러다임 불일치 해결
- **영속성 관리**: 객체의 생명주기를 관리하여 데이터베이스와 동기화

## 🏗️ JPA 아키텍처

### JPA 구현체들

- **Hibernate**: 가장 널리 사용되는 JPA 구현체
- **EclipseLink**: Eclipse 재단에서 개발
- **OpenJPA**: Apache 재단에서 개발

### JPA 동작 구조

```
Application ↔ JPA API ↔ JPA Provider (Hibernate) ↔ JDBC ↔ Database
```

## 📋 JPA 핵심 개념

### 1. Entity (엔티티)

데이터베이스 테이블과 매핑되는 자바 객체

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "username", nullable = false, length = 50)
    private String username;
    
    @Column(name = "email", unique = true)
    private String email;
    
    @Column(name = "created_at")
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    @UpdateTimestamp
    private LocalDateTime updatedAt;
    
    // 기본 생성자 (JPA 필수)
    protected User() {}
    
    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }
    
    // getters and setters
}
```

### 2. EntityManager (엔티티 매니저)

엔티티의 생명주기를 관리하는 핵심 인터페이스

```java
@Service
@Transactional
public class UserService {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    public User saveUser(User user) {
        entityManager.persist(user);  // 영속성 컨텍스트에 저장
        return user;
    }
    
    public User findUser(Long id) {
        return entityManager.find(User.class, id);  // 1차 캐시에서 조회
    }
    
    public User updateUser(Long id, String newUsername) {
        User user = entityManager.find(User.class, id);
        user.setUsername(newUsername);  // 변경 감지(Dirty Checking)
        return user;
    }
    
    public void deleteUser(Long id) {
        User user = entityManager.find(User.class, id);
        entityManager.remove(user);
    }
}
```

### 3. 영속성 컨텍스트 (Persistence Context)

엔티티를 영구 저장하는 환경으로, 1차 캐시 역할을 수행

```java
@Service
@Transactional
public class PersistenceContextExample {
    
    @PersistenceContext
    private EntityManager em;
    
    public void persistenceContextDemo() {
        // 1. 비영속 상태 (new/transient)
        User user = new User("john", "john@example.com");
        
        // 2. 영속 상태 (managed) - 1차 캐시에 저장
        em.persist(user);
        
        // 3. 같은 ID로 조회 시 1차 캐시에서 반환 (DB 조회 X)
        User foundUser = em.find(User.class, user.getId());
        System.out.println(user == foundUser); // true (동일성 보장)
        
        // 4. 변경 감지 (Dirty Checking)
        user.setUsername("john_updated"); // 별도 update 호출 없이 자동 반영
        
        // 5. 준영속 상태 (detached)
        em.detach(user);
        
        // 6. 삭제 상태 (removed)
        em.remove(user);
    }
}
```

## 🔗 연관관계 매핑

### 1. @ManyToOne (다대일)

```java
@Entity
public class Order {
    @Id
    @GeneratedValue
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
    
    private LocalDateTime orderDate;
    private BigDecimal totalAmount;
}
```

### 2. @OneToMany (일대다)

```java
@Entity
public class User {
    @Id
    @GeneratedValue
    private Long id;
    
    private String username;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Order> orders = new ArrayList<>();
    
    // 연관관계 편의 메서드
    public void addOrder(Order order) {
        orders.add(order);
        order.setUser(this);
    }
}
```

### 3. @ManyToMany (다대다)

```java
@Entity
public class User {
    @Id
    @GeneratedValue
    private Long id;
    
    @ManyToMany
    @JoinTable(
        name = "user_role",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles = new HashSet<>();
}

@Entity
public class Role {
    @Id
    @GeneratedValue
    private Long id;
    
    private String name;
    
    @ManyToMany(mappedBy = "roles")
    private Set<User> users = new HashSet<>();
}
```

## 📊 Spring Data JPA Repository

### 1. 기본 Repository 인터페이스

```java
public interface UserRepository extends JpaRepository<User, Long> {
    
    // 메서드 이름으로 쿼리 생성
    List<User> findByUsername(String username);
    List<User> findByUsernameAndEmail(String username, String email);
    List<User> findByUsernameContaining(String username);
    List<User> findByCreatedAtBetween(LocalDateTime start, LocalDateTime end);
    
    // 정렬과 페이징
    List<User> findByUsernameOrderByCreatedAtDesc(String username);
    Page<User> findByUsernameContaining(String username, Pageable pageable);
    
    // 존재 여부 확인
    boolean existsByEmail(String email);
    
    // 개수 조회
    long countByUsername(String username);
    
    // 삭제
    void deleteByUsername(String username);
}
```

### 2. @Query 어노테이션 활용

```java
public interface UserRepository extends JpaRepository<User, Long> {
    
    // JPQL 사용
    @Query("SELECT u FROM User u WHERE u.username = :username AND u.email = :email")
    Optional<User> findByUsernameAndEmail(@Param("username") String username, 
                                        @Param("email") String email);
    
    // Native SQL 사용
    @Query(value = "SELECT * FROM users WHERE created_at > :date", nativeQuery = true)
    List<User> findUsersCreatedAfter(@Param("date") LocalDateTime date);
    
    // DTO 프로젝션
    @Query("SELECT new com.example.dto.UserDto(u.id, u.username, u.email) FROM User u")
    List<UserDto> findAllUserDtos();
    
    // 업데이트 쿼리
    @Modifying
    @Query("UPDATE User u SET u.username = :username WHERE u.id = :id")
    int updateUsername(@Param("id") Long id, @Param("username") String username);
}
```

### 3. Specifications 활용 (동적 쿼리)

```java
public interface UserRepository extends JpaRepository<User, Long>, JpaSpecificationExecutor<User> {
}

@Service
public class UserService {
    
    public List<User> searchUsers(String username, String email, LocalDateTime fromDate) {
        Specification<User> spec = Specification.where(null);
        
        if (username != null) {
            spec = spec.and((root, query, cb) -> 
                cb.like(root.get("username"), "%" + username + "%"));
        }
        
        if (email != null) {
            spec = spec.and((root, query, cb) -> 
                cb.equal(root.get("email"), email));
        }
        
        if (fromDate != null) {
            spec = spec.and((root, query, cb) -> 
                cb.greaterThanOrEqualTo(root.get("createdAt"), fromDate));
        }
        
        return userRepository.findAll(spec);
    }
}
```

## ⚡ JPA 성능 최적화

### 1. N+1 문제 해결

#### 문제 상황

```java
// N+1 문제 발생 코드
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.EAGER) // 즉시 로딩
    private User user;
}

List<Order> orders = orderRepository.findAll(); // 1번의 쿼리
for (Order order : orders) {
    System.out.println(order.getUser().getUsername()); // N번의 추가 쿼리
}
```

#### 해결 방법 1: Fetch Join

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT o FROM Order o JOIN FETCH o.user")
    List<Order> findAllWithUser();
}
```

#### 해결 방법 2: @EntityGraph

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"user"})
    List<Order> findAll();
    
    @EntityGraph(attributePaths = {"user", "orderItems"})
    List<Order> findAllWithUserAndItems();
}
```

#### 해결 방법 3: @BatchSize

```java
@Entity
public class User {
    @OneToMany(mappedBy = "user")
    @BatchSize(size = 100) // 100개씩 배치로 조회
    private List<Order> orders;
}
```

### 2. 적절한 Fetch 전략

```java
@Entity
public class Order {
    // 지연 로딩 (기본값) - 필요할 때만 조회
    @ManyToOne(fetch = FetchType.LAZY)
    private User user;
    
    // 즉시 로딩 - 항상 함께 조회 (신중하게 사용)
    @OneToOne(fetch = FetchType.EAGER)
    private OrderDetail orderDetail;
}
```

### 3. 2차 캐시 활용

```java
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Category {
    @Id
    private Long id;
    private String name;
}

// application.yml 설정
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          region:
            factory_class: org.hibernate.cache.ehcache.EhCacheRegionFactory
```

## 🔧 트랜잭션 관리

### @Transactional 어노테이션

```java
@Service
@Transactional(readOnly = true) // 클래스 레벨: 기본적으로 읽기 전용
public class UserService {
    
    @Transactional // 메서드 레벨: 쓰기 가능
    public User createUser(String username, String email) {
        User user = new User(username, email);
        return userRepository.save(user);
    }
    
    @Transactional(rollbackFor = Exception.class)
    public void updateUserWithRollback(Long id, String username) {
        User user = userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException("User not found"));
        user.setUsername(username);
        
        // 예외 발생 시 롤백
        if (username.equals("invalid")) {
            throw new IllegalArgumentException("Invalid username");
        }
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void independentTransaction() {
        // 새로운 트랜잭션에서 실행
    }
}
```

## 🛠️ JPA 설정

### application.yml 설정

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: user
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
    
  jpa:
    hibernate:
      ddl-auto: validate  # create, create-drop, update, validate, none
    show-sql: true
    format-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        default_batch_fetch_size: 100
        jdbc:
          batch_size: 20
        order_inserts: true
        order_updates: true
        
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

## 🌟 기억해두면 좋은 영어 표현

| 한국어      | 영어                      |
|----------|-------------------------|
| 영속성 컨텍스트 | Persistence Context     |
| 영속 상태    | Managed State           |
| 준영속 상태   | Detached State          |
| 변경 감지    | Dirty Checking          |
| 지연 로딩    | Lazy Loading            |
| 즉시 로딩    | Eager Loading           |
| 연관관계 매핑  | Association Mapping     |
| 트랜잭션 전파  | Transaction Propagation |

## 🎯 영어로 질문하기

**한국어**: "JPA에서 영속성 컨텍스트란 무엇인가요?"
**영어**: "What is the Persistence Context in JPA?"

**한국어**: "N+1 문제를 어떻게 해결할 수 있나요?"
**영어**: "How can we solve the N+1 problem?"

**한국어**: "지연 로딩과 즉시 로딩의 차이점은 무엇인가요?"
**영어**: "What's the difference between lazy loading and eager loading?"

## 핵심 역량

1. **JPA 생명주기 이해**: Entity의 상태 변화와 영속성 컨텍스트 동작 원리
2. **연관관계 매핑**: 다양한 연관관계와 적절한 fetch 전략 선택
3. **성능 최적화**: N+1 문제 해결, 배치 처리, 캐시 활용
4. **트랜잭션 관리**: @Transactional의 다양한 옵션과 전파 속성

## 면접 단골 질문

- **영속성 컨텍스트의 역할과 1차 캐시의 장점**
- **N+1 문제가 발생하는 이유와 해결 방법**
- **지연 로딩 vs 즉시 로딩의 적절한 사용 시점**
- **JPA와 MyBatis의 장단점 비교**
- **트랜잭션 전파 속성의 종류와 차이점**
