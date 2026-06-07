# QueryDSL 완벽 가이드

## 🔍 QueryDSL이란?

**QueryDSL**은 **타입 안전한 쿼리를 작성**할 수 있게 해주는 프레임워크입니다. SQL, JPQL, MongoDB 등 다양한 백엔드를 지원하며, 자바 코드로 쿼리를 작성하여 **컴파일 타임에 쿼리 오류를
검증**할 수 있습니다.

### 핵심 특징

- **타입 안전성**: 컴파일 타임에 쿼리 검증
- **IDE 지원**: 자동완성, 리팩토링, 문법 검사
- **동적 쿼리**: 조건에 따른 쿼리 생성이 용이
- **가독성**: SQL과 유사한 직관적인 문법
- **코드 재사용**: 쿼리 로직을 메서드로 분리 가능

## 🛠️ QueryDSL 설정

### 1. Gradle 설정 (Spring Boot 3.x)

```gradle
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    implementation 'com.querydsl:querydsl-apt:5.0.0:jakarta'
    
    annotationProcessor 'com.querydsl:querydsl-apt:5.0.0:jakarta'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
}

// Q클래스 생성 경로 설정
def querydslDir = "$buildDir/generated/querydsl"

sourceSets {
    main.java.srcDirs += [querydslDir]
}

tasks.withType(JavaCompile) {
    options.getGeneratedSourceOutputDirectory().set(file(querydslDir))
}

clean.doLast {
    file(querydslDir).deleteDir()
}
```

### 2. Maven 설정

```xml

<dependencies>
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-jpa</artifactId>
        <version>5.0.0</version>
        <classifier>jakarta</classifier>
    </dependency>
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-apt</artifactId>
        <version>5.0.0</version>
        <classifier>jakarta</classifier>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
<plugins>
    <plugin>
        <groupId>com.mysema.maven</groupId>
        <artifactId>apt-maven-plugin</artifactId>
        <version>1.1.3</version>
        <executions>
            <execution>
                <goals>
                    <goal>process</goal>
                </goals>
                <configuration>
                    <outputDirectory>target/generated-sources/java</outputDirectory>
                    <processor>com.querydsl.apt.jpa.JPAAnnotationProcessor</processor>
                </configuration>
            </execution>
        </executions>
    </plugin>
</plugins>
</build>
```

### 3. QueryDSL Configuration

```java
@Configuration
public class QueryDslConfig {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Bean
    public JPAQueryFactory jpaQueryFactory() {
        return new JPAQueryFactory(entityManager);
    }
}
```

## 📋 Q클래스 생성

### Entity 정의

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "username")
    private String username;
    
    @Column(name = "email")
    private String email;
    
    @Column(name = "age")
    private Integer age;
    
    @Enumerated(EnumType.STRING)
    private UserStatus status;
    
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    // getters and setters
}

public enum UserStatus {
    ACTIVE, INACTIVE, SUSPENDED
}
```

### 자동 생성되는 Q클래스

```java
// QUser.java (자동 생성)
@Generated("com.querydsl.codegen.EntitySerializer")
public class QUser extends EntityPathBase<User> {
    
    public static final QUser user = new QUser("user");
    
    public final NumberPath<Long> id = createNumber("id", Long.class);
    public final StringPath username = createString("username");
    public final StringPath email = createString("email");
    public final NumberPath<Integer> age = createNumber("age", Integer.class);
    public final EnumPath<UserStatus> status = createEnum("status", UserStatus.class);
    public final DateTimePath<LocalDateTime> createdAt = createDateTime("createdAt", LocalDateTime.class);
    
    // 생성자 등...
}
```

## 🔧 기본 사용법

### 1. Repository 구현

```java
@Repository
@Transactional(readOnly = true)
public class UserRepositoryImpl {
    
    private final JPAQueryFactory queryFactory;
    
    public UserRepositoryImpl(JPAQueryFactory queryFactory) {
        this.queryFactory = queryFactory;
    }
    
    // 기본 조회
    public List<User> findAllUsers() {
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(user)
            .fetch();
    }
    
    // 조건부 조회
    public List<User> findUsersByStatus(UserStatus status) {
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(user)
            .where(user.status.eq(status))
            .fetch();
    }
    
