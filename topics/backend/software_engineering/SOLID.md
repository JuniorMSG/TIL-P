# 🏛️ SOLID 원칙 완벽 가이드

객체지향 설계의 5대 원칙! 로버트 C. 마틴(Uncle Bob)이 제안한 SOLID 원칙을 실무 예제와 함께 알아봅시다.

---

## 1️⃣ SRP (Single Responsibility Principle)
### **단일 책임 원칙: "클래스는 단 하나의 변경 이유만 가져야 한다"**

```kotlin
// ❌ SRP 위반: 여러 책임을 가진 클래스
class UserService {
    // 책임 1: 사용자 비즈니스 로직
    fun createUser(name: String, email: String): User {
        val user = User(name, email)
        
        // 책임 2: 데이터베이스 저장
        val connection = DriverManager.getConnection("jdbc:mysql://...")
        val statement = connection.prepareStatement("INSERT INTO users...")
        statement.setString(1, user.name)
        statement.setString(2, user.email)
        statement.executeUpdate()
        
        // 책임 3: 이메일 발송
        val session = Session.getInstance(properties)
        val message = MimeMessage(session)
        message.setFrom(InternetAddress("noreply@example.com"))
        message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(user.email))
        message.setSubject("환영합니다!")
        Transport.send(message)
        
        // 책임 4: 로깅
        val logger = Logger.getLogger(UserService::class.java.name)
        logger.info("User created: ${user.name}")
        
        return user
    }
}

// 문제점:
// 1. DB 변경 시 → UserService 수정 필요
// 2. 이메일 시스템 변경 시 → UserService 수정 필요
// 3. 로깅 방식 변경 시 → UserService 수정 필요
// 4. 테스트하기 어려움 (DB, 이메일 서버 필요)
```

```kotlin
// ✅ SRP 준수: 각 클래스가 하나의 책임만
class UserService(
    private val userRepository: UserRepository,
    private val emailService: EmailService,
    private val logger: Logger
) {
    // 책임: 사용자 생성 비즈니스 로직만
    fun createUser(name: String, email: String): User {
        val user = User(name, email)
        
        userRepository.save(user)           // 저장은 Repository에 위임
        emailService.sendWelcomeEmail(user) // 이메일은 EmailService에 위임
        logger.info("User created: $name")  // 로깅은 Logger에 위임
        
        return user
    }
}

// 각자의 책임을 가진 클래스들
class UserRepository {
    // 책임: 데이터베이스 접근만
    fun save(user: User): User {
        return jdbcTemplate.update(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            user.name, user.email
        )
    }
}

class EmailService {
    // 책임: 이메일 발송만
    fun sendWelcomeEmail(user: User) {
        val message = createWelcomeMessage(user)
        mailSender.send(message)
    }
}

// 장점:
// ✅ DB 변경 → UserRepository만 수정
// ✅ 이메일 시스템 변경 → EmailService만 수정
// ✅ 각 클래스를 독립적으로 테스트 가능
// ✅ 코드 이해하기 쉬움
```

### **실무 예시: 정산 시스템**

```kotlin
// ❌ 나쁜 예: 모든 책임이 한 곳에
class SettlementService {
    fun processSettlement(accountId: String, month: YearMonth) {
        // 1. 데이터 조회
        val orders = jdbcTemplate.query("SELECT * FROM orders WHERE...")
        
        // 2. 정산 계산
        var totalAmount = BigDecimal.ZERO
        for (order in orders) {
            totalAmount = totalAmount.add(order.amount)
        }
        val fee = totalAmount.multiply(BigDecimal("0.03"))
        val netAmount = totalAmount.subtract(fee)
        
        // 3. 정산 저장
        jdbcTemplate.update("INSERT INTO settlements...")
        
        // 4. 파트너에게 알림
        val email = jdbcTemplate.queryForObject("SELECT email FROM accounts...")
        sendEmail(email, "정산 완료: $netAmount")
        
        // 5. 엑셀 파일 생성
        val workbook = XSSFWorkbook()
        val sheet = workbook.createSheet("정산내역")
        // ... 엑셀 생성 로직
        
        // 6. S3 업로드
        s3Client.putObject(PutObjectRequest.builder()...)
    }
}

// ✅ 좋은 예: 각 책임을 분리
class SettlementService(
    private val settlementRepository: SettlementRepository,
    private val settlementCalculator: SettlementCalculator,
    private val notificationService: NotificationService
) {
    // 책임: 정산 프로세스 조율만
    fun processSettlement(accountId: String, month: YearMonth): Settlement {
        val orders = settlementRepository.findOrdersByAccount(accountId, month)
        val settlement = settlementCalculator.calculate(orders)
        val saved = settlementRepository.save(settlement)
        
        notificationService.notifySettlementComplete(accountId, saved)
        
        return saved
    }
}

class SettlementCalculator {
    // 책임: 정산 금액 계산만
    fun calculate(orders: List<Order>): Settlement {
        val totalAmount = orders.sumOf { it.amount }
        val fee = totalAmount * BigDecimal("0.03")
        val netAmount = totalAmount - fee
        
        return Settlement(
            totalAmount = totalAmount,
            fee = fee,
            netAmount = netAmount
        )
    }
}

class SettlementRepository {
    // 책임: 데이터 저장/조회만
    fun findOrdersByAccount(accountId: String, month: YearMonth): List<Order>
    fun save(settlement: Settlement): Settlement
}

class NotificationService {
    // 책임: 알림 발송만
    fun notifySettlementComplete(accountId: String, settlement: Settlement)
}

class SettlementExportService {
    // 책임: 엑셀 생성/업로드만
    fun exportToExcel(settlement: Settlement): String
}
```

