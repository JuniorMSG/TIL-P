# Kotlin + Spring 학습 로드맵 (백엔드 개발자 관점)

아래 가이드는 Java/Ruby 기반 백엔드 경험이 있는 개발자가 Kotlin + Spring 생태계를 빠르게 흡수할 수 있도록 설계했습니다. (대략 4~6주 로드맵)

---

## 1. 사전 이해: 왜 Kotlin + Spring인가?
- 간결성: 데이터/DTO/Entity boilerplate 감소 (data class, named args, default params)
- Null 안정성: 컴파일 단계에서 NPE 리스크 감소
- 함수형 스타일 & 확장 함수로 도메인 표현력 향상
- 코루틴 기반 비동기 (Spring 6 / Spring Boot 3 이상, WebFlux와 조합)
- 멀티플랫폼 / Gradle Kotlin DSL 시너지원
- 채용 시장: “스프링 + 코틀린” 포지션 증가, 마이크로서비스/클라우드 친화

---

## 2. 개발 환경 설정
### 필수
- JDK 21 (LTS 기준 권장)
- Gradle (Kotlin DSL 사용 권장: build.gradle.kts)
- Spring Boot 3.x
- IDE: IntelliJ (필수 플러그인: Kotlin, Kotlin code style 설정)
- 패키지 네이밍: `com.example.project`
- Kotlin Compiler 옵션: `-Xjsr305=strict` (Null 어노테이션 엄격)

### build.gradle.kts 기본 스켈레톤
````kotlin
plugins {
    id("org.springframework.boot") version "3.3.2"
    id("io.spring.dependency-management") version "1.1.5"
    kotlin("jvm") version "2.0.0"
    kotlin("plugin.spring") version "2.0.0"
    kotlin("plugin.jpa") version "2.0.0"
}

java { toolchain { languageVersion.set(JavaLanguageVersion.of(21)) } }

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("org.jetbrains.kotlin:kotlin-reflect")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test {
    useJUnitPlatform()
}
````

---

## 3. Kotlin 핵심 문법 (Spring에 바로 활용될 부분 위주)
| 주제 | 포인트 | Spring 연계 |
|------|--------|-------------|
| data class | equals/hashCode/toString 자동 | DTO/Response/Command |
| nullable 타입 `String?` | NPE 방지 | 엔티티/외부 API 매핑 |
| Elvis `?:` / safe call `?.` | 방어적 작성 | Controller → Service 변환 |
| 확장 함수 | DSL/유틸 정리 | 공통 응답 포맷 |
| sealed class | 에러/상태 표현 | Domain Result 모델 |
| companion object | 팩토리 | 정적 생성 / 테스트 |
| inline/value class | 경량 타입 | ID 래핑 (타입 안정성) |
| destructuring | Pair/Triple | 단순 반환 처리 |
| default parameter | 오버로드 감소 | Service API 단순화 |

### 간단 DTO / 엔티티 예시
````kotlin
data class CreateUserRequest(
    val email: String,
    val name: String,
    val age: Int? = null,
)

@Entity
class User(
    @Id @GeneratedValue val id: Long? = null,
    val email: String,
    var name: String,
    var age: Int?,
) {
    fun updateName(newName: String) { this.name = newName }
    companion object {
        fun of(req: CreateUserRequest) =
            User(email = req.email, name = req.name, age = req.age)
    }
}
````

---

## 4. Spring Boot에서 Kotlin 특화 적용 포인트
### 4.1 빈 등록
- 기본적으로 클래스/메서드는 final → 프록시 필요 시 `kotlin("plugin.spring")`로 open 처리
- `@Configuration` 클래스는 자동 open (plugin 적용 시)

### 4.2 Null 처리 패턴
````kotlin
val user = userRepository.findByIdOrNull(id)
    ?: throw NotFoundException("User $id not found")
````

### 4.3 Response DSL 같은 확장
````kotlin
fun <T> T.toOkResponse(): ResponseEntity<T> = ResponseEntity.ok(this)
````

### 4.4 예외 & sealed result
````kotlin
sealed interface UserResult {
    data class Success(val user: UserDTO): UserResult
    data class NotFound(val id: Long): UserResult
}

fun findUser(id: Long): UserResult =
    userRepository.findByIdOrNull(id)
        ?.let { UserResult.Success(UserDTO.from(it)) }
        ?: UserResult.NotFound(id)
````

### 4.5 Jackson + Kotlin 주의점
- `jackson-module-kotlin` 포함
- 생성자 기반 바인딩 → 기본값(default parameter) 활용
- nullable 필드 vs. optional semantics 명확히 (필요 시 `JsonInclude`)

---

## 5. 동시성 & 비동기
| 선택지 | 기술 | 장점 | 고려 |
|--------|------|------|------|
| 블로킹 MVC | Spring Web (Tomcat) | 단순/친숙 | 스레드 차단 |
| 반응형 | WebFlux + Reactor | 고밀도 I/O | 연산/디버깅 난이도 |
| 코루틴 | Spring WebFlux + Kotlin coroutines | 자연스러운 명령형 스타일 + non-blocking | 일부 라이브러리 호환성 |
| 혼합 | MVC + 코루틴 디스패처 | 점진적 적용 | 블로킹-논블로킹 혼재 주의 |

