# 1-1. 아키텍처 기본 개념 (Week 1-2)

## 📚 학습 목표

- 소프트웨어 아키텍처의 정의와 중요성 이해
- 좋은 아키텍처의 특징 파악
- 관심사의 분리(Separation of Concerns) 개념 습득
- 실제 프로젝트에서 아키텍처 문제점 발견 능력 배양

---

## 1. 소프트웨어 아키텍처란?

### 정의

> **소프트웨어 아키텍처**는 시스템의 구조, 컴포넌트, 그들 간의 관계, 그리고 설계와 진화를 지배하는 원칙들의 집합입니다.

```kotlin
/**
 * 아키텍처는 다음을 포함합니다:
 * 
 * 1. 구조 (Structure): 시스템을 어떻게 구성할 것인가?
 * 2. 컴포넌트 (Components): 어떤 주요 구성 요소들이 있는가?
 * 3. 관계 (Relationships): 컴포넌트들이 어떻게 상호작용하는가?
 * 4. 원칙 (Principles): 어떤 규칙과 가이드라인을 따르는가?
 */
```

### 왜 아키텍처가 중요한가?

```kotlin
/**
 * 나쁜 아키텍처의 결과:
 * - 코드 수정이 어렵다 (한 곳을 고치면 여러 곳이 깨진다)
 * - 새로운 기능 추가가 느리다
 * - 버그가 자주 발생한다
 * - 테스트가 어렵다
 * - 팀원들이 코드를 이해하기 어렵다
 * 
 * 좋은 아키텍처의 결과:
 * - 변경에 유연하다
 * - 새로운 기능 추가가 빠르다
 * - 버그가 적고 발견하기 쉽다
 * - 테스트가 쉽다
 * - 팀원들이 코드를 쉽게 이해한다
 */
```

---

## 2. 나쁜 아키텍처 vs 좋은 아키텍처

### ❌ 나쁜 예: 모든 것이 한 곳에 (God Class)

```kotlin
// UserController.kt - 모든 로직이 컨트롤러에!
@RestController
class UserController {
    
    @PostMapping("/users")
    fun createUser(@RequestBody request: CreateUserRequest): ResponseEntity<UserResponse> {
        // 1. 입력 검증 로직
        if (request.email.isEmpty()) {
            return ResponseEntity.badRequest().body(
                UserResponse(error = "이메일은 필수입니다")
            )
        }
        if (!request.email.contains("@")) {
            return ResponseEntity.badRequest().body(
                UserResponse(error = "올바른 이메일 형식이 아닙니다")
            )
        }
        if (request.password.length < 8) {
            return ResponseEntity.badRequest().body(
                UserResponse(error = "비밀번호는 8자 이상이어야 합니다")
            )
        }
        
        // 2. 중복 확인 로직
        val connection = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/mydb",
            "root",
            "password"
        )
        val checkQuery = "SELECT COUNT(*) FROM users WHERE email = ?"
        val checkStmt = connection.prepareStatement(checkQuery)
        checkStmt.setString(1, request.email)
        val rs = checkStmt.executeQuery()
        rs.next()
        if (rs.getInt(1) > 0) {
            connection.close()
            return ResponseEntity.badRequest().body(
                UserResponse(error = "이미 존재하는 이메일입니다")
            )
        }
        
        // 3. 비밀번호 암호화 로직
        val salt = ByteArray(16)
        SecureRandom().nextBytes(salt)
        val spec = PBEKeySpec(request.password.toCharArray(), salt, 65536, 128)
        val factory = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA1")
        val hash = factory.generateSecret(spec).encoded
        val hashedPassword = Base64.getEncoder().encodeToString(hash)
        
        // 4. 데이터베이스 저장 로직
        val insertQuery = """
            INSERT INTO users (name, email, password, created_at) 
            VALUES (?, ?, ?, ?)
        """
        val insertStmt = connection.prepareStatement(insertQuery)
        insertStmt.setString(1, request.name)
        insertStmt.setString(2, request.email)
        insertStmt.setString(3, hashedPassword)
        insertStmt.setTimestamp(4, Timestamp(System.currentTimeMillis()))
        insertStmt.executeUpdate()
        
        // 5. 이메일 발송 로직
        val props = Properties()
        props["mail.smtp.host"] = "smtp.gmail.com"
        props["mail.smtp.port"] = "587"
        props["mail.smtp.auth"] = "true"
        val session = Session.getInstance(props)
        val message = MimeMessage(session)
        message.setFrom(InternetAddress("noreply@example.com"))
        message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(request.email))
        message.subject = "회원가입을 환영합니다"
        message.setText("${request.name}님, 회원가입이 완료되었습니다.")
        Transport.send(message)
        
        connection.close()
        
        return ResponseEntity.ok(
            UserResponse(
                id = 1,
                name = request.name,
                email = request.email
            )
        )
    }
    
    @GetMapping("/users/{id}")
    fun getUser(@PathVariable id: Long): ResponseEntity<UserResponse> {
        // 또 다시 데이터베이스 연결 코드...
        val connection = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/mydb",
            "root",
            "password"
        )
        // ... 반복되는 코드
    }
}

/**
 * 문제점:
 * 1. 너무 많은 책임 (검증, DB 접근, 암호화, 이메일 발송)
 * 2. 코드 중복 (DB 연결 코드가 여러 곳에)
 * 3. 테스트 불가능 (외부 의존성이 하드코딩)
 * 4. 변경 어려움 (DB를 바꾸려면 모든 메서드 수정)
 * 5. 가독성 최악 (100줄 넘는 메서드)
 */
```