---

## 2️⃣ OCP (Open/Closed Principle)
### **개방/폐쇄 원칙: "확장에는 열려있고, 수정에는 닫혀있어야 한다"**

```kotlin
// ❌ OCP 위반: 새로운 타입 추가 시 기존 코드 수정 필요
class DiscountCalculator {
    fun calculate(orderType: String, amount: BigDecimal): BigDecimal {
        return when (orderType) {
            "REGULAR" -> amount * BigDecimal("0.05")  // 5% 할인
            "VIP" -> amount * BigDecimal("0.10")      // 10% 할인
            "VVIP" -> amount * BigDecimal("0.15")     // 15% 할인
            // 새로운 타입 추가 시 이 코드를 수정해야 함!
            else -> BigDecimal.ZERO
        }
    }
}

// 문제점:
// - GOLD 등급 추가 시 → calculate 메서드 수정 필요
// - 기존 코드 수정 → 버그 발생 위험
// - 테스트 코드도 수정 필요
```

```kotlin
// ✅ OCP 준수: 새로운 타입 추가 시 기존 코드 수정 불필요
interface DiscountPolicy {
    fun calculate(amount: BigDecimal): BigDecimal
}

class RegularDiscountPolicy : DiscountPolicy {
    override fun calculate(amount: BigDecimal) = amount * BigDecimal("0.05")
}

class VipDiscountPolicy : DiscountPolicy {
    override fun calculate(amount: BigDecimal) = amount * BigDecimal("0.10")
}

class VvipDiscountPolicy : DiscountPolicy {
    override fun calculate(amount: BigDecimal) = amount * BigDecimal("0.15")
}

// 새로운 타입 추가 - 기존 코드 수정 없음!
class GoldDiscountPolicy : DiscountPolicy {
    override fun calculate(amount: BigDecimal) = amount * BigDecimal("0.12")
}

class DiscountCalculator(
    private val policy: DiscountPolicy
) {
    fun calculate(amount: BigDecimal): BigDecimal {
        return policy.calculate(amount)
        // 이 코드는 절대 수정할 필요 없음!
    }
}

// 사용
val calculator = DiscountCalculator(GoldDiscountPolicy())
val discount = calculator.calculate(BigDecimal("10000"))
```

### **실무 예시: 결제 시스템**