    // 복합 조건 조회
    public List<User> findUsersByCondition(String username, Integer minAge) {
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(user)
            .where(
                user.username.containsIgnoreCase(username),
                user.age.goe(minAge)
            )
            .orderBy(user.createdAt.desc())
            .fetch();
    }
}
```

### 2. 다양한 조회 메서드

```java
public class QueryDslExamples {
    
    private final JPAQueryFactory queryFactory;
    
    // 단건 조회
    public User findUserById(Long id) {
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(user)
            .where(user.id.eq(id))
            .fetchOne(); // 단건 조회, 결과가 없으면 null
    }
    
    // 첫 번째 결과만 조회
    public User findFirstUser() {
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(user)
            .orderBy(user.createdAt.asc())
            .fetchFirst(); // limit(1).fetchOne()과 동일
    }
    
    // 결과 개수 조회
    public long countUsers() {
        QUser user = QUser.user;
        
        return queryFactory
            .select(user.count())
            .from(user)
            .fetchOne();
    }
    
    // 존재 여부 확인
    public boolean existsUser(String username) {
        QUser user = QUser.user;
        
        Integer result = queryFactory
            .selectOne()
            .from(user)
            .where(user.username.eq(username))
            .fetchFirst();
            
        return result != null;
    }
}
```

## 🔍 동적 쿼리 작성

### 1. BooleanBuilder 사용

```java
public List<User> searchUsers(UserSearchCondition condition) {
    QUser user = QUser.user;
    
    BooleanBuilder builder = new BooleanBuilder();
    
    if (hasText(condition.getUsername())) {
        builder.and(user.username.contains(condition.getUsername()));
    }
    
    if (hasText(condition.getEmail())) {
        builder.and(user.email.contains(condition.getEmail()));
    }
    
    if (condition.getAgeFrom() != null) {
        builder.and(user.age.goe(condition.getAgeFrom()));
    }
    
    if (condition.getAgeTo() != null) {
        builder.and(user.age.loe(condition.getAgeTo()));
    }
    
    if (condition.getStatus() != null) {
        builder.and(user.status.eq(condition.getStatus()));
    }
    
    return queryFactory
        .selectFrom(user)
        .where(builder)
        .orderBy(user.createdAt.desc())
        .fetch();
}
```

### 2. BooleanExpression 사용 (권장)

```java
public List<User> searchUsersWithExpression(UserSearchCondition condition) {
    QUser user = QUser.user;
    
    return queryFactory
        .selectFrom(user)
        .where(
            usernameContains(condition.getUsername()),
            emailContains(condition.getEmail()),
            ageBetween(condition.getAgeFrom(), condition.getAgeTo()),
            statusEq(condition.getStatus())
        )
        .orderBy(user.createdAt.desc())
        .fetch();
}

// 재사용 가능한 조건 메서드들
private BooleanExpression usernameContains(String username) {
    return hasText(username) ? QUser.user.username.contains(username) : null;
}

private BooleanExpression emailContains(String email) {
    return hasText(email) ? QUser.user.email.contains(email) : null;
}

private BooleanExpression ageBetween(Integer ageFrom, Integer ageTo) {
    if (ageFrom != null && ageTo != null) {
        return QUser.user.age.between(ageFrom, ageTo);
    } else if (ageFrom != null) {
        return QUser.user.age.goe(ageFrom);
    } else if (ageTo != null) {
        return QUser.user.age.loe(ageTo);
    }
    return null;
}

private BooleanExpression statusEq(UserStatus status) {
    return status != null ? QUser.user.status.eq(status) : null;
}
```

## 🔗 조인 쿼리

### Entity 관계 설정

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
    private OrderStatus status;
}

@Entity
public class OrderItem {
    @Id
    @GeneratedValue
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;
    
    private String productName;
    private Integer quantity;
    private BigDecimal price;
}
```

### 다양한 조인 방법