### ✅ 좋은 예: 관심사의 분리

```kotlin
// 1. Controller Layer - HTTP 요청/응답 처리만
@RestController
@RequestMapping("/api/users")
class UserController(
    private val userService: UserService
) {
    @PostMapping
    fun createUser(@RequestBody request: CreateUserRequest): ResponseEntity<UserResponse> {
        return try {
            val user = userService.createUser(request)
            ResponseEntity.ok(UserResponse.from(user))
        } catch (e: DuplicateEmailException) {
            ResponseEntity.badRequest().body(
                UserResponse(error = e.message)
            )
        } catch (e: ValidationException) {
            ResponseEntity.badRequest().body(
                UserResponse(error = e.message)
            )
        }
    }
    
    @GetMapping("/{id}")
    fun getUser(@PathVariable id: Long): ResponseEntity<UserResponse> {
        val user = userService.getUser(id)
        return ResponseEntity.ok(UserResponse.from(user))
    }
}

// 2. Service Layer - 비즈니스 로직 처리
@Service
class UserService(
    private val userRepository: UserRepository,
    private val passwordEncoder: PasswordEncoder,
    private val emailService: EmailService,
    private val userValidator: UserValidator
) {
    @Transactional
    fun createUser(request: CreateUserRequest): User {
        // 검증
        userValidator.validate(request)
        
        // 중복 확인
        if (userRepository.existsByEmail(request.email)) {
            throw DuplicateEmailException("이미 존재하는 이메일입니다")
        }
        
        // 사용자 생성
        val user = User(
            name = request.name,
            email = request.email,
            password = passwordEncoder.encode(request.password)
        )
        
        // 저장
        val savedUser = userRepository.save(user)
        
        // 환영 이메일 발송 (비동기)
        emailService.sendWelcomeEmail(savedUser.email, savedUser.name)
        
        return savedUser
    }
    
    fun getUser(id: Long): User {
        return userRepository.findById(id)
            ?: throw UserNotFoundException("사용자를 찾을 수 없습니다")
    }
}

// 3. Validator - 검증 로직 분리
@Component
class UserValidator {
    fun validate(request: CreateUserRequest) {
        require(request.email.isNotEmpty()) { "이메일은 필수입니다" }
        require(request.email.contains("@")) { "올바른 이메일 형식이 아닙니다" }
        require(request.password.length >= 8) { "비밀번호는 8자 이상이어야 합니다" }
        require(request.name.isNotEmpty()) { "이름은 필수입니다" }
    }
}

// 4. Repository Layer - 데이터 접근 로직
interface UserRepository {
    fun save(user: User): User
    fun findById(id: Long): User?
    fun existsByEmail(email: String): Boolean
}

@Repository
class UserRepositoryImpl(
    private val jdbcTemplate: JdbcTemplate
) : UserRepository {
    override fun save(user: User): User {
        val sql = """
            INSERT INTO users (name, email, password, created_at) 
            VALUES (?, ?, ?, ?)
        """
        jdbcTemplate.update(
            sql,
            user.name,
            user.email,
            user.password,
            Timestamp.from(Instant.now())
        )
        return user
    }
    
    override fun findById(id: Long): User? {
        val sql = "SELECT * FROM users WHERE id = ?"
        return jdbcTemplate.queryForObject(sql, UserRowMapper(), id)
    }
    
    override fun existsByEmail(email: String): Boolean {
        val sql = "SELECT COUNT(*) FROM users WHERE email = ?"
        val count = jdbcTemplate.queryForObject(sql, Int::class.java, email)
        return count != null && count > 0
    }
}

// 5. Email Service - 이메일 발송 로직
@Service
class EmailService(
    private val mailSender: JavaMailSender
) {
    @Async
    fun sendWelcomeEmail(email: String, name: String) {
        val message = mailSender.createMimeMessage()
        val helper = MimeMessageHelper(message, true, "UTF-8")
        
        helper.setFrom("noreply@example.com")
        helper.setTo(email)
        helper.setSubject("회원가입을 환영합니다")
        helper.setText("${name}님, 회원가입이 완료되었습니다.")
        
        mailSender.send(message)
    }
}

// 6. Password Encoder - 암호화 로직
@Component
class PasswordEncoder {
    fun encode(rawPassword: String): String {
        val salt = ByteArray(16)
        SecureRandom().nextBytes(salt)
        val spec = PBEKeySpec(rawPassword.toCharArray(), salt, 65536, 128)
        val factory = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA1")
        val hash = factory.generateSecret(spec).encoded
        return Base64.getEncoder().encodeToString(hash)
    }
}

// 7. Domain Model
data class User(
    val id: Long? = null,
    val name: String,
    val email: String,
    val password: String,
    val createdAt: Instant = Instant.now()
)

/**
 * 개선점:
 * 1. 단일 책임: 각 클래스가 하나의 책임만 가짐
 * 2. 재사용성: 각 컴포넌트를 다른 곳에서도 사용 가능
 * 3. 테스트 용이: Mock을 이용한 단위 테스트 가능
 * 4. 유지보수성: 변경이 필요한 부분만 수정
 * 5. 가독성: 각 클래스가 짧고 명확함
 */
```