```kotlin
// ❌ 나쁜 예
class PaymentService {
    fun processPayment(type: String, amount: BigDecimal) {
        when (type) {
            "CARD" -> {
                // 카드 결제 로직
                val cardApi = CardPaymentApi()
                cardApi.charge(amount)
            }
            "BANK" -> {
                // 계좌이체 로직
                val bankApi = BankTransferApi()
                bankApi.transfer(amount)
            }
            "KAKAO" -> {
                // 카카오페이 로직
                val kakaoApi = KakaoPayApi()
                kakaoApi.pay(amount)
            }
            // 네이버페이 추가 시 → 이 코드 수정 필요!
        }
    }
}

// ✅ 좋은 예: 확장에 열려있고 수정에 닫혀있음
interface PaymentGateway {
    fun process(amount: BigDecimal): PaymentResult
}

class CardPaymentGateway : PaymentGateway {
    override fun process(amount: BigDecimal): PaymentResult {
        // 카드 결제 로직
        return cardApi.charge(amount)
    }
}

class BankTransferGateway : PaymentGateway {
    override fun process(amount: BigDecimal): PaymentResult {
        // 계좌이체 로직
        return bankApi.transfer(amount)
    }
}

class KakaoPayGateway : PaymentGateway {
    override fun process(amount: BigDecimal): PaymentResult {
        // 카카오페이 로직
        return kakaoApi.pay(amount)
    }
}

// 네이버페이 추가 - 기존 코드 수정 없음!
class NaverPayGateway : PaymentGateway {
    override fun process(amount: BigDecimal): PaymentResult {
        return naverApi.pay(amount)
    }
}

class PaymentService(
    private val gateways: Map<PaymentType, PaymentGateway>
) {
    fun processPayment(type: PaymentType, amount: BigDecimal): PaymentResult {
        val gateway = gateways[type] 
            ?: throw UnsupportedPaymentTypeException(type)
        return gateway.process(amount)
        // 이 코드는 절대 수정할 필요 없음!
    }
}

// Spring 설정
@Configuration
class PaymentConfig {
    @Bean
    fun paymentGateways(): Map<PaymentType, PaymentGateway> {
        return mapOf(
            PaymentType.CARD to CardPaymentGateway(),
            PaymentType.BANK to BankTransferGateway(),
            PaymentType.KAKAO to KakaoPayGateway(),
            PaymentType.NAVER to NaverPayGateway()  // 여기만 추가!
        )
    }
}
```

### **Kotlin sealed class로 OCP 구현**

```kotlin
// 타입 안전성 + OCP
sealed interface PaymentResult {
    data class Success(val transactionId: String, val amount: BigDecimal) : PaymentResult
    data class Failure(val reason: String) : PaymentResult
    data class Pending(val estimatedTime: Duration) : PaymentResult
}

// 새로운 결과 타입 추가 - 기존 코드 영향 없음
data class Cancelled(val cancelledAt: Instant) : PaymentResult

// 처리 로직
fun handlePaymentResult(result: PaymentResult) {
    when (result) {
        is PaymentResult.Success -> logger.info("결제 성공: ${result.transactionId}")
        is PaymentResult.Failure -> logger.error("결제 실패: ${result.reason}")
        is PaymentResult.Pending -> logger.info("결제 대기 중")
        is PaymentResult.Cancelled -> logger.info("결제 취소됨")
    }
}
```

---

## 3️⃣ LSP (Liskov Substitution Principle)
### **리스코프 치환 원칙: "자식 클래스는 부모 클래스를 완전히 대체할 수 있어야 한다"**

```kotlin
// ❌ LSP 위반: 자식 클래스가 부모의 계약을 위반
open class Rectangle(
    open var width: Int,
    open var height: Int
) {
    open fun area(): Int = width * height
}

class Square(size: Int) : Rectangle(size, size) {
    override var width: Int
        get() = super.width
        set(value) {
            super.width = value
            super.height = value  // 정사각형이므로 높이도 변경
        }
    
    override var height: Int
        get() = super.height
        set(value) {
            super.width = value   // 정사각형이므로 너비도 변경
            super.height = value
        }
}

// 문제 발생!
fun testRectangle(rect: Rectangle) {
    rect.width = 5
    rect.height = 10
    
    println(rect.area())  // 50을 기대
    // Rectangle이면 50 출력 ✅
    // Square면 100 출력 ❌ (LSP 위반!)
}

testRectangle(Rectangle(0, 0))  // 50 출력
testRectangle(Square(0))         // 100 출력 (예상과 다름!)
```

```kotlin
// ✅ LSP 준수: 상속 대신 인터페이스 사용
interface Shape {
    fun area(): Int
}

class Rectangle(
    private val width: Int,
    private val height: Int
) : Shape {
    override fun area() = width * height
}

class Square(
    private val size: Int
) : Shape {
    override fun area() = size * size
}

// 이제 안전하게 사용 가능
fun testShape(shape: Shape) {
    println(shape.area())  // 각 도형의 올바른 면적 계산
}

testShape(Rectangle(5, 10))  // 50
testShape(Square(10))         // 100
```

### **실무 예시: 저장소 패턴**

