# 🎯 **패러다임 vs 아키텍처 vs 디자인 패턴 완벽 비교**

## 📊 **한눈에 보는 비교표**

| **구분**     | **패러다임**         | **아키텍처**      | **디자인 패턴**     |
|------------|------------------|---------------|----------------|
| **범위**     | 🌍 전체 프로그래밍 사고방식 | 🏗️ 시스템 전체 구조 | 🔧 특정 문제 해결 방법 |
| **추상화 레벨** | ⭐⭐⭐⭐⭐ 가장 높음      | ⭐⭐⭐⭐ 높음       | ⭐⭐⭐ 중간         |
| **적용 시점**  | 🎯 프로젝트 시작 전     | 🏛️ 설계 단계     | 💻 구현 단계       |
| **변경 빈도**  | 🔒 거의 변경 안함      | 🔄 프로젝트 중반까지  | ⚡ 필요시 언제든      |
| **영향 범위**  | 🌐 전체 개발팀        | 🏢 시스템 전체     | 📦 특정 모듈/클래스   |

---

## 🌍 **1. 프로그래밍 패러다임 (Programming Paradigm)**

### **🎯 정의**

**"프로그래밍을 어떻게 접근하고 생각할 것인가?"**에 대한 **철학적 사고방식**

### **🔍 특징**

- **가장 높은 추상화 레벨**
- **전체 개발 방식을 결정**
- **한 번 선택하면 바꾸기 어려움**
- **팀 전체의 사고방식 통일**

### **📚 주요 패러다임들**

#### **1. 객체지향 패러다임 (OOP)**

```kotlin
// 🎯 현실 세계를 객체로 모델링
class BankAccount(private var balance: Long) {
    fun deposit(amount: Long) {
        if (amount > 0) balance += amount
    }
    
    fun withdraw(amount: Long): Boolean {
        return if (amount > 0 && amount <= balance) {
            balance -= amount
            true
        } else false
    }
    
    fun getBalance(): Long = balance
}

// 사용: 객체들 간의 상호작용으로 프로그램 구성
val account = BankAccount(10000)
account.deposit(5000)
account.withdraw(3000)
```

#### **2. 함수형 패러다임 (FP)**

```kotlin
// 🎯 함수들의 조합으로 프로그램 구성
data class Transaction(val amount: Long, val type: String)

// 순수 함수들
fun filterDeposits(transactions: List<Transaction>): List<Transaction> =
    transactions.filter { it.type == "DEPOSIT" }

fun calculateTotal(transactions: List<Transaction>): Long =
    transactions.sumOf { it.amount }

fun processTransactions(transactions: List<Transaction>): Long =
    transactions
        .let(::filterDeposits)      // 함수 조합
        .let(::calculateTotal)      // 함수 조합

// 사용: 함수들의 파이프라인으로 데이터 처리
val transactions = listOf(
    Transaction(1000, "DEPOSIT"),
    Transaction(-500, "WITHDRAW"),
    Transaction(2000, "DEPOSIT")
)
val totalDeposits = processTransactions(transactions)
```

#### **3. 절차지향 패러다임**

```kotlin
// 🎯 순차적인 명령어들의 집합
fun calculateSettlement() {
    // 1단계: 데이터 수집
    val orders = fetchOrders()
    
    // 2단계: 계산
    var totalAmount = 0L
    for (order in orders) {
        totalAmount += order.amount
    }
    
    // 3단계: 수수료 계산
    val fee = totalAmount * 0.03
    
    // 4단계: 최종 정산금액
    val finalAmount = totalAmount - fee
    
    // 5단계: 저장
    saveSettlement(finalAmount)
}
```

### **🎨 패러다임 선택 기준**

```kotlin
// 🏢 기업용 시스템 → 객체지향
class SettlementService {
    fun processMonthlySettlement(accountId: String, month: YearMonth) {
        // 복잡한 비즈니스 로직을 객체들로 모델링
    }
}

// 📊 데이터 처리 → 함수형
fun processSettlementData(rawData: List<RawSettlement>): List<ProcessedSettlement> =
    rawData
        .filter { it.isValid() }
        .map { it.toProcessed() }
        .groupBy { it.accountId }
        .mapValues { (_, settlements) -> settlements.sumByAmount() }

// 🔧 시스템 스크립트 → 절차지향
fun dailyBatchJob() {
    connectToDatabase()
    val data = extractData()
    val processed = transformData(data)
    loadData(processed)
    disconnectFromDatabase()
}
```