---

## 3. 관심사의 분리 (Separation of Concerns)

### 개념

```kotlin
/**
 * 관심사의 분리 (SoC)란?
 * 
 * 프로그램을 서로 다른 관심사(기능)에 따라 
 * 별도의 섹션으로 나누는 설계 원칙
 * 
 * 각 섹션은 하나의 관심사만 다루어야 함
 */
```

### 계층별 관심사

````artifact
id: architecture-layers-diagram
name: 아키텍처 계층 다이어그램
type: mermaid
content: |-
  graph TB
      subgraph "Presentation Layer"
          A[Controller]
          A1[HTTP 요청/응답 처리]
          A2[데이터 변환 DTO]
          A3[에러 핸들링]
      end
      
      subgraph "Business Layer"
          B[Service]
          B1[비즈니스 로직]
          B2[트랜잭션 관리]
          B3[검증 로직]
      end
      
      subgraph "Persistence Layer"
          C[Repository]
          C1[데이터베이스 접근]
          C2[쿼리 실행]
          C3[데이터 매핑]
      end
      
      subgraph "Domain Layer"
          D[Entity/Model]
          D1[비즈니스 규칙]
          D2[도메인 로직]
      end
      
      A --> B
      B --> C
      B --> D
      C --> D
      
      style A fill:#ff6b6b,stroke:#c92a2a,color:#fff
      style B fill:#4ecdc4,stroke:#0a9396,color:#fff
      style C fill:#95e1d3,stroke:#38b000,color:#000
      style D fill:#ffd93d,stroke:#f77f00,color:#000