```kotlin
// ❌ LSP 위반
interface Repository<T> {
    fun save(entity: T): T
    fun findById(id: String): T?
    fun delete(id: String)
}

class DatabaseRepository<T> : Repository<T> {
    override fun save(entity: T): T {
        // DB에 저장
        return entity
    }
    
    override fun findById(id: String): T? {
        // DB에서 조회
        return entity
    }
    
    override fun delete(id: String) {
        // DB에서 삭제
    }
}

class ReadOnlyRepository<T> : Repository<T> {
    override fun save(entity: T): T {
        throw UnsupportedOperationException("읽기 전용입니다!")
        // LSP 위반! Repository 인터페이스는 save를 지원한다고 약속했는데...
    }
    
    override fun findById(id: String): T? {
        return entity
    }
    
    override fun delete(id: String) {
        throw UnsupportedOperationException("읽기 전용입니다!")
        // LSP 위반!
    }
}

// 문제 발생
fun processData(repo: Repository<User>) {
    val user = User("John")
    repo.save(user)  // ReadOnlyRepository면 런타임 에러!
}
```

```kotlin
// ✅ LSP 준수: 인터페이스 분리
interface ReadRepository<T> {
    fun findById(id: String): T?
    fun findAll(): List<T>
}

interface WriteRepository<T> {
    fun save(entity: T): T
    fun delete(id: String)
}

// 읽기/쓰기 모두 지원
class DatabaseRepository<T> : ReadRepository<T>, WriteRepository<T> {
    override fun findById(id: String): T? { /* ... */ }
    override fun findAll(): List<T> { /* ... */ }
    override fun save(entity: T): T { /* ... */ }
    override fun delete(id: String) { /* ... */ }
}

// 읽기만 지원 - LSP 위반 없음!
class ReadOnlyRepository<T> : ReadRepository<T> {
    override fun findById(id: String): T? { /* ... */ }
    override fun findAll(): List<T> { /* ... */ }
    // save, delete 메서드가 없으므로 예외 발생 안 함
}

// 안전하게 사용
fun readData(repo: ReadRepository<User>) {
    val user = repo.findById("123")
    // save 메서드가 없으므로 호출 불가 (컴파일 에러)
}

fun writeData(repo: WriteRepository<User>) {
    repo.save(User("John"))
    // ReadOnlyRepository는 WriteRepository를 구현하지 않으므로
    // 이 함수에 전달할 수 없음 (컴파일 에러)
}
```

### **LSP 체크리스트** ✅

```kotlin
// 자식 클래스가 부모 클래스를 대체할 때:

1. ✅ 부모의 메서드 시그니처를 변경하지 않는가?
2. ✅ 부모가 던지지 않는 예외를 던지지 않는가?
3. ✅ 부모의 사전조건(precondition)을 강화하지 않는가?
4. ✅ 부모의 사후조건(postcondition)을 약화시키지 않는가?
5. ✅ 부모의 불변조건(invariant)을 유지하는가?

// 예시
open class BankAccount(private var balance: BigDecimal) {
    // 사전조건: amount > 0
    // 사후조건: balance가 amount만큼 증가
    open fun deposit(amount: BigDecimal) {
        require(amount > BigDecimal.ZERO) { "금액은 0보다 커야 합니다" }
        balance += amount
    }
}

// ❌ LSP 위반
class RestrictedAccount(balance: BigDecimal) : BankAccount(balance) {
    override fun deposit(amount: BigDecimal) {
        // 사전조건 강화 (부모보다 더 엄격함)
        require(amount > BigDecimal("1000")) { "1000원 이상만 입금 가능" }
        super.deposit(amount)
    }
}

// ✅ LSP 준수
class PremiumAccount(balance: BigDecimal) : BankAccount(balance) {
    override fun deposit(amount: BigDecimal) {
        super.deposit(amount)
        // 사후조건 강화 (보너스 추가)
        val bonus = amount * BigDecimal("0.01")
        super.deposit(bonus)  // 1% 보너스
    }
}
```

---

## 4️⃣ ISP (Interface Segregation Principle)
### **인터페이스 분리 원칙: "클라이언트는 사용하지 않는 인터페이스에 의존하면 안 된다"**

```kotlin
// ❌ ISP 위반: 거대한 인터페이스
interface Worker {
    fun work()
    fun eat()
    fun sleep()
    fun attendMeeting()
    fun writeReport()
    fun answerPhone()
}

class Developer : Worker {
    override fun work() { println("코딩 중...") }
    override fun eat() { println("식사 중...") }
    override fun sleep() { println("수면 중...") }
    override fun attendMeeting() { println("회의 참석...") }
    override fun writeReport() { println("보고서 작성...") }
    override fun answerPhone() { println("전화 응답...") }
}

class Robot : Worker {
    override fun work() { println("작업 중...") }
    override fun eat() { throw UnsupportedOperationException("로봇은 먹지 않습니다") }
    override fun sleep() { throw UnsupportedOperationException("로봇은 자지 않습니다") }
    override fun attendMeeting() { println("회의 참석...") }
    override fun writeReport() { println("보고서 작성...") }
    override fun answerPhone() { println("전화 응답...") }
    // 문제: 사용하지 않는 메서드를 구현해야 함!
}
```

