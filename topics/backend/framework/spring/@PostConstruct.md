# @PostConstruct & @PreDestroy

> Bean 생명주기 콜백 어노테이션. Bean이 초기화/소멸될 때 실행되는 메서드를 지정한다.

---

## @PostConstruct

Bean이 생성되고 의존성 주입이 완료된 **직후** 실행되는 메서드.

```java
@Component
public class CacheWarmupService {

    private final CompanyRepository companyRepository;
    private Map<String, Double> ratingCache;

    public CacheWarmupService(CompanyRepository companyRepository) {
        this.companyRepository = companyRepository;
    }

    @PostConstruct
    public void init() {
        // Bean 생성 + DI 완료 후 실행
        // 캐시 워밍 등 초기화 작업에 사용
        ratingCache = companyRepository.findAllRatings();
        log.info("캐시 워밍 완료: {}건", ratingCache.size());
    }
}
```

### 실행 순서

```
1. Bean 객체 생성 (new)
2. 의존성 주입 (@Autowired, 생성자 주입 등)
3. @PostConstruct 메서드 실행  ← 여기!
4. Bean 사용 가능 상태
```

### 사용 조건
- 반환 타입: `void`
- 파라미터: 없어야 함
- `static`이면 안 됨

---

## @PreDestroy

Bean이 소멸되기 **직전** 실행되는 메서드.

```java
@Component
public class ConnectionPoolManager {

    private ConnectionPool pool;

    @PostConstruct
    public void init() {
        pool = new ConnectionPool(10);
        pool.initialize();
    }

    @PreDestroy
    public void cleanup() {
        // 애플리케이션 종료 시 리소스 정리
        pool.closeAll();
        log.info("커넥션 풀 정리 완료");
    }
}
```

---

## Kotlin에서의 사용

```kotlin
@Component
class CacheWarmupService(
    private val companyRepository: CompanyRepository
) {
    private lateinit var ratingCache: Map<String, Double>

    @PostConstruct
    fun init() {
        ratingCache = companyRepository.findAllRatings()
    }

    @PreDestroy
    fun cleanup() {
        // 정리 작업
    }
}
```

---

## Bean 전체 생명주기 흐름

```
[스프링 컨테이너 시작]
    │
    ├─ Bean 정의 로드 (@Component, @Bean 등)
    ├─ Bean 인스턴스 생성
    ├─ 의존성 주입 (DI)
    ├─ @PostConstruct 실행
    ├─ Bean 사용 (애플리케이션 동작 중)
    ├─ @PreDestroy 실행
    └─ Bean 소멸
[스프링 컨테이너 종료]
```

---

## 면접 포인트

- `@PostConstruct`는 **DI 완료 후** 실행되므로, 생성자에서 할 수 없는 초기화 작업에 사용
- `@PreDestroy`는 리소스 정리(커넥션 풀, 파일 핸들 등)에 사용
- Spring의 Bean은 기본적으로 **싱글톤** → 생명주기 콜백도 1번만 실행됨
- `javax.annotation` 패키지 (Java EE 표준, Spring 전용이 아님)
