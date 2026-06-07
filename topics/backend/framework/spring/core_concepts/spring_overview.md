# Spring Framework 개요

Java 엔터프라이즈 애플리케이션 개발을 위한 오픈소스 프레임워크.

## 핵심 특징

### 1. IoC (Inversion of Control)

객체의 생성과 의존성 관리를 프레임워크가 담당.

```java
// 기존 방식 - 직접 생성
UserService userService = new UserService(new UserRepository());

// Spring 방식 - 컨테이너가 관리
@Service
public class UserService {
    private final UserRepository userRepository;

    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

### 2. DI (Dependency Injection)

의존성을 외부에서 주입받는 패턴.

| 방식 | 설명 | 권장 |
|------|------|------|
| 생성자 주입 | 생성자를 통해 주입 | 권장 |
| Setter 주입 | Setter 메서드로 주입 | 선택적 의존성 |
| 필드 주입 | @Autowired로 직접 주입 | 비권장 |

### 3. AOP (Aspect Oriented Programming)

횡단 관심사를 모듈화.

```java
@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.example.service.*.*(..))")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long time = System.currentTimeMillis() - start;
        log.info("{} executed in {}ms", joinPoint.getSignature(), time);
        return result;
    }
}
```

## Spring 모듈 구조

```
Spring Framework
├── Core Container
│   ├── spring-core
│   ├── spring-beans
│   ├── spring-context
│   └── spring-expression
├── Data Access
│   ├── spring-jdbc
│   ├── spring-tx
│   └── spring-orm
├── Web
│   ├── spring-web
│   ├── spring-webmvc
│   └── spring-websocket
└── AOP & Test
    ├── spring-aop
    └── spring-test
```

## Spring Boot vs Spring

| 항목 | Spring | Spring Boot |
|------|--------|-------------|
| 설정 | XML/Java Config 직접 작성 | 자동 설정 |
| 서버 | 외부 WAS 필요 | 내장 톰캣 |
| 의존성 | 개별 관리 | starter로 간편화 |
| 배포 | WAR | JAR (실행 가능) |

## Bean 생명주기

```
1. 인스턴스화
2. 의존성 주입
3. @PostConstruct
4. 사용
5. @PreDestroy
6. 소멸
```

## 참고

- [Spring 공식 문서](https://spring.io/projects/spring-framework)
- [Spring Boot 가이드](https://spring.io/guides)