```kotlin
// ✅ ISP 준수: 작고 구체적인 인터페이스
interface Workable {
    fun work()
}

interface Eatable {
    fun eat()
}

interface Sleepable {
    fun sleep()
}

interface Communicable {
    fun attendMeeting()
    fun answerPhone()
}

interface Reportable {
    fun writeReport()
}

// 필요한 인터페이스만 구현
class Developer : Workable, Eatable, Sleepable, Communicable, Reportable {
    override fun work() { println("코딩 중...") }
    override fun eat() { println("식사 중...") }
    override fun sleep() { println("수면 중...") }
    override fun attendMeeting() { println("회의 참석...") }
    override fun answerPhone() { println("전화 응답...") }
    override fun writeReport() { println("보고서 작성...") }
}

class Robot : Workable, Communicable, Reportable {
    override fun work() { println("작업 중...") }
    override fun attendMeeting() { println("회의 참석...") }
    override fun answerPhone() { println("전화 응답...") }
    override fun writeReport() { println("보고서 작성...") }
    // eat(), sleep() 구현 불필요!
}
```

### **실무 예시: 사용자 서비스**

```kotlin
// ❌ ISP 위반: 모든 기능이 한 인터페이스에
interface UserService {
    // 기본 CRUD
    fun createUser(user: User): User
    fun updateUser(user: User): User
    fun deleteUser(id: String)
    fun findUser(id: String): User?
    
    // 인증 관련
    fun login(username: String, password: String): Token
    fun logout(token: String)
    fun refreshToken(token: String): Token
    
    // 프로필 관련
    fun updateProfile(profile: Profile): Profile
    fun uploadAvatar(file: MultipartFile): String
    
    // 알림 관련
    fun sendNotification(userId: String, message: String)
    fun getNotifications(userId: String): List<Notification>
    
    // 통계 관련
    fun getUserStatistics(userId: String): Statistics
    fun generateReport(userId: String): Report
}

// 문제: 로그인만 필요한 컨트롤러도 모든 메서드를 알아야 함
class LoginController(
    private val userService: UserService  // 12개 메서드 중 2개만 사용
) {
    fun login(request: LoginRequest): TokenResponse {
        val token = userService.login(request.username, request.password)
        return TokenResponse(token)
    }
}
```

```kotlin
// ✅ ISP 준수: 역할별로 인터페이스 분리
interface UserRepository {
    fun save(user: User): User
    fun findById(id: String): User?
    fun delete(id: String)
}

interface AuthenticationService {
    fun login(username: String, password: String): Token
    fun logout(token: String)
    fun refreshToken(token: String): Token
}

interface ProfileService {
    fun updateProfile(profile: Profile): Profile
    fun uploadAvatar(file: MultipartFile): String
}

interface NotificationService {
    fun send(userId: String, message: String)
    fun getNotifications(userId: String): List<Notification>
}

interface UserStatisticsService {
    fun getStatistics(userId: String): Statistics
    fun generateReport(userId: String): Report
}

// 각 컨트롤러가 필요한 인터페이스만 의존
class LoginController(
    private val authService: AuthenticationService  // 필요한 것만!
) {
    fun login(request: LoginRequest): TokenResponse {
        val token = authService.login(request.username, request.password)
        return TokenResponse(token)
    }
}

class ProfileController(
    private val profileService: ProfileService  // 필요한 것만!
) {
    fun updateProfile(request: ProfileRequest): ProfileResponse {
        val profile = profileService.updateProfile(request.toProfile())
        return ProfileResponse.from(profile)
    }
}
```

### **API Response DTO에서의 ISP**

```kotlin
// ❌ ISP 위반: 모든 API가 같은 DTO 사용
data class UserResponse(
    val id: String,
    val name: String,
    val email: String,
    val phone: String?,      // 기본 정보 API에서만 필요
    val address: String?,    // 배송 정보 API에서만 필요
    val salary: BigDecimal?, // 급여 정보 API에서만 필요
    val department: String?, // 조직 정보 API에서만 필요
    val createdAt: Instant,
    val updatedAt: Instant
)

// 문제: 모든 API가 불필요한 필드까지 노출
@GetMapping("/users/{id}/basic")
fun getBasicInfo(@PathVariable id: String): UserResponse {
    // salary, department 등 불필요한 필드도 포함
}
```

