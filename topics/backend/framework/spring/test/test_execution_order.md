# afterContainer vs beforeTest 비교

테스트 프레임워크에서 사용되는 **afterContainer**와 **beforeTest**는 서로 다른 시점에 실행되는 라이프사이클 메서드입니다.

## 📋 주요 차이점

| 구분        | afterContainer     | beforeTest      |
|-----------|--------------------|-----------------|
| **실행 시점** | 컨테이너 종료 후          | 각 테스트 실행 전      |
| **실행 빈도** | 컨테이너당 1회           | 테스트당 1회         |
| **용도**    | 리소스 정리, 컨테이너 종료 작업 | 테스트 데이터 준비, 초기화 |
| **범위**    | 전체 테스트 스위트         | 개별 테스트 메서드      |

## 🔄 실행 순서

```
1. beforeContainer (컨테이너 시작 전)
2. beforeTest (첫 번째 테스트 전)
3. 첫 번째 테스트 실행
4. afterTest (첫 번째 테스트 후)
5. beforeTest (두 번째 테스트 전)
6. 두 번째 테스트 실행
7. afterTest (두 번째 테스트 후)
...
8. afterContainer (모든 테스트 완료 후)
```

## 💻 코드 예시 (JUnit 5 + Testcontainers)

```java
@Testcontainers
class DatabaseIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:13")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    private DataSource dataSource;
    
    @BeforeAll  // beforeContainer 역할
    static void setupContainer() {
        // 컨테이너 시작 후 전역 설정
        System.setProperty("spring.datasource.url", postgres.getJdbcUrl());
        System.setProperty("spring.datasource.username", postgres.getUsername());
        System.setProperty("spring.datasource.password", postgres.getPassword());
    }
    
    @BeforeEach  // beforeTest 역할
    void setupTest() {
        // 각 테스트 전 데이터 초기화
        dataSource = createDataSource();
        cleanDatabase();
        insertTestData();
    }
    
    @AfterEach  // afterTest 역할
    void cleanupTest() {
        // 각 테스트 후 정리
        cleanDatabase();
    }
    
    @AfterAll  // afterContainer 역할
    static void teardownContainer() {
        // 컨테이너 종료 후 정리
        System.clearProperty("spring.datasource.url");
        System.clearProperty("spring.datasource.username");
        System.clearProperty("spring.datasource.password");
    }
}
```

## 🎯 사용 사례

### afterContainer

- 데이터베이스 연결 종료
- 임시 파일 삭제
- 외부 서비스 연결 해제
- 로그 파일 정리
- 리소스 반환

### beforeTest

- 테스트 데이터 삽입
- Mock 객체 초기화
- 테스트 환경 변수 설정
- 캐시 초기화
- 상태 리셋

## ⚠️ 주의사항

1. **afterContainer**는 예외가 발생해도 실행되어야 하므로 try-catch 블록 사용 권장
2. **beforeTest**에서 실패하면 해당 테스트는 실행되지 않음
3. 컨테이너 리소스는 비용이 크므로 afterContainer에서 확실히 정리
4. beforeTest는 테스트 간 독립성을 보장하기 위해 중요