```java
public class JoinQueryExamples {
    
    private final JPAQueryFactory queryFactory;
    
    // 내부 조인
    public List<Order> findOrdersWithUser() {
        QOrder order = QOrder.order;
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(order)
            .join(order.user, user)
            .where(user.status.eq(UserStatus.ACTIVE))
            .fetch();
    }
    
    // 페치 조인 (N+1 문제 해결)
    public List<Order> findOrdersWithUserFetchJoin() {
        QOrder order = QOrder.order;
        QUser user = QUser.user;
        
        return queryFactory
            .selectFrom(order)
            .join(order.user, user).fetchJoin()
            .fetch();
    }
    
    // 외부 조인
    public List<User> findUsersWithOrders() {
        QUser user = QUser.user;
        QOrder order = QOrder.order;
        
        return queryFactory
            .selectFrom(user)
            .leftJoin(user.orders, order)
            .fetch();
    }
    
    // 세타 조인 (연관관계 없는 테이블 조인)
    public List<User> findUsersByOrderAmount(BigDecimal amount) {
        QUser user = QUser.user;
        QOrder order = QOrder.order;
        
        return queryFactory
            .select(user)
            .from(user, order)
            .where(
                user.id.eq(order.user.id),
                order.totalAmount.gt(amount)
            )
            .fetch();
    }
}
```

## 📊 프로젝션과 DTO 조회

### 1. Projections.constructor 사용

```java
@Data
@AllArgsConstructor
public class UserDto {
    private Long id;
    private String username;
    private String email;
    private Integer age;
}

public List<UserDto> findUserDtos() {
    QUser user = QUser.user;
    
    return queryFactory
        .select(Projections.constructor(UserDto.class,
            user.id,
            user.username,
            user.email,
            user.age
        ))
        .from(user)
        .fetch();
}
```

### 2. Projections.fields 사용

```java
public List<UserDto> findUserDtosWithFields() {
    QUser user = QUser.user;
    
    return queryFactory
        .select(Projections.fields(UserDto.class,
            user.id,
            user.username,
            user.email,
            user.age
        ))
        .from(user)
        .fetch();
}
```

### 3. Projections.bean 사용

```java
public List<UserDto> findUserDtosWithBean() {
    QUser user = QUser.user;
    
    return queryFactory
        .select(Projections.bean(UserDto.class,
            user.id,
            user.username,
            user.email,
            user.age
        ))
        .from(user)
        .fetch();
}
```

### 4. @QueryProjection 사용 (권장)

```java
@Data
public class UserDto {
    private Long id;
    private String username;
    private String email;
    private Integer age;
    
    @QueryProjection
    public UserDto(Long id, String username, String email, Integer age) {
        this.id = id;
        this.username = username;
        this.email = email;
        this.age = age;
    }
}

// 컴파일 후 QUserDto 생성됨
public List<UserDto> findUserDtosWithQueryProjection() {
    QUser user = QUser.user;
    
    return queryFactory
        .select(new QUserDto(
            user.id,
            user.username,
            user.email,
            user.age
        ))
        .from(user)
        .fetch();
}
```

## 📈 집계 쿼리

### 기본 집계 함수

```java
public class AggregationExamples {
    
    private final JPAQueryFactory queryFactory;
    
    // 기본 통계
    public UserStatistics getUserStatistics() {
        QUser user = QUser.user;
        
        return queryFactory
            .select(Projections.constructor(UserStatistics.class,
                user.count(),           // 총 사용자 수
                user.age.avg(),         // 평균 나이
                user.age.min(),         // 최소 나이
                user.age.max(),         // 최대 나이
                user.age.sum()          // 나이 합계
            ))
            .from(user)
            .where(user.status.eq(UserStatus.ACTIVE))
            .fetchOne();
    }
    
    // 그룹별 집계
    public List<StatusCount> countByStatus() {
        QUser user = QUser.user;
        
        return queryFactory
            .select(Projections.constructor(StatusCount.class,
                user.status,
                user.count()
            ))
            .from(user)
            .groupBy(user.status)
            .fetch();
    }
    
    // Having 절 사용
    public List<AgeGroup> findAgeGroupsWithMinCount(long minCount) {
        QUser user = QUser.user;
        
        return queryFactory
            .select(Projections.constructor(AgeGroup.class,
                user.age.divide(10).multiply(10).as("ageGroup"),
                user.count()
            ))
            .from(user)
            .groupBy(user.age.divide(10))
            .having(user.count().gt(minCount))
            .fetch();
    }
}
```

## 📄 페이징 처리

### 1. 기본 페이징

```java
public Page<User> findUsersWithPaging(Pageable pageable) {
    QUser user = QUser.user;
    
    List<User> content = queryFactory
        .selectFrom(user)
        .orderBy(user.createdAt.desc())
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();
    
    long total = queryFactory
        .select(user.count())
        .from(user)
        .fetchOne();
    
    return new PageImpl<>(content, pageable, total);
}
```