```kotlin
// ✅ ISP 준수: API별로 전용 DTO
data class UserBasicResponse(
    val id: String,
    val name: String,
    val email: String
)

data class UserShippingResponse(
    val id: String,
    val name: String,
    val phone: String,
    val address: String
)

data class UserSalaryResponse(
    val id: String,
    val name: String,
    val department: String,
    val salary: BigDecimal
)

// 각 API가 필요한 정보만 반환
@GetMapping("/users/{id}/basic")
fun getBasicInfo(@PathVariable id: String): UserBasicResponse {
    // 필요한 정보만!
}

@GetMapping("/users/{id}/shipping")
fun getShippingInfo(@PathVariable id: String): UserShippingResponse {
    // 필요한 정보만!
}

@GetMapping("/users/{id}/salary")
fun getSalaryInfo(@PathVariable id: String): UserSalaryResponse {
    // 필요한 정보만!
}
```

---

## 5️⃣ DIP (Dependency Inversion Principle)
### **의존성 역전 원칙: "고수준 모듈은 저수준 모듈에 의존하면 안 된다. 둘 다 추상화에 의존해야 한다"**

```kotlin
// ❌ DIP 위반: 고수준 모듈이 저수준 모듈에 직접 의존
class OrderService {
    // 구체적인 클래스에 직접 의존
    private val mysqlDatabase = MySQLDatabase()
    private val emailSender = SmtpEmailSender()
    private val logger = FileLogger()
    
    fun createOrder(order: Order) {
        // 주문 생성 로직
        mysqlDatabase.save(order)
        emailSender.send("주문이 생성되었습니다")
        logger.log("Order created: ${order.id}")
    }
}

// 저수준 모듈들
class MySQLDatabase {
    fun save(order: Order) { /* MySQL 저장 */ }
}

class SmtpEmailSender {
    fun send(message: String) { /* SMTP 이메일 발송 */ }
}

class FileLogger {
    fun log(message: String) { /* 파일에 로그 */ }
}

// 문제점:
// 1. MySQL → PostgreSQL 변경 시 OrderService 수정 필요
// 2. SMTP → SendGrid 변경 시 OrderService 수정 필요
// 3. 테스트 시 실제 DB, 이메일 서버 필요
// 4. OrderService가 저수준 구현에 강하게 결합됨
```

```kotlin
// ✅ DIP 준수: 추상화에 의존
// 고수준 모듈
class OrderService(
    private val database: Database,           // 인터페이스에 의존
    private val emailSender: EmailSender,     // 인터페이스에 의존
    private val logger: Logger                // 인터페이스에 의존
) {
    fun createOrder(order: Order) {
        database.save(order)
        emailSender.send("주문이 생성되었습니다")
        logger.log("Order created: ${order.id}")
    }
}

// 추상화 (인터페이스)
interface Database {
    fun save(order: Order)
}

interface EmailSender {
    fun send(message: String)
}

interface Logger {
    fun log(message: String)
}

// 저수준 모듈 - 인터페이스 구현
class MySQLDatabase : Database {
    override fun save(order: Order) { /* MySQL 저장 */ }
}

class PostgreSQLDatabase : Database {
    override fun save(order: Order) { /* PostgreSQL 저장 */ }
}

class SmtpEmailSender : EmailSender {
    override fun send(message: String) { /* SMTP 이메일 */ }
}

class SendGridEmailSender : EmailSender {
    override fun send(message: String) { /* SendGrid 이메일 */ }
}

class FileLogger : Logger {
    override fun log(message: String) { /* 파일 로그 */ }
}

class CloudLogger : Logger {
    override fun log(message: String) { /* 클라우드 로그 */ }
}

// Spring 설정으로 구현체 주입
@Configuration
class AppConfig {
    @Bean
    fun database(): Database = PostgreSQLDatabase()  // 여기만 변경!
    
    @Bean
    fun emailSender(): EmailSender = SendGridEmailSender()  // 여기만 변경!
    
    @Bean
    fun logger(): Logger = CloudLogger()  // 여기만 변경!
}

// 테스트도 쉬워짐
class OrderServiceTest {
    @Test
    fun `주문 생성 테스트`() {
        // Mock 객체 사용
        val mockDb = mockk<Database>()
        val mockEmail = mockk<EmailSender>()
        val mockLogger = mockk<Logger>()
        
        val service = OrderService(mockDb, mockEmail, mockLogger)
        
        service.createOrder(testOrder)
        
        verify { mockDb.save(testOrder) }
        verify { mockEmail.send(any()) }
        verify { mockLogger.log(any()) }
    }
}
```