---

## 🏗️ **2. 소프트웨어 아키텍처 (Software Architecture)**

### **🎯 정의**

**"시스템을 어떻게 구조화하고 조직할 것인가?"**에 대한 **시스템 설계 청사진**

### **🔍 특징**

- **시스템 전체 구조 정의**
- **컴포넌트 간 관계 설정**
- **비기능적 요구사항 해결** (성능, 확장성, 보안 등)
- **기술 스택과 배포 전략 결정**

### **🏛️ 주요 아키텍처 패턴들**

#### **1. Layered Architecture (계층형 아키텍처)**

```kotlin
// 📱 Presentation Layer
@RestController
class SettlementController(
    private val settlementService: SettlementService
) {
    @GetMapping("/settlements/{accountId}")
    fun getSettlement(@PathVariable accountId: String): SettlementResponse {
        return settlementService.getAccountSettlement(accountId)
    }
}

// 🔧 Business Layer  
@Service
class SettlementService(
    private val settlementRepository: SettlementRepository,
    private val calculationService: CalculationService
) {
    fun getAccountSettlement(accountId: String): SettlementResponse {
        val settlement = settlementRepository.findByAccountId(accountId)
        val calculatedAmount = calculationService.calculate(settlement)
        return SettlementResponse(accountId, calculatedAmount)
    }
}

// 💾 Data Access Layer
@Repository
class SettlementRepository {
    fun findByAccountId(accountId: String): Settlement {
        // 데이터베이스 조회 로직
    }
}
```

#### **2. Clean Architecture (클린 아키텍처)**

```kotlin
// 🎯 Domain Layer (가장 안쪽 - 비즈니스 규칙)
data class Settlement(
    val accountId: String,
    val amount: BigDecimal,
    val month: YearMonth
) {
    fun isValid(): Boolean = amount > BigDecimal.ZERO
}

interface SettlementRepository {  // 인터페이스는 Domain에
    fun save(settlement: Settlement)
    fun findByAccountId(accountId: String): Settlement?
}

// 🔧 Use Case Layer (애플리케이션 비즈니스 규칙)
@UseCase
class ProcessSettlementUseCase(
    private val settlementRepository: SettlementRepository,
    private val notificationService: NotificationService
) {
    fun execute(accountId: String, month: YearMonth) {
        val settlement = calculateSettlement(accountId, month)
        settlementRepository.save(settlement)
        notificationService.sendNotification(settlement)
    }
}

// 🔌 Infrastructure Layer (외부 세계와의 연결)
@Repository
class JpaSettlementRepository : SettlementRepository {  // 구현체는 Infrastructure에
    override fun save(settlement: Settlement) {
        // JPA를 통한 실제 저장
    }
}
```

#### **3. Microservices Architecture (마이크로서비스)**

```kotlin
// 🏪 Order Service
@RestController
class OrderController {
    @PostMapping("/orders")
    fun createOrder(@RequestBody order: OrderRequest): OrderResponse {
        // 주문 처리 로직
        // 이벤트 발행: OrderCreated
    }
}

// 💰 Settlement Service  
@RestController
class SettlementController {
    @EventListener
    fun handleOrderCreated(event: OrderCreatedEvent) {
        // 정산 데이터 생성
    }
    
    @GetMapping("/settlements")
    fun getSettlements(): List<SettlementResponse> {
        // 정산 조회
    }
}

// 📧 Notification Service
@RestController  
class NotificationController {
    @EventListener
    fun handleSettlementCompleted(event: SettlementCompletedEvent) {
        // 알림 발송
    }
}
```

### **🎨 아키텍처 선택 기준**

| **프로젝트 특성**        | **추천 아키텍처**               | **이유**       |
|--------------------|---------------------------|--------------|
| 🏢 **중소규모 기업 시스템** | Layered Architecture      | 단순하고 이해하기 쉬움 |
| 🚀 **복잡한 도메인**     | Clean Architecture        | 비즈니스 로직 보호   |
| 🌐 **대규모 분산 시스템**  | Microservices             | 독립적 배포와 확장   |
| ⚡ **실시간 처리**       | Event-Driven Architecture | 비동기 처리 최적화   |