### 2. 조건부 페이징 (최적화)

```java
public Page<User> findUsersWithConditionPaging(UserSearchCondition condition, Pageable pageable) {
    QUser user = QUser.user;
    
    List<User> content = queryFactory
        .selectFrom(user)
        .where(
            usernameContains(condition.getUsername()),
            statusEq(condition.getStatus())
        )
        .orderBy(user.createdAt.desc())
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();
    
    // count 쿼리 최적화
    JPAQuery<Long> countQuery = queryFactory
        .select(user.count())
        .from(user)
        .where(
            usernameContains(condition.getUsername()),
            statusEq(condition.getStatus())
        );
    
    return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
}
```

## 🔄 서브쿼리

### 다양한 서브쿼리 패턴

```java
public class SubQueryExamples {
    
    private final JPAQueryFactory queryFactory;
    
    // WHERE 절 서브쿼리
    public List<User> findUsersWithMaxAge() {
        QUser user = QUser.user;
        QUser subUser = new QUser("subUser");
        
        return queryFactory
            .selectFrom(user)
            .where(user.age.eq(
                JPAExpressions
                    .select(subUser.age.max())
                    .from(subUser)
            ))
            .fetch();
    }
    
    // EXISTS 서브쿼리
    public List<User> findUsersWithOrders() {
        QUser user = QUser.user;
        QOrder order = QOrder.order;
        
        return queryFactory
            .selectFrom(user)
            .where(JPAExpressions
                .selectOne()
                .from(order)
                .where(order.user.eq(user))
                .exists()
            )
            .fetch();
    }
    
    // IN 서브쿼리
    public List<User> findActiveUsersWithRecentOrders() {
        QUser user = QUser.user;
        QOrder order = QOrder.order;
        
        return queryFactory
            .selectFrom(user)
            .where(user.id.in(
                JPAExpressions
                    .select(order.user.id)
                    .from(order)
                    .where(order.orderDate.after(LocalDateTime.now().minusDays(30)))
            ))
            .fetch();
    }
}
```

## ⚡ 성능 최적화 팁

### 1. 배치 처리

```java
@Transactional
public void updateUserStatusBatch(List<Long> userIds, UserStatus newStatus) {
    QUser user = QUser.user;
    
    queryFactory
        .update(user)
        .set(user.status, newStatus)
        .where(user.id.in(userIds))
        .execute();
}
```

### 2. 벌크 삭제

```java
@Transactional
public long deleteInactiveUsers() {
    QUser user = QUser.user;
    
    return queryFactory
        .delete(user)
        .where(
            user.status.eq(UserStatus.INACTIVE),
            user.createdAt.before(LocalDateTime.now().minusYears(1))
        )
        .execute();
}
```

### 3. 인덱스 활용을 위한 쿼리 최적화

```java
// 인덱스를 활용한 범위 검색
public List<User> findUsersByDateRange(LocalDateTime start, LocalDateTime end) {
    QUser user = QUser.user;
    
    return queryFactory
        .selectFrom(user)
        .where(
            user.createdAt.between(start, end),
            user.status.eq(UserStatus.ACTIVE)
        )
        .orderBy(user.createdAt.desc()) // 인덱스 순서와 일치
        .fetch();
}
```

## 🌟 기억해두면 좋은 영어 표현

| 한국어    | 영어                 |
|--------|--------------------|
| 타입 안전성 | Type Safety        |
| 동적 쿼리  | Dynamic Query      |
| 프로젝션   | Projection         |
| 집계 함수  | Aggregate Function |
| 서브쿼리   | Subquery           |
| 페이징 처리 | Pagination         |
| 벌크 연산  | Bulk Operation     |
| 쿼리 최적화 | Query Optimization |

## 🎯 영어로 질문하기

**한국어**: "QueryDSL로 동적 쿼리를 어떻게 작성하나요?"
**영어**: "How do you write dynamic queries with QueryDSL?"

**한국어**: "QueryDSL에서 페이징 처리는 어떻게 하나요?"
**영어**: "How do you handle pagination in QueryDSL?"

**한국어**: "QueryDSL과 JPQL의 차이점은 무엇인가요?"
**영어**: "What are the differences between QueryDSL and JPQL?"