### **실무 예시: 결제 시스템**

```kotlin
// ❌ DIP 위반
class PaymentProcessor {
    fun processPayment(amount: BigDecimal) {
        // 구체적인 결제 API에 직접 의존
        val tossApi = TossPaymentsApi(
            secretKey = "test_sk_...",
            baseUrl = "https://api.tosspayments.com"
        )
        
        val response = tossApi.requestPayment(
            amount = amount,
            orderId = UUID.randomUUID().toString(),
            orderName = "주문"
        )
        
        if (response.status == "DONE") {
            // 성공 처리
            val mysqlDb = MySQLConnection("jdbc:mysql://...")
            mysqlDb.execute("INSERT INTO payments...")
        }
    }
}

// 문제: Toss → 다른 PG사 변경 시 PaymentProcessor 전체 수정
```

```kotlin
// ✅ DIP 준수
// 고수준 정책
class PaymentProcessor(
    private val paymentGateway: PaymentGateway,
    private val paymentRepository: PaymentRepository
) {
    fun processPayment(request: PaymentRequest): PaymentResult {
        val result = paymentGateway.charge(request)
        
        if (result is PaymentResult.Success) {
            paymentRepository.save(result.toPayment())
        }
        
        return result
    }
}

// 추상화
interface PaymentGateway {
    fun charge(request: PaymentRequest): PaymentResult
}

interface PaymentRepository {
    fun save(payment: Payment): Payment
}

// 저수준 구현 - Toss Payments
class TossPaymentGateway(
    private val apiClient: TossApiClient
) : PaymentGateway {
    override fun charge(request: PaymentRequest): PaymentResult {
        return try {
            val response = apiClient.requestPayment(
                amount = request.amount,
                orderId = request.orderId,
                orderName = request.orderName
            )
            
            if (response.status == "DONE") {
                PaymentResult.Success(
                    transactionId = response.paymentKey,
                    amount = response.totalAmount
                )
            } else {
                PaymentResult.Failure("결제 실패")
            }
        } catch (e: Exception) {
            PaymentResult.Failure(e.message ?: "알 수 없는 오류")
        }
    }
}

// 저수준 구현 - Stripe (쉽게 교체 가능!)
class StripePaymentGateway(
    private val stripeClient: StripeClient
) : PaymentGateway {
    override fun charge(request: PaymentRequest): PaymentResult {
        return try {
            val charge = stripeClient.charges.create(
                ChargeCreateParams.builder()
                    .setAmount(request.amount.toLong())
                    .setCurrency("krw")
                    .build()
            )
            
            PaymentResult.Success(
                transactionId = charge.id,
                amount = BigDecimal(charge.amount)
            )
        } catch (e: Exception) {
            PaymentResult.Failure(e.message ?: "알 수 없는 오류")
        }
    }
}

// Spring 설정
@Configuration
class PaymentConfig {
    @Bean
    @ConditionalOnProperty(name = "payment.provider", havingValue = "toss")
    fun tossPaymentGateway(): PaymentGateway {
        return TossPaymentGateway(TossApiClient())
    }
    
    @Bean
    @ConditionalOnProperty(name = "payment.provider", havingValue = "stripe")
    fun stripePaymentGateway(): PaymentGateway {
        return StripePaymentGateway(StripeClient())
    }
}

// application.yml에서 간단히 변경
# payment:
#   provider: toss  # 또는 stripe
```

### **Clean Architecture와 DIP**

```kotlin
// DIP를 적용한 레이어 구조
┌─────────────────────────────────────┐
│     Controller (고수준)              │
│     - 비즈니스 로직 조율              │
├─────────────────────────────────────┤
│           ↓ 의존                     │
│     Service Interface (추상화)       │
│     - 비즈니스 규칙 정의              │
├─────────────────────────────────────┤
│           ↑ 구현                     │
│     Service Impl (저수준)            │
│     - 실제 비즈니스 로직              │
├─────────────────────────────────────┤
│           ↓ 의존                     │
│     Repository Interface (추상화)    │
│     - 데이터 접근 규칙 정의           │
├─────────────────────────────────────┤
│           ↑ 구현                     │
│     Repository Impl (저수준)         │
│     - 실제 데이터 접근                │
└─────────────────────────────────────┘

// 핵심: 화살표가 항상 위(추상화)를 향함!
```

