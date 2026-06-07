## 🧭 네비게이션

### 🔴 QueryDSL

* [QueryDSL_Complete_Guide.md](QueryDSL_Complete_Guide.md)

# QueryDSL 스텝바이스텝 학습 가이드

## 🎯 학습 목표

이 가이드를 통해 **QueryDSL을 실무에서 활용할 수 있는 수준**까지 단계별로 학습하게 됩니다.

---

## 📚 Phase 1: 기본기 다지기 (1-2주)

### Step 1: 기본 개념 이해 (1-2일)

**학습 내용**

- QueryDSL이 무엇인지, 왜 사용하는지
- JPQL vs QueryDSL 비교
- 타입 안전성의 개념

**실습**

```java
// 기본 Entity 생성
@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;
    private String username;
    private int age;
}

// Q클래스 생성 확인
// QMember.member 사용해보기
```

**체크포인트**

- [ ] QueryDSL의 장점 3가지 설명 가능
- [ ] Q클래스가 무엇인지 이해
- [ ] 기본 프로젝트 설정 완료

### Step 2: 환경 설정 마스터 (2-3일)

**학습 내용**

- Gradle/Maven 설정
- QueryDSL Configuration 작성
- Q클래스 생성 과정 이해

**실습**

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

**체크포인트**

- [ ] 프로젝트에 QueryDSL 설정 완료
- [ ] Q클래스 자동 생성 확인
- [ ] JPAQueryFactory 빈 등록 완료

### Step 3: 기본 쿼리 작성 (3-4일)

**학습 내용**

- selectFrom, where, orderBy 기본 문법
- 다양한 조건절 작성
- fetch(), fetchOne(), fetchFirst() 차이점

**실습**

```java
public class MemberRepository {
    private final JPAQueryFactory queryFactory;
    
    // 기본 조회
    public List<Member> findAll() {
        return queryFactory
            .selectFrom(member)
            .fetch();
    }
    
    // 조건 조회
    public List<Member> findByUsername(String username) {
        return queryFactory
            .selectFrom(member)
            .where(member.username.eq(username))
            .fetch();
    }
}
```

**체크포인트**

- [ ] 기본 CRUD 쿼리 작성 가능
- [ ] 다양한 조건절 활용 가능
- [ ] 정렬과 제한 기능 사용 가능

---

## 🔧 Phase 2: 실무 기능 익히기 (2-3주)

### Step 4: 동적 쿼리 마스터 (4-5일)

**학습 내용**

- BooleanBuilder vs BooleanExpression
- 재사용 가능한 조건 메서드 작성
- null 체크와 조건 분기

**실습**

```java
public List<Member> searchMembers(MemberSearchCondition condition) {
    return queryFactory
        .selectFrom(member)
        .where(
            usernameEq(condition.getUsername()),
            ageGoe(condition.getAgeGoe()),
            ageLoe(condition.getAgeLoe())
        )
        .fetch();
}

private BooleanExpression usernameEq(String username) {
    return hasText(username) ? member.username.eq(username) : null;
}
```

**체크포인트**

- [ ] BooleanExpression으로 동적 쿼리 작성
- [ ] 조건 메서드 재사용 가능
- [ ] 복잡한 검색 조건 처리 가능

### Step 5: 조인 쿼리 정복 (5-6일)

**학습 내용**

- 내부조인, 외부조인, 세타조인
- 페치조인으로 N+1 문제 해결
- 연관관계 없는 테이블 조인

**실습**

```java
@Entity
public class Team {
    @Id @GeneratedValue
    private Long id;
    private String name;
    
    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();
}

// 조인 쿼리 실습
public List<Member> findMembersWithTeam() {
    return queryFactory
        .selectFrom(member)
        .join(member.team, team).fetchJoin()
        .fetch();
}
```

**체크포인트**

- [ ] 다양한 조인 방식 활용 가능
- [ ] 페치조인으로 성능 최적화 가능
- [ ] 복잡한 연관관계 쿼리 작성 가능

### Step 6: DTO 조회와 프로젝션 (4-5일)

**학습 내용**