````

### 실제 예제: 주문 시스템

```kotlin
// 1. Presentation Layer (Controller)
@RestController
@RequestMapping("/api/orders")
class OrderController(
    private val orderService: OrderService
) {
    // 관심사: HTTP 요청 처리, 응답 변환
    @PostMapping
    fun createOrder(@RequestBody request: CreateOrderRequest): ResponseEntity<OrderResponse> {
        val order = orderService.createOrder(request)
        return ResponseEntity.ok(OrderResponse.from(order))
    }
    
    @GetMapping("/{id}")
    fun getOrder(@PathVariable id: Long): ResponseEntity<OrderResponse> {
        val order = orderService.getOrder(id)
        return ResponseEntity.ok(OrderResponse.from(order))
    }
}

// 2. Business Layer (Service)
@Service
class OrderService(
    private val orderRepository: OrderRepository,
    private val productRepository: ProductRepository,
    private val paymentService: PaymentService,
    private val inventoryService: InventoryService
) {
    // 관심사: 비즈니스 로직, 트랜잭션
    @Transactional
    fun createOrder(request: CreateOrderRequest): Order {
        // 1. 상품 정보 조회
        val products = productRepository.findAllById(
            request.items.map { it.productId }
        )
        
        // 2. 재고 확인
        products.forEach { product ->
            val requestedQty = request.items
                .find { it.productId == product.id }?.quantity ?: 0
            
            if (!inventoryService.hasStock(product.id, requestedQty)) {
                throw InsufficientStockException("재고가 부족합니다: ${product.name}")
            }
        }
        
        // 3. 주문 생성
        val order = Order.create(
            userId = request.userId,
            items = request.items.map { item ->
                val product = products.find { it.id == item.productId }!!
                OrderItem(
                    productId = product.id,
                    productName = product.name,
                    quantity = item.quantity,
                    price = product.price
                )
            }
        )
        
        // 4. 결제 처리
        val paymentResult = paymentService.processPayment(
            orderId = order.id!!,
            amount = order.totalAmount,
            paymentMethod = request.paymentMethod
        )
        
        if (!paymentResult.isSuccess) {
            throw PaymentFailedException("결제에 실패했습니다")
        }
        
        // 5. 재고 차감
        order.items.forEach { item ->
            inventoryService.decreaseStock(item.productId, item.quantity)
        }
        
        // 6. 주문 저장
        order.complete()
        return orderRepository.save(order)
    }
    
    fun getOrder(id: Long): Order {
        return orderRepository.findById(id)
            ?: throw OrderNotFoundException("주문을 찾을 수 없습니다")
    }
}

// 3. Persistence Layer (Repository)
interface OrderRepository {
    // 관심사: 데이터 접근
    fun save(order: Order): Order
    fun findById(id: Long): Order?
    fun findByUserId(userId: Long): List<Order>
}

@Repository
class OrderRepositoryImpl(
    private val jdbcTemplate: JdbcTemplate
) : OrderRepository {
    override fun save(order: Order): Order {
        val sql = """
            INSERT INTO orders (user_id, total_amount, status, created_at)
            VALUES (?, ?, ?, ?)
        """
        jdbcTemplate.update(
            sql,
            order.userId,
            order.totalAmount,
            order.status.name,
            Timestamp.from(order.createdAt)
        )
        
        // 주문 항목 저장
        order.items.forEach { item ->
            saveOrderItem(order.id!!, item)
        }
        
        return order
    }
    
    private fun saveOrderItem(orderId: Long, item: OrderItem) {
        val sql = """
            INSERT INTO order_items (order_id, product_id, product_name, quantity, price)
            VALUES (?, ?, ?, ?, ?)
        """
        jdbcTemplate.update(
            sql,
            orderId,
            item.productId,
            item.productName,
            item.quantity,
            item.price
        )
    }
    
    override fun findById(id: Long): Order? {
        // 쿼리 실행 및 매핑
        // ...
    }
    
    override fun findByUserId(userId: Long): List<Order> {
        // 쿼리 실행 및 매핑
        // ...
    }
}

// 4. Domain Layer (Entity)
data class Order(
    val id: Long? = null,
    val userId: Long,
    val items: List<OrderItem>,
    var status: OrderStatus = OrderStatus.PENDING,
    val createdAt: Instant = Instant.now()
) {
    // 관심사: 비즈니스 규칙, 도메인 로직
    val totalAmount: BigDecimal
        get() = items.sumOf { it.totalPrice }
    
    fun complete() {
        require(status == OrderStatus.PENDING) {
            "대기 중인 주문만 완료할 수 있습니다"
        }
        status = OrderStatus.COMPLETED
    }
    
    fun cancel() {
        require(status == OrderStatus.PENDING) {
            "대기 중인 주문만 취소할 수 있습니다"
        }
        status = OrderStatus.CANCELLED
    }
    
    companion object {
        fun create(userId: Long, items: List<OrderItem>): Order {
            require(items.isNotEmpty()) { "주문 항목이 비어있습니다" }
            return Order(userId = userId, items = items)
        }
    }
}

data class OrderItem(
    val productId: Long,
    val productName: String,
    val quantity: Int,
    val price: BigDecimal
) {
    val totalPrice: BigDecimal
        get() = price * quantity.toBigDecimal()
}

enum class OrderStatus {
    PENDING, COMPLETED, CANCELLED
}
```