```kotlin
// 실제 코드 예시
// Domain Layer (고수준 - 비즈니스 규칙)
interface SettlementService {
    fun calculateSettlement(accountId: String, month: YearMonth): Settlement
}

interface SettlementRepository {
    fun findOrders(accountId: String, month: YearMonth): List<Order>
    fun save(settlement: Settlement): Settlement
}

// Application Layer (고수준 정책)
class SettlementServiceImpl(
    private val repository: SettlementRepository  // 인터페이스에 의존!
) : SettlementService {
    override fun calculateSettlement(
        accountId: String, 
        month: YearMonth
    ): Settlement {
        val orders = repository.findOrders(accountId, month)
        val totalAmount = orders.sumOf { it.amount }
        val fee = totalAmount * BigDecimal("0.03")
        
        val settlement = Settlement(
            accountId = accountId,
            month = month,
            totalAmount = totalAmount,
            fee = fee,
            netAmount = totalAmount - fee
        )
        
        return repository.save(settlement)
    }
}

// Infrastructure Layer (저수준 - 구현 세부사항)
@Repository
class JpaSettlementRepository(
    private val jpaRepository: SettlementJpaRepository
) : SettlementRepository {  // 인터페이스 구현!
    override fun findOrders(accountId: String, month: YearMonth): List<Order> {
        // JPA 쿼리 실행
        return jpaRepository.findByAccountIdAndMonth(accountId, month)
    }
    
    override fun save(settlement: Settlement): Settlement {
        val entity = settlement.toEntity()
        val saved = jpaRepository.save(entity)
        return saved.toDomain()
    }
}

// 의존성 방향:
// Controller → SettlementService (인터페이스)
//                     ↑
//                     | 구현
//                     |
//            SettlementServiceImpl
//                     ↓ 의존
//            SettlementRepository (인터페이스)
//                     ↑
//                     | 구현
//                     |
//            JpaSettlementRepository

// 핵심: 고수준(비즈니스 로직)이 저수준(DB)에 의존하지 않음!
//      저수준이 고수준의 인터페이스를 구현함!
```

---

## 🎯 SOLID 원칙 요약

```kotlin
┌─────────────────────────────────────────────────────────┐
│  S - Single Responsibility Principle                    │
│      "한 클래스는 하나의 책임만"                           │
│      → 변경 이유가 하나여야 함                            │
├─────────────────────────────────────────────────────────┤
│  O - Open/Closed Principle                              │
│      "확장에는 열려있고, 수정에는 닫혀있어야"               │
│      → 새 기능 추가 시 기존 코드 수정 최소화               │
├─────────────────────────────────────────────────────────┤
│  L - Liskov Substitution Principle                      │
│      "자식은 부모를 완전히 대체 가능해야"                  │
│      → 상속 시 부모의 계약을 지켜야 함                     │
├─────────────────────────────────────────────────────────┤
│  I - Interface Segregation Principle                    │
│      "클라이언트는 사용하지 않는 인터페이스에 의존 금지"    │
│      → 작고 구체적인 인터페이스 선호                       │
├─────────────────────────────────────────────────────────┤
│  D - Dependency Inversion Principle                     │
│      "구체화가 아닌 추상화에 의존"                         │
│      → 인터페이스를 통한 느슨한 결합                       │
└─────────────────────────────────────────────────────────┘
```

## 💡 실무 적용 체크리스트

```kotlin
// 새 클래스 작성 시:

✅ SRP 체크
- [ ] 이 클래스가 변경되는 이유가 2개 이상인가?
- [ ] 클래스 이름이 "Manager", "Handler", "Util"인가? (나쁜 신호!)

✅ OCP 체크
- [ ] 새로운 기능 추가 시 기존 코드를 수정해야 하는가?
- [ ] if-else/when 분기가 많은가? (전략 패턴 고려)

✅ LSP 체크
- [ ] 자식 클래스가 부모의 메서드를 오버라이드하면서 예외를 던지는가?
- [ ] 상속보다 조합(composition)이 더 적합하지 않은가?

✅ ISP 체크
- [ ] 인터페이스의 메서드가 10개 이상인가?
- [ ] 구현 클래스가 일부 메서드에서 UnsupportedOperationException을 던지는가?

✅ DIP 체크
- [ ] 구체 클래스에 직접 의존하는가?
- [ ] new 키워드로 직접 객체를 생성하는가? (DI 컨테이너 사용 고려)
```

SOLID 원칙을 지키면 **유지보수하기 쉽고, 테스트하기 쉽고, 확장하기 쉬운** 코드를 작성할 수 있습니다! 🚀