- Projections.constructor/fields/bean
- @QueryProjection 활용
- 성능을 고려한 DTO 설계

**실습**

```java
@Data
public class MemberDto {
    private String username;
    private int age;
    private String teamName;
    
    @QueryProjection
    public MemberDto(String username, int age, String teamName) {
        this.username = username;
        this.age = age;
        this.teamName = teamName;
    }
}

public List<MemberDto> findMemberDtos() {
    return queryFactory
        .select(new QMemberDto(
            member.username,
            member.age,
            team.name
        ))
        .from(member)
        .join(member.team, team)
        .fetch();
}
```

**체크포인트**

- [ ] 다양한 프로젝션 방식 활용
- [ ] @QueryProjection 사용 가능
- [ ] 필요한 데이터만 조회하여 성능 최적화

---

## 🚀 Phase 3: 고급 기능 활용 (2-3주)

### Step 7: 집계와 그룹핑 (3-4일)

**학습 내용**

- count, sum, avg, max, min 함수
- groupBy, having 절 활용
- 복잡한 통계 쿼리 작성

**실습**

```java
public List<MemberTeamDto> getMemberCountByTeam() {
    return queryFactory
        .select(Projections.constructor(MemberTeamDto.class,
            team.name,
            member.count()
        ))
        .from(member)
        .join(member.team, team)
        .groupBy(team.name)
        .having(member.count().gt(5))
        .fetch();
}
```

**체크포인트**

- [ ] 집계 함수 활용 가능
- [ ] 그룹핑과 필터링 조합 사용
- [ ] 통계 데이터 추출 가능

### Step 8: 서브쿼리와 복잡한 쿼리 (4-5일)

**학습 내용**

- JPAExpressions를 이용한 서브쿼리
- EXISTS, IN 서브쿼리
- 스칼라 서브쿼리 활용

**실습**

```java
public List<Member> findMembersWithMaxAge() {
    return queryFactory
        .selectFrom(member)
        .where(member.age.eq(
            JPAExpressions
                .select(memberSub.age.max())
                .from(memberSub)
        ))
        .fetch();
}
```

**체크포인트**

- [ ] 다양한 서브쿼리 패턴 활용
- [ ] 복잡한 비즈니스 로직을 쿼리로 표현
- [ ] 성능을 고려한 서브쿼리 작성

### Step 9: 페이징과 성능 최적화 (4-5일)

**학습 내용**

- Spring Data의 Pageable 연동
- Count 쿼리 최적화
- 커서 기반 페이징

**실습**

```java
public Page<MemberDto> searchMembersWithPaging(
    MemberSearchCondition condition, Pageable pageable) {
    
    List<MemberDto> content = queryFactory
        .select(new QMemberDto(
            member.username,
            member.age,
            team.name
        ))
        .from(member)
        .leftJoin(member.team, team)
        .where(
            usernameEq(condition.getUsername()),
            ageGoe(condition.getAgeGoe())
        )
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();

    JPAQuery<Long> countQuery = queryFactory
        .select(member.count())
        .from(member)
        .where(
            usernameEq(condition.getUsername()),
            ageGoe(condition.getAgeGoe())
        );

    return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
}
```

**체크포인트**

- [ ] 페이징 처리 완벽 구현
- [ ] Count 쿼리 최적화 적용
- [ ] 대용량 데이터 처리 가능

---

## 🎯 Phase 4: 실무 프로젝트 적용 (1-2주)

### Step 10: 실제 프로젝트 적용 (7-10일)

**학습 내용**

- 기존 JPQL을 QueryDSL로 마이그레이션
- 복잡한 비즈니스 로직 구현
- 성능 모니터링과 튜닝

**실습 프로젝트**

```java
// 실제 업무에서 사용할 수 있는 복합 검색 기능
@Service
public class MemberSearchService {
    
    public Page<MemberSearchResult> searchMembers(
        MemberSearchRequest request, Pageable pageable) {
        
        // 복잡한 검색 조건 처리
        // 다중 테이블 조인
        // 성능 최적화된 페이징
        // DTO 프로젝션
    }
}
```

