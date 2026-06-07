# 🔄 통합 테스트 (Integration Testing)

## 1. 개요

통합 테스트는 여러 컴포넌트 간의 상호작용을 검증하는 테스트입니다. 개별 모듈이 함께 작동할 때 올바르게 동작하는지 확인하며, 특히 외부 의존성(데이터베이스, API 등)과의 통합을 검증합니다.

## 2. 통합 테스트 전략

### 2.1 접근 방식
```mermaid
graph TD
    A[통합 테스트 전략] --> B[빅뱅 접근법]
    A --> C[상향식 접근법]
    A --> D[하향식 접근법]
    A --> E[샌드위치 접근법]
    
    B --> B1[모든 모듈을 한번에 통합]
    C --> C1[낮은 레벨부터 통합]
    D --> D1[높은 레벨부터 통합]
    E --> E1[상향식과 하향식 혼합]
```

### 2.2 테스트 범위
- **컴포넌트 간 통신**
- **데이터베이스 연동**
- **외부 API 통합**
- **미들웨어 상호작용**
- **서비스 간 통신**

## 3. 데이터베이스 통합 테스트

### 3.1 JPA/Hibernate 테스트 예시
```java
@SpringBootTest
class UserRepositoryIntegrationTest {
    @Autowired
    private UserRepository userRepository;
    
    @Test
    @Transactional
    void shouldSaveAndRetrieveUser() {
        // Given
        User user = new User("test@example.com", "Test User");
        
        // When
        User savedUser = userRepository.save(user);
        User retrievedUser = userRepository.findById(savedUser.getId()).orElse(null);
        
        // Then
        assertNotNull(retrievedUser);
        assertEquals(user.getEmail(), retrievedUser.getEmail());
        assertEquals(user.getName(), retrievedUser.getName());
    }
}
```

### 3.2 테스트 데이터 관리
```java
@TestConfiguration
public class TestDatabaseConfig {
    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .addScript("schema.sql")
            .addScript("test-data.sql")
            .build();
    }
}
```

## 4. API 통합 테스트

### 4.1 REST API 테스트
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UserControllerIntegrationTest {
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void shouldCreateUser() {
        // Given
        UserDTO userDTO = new UserDTO("test@example.com", "password123");
        
        // When
        ResponseEntity<User> response = restTemplate.postForEntity(
            "/api/users",
            userDTO,
            User.class
        );
        
        // Then
        assertEquals(HttpStatus.CREATED, response.getStatusCode());
        assertNotNull(response.getBody());
        assertEquals(userDTO.getEmail(), response.getBody().getEmail());
    }
}
```

### 4.2 Mock 서버를 활용한 외부 API 테스트
```java
@Test
void shouldCallExternalAPI() {
    // Mock 서버 설정
    mockServer.expect(requestTo("https://api.external.com/users"))
        .andRespond(withSuccess(
            "{\"id\":1,\"name\":\"Test User\"}",
            MediaType.APPLICATION_JSON
        ));
    
    // 테스트 실행
    ExternalAPIResponse response = service.callExternalAPI();
    
    // 검증
    assertEquals(1, response.getId());
    assertEquals("Test User", response.getName());
    mockServer.verify();
}
```

## 5. 메시징 시스템 통합 테스트

### 5.1 카프카 통합 테스트
```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = {"test-topic"})
class KafkaIntegrationTest {
    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;
    
    @Autowired
    private MessageConsumer consumer;
    
    @Test
    void shouldSendAndReceiveMessage() throws InterruptedException {
        // Given
        String message = "Test Message";
        
        // When
        kafkaTemplate.send("test-topic", message);
        
        // Then
        assertTrue(consumer.getLatch().await(10, TimeUnit.SECONDS));
        assertEquals(message, consumer.getPayload());
    }
}
```

### 5.2 RabbitMQ 통합 테스트
```java
@SpringBootTest
class RabbitMQIntegrationTest {
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    @Test
    void shouldPublishAndConsumeMessage() {
        // Given
        String message = "Test Message";
        
        // When
        rabbitTemplate.convertAndSend("test.exchange", "test.key", message);
        
        // Then
        Object received = rabbitTemplate.receiveAndConvert("test.queue");
        assertEquals(message, received);
    }
}
```

## 6. 컨테이너 기반 통합 테스트

### 6.1 TestContainers 활용
```java
@Testcontainers
class DatabaseIntegrationTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:13")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");
    
    @Test
    void shouldConnectToDatabase() {
        assertTrue(postgres.isRunning());
        // 데이터베이스 연결 및 테스트 수행
    }
}
```

### 6.2 Docker Compose 활용
```yaml
# docker-compose.test.yml
version: '3'
services:
  app:
    build: .
    depends_on:
      - db
      - redis
  db:
    image: postgres:13
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
  redis:
    image: redis:6
```

## 7. 모범 사례

### 7.1 통합 테스트 설계 원칙
- 독립적인 테스트 환경 구성
- 테스트 데이터 격리
- 적절한 테스트 범위 설정
- 테스트 실행 시간 최적화

### 7.2 안티 패턴
- 불필요하게 많은 의존성 포함
- 테스트 환경 공유
- 너무 큰 테스트 스코프
- 불안정한 외부 서비스 의존

## 8. 도구 및 프레임워크

### 8.1 테스트 도구
- **Spring Test:** 스프링 애플리케이션 테스트
- **TestContainers:** 컨테이너 기반 테스트
- **WireMock:** HTTP 서비스 모킹
- **REST Assured:** REST API 테스트
- **DBUnit:** 데이터베이스 테스트

### 8.2 모니터링 및 디버깅
- **Logging:** SLF4J, Log4j
- **Metrics:** Micrometer, Prometheus
- **Tracing:** Zipkin, Jaeger

## 📌 기억해두면 좋은 영어 표현

- **Integration Point:** 통합 지점
- **Test Environment:** 테스트 환경
- **Service Layer:** 서비스 계층
- **End-to-End Testing:** 종단간 테스트
- **Test Fixtures:** 테스트 픽스처
- **Test Data Setup:** 테스트 데이터 설정
- **Mock Service:** 모의 서비스

## ❓ 영어로 질문하기

- **한글:** 통합 테스트와 단위 테스트의 차이점은 무엇인가요?
- **영어:** "What are the differences between integration tests and unit tests?"

- **한글:** 통합 테스트 환경을 어떻게 구성해야 하나요?
- **영어:** "How should I set up an integration test environment?"

- **한글:** 외부 서비스 의존성을 어떻게 처리해야 하나요?
- **영어:** "How should I handle external service dependencies in integration tests?"

## 🚀 도움되는 정보

1. **실무 경험 강조 포인트:**
    - 마이크로서비스 통합 테스트 경험
    - 데이터베이스 통합 테스트 구현
    - CI/CD 파이프라인에 통합 테스트 구성
    - 테스트 환경 자동화 경험

2. **필요한 기술 스택:**
    - 컨테이너 기술 (Docker, Kubernetes)
    - 테스트 프레임워크 (JUnit, TestNG)
    - 데이터베이스 기술
    - API 테스트 도구

3. **포트폴리오 작성 팁:**
    - 실제 통합 테스트 사례 포함
    - 테스트 환경 구성 문서화
    - 성능 개선 사례 제시
    - 문제 해결 경험 강조

4. **면접 준비:**
    - 통합 테스트 전략 설명 가능
    - 실제 문제 해결 사례 준비
    - 테스트 자동화 경험 공유
    - 성능 최적화 방법 이해