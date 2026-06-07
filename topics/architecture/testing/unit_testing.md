# 📝 단위 테스트 (Unit Testing)

## 1. 개요

단위 테스트는 소프트웨어의 가장 작은 테스트 가능한 단위(일반적으로 메소드/함수 수준)를 검증하는 테스트입니다. 개별 컴포넌트가 의도된 대로 동작하는지 확인하는 것이 주요 목적입니다.

## 2. 핵심 개념

### 2.1 단위 테스트의 특징
- **독립성:** 다른 테스트나 외부 의존성에 영향받지 않음
- **반복 가능성:** 동일한 조건에서 항상 같은 결과
- **빠른 실행:** 즉각적인 피드백 제공
- **자동화 용이성:** CI/CD 파이프라인에 쉽게 통합

### 2.2 FIRST 원칙
- **Fast:** 테스트는 빠르게 실행되어야 함
- **Independent:** 각 테스트는 독립적이어야 함
- **Repeatable:** 어떤 환경에서도 반복 가능해야 함
- **Self-validating:** 자동으로 결과를 검증할 수 있어야 함
- **Timely:** 테스트는 적시에 작성되어야 함

## 3. 테스트 구조

### 3.1 AAA 패턴
```java
@Test
public void userRegistrationTest() {
    // Arrange (준비)
    String email = "test@example.com";
    String password = "password123";
    UserService userService = new UserService();

    // Act (실행)
    User user = userService.register(email, password);

    // Assert (검증)
    assertNotNull(user);
    assertEquals(email, user.getEmail());
    assertTrue(user.isActive());
}
```

### 3.2 Given-When-Then 구조
```python
def test_calculate_total_price():
    # Given (주어진 상황)
    cart = ShoppingCart()
    cart.add_item(Product("book", 10.00))
    cart.add_item(Product("pen", 5.00))

    # When (동작 수행)
    total = cart.calculate_total()

    # Then (결과 검증)
    assert total == 15.00
```

## 4. 테스트 더블

### 4.1 종류와 용도
```mermaid
graph TD
    A[테스트 더블] --> B[Dummy]
    A --> C[Stub]
    A --> D[Spy]
    A --> E[Mock]
    A --> F[Fake]

    B --> B1[단순 객체]
    C --> C1[미리 정의된 응답]
    D --> D1[호출 정보 기록]
    E --> E1[동작 검증]
    F --> F1[간단한 구현체]
```

### 4.2 Mock 객체 사용 예시
```java
// Mockito를 사용한 예시
@Test
public void shouldSendWelcomeEmail() {
    // Mock 생성
    EmailService emailService = mock(EmailService.class);
    UserService userService = new UserService(emailService);

    // 테스트 수행
    userService.register("user@example.com");

    // Mock 검증
    verify(emailService).sendWelcomeEmail("user@example.com");
}
```

## 5. 테스트 커버리지

### 5.1 커버리지 유형
- **구문 커버리지:** 코드 라인 실행 비율
- **분기 커버리지:** 조건문의 각 분기 실행 비율
- **경로 커버리지:** 가능한 실행 경로 테스트 비율

### 5.2 커버리지 측정
```python
# Python coverage.py 사용 예시
"""
$ coverage run -m pytest test_calculator.py
$ coverage report
Name                  Stmts   Miss  Cover
-----------------------------------------
calculator.py            20      4    80%
test_calculator.py       15      0   100%
-----------------------------------------
TOTAL                   35      4    89%
"""
```

## 6. 실무 예제

### 6.1 계산기 클래스 테스트
```python
class Calculator:
    def add(self, a, b):
        return a + b

    def divide(self, a, b):
        if b == 0:
            raise ValueError("Cannot divide by zero")
        return a / b

class TestCalculator:
    def setup_method(self):
        self.calc = Calculator()

    def test_add(self):
        assert self.calc.add(2, 3) == 5
        assert self.calc.add(-1, 1) == 0
        assert self.calc.add(0, 0) == 0

    def test_divide(self):
        assert self.calc.divide(6, 2) == 3
        assert self.calc.divide(5, 2) == 2.5

    def test_divide_by_zero(self):
        with pytest.raises(ValueError):
            self.calc.divide(5, 0)
```

### 6.2 사용자 서비스 테스트
```typescript
describe('UserService', () => {
    let userService: UserService;
    let userRepository: MockUserRepository;

    beforeEach(() => {
        userRepository = new MockUserRepository();
        userService = new UserService(userRepository);
    });

    test('should create user successfully', async () => {
        // Arrange
        const userData = {
            email: 'test@example.com',
            password: 'password123'
        };

        // Act
        const user = await userService.createUser(userData);

        // Assert
        expect(user).toBeDefined();
        expect(user.email).toBe(userData.email);
        expect(user.isActive).toBe(true);
    });
});
```

## 7. 모범 사례

### 7.1 테스트 작성 가이드라인
- 하나의 테스트는 하나의 개념만 테스트
- 테스트 이름은 명확하고 설명적으로
- 테스트 코드도 프로덕션 코드만큼 깔끔하게 관리
- 불필요한 테스트 피하기

### 7.2 안티 패턴
- 테스트 간 의존성 생성
- 불안정한 테스트 작성
- 너무 많은 설정이 필요한 테스트
- 비결정적인 테스트

## 8. 도구 및 프레임워크

### 8.1 주요 테스팅 프레임워크
- **Java:** JUnit, TestNG
- **Python:** pytest, unittest
- **JavaScript:** Jest, Mocha
- **.NET:** NUnit, MSTest
- **Go:** testing package

### 8.2 모킹 프레임워크
- **Java:** Mockito, EasyMock
- **Python:** unittest.mock, pytest-mock
- **JavaScript:** Jest, Sinon.js

## 📌 기억해두면 좋은 영어 표현

- **Unit Under Test (UUT):** 테스트 대상 단위
- **Test Fixture:** 테스트를 위한 고정된 상태나 환경
- **Test Suite:** 관련된 테스트들의 모음
- **Test Case:** 특정 기능이나 요구사항을 검증하는 테스트
- **Assertion:** 테스트 조건 검증문
- **Test Coverage:** 테스트 커버리지
- **Test Double:** 테스트용 대역

## ❓ 영어로 질문하기

- **한글:** 단위 테스트에서 모킹은 언제 사용해야 하나요?
- **영어:** "When should I use mocking in unit tests?"

- **한글:** 좋은 단위 테스트의 특징은 무엇인가요?
- **영어:** "What are the characteristics of a good unit test?"

- **한글:** 테스트 커버리지를 높이는 효과적인 방법은 무엇인가요?
- **영어:** "What are effective ways to increase test coverage?"

## 🚀 도움되는 정보

1. **실무 경험 강조 포인트:**
  - TDD 실천 경험
  - 테스트 자동화 구축 경험
  - 테스트 커버리지 개선 사례
  - 레거시 코드 테스트 전략 수립

2. **필요한 기술 스택:**
  - 단위 테스트 프레임워크 (JUnit, pytest 등)
  - 모킹 프레임워크 (Mockito, unittest.mock 등)
  - CI/CD 도구에서의 테스트 자동화
  - 코드 커버리지 도구

3. **포트폴리오 작성 팁:**
  - 테스트 코드가 포함된 프로젝트 공개
  - 테스트 커버리지 리포트 포함
  - 테스트 전략 문서화
  - 실제 버그 발견 사례 포함