---

## 🔧 **3. 디자인 패턴 (Design Pattern)**

### **🎯 정의**

**"특정 상황에서 자주 발생하는 문제를 어떻게 해결할 것인가?"**에 대한 **검증된 해결책**

### **🔍 특징**

- **구체적인 코드 레벨 해결책**
- **재사용 가능한 설계 템플릿**
- **개발자 간 공통 언어 역할**
- **필요에 따라 언제든 적용/변경 가능**

### **🎨 주요 디자인 패턴들**

#### **1. 생성 패턴 (Creational Patterns)**

##### **Factory Pattern**

```kotlin
// 🏭 객체 생성을 캡슐화
interface PaymentProcessor {
    fun process(amount: BigDecimal): PaymentResult
}

class CreditCardProcessor : PaymentProcessor {
    override fun process(amount: BigDecimal): PaymentResult {
        return PaymentResult("Credit Card", amount, "SUCCESS")
    }
}

class KakaoPayProcessor : PaymentProcessor {
    override fun process(amount: BigDecimal): PaymentResult {
        return PaymentResult("KakaoPay", amount, "SUCCESS")
    }
}

// 🏭 Factory
object PaymentProcessorFactory {
    fun create(type: PaymentType): PaymentProcessor {
        return when (type) {
            PaymentType.CREDIT_CARD -> CreditCardProcessor()
            PaymentType.KAKAO_PAY -> KakaoPayProcessor()
            PaymentType.BANK_TRANSFER -> BankTransferProcessor()
        }
    }
}

// 사용
val processor = PaymentProcessorFactory.create(PaymentType.KAKAO_PAY)
val result = processor.process(BigDecimal("10000"))
```

##### **Builder Pattern**

```kotlin
// 🔨 복잡한 객체를 단계별로 생성
data class Settlement(
    val accountId: String,
    val amount: BigDecimal,
    val month: YearMonth,
    val type: SettlementType,
    val description: String?,
    val metadata: Map<String, Any>
) {
    class Builder {
        private var accountId: String = ""
        private var amount: BigDecimal = BigDecimal.ZERO
        private var month: YearMonth = YearMonth.now()
        private var type: SettlementType = SettlementType.REGULAR
        private var description: String? = null
        private var metadata: MutableMap<String, Any> = mutableMapOf()
        
        fun accountId(accountId: String) = apply { this.accountId = accountId }
        fun amount(amount: BigDecimal) = apply { this.amount = amount }
        fun month(month: YearMonth) = apply { this.month = month }
        fun type(type: SettlementType) = apply { this.type = type }
        fun description(description: String?) = apply { this.description = description }
        fun addMetadata(key: String, value: Any) = apply { this.metadata[key] = value }
        
        fun build(): Settlement = Settlement(accountId, amount, month, type, description, metadata)
    }
}

// 사용
val settlement = Settlement.Builder()
    .accountId("ACCOUNT_001")
    .amount(BigDecimal("50000"))
    .month(YearMonth.of(2025, 9))
    .type(SettlementType.PROMOTION)
    .description("9월 프로모션 정산")
    .addMetadata("campaign", "autumn_sale")
    .build()
```

#### **2. 구조 패턴 (Structural Patterns)**

##### **Adapter Pattern**

```kotlin
// 🔌 기존 인터페이스를 새로운 인터페이스로 변환
// 기존 외부 라이브러리
class LegacyPaymentGateway {
    fun makePayment(cardNumber: String, amount: Double): String {
        return "Legacy payment processed: $amount"
    }
}

// 우리 시스템의 인터페이스
interface ModernPaymentProcessor {
    fun processPayment(request: PaymentRequest): PaymentResult
}

// 🔌 Adapter
class PaymentGatewayAdapter(
    private val legacyGateway: LegacyPaymentGateway
) : ModernPaymentProcessor {
    
    override fun processPayment(request: PaymentRequest): PaymentResult {
        // 형식 변환
        val result = legacyGateway.makePayment(
            request.cardNumber, 
            request.amount.toDouble()
        )
        
        // 결과 변환
        return PaymentResult(
            success = result.contains("processed"),
            message = result,
            transactionId = generateTransactionId()
        )
    }
}

// 사용
val legacyGateway = LegacyPaymentGateway()
val adapter = PaymentGatewayAdapter(legacyGateway)
val result = adapter.processPayment(PaymentRequest("1234-5678", BigDecimal("10000")))
```