예시 (코루틴 + WebClient)
````kotlin
@Service
class ExternalUserService(
    private val webClient: WebClient,
) {
    suspend fun fetchProfile(id: Long): Profile =
        webClient.get()
            .uri("/profiles/{id}", id)
            .retrieve()
            .awaitBody()
}
````

---

## 6. 테스트 작성 (JUnit5 + Kotest/AssertJ)
````kotlin
class UserServiceTest(
    private val userService: UserService,
    private val userRepository: UserRepository
) : BehaviorSpec({

    Given("새 사용자 생성") {
        val req = CreateUserRequest("a@b.com", "Alice")
        When("createUser 호출") {
            val created = userService.create(req)
            Then("저장됨") {
                created.email shouldBe "a@b.com"
            }
        }
    }
})
````

(초기엔 JUnit + assertj → 이후 Kotest adoption)

---

## 7. 모듈 구조 (확장성과 이직 포인트)
예: 헥사고날/클린 구조 (도메인-애플리케이션-어댑터)
```
project
 ├─ domain
 │   ├─ model (엔티티, value objects)
 │   ├─ service (도메인 규칙)
 ├─ application
 │   ├─ usecase (유스케이스/트랜잭션 경계)
 │   └─ dto
 ├─ adapter
 │   ├─ web (controller, request/response)
 │   ├─ persistence (repository 구현)
 │   └─ external (api client)
```
장점:
- 테스트 범위 축소 가능
- 도메인 순수성 강조 → 이직 시 설계 역량 어필

---

## 8. 학습 주차별 로드맵

### 1주차
- Kotlin 문법 (data class, null, when, sealed, extension)
- Gradle Kotlin DSL 변환
- 간단 REST API (CRUD)

### 2주차
- JPA + Kotlin (지연 로딩 관련 NPE 주의, `var` vs `val`)
- DTO 매핑 전략
- 예외 처리 글로벌 핸들러 (`@ControllerAdvice`)

### 3주차
- 테스트 (단위/통합), TestContainers 도입
- 로깅 구조 (Kotlin logging DSL: `logger.info { "message $id" }`)
- 확장 함수/Result 모델 정리

### 4주차
- 코루틴 / WebClient / 비동기 패턴
- 멱등성, 재시도, CircuitBreaker (Resilience4j) 적용
- Validation (Hibernate Validator + Kotlin)

### 5주차
- 구조 재정리 (모듈화 / 패키지 전략)
- AOT / Native Image (GraalVM) 개념 파악
- Observability (Micrometer, OpenTelemetry 초기 적용)

### 6주차
- 성능: JPA N+1 → fetch join, DTO projection, QueryDSL or jOOQ
- 캐싱 (Spring Cache + Redis)
- 최종 샘플 프로젝트 정리 + README 영문 작성

---

## 9. 자주 발생하는 실수 & 회피법
| 실수 | 설명 | 해결 |
|------|------|------|
| lateinit 남용 | nullable 회피하려다 지연초기화 오류 | 가능한 생성자 주입, `val` 활용 |
| JPA 엔티티 data class | equals/hashCode 문제 (식별자 변경) | 엔티티는 class, DTO는 data class |
| 기본값 + @RequestBody 혼동 | JSON 미포함 필드가 기본값으로 들어감 | PATCH 분리 or JsonMerge/nullable 명확 |
| 코루틴 + 블로킹 혼합 | Dispatcher starvation | IO 경계 분리, `withContext(Dispatchers.IO)` |
| final 클래스 프록시 문제 | AOP/Transactional 안 먹힘 | spring plugin 적용 확인 |
| MapStruct 사용시 null | Kotlin 기본 non-null 필드 | mapper에 nullable 정의 |

---

## 10. 추천 학습/실무 To-Do
- 작은 Personal Service (예: 간단 포인트/배너 시스템) Kotlin으로 재구현
- 에러 모델 통일: ErrorCode enum + sealed class
- GitHub Actions + Kotlin DSL 빌드 파이프라인 구성
- README 영문: 설계 의도 + 의사결정 기록 (이직 포트폴리오 강화)

---

## 11. 실무형 샘플 Controller ~ Service 흐름

````kotlin
@RestController
@RequestMapping("/api/users")
class UserController(
    private val userFacade: UserFacade
) {
    @PostMapping
    fun create(@RequestBody req: CreateUserRequest): ResponseEntity<UserResponse> =
        userFacade.createUser(req).toOkResponse()

    @GetMapping("/{id}")
    fun get(@PathVariable id: Long): ResponseEntity<UserResponse> =
        userFacade.getUser(id).toOkResponse()
}

@Service
class UserFacade(
    private val userService: UserService
) {
    @Transactional
    fun createUser(req: CreateUserRequest): UserResponse =
        userService.create(req).let { UserResponse.from(it) }

    @Transactional(readOnly = true)
    fun getUser(id: Long): UserResponse =
        userService.getById(id).let { UserResponse.from(it) }
}

