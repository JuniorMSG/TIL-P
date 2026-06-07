## 🏛️ **아키텍처 패턴 (Architectural Patterns)**

> **시스템 전체의 구조와 레이어 간의 관계**를 정의하는 고수준 패턴

### **1. Clean Architecture**

```kotlin
// 🏗️ 시스템 전체 구조를 정의
┌─────────────────────────────────────┐
│         Presentation Layer          │ ← Controllers, DTOs
├─────────────────────────────────────┤
│         Application Layer           │ ← Services, Use Cases
├─────────────────────────────────────┤
│           Domain Layer              │ ← Entities, Domain Services
├─────────────────────────────────────┤
│        Infrastructure Layer         │ ← Repositories, External APIs
└─────────────────────────────────────┘

// 실제 프로젝트 구조 (정산 시스템 예시)
settlement-api/          // Presentation Layer
├── controller/
├── dto/
└── config/

settlement-core/         // Application + Domain Layer  
├── domain/
├── service/
└── repository/

settlement-batch/        // Infrastructure Layer
├── job/
└── scheduler/
```

### **2. MVC (Model-View-Controller)**

```kotlin
// 🎯 웹 애플리케이션의 전체적인 구조 패턴
@RestController
class SettlementController {  // Controller: 요청 처리
    
    @GetMapping("/settlements/{accountId}")
    fun getSettlement(@PathVariable accountId: String): SettlementResponse {
        val settlement = settlementService.getSettlement(accountId)  // Model 호출
        return settlement.toResponse()  // View로 변환
    }
}

@Service  
class SettlementService {  // Model: 비즈니스 로직
    fun getSettlement(accountId: String): Settlement = // ...
}

data class SettlementResponse(...)  // View: 응답 데이터
```

### **3. Layered Architecture**

```kotlin
// 🏗️ 계층별 책임 분리
// Presentation Layer
@RestController
class AccountController(private val accountService: AccountService)

// Business Layer  
@Service
class AccountService(private val accountRepository: AccountRepository)

// Data Access Layer
@Repository
interface AccountRepository : JpaRepository<Account, String>

// Database Layer
@Entity
@Table(name = "accounts")
class Account(...)
```

### **4. Hexagonal Architecture (Ports & Adapters)**

```kotlin
// 🔌 외부 의존성을 포트와 어댑터로 분리
// Domain (Core)
interface SettlementRepository {  // Port (인터페이스)
    fun findByAccountId(accountId: String): Settlement?
}

// Infrastructure (Adapter)
@Repository
class JpaSettlementRepository : SettlementRepository {  // Adapter (구현체)
    override fun findByAccountId(accountId: String): Settlement? = // ...
}

@Service
class SettlementService(
    private val settlementRepository: SettlementRepository  // Port에 의존
)
```

---

## 🔧 **디자인 패턴 (Design Patterns)**

> **특정 문제 해결을 위한 클래스/객체 수준의 재사용 가능한 솔루션**

### **1. 생성 패턴 (Creational Patterns)**

#### **Factory Method Pattern**

```kotlin
// 🏭 객체 생성 로직을 캡슐화
data class MonthSettlementItem(...) {
    companion object {
        fun from(source: SettlementResult): MonthSettlementItem =
            MonthSettlementItem(
                accountId = source.accountId,
                amount = source.amount
            )
        
        fun empty(): MonthSettlementItem =
            MonthSettlementItem(accountId = "", amount = BigDecimal.ZERO)
    }
}

// 사용
val item = MonthSettlementItem.from(result)
val emptyItem = MonthSettlementItem.empty()
```

#### **Builder Pattern**

```kotlin
// 🏗️ 복잡한 객체를 단계별로 생성
class SettlementQueryBuilder {
    private var accountId: String? = null
    private var startDate: LocalDate? = null
    private var endDate: LocalDate? = null
    
    fun accountId(accountId: String) = apply { this.accountId = accountId }
    fun dateRange(start: LocalDate, end: LocalDate) = apply { 
        this.startDate = start
        this.endDate = end 
    }
    
    fun build(): SettlementQuery = SettlementQuery(accountId, startDate, endDate)
}

// 사용
val query = SettlementQueryBuilder()
    .accountId("ACCOUNT_001")
    .dateRange(LocalDate.of(2025, 9, 1), LocalDate.of(2025, 9, 30))
    .build()
```

#### **Singleton Pattern**