#### **3. 행위 패턴 (Behavioral Patterns)**

##### **Strategy Pattern**

```kotlin
// 🎯 알고리즘을 런타임에 선택
interface DiscountStrategy {
    fun calculateDiscount(amount: BigDecimal): BigDecimal
}

class RegularCustomerDiscount : DiscountStrategy {
    override fun calculateDiscount(amount: BigDecimal): BigDecimal {
        return amount.multiply(BigDecimal("0.05"))  // 5% 할인
    }
}

class VipCustomerDiscount : DiscountStrategy {
    override fun calculateDiscount(amount: BigDecimal): BigDecimal {
        return amount.multiply(BigDecimal("0.15"))  // 15% 할인
    }
}

class SeasonalDiscount : DiscountStrategy {
    override fun calculateDiscount(amount: BigDecimal): BigDecimal {
        return amount.multiply(BigDecimal("0.20"))  // 20% 할인
    }
}

class PriceCalculator(private var discountStrategy: DiscountStrategy) {
    fun setDiscountStrategy(strategy: DiscountStrategy) {
        this.discountStrategy = strategy
    }
    
    fun calculateFinalPrice(originalAmount: BigDecimal): BigDecimal {
        val discount = discountStrategy.calculateDiscount(originalAmount)
        return originalAmount.subtract(discount)
    }
}

// 사용
val calculator = PriceCalculator(RegularCustomerDiscount())
var finalPrice = calculator.calculateFinalPrice(BigDecimal("10000"))  // 9500

calculator.setDiscountStrategy(VipCustomerDiscount())
finalPrice = calculator.calculateFinalPrice(BigDecimal("10000"))  // 8500
```

##### **Observer Pattern**

```kotlin
// 👀 상태 변화를 여러 객체에 알림
interface SettlementObserver {
    fun onSettlementCompleted(settlement: Settlement)
}

class EmailNotificationObserver : SettlementObserver {
    override fun onSettlementCompleted(settlement: Settlement) {
        println("📧 ${settlement.accountId}에게 정산 완료 이메일 발송")
    }
}

class SlackNotificationObserver : SettlementObserver {
    override fun onSettlementCompleted(settlement: Settlement) {
        println("💬 슬랙에 정산 완료 알림: ${settlement.accountId}")
    }
}

class AuditLogObserver : SettlementObserver {
    override fun onSettlementCompleted(settlement: Settlement) {
        println("📝 감사 로그 기록: ${settlement.accountId} 정산 완료")
    }
}

class SettlementService {
    private val observers = mutableListOf<SettlementObserver>()
    
    fun addObserver(observer: SettlementObserver) {
        observers.add(observer)
    }
    
    fun removeObserver(observer: SettlementObserver) {
        observers.remove(observer)
    }
    
    fun completeSettlement(settlement: Settlement) {
        // 정산 처리 로직
        println("💰 정산 처리 완료: ${settlement.accountId}")
        
        // 모든 관찰자에게 알림
        observers.forEach { it.onSettlementCompleted(settlement) }
    }
}

// 사용
val settlementService = SettlementService()
settlementService.addObserver(EmailNotificationObserver())
settlementService.addObserver(SlackNotificationObserver())
settlementService.addObserver(AuditLogObserver())

val settlement = Settlement("ACCOUNT_001", BigDecimal("50000"), YearMonth.now())
settlementService.completeSettlement(settlement)
```

---

## 🎯 **실제 프로젝트에서의 조합 예시**

### **🏢 정산 시스템 예시 프로젝트**