**체크포인트**

- [ ] 실제 프로젝트에 QueryDSL 도입
- [ ] 복잡한 요구사항을 QueryDSL로 해결
- [ ] 성능 이슈 해결 경험

---

## 📚 다음 학습하기 좋은 항목

### 🔄 연관 기술

- **Spring Data JPA Custom Repository** - QueryDSL과 JPA Repository 통합
- **JPA N+1 문제 해결** - 페치조인, 배치사이즈 등
- **Database Indexing** - 쿼리 성능 최적화
- **Redis Caching** - 조회 성능 향상

### 🏗️ 고급 주제

- **Query Optimization** - 실행계획 분석, 쿼리 튜닝
- **Database Sharding** - 대용량 데이터 처리
- **CQRS Pattern** - 명령과 조회 분리
- **Event Sourcing** - 이벤트 기반 데이터 모델링

## 🏗️ 기본기

### 필수 선수 지식

- **JPA 기본** - Entity, 연관관계, 영속성 컨텍스트
- **Spring Boot** - 의존성 주입, 설정 관리
- **SQL 기본** - SELECT, JOIN, 서브쿼리
- **Java 8+** - 람다, 스트림 API

### 권장 사전 학습

- **Spring Data JPA** - Repository 패턴 이해
- **Database 기본** - 인덱스, 실행계획
- **테스트 작성** - JUnit, TestContainers

## 🏗️ 아키텍처

### QueryDSL 내부 구조

```
Application Layer
    ↓
QueryDSL API Layer (JPAQueryFactory)
    ↓
Query Generation Layer (Q-Classes)
    ↓
JPA Provider (Hibernate)
    ↓
JDBC Driver
    ↓
Database
```

### 권장 프로젝트 구조

```
src/main/java/
├── domain/
│   ├── member/
│   │   ├── Member.java (Entity)
│   │   ├── MemberRepository.java (Interface)
│   │   ├── MemberRepositoryImpl.java (QueryDSL 구현)
│   │   └── dto/
│   │       ├── MemberDto.java
│   │       └── MemberSearchCondition.java
│   └── team/
└── config/
    └── QueryDslConfig.java
```

## 🔧 실무 적용

### 도입 전 고려사항

- **팀의 JPA 숙련도** - 기본기가 부족하면 먼저 JPA 학습
- **프로젝트 복잡도** - 단순한 CRUD는 Spring Data JPA로 충분
- **성능 요구사항** - 복잡한 조회가 많은 경우 도입 고려

### 점진적 도입 전략

1. **새로운 복잡한 쿼리**부터 QueryDSL 적용
2. **성능 이슈가 있는 기존 쿼리** 마이그레이션
3. **팀 전체 스킬 향상** 후 전면 도입

## 🛠️ 트러블슈팅

### 자주 발생하는 문제들

- **Q클래스 생성 안됨** - 빌드 설정, 어노테이션 프로세서 확인
- **LazyInitializationException** - 페치조인 또는 트랜잭션 범위 확인
- **성능 저하** - N+1 문제, 불필요한 조인 확인

## 🌟 기억해두면 좋은 영어 표현

| 한국어     | 영어                       |
|---------|--------------------------|
| 단계별 학습  | Step-by-step Learning    |
| 기본기 다지기 | Building Fundamentals    |
| 실무 적용   | Practical Application    |
| 성능 최적화  | Performance Optimization |
| 점진적 도입  | Gradual Adoption         |
| 복잡한 쿼리  | Complex Query            |
| 동적 쿼리   | Dynamic Query            |
| 타입 안전성  | Type Safety              |

## 🎯 영어로 질문하기

**한국어**: "QueryDSL을 단계별로 어떻게 학습하면 좋을까요?"
**영어**: "How should I learn QueryDSL step by step?"

**한국어**: "QueryDSL 실무 적용 시 주의사항은 무엇인가요?"
**영어**: "What should I be careful about when applying QueryDSL in production?"

**한국어**: "QueryDSL 성능 최적화 방법을 알려주세요."
**영어**: "Could you tell me about QueryDSL performance optimization techniques?"