```kotlin
// 🎯 단일 인스턴스 보장
object DatabaseConnectionPool {
    private val connections = mutableListOf<Connection>()
    
    fun getConnection(): Connection = // ...
    fun releaseConnection(connection: Connection) = // ...
}
```

### **2. 구조 패턴 (Structural Patterns)**

#### **Adapter Pattern**

```kotlin
// 🔌 호환되지 않는 인터페이스를 연결
// 기존 레거시 서비스
class LegacySettlementService {
    fun calculateOldWay(data: LegacyData): LegacyResult = // ...
}

// 새로운 인터페이스
interface ModernSettlementService {
    fun calculate(data: ModernData): ModernResult
}

// 어댑터
class SettlementServiceAdapter(
    private val legacyService: LegacySettlementService
) : ModernSettlementService {
    
    override fun calculate(data: ModernData): ModernResult {
        val legacyData = data.toLegacyFormat()
        val legacyResult = legacyService.calculateOldWay(legacyData)
        return legacyResult.toModernFormat()
    }
}
```

#### **Decorator Pattern**

```kotlin
// 🎨 객체에 동적으로 기능 추가
interface SettlementCalculator {
    fun calculate(amount: BigDecimal): BigDecimal
}

class BasicSettlementCalculator : SettlementCalculator {
    override fun calculate(amount: BigDecimal): BigDecimal = amount
}

class TaxDecorator(
    private val calculator: SettlementCalculator
) : SettlementCalculator {
    override fun calculate(amount: BigDecimal): BigDecimal {
        val baseAmount = calculator.calculate(amount)
        return baseAmount * BigDecimal("1.1")  // 10% 세금 추가
    }
}

class DiscountDecorator(
    private val calculator: SettlementCalculator,
    private val discountRate: BigDecimal
) : SettlementCalculator {
    override fun calculate(amount: BigDecimal): BigDecimal {
        val baseAmount = calculator.calculate(amount)
        return baseAmount * (BigDecimal.ONE - discountRate)
    }
}

// 사용: 기능을 동적으로 조합
val calculator = DiscountDecorator(
    TaxDecorator(BasicSettlementCalculator()),
    BigDecimal("0.05")  // 5% 할인
)
```

### **3. 행위 패턴 (Behavioral Patterns)**

#### **Strategy Pattern**

```kotlin
// 🎯 알고리즘을 런타임에 선택
interface SettlementStrategy {
    fun calculate(data: SettlementData): BigDecimal
}

class StandardSettlementStrategy : SettlementStrategy {
    override fun calculate(data: SettlementData): BigDecimal =
        data.baseAmount * BigDecimal("1.0")
}

class PremiumSettlementStrategy : SettlementStrategy {
    override fun calculate(data: SettlementData): BigDecimal =
        data.baseAmount * BigDecimal("1.2")
}

class SettlementCalculator(private var strategy: SettlementStrategy) {
    fun setStrategy(strategy: SettlementStrategy) {
        this.strategy = strategy
    }
    
    fun calculate(data: SettlementData): BigDecimal =
        strategy.calculate(data)
}

// 사용
val calculator = SettlementCalculator(StandardSettlementStrategy())
calculator.calculate(data)  // 표준 계산

calculator.setStrategy(PremiumSettlementStrategy())
calculator.calculate(data)  // 프리미엄 계산
```

#### **Template Method Pattern**

```kotlin
// 📋 공통 알고리즘 구조를 정의하고 세부사항은 하위 클래스에서 구현
abstract class SettlementProcessor {
    
    // 템플릿 메서드: 전체 프로세스 정의
    fun processSettlement(data: SettlementData): SettlementResult {
        validateData(data)
        val calculatedAmount = calculateAmount(data)  // 추상 메서드
        val adjustedAmount = applyAdjustments(calculatedAmount)  // 추상 메서드
        return createResult(adjustedAmount)
    }
    
    private fun validateData(data: SettlementData) {
        require(data.accountId.isNotBlank()) { "Account ID is required" }
    }
    
    private fun createResult(amount: BigDecimal): SettlementResult =
        SettlementResult(amount = amount, processedAt = LocalDateTime.now())
    
    // 하위 클래스에서 구현해야 하는 추상 메서드들
    protected abstract fun calculateAmount(data: SettlementData): BigDecimal
    protected abstract fun applyAdjustments(amount: BigDecimal): BigDecimal
}

class LogisticsSettlementProcessor : SettlementProcessor() {
    override fun calculateAmount(data: SettlementData): BigDecimal =
        data.baseAmount * BigDecimal("0.05")  // 물류비 5%
    
    override fun applyAdjustments(amount: BigDecimal): BigDecimal =
        amount  // 조정 없음
}

class PromotionSettlementProcessor : SettlementProcessor() {
    override fun calculateAmount(data: SettlementData): BigDecimal =
        data.baseAmount * BigDecimal("0.03")  // 프로모션비 3%
    
    override fun applyAdjustments(amount: BigDecimal): BigDecimal =
        amount * BigDecimal("0.9")  // 10% 할인 적용
}
```