```kotlin
// 🌍 패러다임: 객체지향 + 함수형 (Kotlin의 멀티 패러다임)
// 🏗️ 아키텍처: Clean Architecture + Microservices
// 🔧 디자인 패턴: Factory, Strategy, Observer 등 조합

// Domain Layer (Clean Architecture)
data class MonthlySettlement(  // 객체지향 패러다임
    val accountId: String,
    val month: YearMonth,
    val totalAmount: BigDecimal
) {
    // 함수형 패러다임 - 순수 함수
    fun isValid(): Boolean = totalAmount > BigDecimal.ZERO
    
    companion object {
        // Factory Pattern
        fun create(accountId: String, month: YearMonth, amount: BigDecimal): MonthlySettlement {
            require(accountId.isNotBlank()) { "Account ID cannot be blank" }
            require(amount >= BigDecimal.ZERO) { "Amount cannot be negative" }
            return MonthlySettlement(accountId, month, amount)
        }
    }
}

// Use Case Layer (Clean Architecture)
@UseCase
class ProcessMonthlySettlementUseCase(
    private val settlementRepository: SettlementRepository,
    private val calculationStrategy: CalculationStrategy,  // Strategy Pattern
    private val eventPublisher: EventPublisher  // Observer Pattern
) {
    fun execute(request: ProcessSettlementRequest): ProcessSettlementResponse {
        // 함수형 스타일의 데이터 처리
        val settlements = request.accountIds
            .map { accountId -> 
                val amount = calculationStrategy.calculate(accountId, request.month)
                MonthlySettlement.create(accountId, request.month, amount)
            }
            .filter { it.isValid() }  // 함수형 체이닝
        
        // 저장
        settlements.forEach { settlementRepository.save(it) }
        
        // 이벤트 발행 (Observer Pattern)
        settlements.forEach { settlement ->
            eventPublisher.publish(SettlementCompletedEvent(settlement))
        }
        
        return ProcessSettlementResponse(settlements.size)
    }
}

// Infrastructure Layer (Clean Architecture)
@RestController  // Microservices Architecture
class SettlementController(
    private val processSettlementUseCase: ProcessMonthlySettlementUseCase
) {
    @PostMapping("/v1/settlements/process")
    fun processMonthlySettlement(
        @RequestBody request: ProcessSettlementRequest
    ): ResponseEntity<ProcessSettlementResponse> {
        val response = processSettlementUseCase.execute(request)
        return ResponseEntity.ok(response)
    }
}
```

---

## 🎓 **선택 가이드라인**

### **🌍 패러다임 선택**

```kotlin
// 🏢 기업용 복잡한 도메인 → 객체지향
class OrderManagementSystem {
    // 복잡한 비즈니스 규칙을 객체로 모델링
}

// 📊 대용량 데이터 처리 → 함수형
fun processSettlementData(data: List<RawData>): List<ProcessedData> =
    data.parallelStream()
        .filter { it.isValid() }
        .map { it.transform() }
        .collect(toList())

// 🔧 간단한 스크립트 → 절차지향
fun migrateDatabase() {
    connectToOldDB()
    val data = extractData()
    connectToNewDB()
    insertData(data)
    cleanup()
}
```

### **🏗️ 아키텍처 선택**

```kotlin
// 📈 성장 단계별 아키텍처 진화
// Phase 1: MVP → Monolithic (Layered Architecture)
// Phase 2: 성장기 → Modular Monolith (Clean Architecture)  
// Phase 3: 확장기 → Microservices Architecture
```

### **🔧 디자인 패턴 선택**

```kotlin
// 🎯 문제 상황별 패턴 적용
when (problem) {
    "객체 생성이 복잡함" -> Factory.Pattern()
    "알고리즘을 런타임에 변경해야 함" -> Strategy.Pattern()
    "상태 변화를 여러 곳에 알려야 함" -> Observer.Pattern()
    "기존 인터페이스가 맞지 않음" -> Adapter.Pattern()
    "복잡한 객체 생성 과정" -> Builder.Pattern()
}
```

## 🎯 **핵심 정리**

### **🌍 패러다임 = 사고방식**

- "어떻게 생각할 것인가?"
- 프로젝트 전체의 철학 결정
- 한 번 선택하면 바꾸기 어려움

### **🏗️ 아키텍처 = 구조 설계**

- "어떻게 조직할 것인가?"
- 시스템의 전체적인 구조 결정
- 비기능적 요구사항 해결

### **🔧 디자인 패턴 = 문제 해결책**

- "어떻게 구현할 것인가?"
- 구체적인 코딩 문제의 해결책
- 필요에 따라 유연하게 적용

**이 세 가지는 서로 보완하며, 좋은 소프트웨어를 만들기 위해 함께 사용됩니다!** 🚀