# 코틀린 테스트 메서드 정리

코틀린에서 사용하는 다양한 테스트 라이브러리와 메서드들을 정리해드리겠습니다. 크게 JUnit, AssertJ, Mockito, MockK 등의 라이브러리로 나눌 수 있습니다.

## 1. JUnit 5 기본 어노테이션

```kotlin
import org.junit.jupiter.api.*
```

- **@Test**: 테스트 메서드 표시
- **@DisplayName**: 테스트에 표시될 이름 지정
- **@BeforeEach**: 각 테스트 메서드 실행 전에 실행
- **@AfterEach**: 각 테스트 메서드 실행 후에 실행
- **@BeforeAll**: 모든 테스트 실행 전에 한 번 실행 (static 메서드여야 함)
- **@AfterAll**: 모든 테스트 실행 후에 한 번 실행 (static 메서드여야 함)
- **@Disabled**: 테스트 비활성화
- **@Nested**: 중첩 테스트 클래스 정의
- **@ParameterizedTest**: 파라미터화된 테스트 정의
- **@ValueSource**, **@CsvSource**, **@MethodSource**: 파라미터화된 테스트의 데이터 소스 정의

## 2. JUnit 5 기본 Assertions

```kotlin
import org.junit.jupiter.api.Assertions.*
```

- **assertEquals(expected, actual)**: 두 값이 같은지 확인
- **assertNotEquals(expected, actual)**: 두 값이 다른지 확인
- **assertTrue(condition)**: 조건이 참인지 확인
- **assertFalse(condition)**: 조건이 거짓인지 확인
- **assertNull(actual)**: 값이 null인지 확인
- **assertNotNull(actual)**: 값이 null이 아닌지 확인
- **assertThrows<ExceptionType> { code }**: 코드 블록이 특정 예외를 던지는지 확인
- **assertDoesNotThrow { code }**: 코드 블록이 예외를 던지지 않는지 확인
- **assertAll { assertions }**: 여러 assertion을 그룹화하여 모든 실패를 한번에 보고
- **fail()**: 테스트 실패 강제

## 3. AssertJ

```kotlin
import org.assertj.core.api.Assertions.*
```

AssertJ는 더 풍부하고 유창한(fluent) API를 제공하는 assertion 라이브러리입니다.

### 기본 Assertions

- **assertThat(actual).isEqualTo(expected)**: 두 값이 같은지 확인
- **assertThat(actual).isNotEqualTo(expected)**: 두 값이 다른지 확인
- **assertThat(actual).isNull()**: 값이 null인지 확인
- **assertThat(actual).isNotNull()**: 값이 null이 아닌지 확인
- **assertThat(condition).isTrue()**: 조건이 참인지 확인
- **assertThat(condition).isFalse()**: 조건이 거짓인지 확인

### 컬렉션 관련 Assertions

- **assertThat(collection).isEmpty()**: 컬렉션이 비어있는지 확인
- **assertThat(collection).isNotEmpty()**: 컬렉션이 비어있지 않은지 확인
- **assertThat(collection).hasSize(n)**: 컬렉션 크기 확인
- **assertThat(collection).contains(elements...)**: 컬렉션에 특정 요소가 포함되어 있는지 확인
- **assertThat(collection).containsExactly(elements...)**: 컬렉션이 정확히 지정된 요소만 포함하는지 확인
- **assertThat(collection).containsExactlyInAnyOrder(elements...)**: 순서 무관하게 정확한 요소를 포함하는지 확인

### 예외 관련 Assertions

- **assertThatThrownBy { code }.isInstanceOf(ExceptionType::class.java)**: 코드가 특정 예외를 던지는지 확인
- **assertThatExceptionOfType(ExceptionType::class.java).isThrownBy { code }**: 코드가 특정 예외를 던지는지 확인
- **assertThatCode { code }.doesNotThrowAnyException()**: 코드가 예외를 던지지 않는지 확인

### 문자열 관련 Assertions