---

## 4. 좋은 아키텍처의 특징

### 1. 변경 용이성 (Changeability)

```kotlin
/**
 * 나쁜 예: 결제 방식을 변경하려면 여러 곳 수정
 */
class OrderService {
    fun processPayment(amount: BigDecimal) {
        // 카드 결제 로직이 하드코딩
        val cardApi = CardPaymentAPI()
        cardApi.charge(amount)
    }
}

/**
 * 좋은 예: 결제 방식을 쉽게 교체 가능
 */
interface PaymentProcessor {
    fun process(amount: BigDecimal): PaymentResult
}

class CardPaymentProcessor : PaymentProcessor {
    override fun process(amount: BigDecimal): PaymentResult {
        // 카드 결제
    }
}

class KakaoPaymentProcessor : PaymentProcessor {
    override fun process(amount: BigDecimal): PaymentResult {
        // 카카오페이
    }
}

class OrderService(
    private val paymentProcessor: PaymentProcessor  // 주입받음
) {
    fun processPayment(amount: BigDecimal) {
        paymentProcessor.process(amount)
    }
}
```

### 2. 테스트 용이성 (Testability)

```kotlin
/**
 * 나쁜 예: 테스트 불가능
 */
class UserService {
    fun createUser(email: String) {
        // 실제 DB에 직접 연결
        val connection = DriverManager.getConnection("jdbc:mysql://...")
        // 테스트할 때마다 실제 DB 필요!
    }
}

/**
 * 좋은 예: Mock을 이용한 테스트 가능
 */
class UserService(
    private val userRepository: UserRepository  // 인터페이스
) {
    fun createUser(email: String): User {
        val user = User(email = email)
        return userRepository.save(user)
    }
}

// 테스트 코드
class UserServiceTest {
    @Test
    fun `사용자 생성 테스트`() {
        // Mock 리포지토리 사용
        val mockRepository = mockk<UserRepository>()
        every { mockRepository.save(any()) } returns User(id = 1, email = "test@test.com")
        
        val service = UserService(mockRepository)
        val user = service.createUser("test@test.com")
        
        assertEquals("test@test.com", user.email)
        verify { mockRepository.save(any()) }
    }
}
```

