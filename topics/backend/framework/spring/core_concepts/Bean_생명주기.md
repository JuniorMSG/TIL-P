# Spring Bean 생명주기 (Lifecycle)

> 스프링 컨테이너가 Bean을 생성하고 소멸하기까지의 전체 과정.

---

## 전체 흐름

```
[1] 스프링 컨테이너 시작
    │
[2] Bean 정의 스캔/로드
    │  - @Component, @Service, @Repository, @Controller
    │  - @Configuration + @Bean 메서드
    │
[3] Bean 인스턴스 생성
    │  - 생성자 호출
    │
[4] 의존성 주입 (DI)
    │  - 생성자 주입 / 세터 주입 / 필드 주입
    │
[5] 초기화 콜백
    │  - @PostConstruct
    │  - InitializingBean.afterPropertiesSet()
    │  - @Bean(initMethod = "init")
    │
[6] Bean 사용 (애플리케이션 동작)
    │
[7] 소멸 콜백
    │  - @PreDestroy
    │  - DisposableBean.destroy()
    │  - @Bean(destroyMethod = "cleanup")
    │
[8] 스프링 컨테이너 종료
```

---

## 초기화/소멸 콜백 3가지 방식

### 1. 어노테이션 방식 (권장)

```java
@Component
public class MyService {

    @PostConstruct
    public void init() {
        // 초기화 로직
    }

    @PreDestroy
    public void cleanup() {
        // 소멸 로직
    }
}
```

### 2. 인터페이스 방식

```java
@Component
public class MyService implements InitializingBean, DisposableBean {

    @Override
    public void afterPropertiesSet() throws Exception {
        // 초기화 로직
    }

    @Override
    public void destroy() throws Exception {
        // 소멸 로직
    }
}
```

### 3. @Bean 설정 방식

```java
@Configuration
public class AppConfig {

    @Bean(initMethod = "init", destroyMethod = "cleanup")
    public MyService myService() {
        return new MyService();
    }
}
```

---

## Bean Scope와 생명주기

| Scope | 생명주기 | 설명 |
|-------|---------|------|
| **singleton** (기본) | 컨테이너와 동일 | 앱 시작 ~ 종료까지 1개만 존재 |
| **prototype** | 요청마다 새로 | 생성까지만 관리, 소멸 콜백 호출 안 됨 |
| **request** | HTTP 요청 단위 | 웹 애플리케이션에서 사용 |
| **session** | HTTP 세션 단위 | 웹 애플리케이션에서 사용 |

> singleton이 기본이라 대부분의 Bean은 애플리케이션과 생명주기가 같다.

---

## Kotlin에서의 Bean 생명주기

```kotlin
@Service
class CacheService(
    private val repository: DataRepository  // 생성자 주입 (primary constructor = DI)
) {
    private lateinit var cache: Map<String, Any>

    @PostConstruct
    fun warmUp() {
        cache = repository.loadAll()
    }

    @PreDestroy
    fun clearCache() {
        // 리소스 정리
    }
}
```

---

## 면접 포인트

- **생성 → DI → 초기화(@PostConstruct) → 사용 → 소멸(@PreDestroy)** 순서
- 3가지 초기화 방식 중 **어노테이션(@PostConstruct)이 권장**
- 기본 scope는 **singleton** → 생명주기 콜백도 1번만 실행
- prototype scope Bean은 **소멸 콜백이 호출되지 않음** (컨테이너가 관리 안 함)