- **assertThat(string).startsWith(prefix)**: 문자열이 특정 접두사로 시작하는지 확인
- **assertThat(string).endsWith(suffix)**: 문자열이 특정 접미사로 끝나는지 확인
- **assertThat(string).contains(substring)**: 문자열이 특정 부분 문자열을 포함하는지 확인
- **assertThat(string).matches(regex)**: 문자열이 정규식과 일치하는지 확인

## 4. Mockito

```kotlin
import org.mockito.Mockito.*
```

Mockito는 Java 기반의 모킹 프레임워크로, 코틀린에서도 사용할 수 있습니다.

- **mock(Class<T>)**: 클래스의 모의 객체 생성
- **when(mock.method()).thenReturn(value)**: 모의 객체의 메서드 호출 시 반환할 값 지정
- **when(mock.method()).thenThrow(exception)**: 모의 객체의 메서드 호출 시 던질 예외 지정
- **verify(mock).method()**: 모의 객체의 메서드가 호출되었는지 확인
- **verify(mock, times(n)).method()**: 모의 객체의 메서드가 n번 호출되었는지 확인
- **verify(mock, never()).method()**: 모의 객체의 메서드가 호출되지 않았는지 확인
- **verifyNoMoreInteractions(mock)**: 더 이상의 상호작용이 없는지 확인
- **reset(mock)**: 모의 객체 초기화

## 5. MockK (코틀린 전용 모킹 라이브러리)

```kotlin
import io.mockk.*
```

MockK는 코틀린을 위해 특별히 설계된 모킹 라이브러리입니다.

### 모의 객체 생성

- **mockk<Type>()**: 느슨한(relaxed=false) 모의 객체 생성
- **mockk<Type>(relaxed = true)**: 느슨한 모의 객체 생성 (기본 값 반환)
- **spyk(obj)**: 실제 객체를 스파이로 만들어 일부 메서드만 모킹

### 동작 정의

- **every { mock.method() } returns value**: 모의 객체의 메서드 호출 시 반환할 값 지정
- **every { mock.method() } throws exception**: 모의 객체의 메서드 호출 시 던질 예외 지정
- **every { mock.method() } answers { callOriginal() }**: 원본 메서드 호출
- **every { mock.method() } just runs**: 반환 값 없이 실행만 함
- **every { mock.method(capture(slot)) } returns value**: 인자 캡처
- **coEvery { mock.suspendMethod() } returns value**: 코루틴 함수 모킹

### 검증

- **verify { mock.method() }**: 모의 객체의 메서드가 호출되었는지 확인
- **verify(exactly = n) { mock.method() }**: 모의 객체의 메서드가 정확히 n번 호출되었는지 확인
- **verify(atLeast = n) { mock.method() }**: 모의 객체의 메서드가 최소 n번 호출되었는지 확인
- **verify(atMost = n) { mock.method() }**: 모의 객체의 메서드가 최대 n번 호출되었는지 확인
- **verifySequence { mock.method1(); mock.method2() }**: 메서드 호출 순서 확인
- **verifyAll { mock.method1(); mock.method2() }**: 모든 메서드가 호출되었는지 확인 (순서 무관)
- **confirmVerified(mock)**: 모든 상호작용이 확인되었는지 검증
- **coVerify { mock.suspendMethod() }**: 코루틴 함수 호출 검증

### 슬롯과 캡처

- **slot<Type>()**: 인자를 캡처할 슬롯 생성
- **captured**: 캡처된 값 접근

## 6. Kotest (코틀린 전용 테스트 프레임워크)

```kotlin
import io.kotest.*
```

Kotest는 코틀린을 위한 종합 테스트 프레임워크로, 다양한 테스트 스타일과 matcher를 제공합니다.

### 테스트 스타일

- **StringSpec**: 문자열 기반 테스트 명세
- **FunSpec**: 함수 기반 테스트 명세
- **BehaviorSpec**: BDD 스타일 테스트 (given/when/then)
- **DescribeSpec**: 중첩된 describe/it 스타일
- **ShouldSpec**: should 키워드 기반 스타일
- **WordSpec**: 영어 문장 스타일 테스트