### 3. 확장성 (Scalability)

```kotlin
/**
 * 나쁜 예: 새로운 기능 추가 시 기존 코드 수정
 */
class NotificationService {
    fun send(message: String, type: String) {
        when (type) {
            "EMAIL" -> sendEmail(message)
            "SMS" -> sendSms(message)
            // 새로운 타입 추가 시 이 코드를 수정해야 함!
        }
    }
}

/**
 * 좋은 예: 새로운 기능 추가 시 기존 코드 수정 불필요
 */
interface NotificationSender {
    fun send(message: String)
}

class EmailNotificationSender : NotificationSender {
    override fun send(message: String) {
        // 이메일 발송
    }
}

class SmsNotificationSender : NotificationSender {
    override fun send(message: String) {
        // SMS 발송
    }
}

// 새로운 타입 추가 - 기존 코드 수정 불필요!
class PushNotificationSender : NotificationSender {
    override fun send(message: String) {
        // 푸시 알림
    }
}

class NotificationService(
    private val senders: Map<NotificationType, NotificationSender>
) {
    fun send(message: String, type: NotificationType) {
        val sender = senders[type] 
            ?: throw IllegalArgumentException("지원하지 않는 알림 타입")
        sender.send(message)
    }
}
```

### 4. 가독성 (Readability)

```kotlin
/**
 * 나쁜 예: 무슨 일을 하는지 이해하기 어려움
 */
fun p(u: User): Boolean {
    val d = System.currentTimeMillis() - u.c
    return d > 86400000 && u.s == 1
}

/**
 * 좋은 예: 의도가 명확함
 */
fun isEligibleForPremiumUpgrade(user: User): Boolean {
    val daysSinceCreation = Duration.between(user.createdAt, Instant.now()).toDays()
    val hasActiveSubscription = user.subscriptionStatus == SubscriptionStatus.ACTIVE
    
    return daysSinceCreation > 1 && hasActiveSubscription
}
```

---

## 5. 실습 과제

### 과제 1: 현재 프로젝트 분석

```markdown
# 프로젝트 아키텍처 분석

## 1. 현재 구조
- 어떤 계층으로 나뉘어 있는가?
- 각 계층의 책임은 무엇인가?

## 2. 문제점 찾기
- [ ] God Class가 있는가?
- [ ] 중복 코드가 있는가?
- [ ] 테스트하기 어려운 코드가 있는가?
- [ ] 한 클래스가 여러 책임을 가지고 있는가?

## 3. 개선 방안
- 어떻게 리팩토링할 수 있는가?
- 어떤 계층으로 분리할 수 있는가?
```

### 과제 2: 간단한 CRUD 리팩토링

```kotlin
/**
 * 다음 코드를 관심사의 분리 원칙에 따라 리팩토링하세요
 */

// Before: 모든 로직이 한 곳에
@RestController
class ProductController {
    @GetMapping("/products")
    fun getProducts(): List<Product> {
        val connection = DriverManager.getConnection("jdbc:mysql://...")
        val statement = connection.createStatement()
        val rs = statement.executeQuery("SELECT * FROM products")
        
        val products = mutableListOf<Product>()
        while (rs.next()) {
            products.add(
                Product(
                    id = rs.getLong("id"),
                    name = rs.getString("name"),
                    price = rs.getBigDecimal("price")
                )
            )
        }
        connection.close()
        return products
    }
}

// TODO: Controller, Service, Repository로 분리하세요
```

---

## 📝 정리

### 핵심 개념

```
1. 소프트웨어 아키텍처 = 구조 + 컴포넌트 + 관계 + 원칙

2. 관심사의 분리 (SoC)
   - Presentation Layer: HTTP 처리
   - Business Layer: 비즈니스 로직
   - Persistence Layer: 데이터 접근
   - Domain Layer: 도메인 모델

3. 좋은 아키텍처의 특징
   - 변경 용이성
   - 테스트 용이성
   - 확장성
   - 가독성
```