@Service
class UserService(
    private val userRepository: UserRepository
) {
    fun create(req: CreateUserRequest): User =
        userRepository.save(User.of(req))

    fun getById(id: Long): User =
        userRepository.findByIdOrNull(id)
            ?: throw NotFoundException("User $id")
}

data class UserResponse(
    val id: Long,
    val email: String,
    val name: String
) {
    companion object {
        fun from(user: User) = UserResponse(
            id = user.id!!,
            email = user.email,
            name = user.name
        )
    }
}
````

---

## 12. 이직(커리어) 관점 어필 포인트
- JVM 다언어 경험 (Java → Kotlin 전환 사례)
- Kotlin 도입 시 생산성/버그 감소 지표 (ex: NPE 감소량, LOC 차이)
- 모듈 분리 & 설계 패턴 (헥사고날, CQRS 도입 여부)
- 비동기 전략 (Reactor vs Coroutine 선택 근거 문서화)
- 성능 최적화 사례: N+1 제거, 캐시 적중률, TPS 향상 수치
- 테스트 전략: Contract test, TestContainers, fixture DSL
- Observability: Trace ID 연계, slow query logging 구조

---

## 13. 다음 심화 학습 경로
1. 코루틴 Flow + R2DBC
2. Kotlin Symbol Processing(KSP) 기반 코드 생성
3. GraphQL (Netflix DGS + Kotlin)
4. Kotlin Multiplatform (공유 Domain) 실험
5. GraalVM Native Image & cold start 개선 (서버리스 대비)

---

## 14. 학습 체크리스트 (Self-Assessment)
- [ ] data class / sealed class 차이 명확
- [ ] Controller → Service → Domain 단방향 의존
- [ ] 예외 계층 & 공통 에러 응답
- [ ] DTO ↔ Entity 변환 일관 패턴
- [ ] Kotlin null-safety로 NPE 회피 비율 기록
- [ ] 비동기 전략 1종 이상 PoC 완료
- [ ] 테스트 커버리지 & 효과성 (주요 유스케이스 시나리오화)
- [ ] README(영문) / ADR(Architecture Decision Record) 2개 이상 작성

---

## 15. 학습 후 자기 어필 문장(영문 예시)
- Migrated legacy Java Spring services to Kotlin, reducing boilerplate LOC by ~30% and eliminating common NPE sources through strict null-safety.
- Introduced coroutine-based async architecture for external I/O calls, improving throughput under load by 18%.
- Implemented a modular hexagonal structure separating domain logic from infrastructure, increasing testability and reducing cycle time for feature changes.

---

## 기억해두면 좋은 영어 표현 (Kotlin/Spring 관련)
| 영어 표현 | 한국어 의미 |
|-----------|-------------|
| idiomatic Kotlin | 코틀린다운/관용적인 코틀린 스타일 |
| boilerplate reduction | 반복 코드 감소 |
| null-safety enforcement | 널 안정성 적용 |
| domain-centric design | 도메인 중심 설계 |
| transactional boundary | 트랜잭션 경계 |
| optimistic locking conflict | 낙관적 락 충돌 |
| lazy initialization issue | 지연 초기화 문제 |
| object mapping strategy | 객체 매핑 전략 |
| result modeling with sealed classes | sealed class로 결과 모델링 |
| asynchronous workflow orchestration | 비동기 워크플로 오케스트레이션 |

---

## 영어로 질문하기 예시 (한국어 → 영어)
1. Kotlin + Spring에서 JPA 엔티티를 data class로 쓰면 어떤 문제가 생기나요?  
   → What issues arise when using data classes for JPA entities in Kotlin?

2. 코틀린 코루틴과 Reactor를 선택할 때 고려해야 할 기준은 무엇인가요?  
   → What criteria should I consider when choosing between Kotlin coroutines and Reactor in a Spring application?

3. 기존 Java 기반 Spring 프로젝트를 Kotlin으로 점진적으로 마이그레이션하려면 어떤 전략이 좋을까요?  
   → What strategies are effective for incrementally migrating an existing Java-based Spring project to Kotlin?

4. Kotlin에서 Null 처리 전략을 설계할 때 DTO와 Entity 사이에 어떤 차이를 둬야 하나요?  
   → How should I differentiate null-handling strategies between DTOs and entities in Kotlin?

5. 코루틴 기반 WebClient 호출을 도입할 때 생길 수 있는 디버깅 이슈는 무엇인가요?  
   → What debugging issues might occur when introducing coroutine-based WebClient calls?

---

## 이직에 도움되는 팁 (정리)
- 포트폴리오: Kotlin 전환 전/후 문제-해결-결과(수치) 구조로 문서화
- ADR 작성 경험 강조 (기술 선택 이유를 명확히 표현 가능)
- 코드 예시: 확장 함수/ sealed result / coroutine 사용 케이스
- 테스트 신뢰도 향상 지표 (배포 전 결함 감소율)
- Infra 연계 (Docker + TestContainers + GitHub Actions → Kotlin 파이프라인)

---