#### **Observer Pattern**

```kotlin
// 👀 상태 변화를 여러 객체에 알림
interface SettlementEventListener {
    fun onSettlementCompleted(settlement: Settlement)
    fun onSettlementFailed(settlement: Settlement, error: Exception)
}

class SettlementService {
    private val listeners = mutableListOf<SettlementEventListener>()
    
    fun addListener(listener: SettlementEventListener) {
        listeners.add(listener)
    }
    
    fun processSettlement(data: SettlementData) {
        try {
            val settlement = calculateSettlement(data)
            // 성공 이벤트 발생
            listeners.forEach { it.onSettlementCompleted(settlement) }
        } catch (e: Exception) {
            // 실패 이벤트 발생  
            listeners.forEach { it.onSettlementFailed(Settlement(), e) }
        }
    }
}

class EmailNotificationListener : SettlementEventListener {
    override fun onSettlementCompleted(settlement: Settlement) {
        sendEmail("정산이 완료되었습니다: ${settlement.id}")
    }
    
    override fun onSettlementFailed(settlement: Settlement, error: Exception) {
        sendEmail("정산 실패: ${error.message}")
    }
}

class SlackNotificationListener : SettlementEventListener {
    override fun onSettlementCompleted(settlement: Settlement) {
        sendSlackMessage("✅ 정산 완료: ${settlement.id}")
    }
    
    override fun onSettlementFailed(settlement: Settlement, error: Exception) {
        sendSlackMessage("❌ 정산 실패: ${error.message}")
    }
}
```

---

## 📊 **아키텍처 패턴 vs 디자인 패턴 비교**

| **구분**     | **아키텍처 패턴**             | **디자인 패턴**                  |
|------------|-------------------------|-----------------------------|
| **스코프**    | 시스템 전체                  | 클래스/객체 수준                   |
| **목적**     | 전체 구조 설계                | 특정 문제 해결                    |
| **적용 시점**  | 프로젝트 초기 설계              | 개발 중 구체적 구현                 |
| **변경 영향도** | 시스템 전체에 영향              | 특정 모듈에만 영향                  |
| **예시**     | Clean Architecture, MVC | Factory, Strategy, Observer |

## 🎯 **실제 프로젝트에서의 조합**

```kotlin
// 🏗️ Clean Architecture (아키텍처 패턴)
//     + Factory Method (디자인 패턴)
//     + Strategy Pattern (디자인 패턴)

// Domain Layer
data class Settlement(...) {
    companion object {  // Factory Method Pattern
        fun from(data: SettlementData): Settlement = // ...
    }
}

// Application Layer  
@Service
class SettlementService(
    private val repository: SettlementRepository,
    private val strategy: SettlementStrategy  // Strategy Pattern
) {
    fun processSettlement(data: SettlementData): Settlement {
        val settlement = Settlement.from(data)  // Factory Method 사용
        val calculatedAmount = strategy.calculate(data)  // Strategy 사용
        return repository.save(settlement.copy(amount = calculatedAmount))
    }
}

// Infrastructure Layer
@Repository
class JpaSettlementRepository : SettlementRepository {
    // Repository 구현
}
```

## 💡 **핵심 포인트**

1. **아키텍처 패턴**: "어떻게 시스템을 구조화할 것인가?"
2. **디자인 패턴**: "이 특정 문제를 어떻게 해결할 것인가?"
3. **조합 사용**: 아키텍처 패턴 위에 디자인 패턴들을 적절히 조합
4. **레벨 차이**: 아키텍처는 숲, 디자인은 나무
5. **의존 관계**: 아키텍처 패턴이 디자인 패턴을 포함하는 구조

**아키텍처 패턴**으로 전체 구조를 잡고, **디자인 패턴**으로 세부 구현 문제를 해결하는 것이 좋은 소프트웨어 설계의 핵심입니다! 🚀