### Matchers

- **shouldBe(expected)**: 값이 기대값과 같은지 확인
- **shouldNotBe(expected)**: 값이 기대값과 다른지 확인
- **shouldBeNull()**: 값이 null인지 확인
- **shouldNotBeNull()**: 값이 null이 아닌지 확인
- **shouldContain(element)**: 컬렉션이 요소를 포함하는지 확인
- **shouldHaveSize(n)**: 컬렉션 크기 확인
- **shouldThrow<ExceptionType>()**: 코드 블록이 예외를 던지는지 확인

## 사용 예시

### JUnit + AssertJ + MockK 조합 예시

```kotlin
@DisplayName("상품 서비스 테스트")
class ProductServiceTest {

    private val productRepository = mockk<ProductRepository>()
    private val productService = ProductService(productRepository)

    @Test
    @DisplayName("상품 ID로 상품을 조회할 수 있다")
    fun getProductById() {
        // Given
        val productId = 1L
        val expectedProduct = Product(id = productId, name = "테스트 상품", price = 10000)
        every { productRepository.findById(productId) } returns expectedProduct

        // When
        val actualProduct = productService.getProductById(productId)

        // Then
        assertThat(actualProduct).isEqualTo(expectedProduct)
        verify(exactly = 1) { productRepository.findById(productId) }
    }

    @Test
    @DisplayName("존재하지 않는 상품 ID로 조회시 예외가 발생한다")
    fun getProductByIdNotFound() {
        // Given
        val productId = 999L
        every { productRepository.findById(productId) } returns null

        // When & Then
        assertThatThrownBy { productService.getProductById(productId) }
            .isInstanceOf(ProductNotFoundException::class.java)
            .hasMessage("Product not found with id: $productId")

        verify(exactly = 1) { productRepository.findById(productId) }
    }
}
```

### Kotest + MockK 조합 예시

```kotlin
class ProductServiceTest : StringSpec({
    val productRepository = mockk<ProductRepository>()
    val productService = ProductService(productRepository)

    "상품 ID로 상품을 조회할 수 있다" {
        // Given
        val productId = 1L
        val expectedProduct = Product(id = productId, name = "테스트 상품", price = 10000)
        every { productRepository.findById(productId) } returns expectedProduct

        // When
        val actualProduct = productService.getProductById(productId)

        // Then
        actualProduct shouldBe expectedProduct
        verify(exactly = 1) { productRepository.findById(productId) }
    }

    "존재하지 않는 상품 ID로 조회시 예외가 발생한다" {
        // Given
        val productId = 999L
        every { productRepository.findById(productId) } returns null

        // When & Then
        val exception = shouldThrow<ProductNotFoundException> {
            productService.getProductById(productId)
        }
        exception.message shouldBe "Product not found with id: $productId"

        verify(exactly = 1) { productRepository.findById(productId) }
    }
})
```

## 라이브러리 의존성 추가 방법

### Gradle (build.gradle.kts)

```kotlin
dependencies {
    // JUnit 5
    testImplementation("org.junit.jupiter:junit-jupiter-api:5.10.0")
    testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:5.10.0")
    
    // AssertJ
    testImplementation("org.assertj:assertj-core:3.24.2")
    
    // MockK
    testImplementation("io.mockk:mockk:1.13.5")
    
    // Kotest
    testImplementation("io.kotest:kotest-runner-junit5:5.6.2")
    testImplementation("io.kotest:kotest-assertions-core:5.6.2")
    
    // Mockito (Java 기반 모킹 라이브러리)
    testImplementation("org.mockito:mockito-core:5.3.1")
    testImplementation("org.mockito.kotlin:mockito-kotlin:5.0.0")
}

tasks.test {
    useJUnitPlatform()
}
```

각 라이브러리는 독립적으로 사용할 수도 있고, 위 예시처럼 함께 조합해서 사용할 수도 있습니다. 프로젝트 요구사항과 팀의 선호도에 따라 적절한 조합을 선택하시면 됩니다.