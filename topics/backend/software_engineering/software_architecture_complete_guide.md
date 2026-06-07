# 소프트웨어 개념 완전 분류 가이드 🎯

## 1. 핵심 분류 체계

```
┌─────────────────────────────────────────────────────────────┐
│  Programming Paradigms (프로그래밍 패러다임)                  │
│  = 프로그래밍 사고방식                                        │
│  = "어떤 방식으로 생각할 것인가?"                              │
└─────────────────────────────────────────────────────────────┘
    ✅ OOP (Object-Oriented Programming) - 객체지향
    ✅ FP (Functional Programming) - 함수형
    ✅ Procedural Programming - 절차형
    ✅ Reactive Programming - 반응형

┌─────────────────────────────────────────────────────────────┐
│  Architecture Patterns (아키텍처 패턴)                        │
│  = 시스템 전체 구조                                           │
│  = "시스템을 어떻게 나눌 것인가?"                              │
└─────────────────────────────────────────────────────────────┘
    ✅ Layered Architecture (계층형 아키텍처)
    ✅ Hexagonal Architecture (육각형 아키텍처)
    ✅ Clean Architecture
    ✅ MSA (Microservices Architecture)
    ✅ Event-Driven Architecture
    ✅ CQRS (Command Query Responsibility Segregation)
    ✅ Event Sourcing
    ✅ Saga Pattern
    ✅ DDD (Domain-Driven Design)

┌─────────────────────────────────────────────────────────────┐
│  Design Patterns (디자인 패턴)                                │
│  = 클래스/객체 수준 설계                                      │
│  = "코드를 어떻게 구조화할 것인가?"                            │
└─────────────────────────────────────────────────────────────┘
    ✅ Factory Pattern - 객체 생성
    ✅ Strategy Pattern - 알고리즘 교체
    ✅ Repository Pattern - 데이터 접근
    ✅ Observer Pattern - 이벤트 구독
    ✅ Singleton Pattern - 단일 인스턴스
    ✅ Adapter Pattern - 인터페이스 변환
    ✅ Decorator Pattern - 기능 확장

┌─────────────────────────────────────────────────────────────┐
│  Project Structure (프로젝트 구조)                            │
│  = 코드 조직화 방식                                           │
│  = "코드를 어떻게 조직할 것인가?"                              │
└─────────────────────────────────────────────────────────────┘
    ✅ Multi-Module (멀티모듈)
    ✅ Monorepo (모노레포)
    ✅ Feature-based Structure (기능 기반 구조)
    ✅ Domain-based Structure (도메인 기반 구조)

┌─────────────────────────────────────────────────────────────┐
│  Development Methodologies (개발 방법론)                      │
│  = 개발 프로세스/절차                                         │
│  = "어떤 순서로 개발할 것인가?"                                │
└─────────────────────────────────────────────────────────────┘
    ✅ TDD (Test-Driven Development)
    ✅ BDD (Behavior-Driven Development)
    ✅ DDD (Domain-Driven Development)
    ✅ Agile
    ✅ Scrum
    ✅ Kanban
    ✅ Waterfall

┌─────────────────────────────────────────────────────────────┐
│  Design Principles (설계 원칙)                                │
│  = 좋은 설계를 위한 가이드라인                                 │
│  = "좋은 설계란 무엇인가?"                                     │
└─────────────────────────────────────────────────────────────┘
    ✅ SOLID Principles
    ✅ DRY (Don't Repeat Yourself)
    ✅ KISS (Keep It Simple, Stupid)
    ✅ YAGNI (You Aren't Gonna Need It)
    ✅ Separation of Concerns
    ✅ Law of Demeter
```

---

## 2. 아키텍처 패턴 상세 설명

### 2.1 Layered Architecture (계층형 아키텍처) ⭐

**가장 전통적이고 널리 사용되는 아키텍처 패턴**

```
┌─────────────────────────────────────┐
│  Presentation Layer (표현 계층)      │
│  - Controller, View, API            │
├─────────────────────────────────────┤
│  Application Layer (응용 계층)       │  ↓ 단방향 의존
│  - Service, Use Case                │
├─────────────────────────────────────┤
│  Domain Layer (도메인 계층)          │
│  - Entity, Value Object, Domain     │
├─────────────────────────────────────┤
│  Infrastructure Layer (인프라 계층)  │
│  - Repository, DB, External API     │
└─────────────────────────────────────┘
```

**특징:**
- 위에서 아래로만 의존 (단방향)
- 각 계층은 바로 아래 계층만 사용
- 가장 이해하기 쉬운 구조

**Ruby on Rails 예시:**

```ruby
# Presentation Layer (Controller)
class OrdersController < ApplicationController
  def create
    result = OrderService.new.create_order(order_params)
    render json: result, status: :created
  end
end

# Application Layer (Service)
class OrderService
  def create_order(params)
    order = Order.new(params)
    OrderRepository.new.save(order)
    OrderNotifier.new.notify(order)
    order
  end
end

# Domain Layer (Entity)
class Order
  attr_reader :id, :items, :customer_id
  
  def initialize(params)
    @id = params[:id]
    @customer_id = params[:customer_id]
    @items = []
  end
  
  def add_item(product, quantity)
    @items << OrderItem.new(product, quantity)
  end
  
  def total_amount
    @items.sum(&:amount)
  end
end

# Infrastructure Layer (Repository)
class OrderRepository
  def save(order)
    ActiveRecord::Base.connection.execute(
      "INSERT INTO orders (id, customer_id) VALUES (?, ?)",
      order.id, order.customer_id
    )
  end
  
  def find(order_id)
    # DB 조회 로직
  end
end
```

---

### 2.2 Hexagonal Architecture (육각형 아키텍처)

**Port & Adapters 패턴이라고도 함**

```
                ┌─────────────┐
                │   Adapter   │ (Web Controller)
                └──────┬──────┘
                       │
        ┌──────────────▼──────────────┐
        │         Port (Interface)     │
        ├─────────────────────────────┤
        │                             │
        │      Domain Logic           │
        │      (Business Rules)       │
        │                             │
        ├─────────────────────────────┤
        │         Port (Interface)     │
        └──────────────┬──────────────┘
                       │
                ┌──────▼──────┐
                │   Adapter   │ (DB Repository)
                └─────────────┘
```

**특징:**
- 도메인이 중심 (외부 의존성 없음)
- Port: 인터페이스
- Adapter: 구현체
- 테스트 용이

**Ruby 예시:**

```ruby
# Port (Interface)
module OrderRepositoryPort
  def save(order)
    raise NotImplementedError
  end
  
  def find(order_id)
    raise NotImplementedError
  end
end

# Domain (Core)
class OrderService
  def initialize(repository:)
    @repository = repository
  end
  
  def create_order(params)
    order = Order.new(params)
    @repository.save(order)
    order
  end
end

# Adapter (Implementation)
class PostgresOrderRepository
  include OrderRepositoryPort
  
  def save(order)
    # PostgreSQL 저장
  end
end

class MongoOrderRepository
  include OrderRepositoryPort
  
  def save(order)
    # MongoDB 저장
  end
end

# 사용
service = OrderService.new(repository: PostgresOrderRepository.new)
```

---

### 2.3 MSA (Microservices Architecture)

**서비스를 독립적인 작은 단위로 분리**

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│   Order     │   │  Payment    │   │  Inventory  │
│   Service   │   │  Service    │   │  Service    │
│             │   │             │   │             │
│   Port:8001 │   │   Port:8002 │   │   Port:8003 │
│   DB: MySQL │   │   DB: Mongo │   │   DB: Redis │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                  │
       └─────────────────┴──────────────────┘
                         │
                  ┌──────▼──────┐
                  │  API Gateway │
                  └─────────────┘
```

**특징:**
- 각 서비스는 독립적으로 배포
- 각 서비스는 자체 DB 보유
- 서비스 간 통신: REST API, gRPC, Message Queue

**Ruby on Rails 예시:**

```ruby
# Order Service (Port: 3001)
class OrdersController < ApplicationController
  def create
    order = Order.create!(order_params)
    
    # Payment Service 호출
    payment_result = PaymentServiceClient.process_payment(
      order_id: order.id,
      amount: order.total_amount
    )
    
    # Inventory Service 호출
    InventoryServiceClient.decrease_stock(order.items)
    
    render json: order
  end
end

# Payment Service Client
class PaymentServiceClient
  def self.process_payment(order_id:, amount:)
    HTTParty.post(
      "http://payment-service:3002/payments",
      body: { order_id: order_id, amount: amount }
    )
  end
end

# Payment Service (Port: 3002)
class PaymentsController < ApplicationController
  def create
    payment = Payment.create!(payment_params)
    render json: payment
  end
end
```

---

### 2.4 Saga Pattern

**MSA 환경에서 분산 트랜잭션 관리**

```
Order Service → Payment Service → Inventory Service
     ↓                ↓                  ↓
  Success         Success            Failed ❌
     ↓                ↓                  ↓
     ←────────── Rollback ──────────────┘
  (보상 트랜잭션)
```

**Choreography 방식 (이벤트 기반):**

```ruby
# Order Service
class OrderService
  def create_order(params)
    order = Order.create!(params)
    
    # 이벤트 발행
    EventBus.publish('order.created', {
      order_id: order.id,
      amount: order.total_amount
    })
  end
end

# Payment Service (이벤트 구독)
class PaymentEventHandler
  def handle_order_created(event)
    payment = Payment.create!(
      order_id: event[:order_id],
      amount: event[:amount]
    )
    
    if payment.success?
      EventBus.publish('payment.completed', {
        order_id: event[:order_id]
      })
    else
      EventBus.publish('payment.failed', {
        order_id: event[:order_id]
      })
    end
  end
end

# Order Service (보상 트랜잭션)
class OrderCompensationHandler
  def handle_payment_failed(event)
    order = Order.find(event[:order_id])
    order.cancel!
  end
end
```

---

### 2.5 CQRS (Command Query Responsibility Segregation)

**명령(쓰기)과 조회(읽기)를 분리**

```
┌─────────────────────────────────────┐
│           Command (Write)            │
│                                     │
│  CreateOrder, UpdateOrder, Delete   │
│         ↓                           │
│    Write Database (정규화)          │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│            Query (Read)              │
│                                     │
│  GetOrder, ListOrders, Search       │
│         ↓                           │
│    Read Database (비정규화)         │
└─────────────────────────────────────┘
```

**Ruby 예시:**

```ruby
# Command (Write)
class CreateOrderCommand
  def execute(params)
    order = Order.create!(params)
    
    # Write DB에 저장
    OrderWriteRepository.save(order)
    
    # Read DB에 동기화 (비동기)
    OrderReadModelSyncJob.perform_later(order.id)
  end
end

# Query (Read)
class OrderQuery
  def find_by_customer(customer_id)
    # Read DB에서 조회 (비정규화된 데이터)
    OrderReadModel.where(customer_id: customer_id)
  end
  
  def find_with_details(order_id)
    # Join 없이 한 번에 조회 가능
    OrderReadModel.find(order_id)
  end
end

# Read Model (비정규화)
class OrderReadModel < ApplicationRecord
  # 모든 정보를 한 테이블에 저장
  # order_id, customer_name, product_names, total_amount, status
end
```

---

## 3. 프로젝트 구조 상세 설명

### 3.1 Multi-Module (멀티모듈)

**하나의 프로젝트를 여러 모듈로 분리**

```
ecommerce-project/
  ├── order-service/
  │   ├── order-api/              # API 모듈
  │   │   ├── controllers/
  │   │   └── build.gradle
  │   │
  │   ├── order-domain/           # 도메인 모듈
  │   │   ├── entities/
  │   │   ├── value_objects/
  │   │   └── build.gradle
  │   │
  │   ├── order-application/      # 응용 모듈
  │   │   ├── services/
  │   │   └── build.gradle
  │   │
  │   └── order-infrastructure/   # 인프라 모듈
  │       ├── repositories/
  │       ├── external_apis/
  │       └── build.gradle
  │
  ├── payment-service/
  │   ├── payment-api/
  │   ├── payment-domain/
  │   └── payment-infrastructure/
  │
  └── common/                     # 공통 모듈
      ├── common-utils/
      ├── common-domain/
      └── build.gradle
```

**특징:**
- 각 모듈은 독립적으로 빌드/테스트 가능
- 의존성 관리 명확
- 코드 재사용성 향상
- 변경된 모듈만 빌드 (빌드 시간 단축)

**Gradle 설정 예시:**

```groovy
// settings.gradle
rootProject.name = 'ecommerce-project'

include 'order-api'
include 'order-domain'
include 'order-application'
include 'order-infrastructure'
include 'common-utils'

// order-api/build.gradle
dependencies {
    implementation project(':order-application')
    implementation project(':common-utils')
}

// order-application/build.gradle
dependencies {
    implementation project(':order-domain')
}

// order-infrastructure/build.gradle
dependencies {
    implementation project(':order-domain')
}
```

---

### 3.2 Monorepo (모노레포)

**여러 프로젝트를 하나의 저장소에서 관리**

```
monorepo/
  ├── services/
  │   ├── order-service/       # Node.js
  │   ├── payment-service/     # Ruby
  │   └── inventory-service/   # Java
  │
  ├── libraries/
  │   ├── shared-utils/
  │   └── shared-types/
  │
  ├── apps/
  │   ├── admin-dashboard/     # React
  │   └── customer-app/        # React Native
  │
  └── package.json             # 루트 패키지
```

**특징:**
- 코드 공유 용이
- 일관된 버전 관리
- 통합 CI/CD
- 예: Google, Facebook 사용

---

## 4. 디자인 패턴 상세 설명

### 4.1 Repository Pattern

**데이터 접근 로직을 캡슐화**

```ruby
# Repository Interface
class OrderRepository
  def save(order)
    raise NotImplementedError
  end
  
  def find(order_id)
    raise NotImplementedError
  end
  
  def find_by_customer(customer_id)
    raise NotImplementedError
  end
end

# Implementation
class ActiveRecordOrderRepository < OrderRepository
  def save(order)
    OrderModel.create!(
      id: order.id,
      customer_id: order.customer_id,
      total_amount: order.total_amount
    )
  end
  
  def find(order_id)
    model = OrderModel.find(order_id)
    Order.new(
      id: model.id,
      customer_id: model.customer_id
    )
  end
end

# Service에서 사용
class OrderService
  def initialize(repository: ActiveRecordOrderRepository.new)
    @repository = repository
  end
  
  def create_order(params)
    order = Order.new(params)
    @repository.save(order)
  end
end
```

---

### 4.2 Factory Pattern

**객체 생성 로직을 캡슐화**

```ruby
# Factory
class PaymentMethodFactory
  def self.create(payment_type)
    case payment_type
    when 'credit_card'
      CreditCardPayment.new
    when 'bank_transfer'
      BankTransferPayment.new
    when 'kakao_pay'
      KakaoPayPayment.new
    when 'naver_pay'
      NaverPayPayment.new
    else
      raise "Unknown payment type: #{payment_type}"
    end
  end
end

# Payment Interface
class Payment
  def process(amount)
    raise NotImplementedError
  end
end

# Implementations
class CreditCardPayment < Payment
  def process(amount)
    # 신용카드 결제 로직
    puts "Processing credit card payment: #{amount}"
  end
end

class KakaoPayPayment < Payment
  def process(amount)
    # 카카오페이 결제 로직
    puts "Processing Kakao Pay payment: #{amount}"
  end
end

# 사용
payment = PaymentMethodFactory.create('kakao_pay')
payment.process(10000)
```

---

### 4.3 Strategy Pattern

**알고리즘을 런타임에 교체 가능하게**

```ruby
# Strategy Interface
class DiscountStrategy
  def calculate(amount)
    raise NotImplementedError
  end
end

# Concrete Strategies
class PercentageDiscount < DiscountStrategy
  def initialize(percentage)
    @percentage = percentage
  end
  
  def calculate(amount)
    amount * (1 - @percentage / 100.0)
  end
end

class FixedAmountDiscount < DiscountStrategy
  def initialize(discount_amount)
    @discount_amount = discount_amount
  end
  
  def calculate(amount)
    [amount - @discount_amount, 0].max
  end
end

class NoDiscount < DiscountStrategy
  def calculate(amount)
    amount
  end
end

# Context
class Order
  attr_reader :items
  
  def initialize(discount_strategy: NoDiscount.new)
    @items = []
    @discount_strategy = discount_strategy
  end
  
  def set_discount_strategy(strategy)
    @discount_strategy = strategy
  end
  
  def total_amount
    subtotal = @items.sum(&:price)
    @discount_strategy.calculate(subtotal)
  end
end

# 사용
order = Order.new

# 10% 할인
order.set_discount_strategy(PercentageDiscount.new(10))
puts order.total_amount

# 5000원 할인
order.set_discount_strategy(FixedAmountDiscount.new(5000))
puts order.total_amount
```

---

## 5. 실전 조합 예시

### 시나리오: 이커머스 백엔드 시스템 개발

```
🎯 목표: 확장 가능한 이커머스 백엔드 시스템

✅ 프로그래밍 패러다임: 객체지향 (OOP)
   → Ruby/Java로 클래스 기반 개발
   → 캡슐화, 상속, 다형성 활용

✅ 아키텍처 패턴: Layered + MSA + Saga
   → Layered Architecture로 각 서비스 내부 구조화
   → MSA로 서비스 분리 (Order, Payment, Inventory)
   → Saga Pattern으로 분산 트랜잭션 관리

✅ 프로젝트 구조: Multi-Module
   → 각 서비스는 api/domain/application/infrastructure 모듈로 구성
   → common 모듈로 공통 코드 재사용

✅ 디자인 패턴: Repository + Factory + Strategy
   → Repository Pattern으로 데이터 접근 추상화
   → Factory Pattern으로 결제 수단 객체 생성
   → Strategy Pattern으로 할인 정책 교체

✅ 개발 방법론: TDD + Agile
   → 테스트 먼저 작성 (Red-Green-Refactor)
   → 2주 스프린트로 개발

✅ 설계 원칙: SOLID + DRY
   → 단일 책임 원칙 준수
   → 코드 중복 제거
```

### 프로젝트 구조

```
ecommerce-monorepo/
  │
  ├── services/
  │   │
  │   ├── order-service/                    # MSA: Order Service
  │   │   ├── order-api/                    # Layered: Presentation
  │   │   │   └── controllers/
  │   │   │       └── orders_controller.rb
  │   │   │
  │   │   ├── order-application/            # Layered: Application
  │   │   │   └── services/
  │   │   │       └── order_service.rb      # Strategy Pattern 사용
  │   │   │
  │   │   ├── order-domain/                 # Layered: Domain
  │   │   │   ├── entities/
  │   │   │   │   └── order.rb              # OOP: Entity
  │   │   │   └── value_objects/
  │   │   │       └── money.rb              # OOP: Value Object
  │   │   │
  │   │   └── order-infrastructure/         # Layered: Infrastructure
  │   │       └── repositories/
  │   │           └── order_repository.rb   # Repository Pattern
  │   │
  │   ├── payment-service/                  # MSA: Payment Service
  │   │   ├── payment-api/
  │   │   ├── payment-application/
  │   │   │   └── factories/
  │   │   │       └── payment_factory.rb    # Factory Pattern
  │   │   ├── payment-domain/
  │   │   └── payment-infrastructure/
  │   │
  │   └── inventory-service/                # MSA: Inventory Service
  │       └── ...
  │
  ├── libraries/                            # Multi-Module: 공통 라이브러리
  │   ├── common-domain/
  │   └── common-utils/
  │
  └── saga-orchestrator/                    # Saga Pattern
      └── order_saga.rb
```

### 코드 예시

```ruby
# ===== OOP + Layered Architecture =====

# Domain Layer (Entity)
class Order
  attr_reader :id, :customer_id, :items, :status
  
  def initialize(id:, customer_id:)
    @id = id
    @customer_id = customer_id
    @items = []
    @status = 'pending'
  end
  
  def add_item(product, quantity)
    @items << OrderItem.new(product, quantity)
  end
  
  def total_amount
    @items.sum(&:amount)
  end
  
  def confirm
    @status = 'confirmed'
  end
  
  def cancel
    @status = 'cancelled'
  end
end

# Application Layer (Service) + Strategy Pattern
class OrderService
  def initialize(
    repository:,
    discount_strategy: NoDiscount.new,
    saga_orchestrator:
  )
    @repository = repository
    @discount_strategy = discount_strategy
    @saga_orchestrator = saga_orchestrator
  end
  
  def create_order(params)
    # 1. 도메인 객체 생성
    order = Order.new(
      id: SecureRandom.uuid,
      customer_id: params[:customer_id]
    )
    
    params[:items].each do |item|
      order.add_item(item[:product], item[:quantity])
    end
    
    # 2. 할인 적용 (Strategy Pattern)
    discounted_amount = @discount_strategy.calculate(order.total_amount)
    
    # 3. 저장 (Repository Pattern)
    @repository.save(order)
    
    # 4. Saga 시작 (Saga Pattern)
    @saga_orchestrator.start_order_saga(order)
    
    order
  end
end

# Infrastructure Layer (Repository Pattern)
class OrderRepository
  def save(order)
    OrderModel.create!(
      id: order.id,
      customer_id: order.customer_id,
      status: order.status,
      total_amount: order.total_amount
    )
  end
  
  def find(order_id)
    model = OrderModel.find(order_id)
    Order.new(
      id: model.id,
      customer_id: model.customer_id
    )
  end
end

# Presentation Layer (Controller)
class OrdersController < ApplicationController
  def create
    service = OrderService.new(
      repository: OrderRepository.new,
      discount_strategy: determine_discount_strategy,
      saga_orchestrator: OrderSagaOrchestrator.new
    )
    
    order = service.create_order(order_params)
    render json: order, status: :created
  end
  
  private
  
  def determine_discount_strategy
    if params[:coupon_code].present?
      PercentageDiscount.new(10)
    else
      NoDiscount.new
    end
  end
end

# ===== Factory Pattern =====

class PaymentMethodFactory
  def self.create(payment_type, config = {})
    case payment_type
    when 'credit_card'
      CreditCardPayment.new(config)
    when 'kakao_pay'
      KakaoPayPayment.new(config)
    else
      raise "Unknown payment type: #{payment_type}"
    end
  end
end

# ===== Saga Pattern =====

class OrderSagaOrchestrator
  def start_order_saga(order)
    # 1. Payment Service 호출
    payment_result = call_payment_service(order)
    
    unless payment_result.success?
      compensate_order(order)
      return
    end
    
    # 2. Inventory Service 호출
    inventory_result = call_inventory_service(order)
    
    unless inventory_result.success?
      compensate_payment(payment_result)
      compensate_order(order)
      return
    end
    
    # 3. 주문 확정
    order.confirm
  end
  
  private
  
  def call_payment_service(order)
    HTTParty.post(
      "http://payment-service:3002/payments",
      body: { order_id: order.id, amount: order.total_amount }
    )
  end
  
  def call_inventory_service(order)
    HTTParty.post(
      "http://inventory-service:3003/decrease",
      body: { items: order.items }
    )
  end
  
  def compensate_order(order)
    order.cancel
  end
  
  def compensate_payment(payment_result)
    HTTParty.post(
      "http://payment-service:3002/payments/#{payment_result.id}/refund"
    )
  end
end

# ===== TDD 예시 =====

RSpec.describe OrderService do
  describe '#create_order' do
    it 'creates an order with discount applied' do
      # Given
      repository = instance_double(OrderRepository)
      discount_strategy = PercentageDiscount.new(10)
      saga = instance_double(OrderSagaOrchestrator)
      
      allow(repository).to receive(:save)
      allow(saga).to receive(:start_order_saga)
      
      service = OrderService.new(
        repository: repository,
        discount_strategy: discount_strategy,
        saga_orchestrator: saga
      )
      
      # When
      order = service.create_order(
        customer_id: 1,
        items: [
          { product: Product.new(price: 10000), quantity: 2 }
        ]
      )
      
      # Then
      expect(order.total_amount).to eq(18000) # 10% 할인
      expect(repository).to have_received(:save).with(order)
      expect(saga).to have_received(:start_order_saga).with(order)
    end
  end
end
```

---

## 6. 비교 표

| 개념 | 분류 | 범위 | 예시 | 핵심 질문 |
|------|------|------|------|-----------|
| **OOP** | 프로그래밍 패러다임 | 코드 작성 방식 | 클래스, 상속, 다형성 | "어떤 방식으로 생각할 것인가?" |
| **Layered** | 아키텍처 패턴 | 시스템 구조 | Presentation → Domain → Infrastructure | "시스템을 어떻게 계층화할 것인가?" |
| **MSA** | 아키텍처 패턴 | 시스템 구조 | Order Service, Payment Service 분리 | "시스템을 어떻게 나눌 것인가?" |
| **Saga** | 아키텍처 패턴 | 분산 트랜잭션 | 보상 트랜잭션 | "분산 트랜잭션을 어떻게 관리할 것인가?" |
| **CQRS** | 아키텍처 패턴 | 읽기/쓰기 분리 | Command DB, Query DB | "읽기와 쓰기를 어떻게 분리할 것인가?" |
| **Repository** | 디자인 패턴 | 데이터 접근 | OrderRepository | "데이터 접근을 어떻게 추상화할 것인가?" |
| **Factory** | 디자인 패턴 | 객체 생성 | PaymentMethodFactory | "객체를 어떻게 만들 것인가?" |
| **Strategy** | 디자인 패턴 | 알고리즘 교체 | DiscountStrategy | "알고리즘을 어떻게 교체할 것인가?" |
| **Multi-Module** | 프로젝트 구조 | 코드 조직 | api/, domain/, infrastructure/ | "코드를 어떻게 조직할 것인가?" |
| **Monorepo** | 프로젝트 구조 | 저장소 관리 | services/, libraries/, apps/ | "여러 프로젝트를 어떻게 관리할 것인가?" |
| **TDD** | 개발 방법론 | 개발 프로세스 | Red-Green-Refactor | "어떤 순서로 개발할 것인가?" |
| **SOLID** | 설계 원칙 | 설계 가이드라인 | 단일 책임, 개방-폐쇄 | "좋은 설계란 무엇인가?" |

---

## 7. 계층 구조

```
프로그래밍 패러다임 (가장 추상적, 사고방식)
  ↓
아키텍처 패턴 (시스템 전체 구조)
  ↓
프로젝트 구조 (코드 조직화)
  ↓
디자인 패턴 (클래스/객체 설계)
  ↓
설계 원칙 (가장 구체적, 가이드라인)

────────────────────────────────────
개발 방법론 (별도 레이어, 프로세스)
```

---

## 8. 핵심 정리

### Layered Architecture vs Multi-Module

| 구분 | Layered Architecture | Multi-Module |
|------|---------------------|--------------|
| **분류** | 아키텍처 패턴 | 프로젝트 구조 |
| **목적** | 논리적 계층 분리 | 물리적 모듈 분리 |
| **범위** | 시스템 구조 | 코드 조직 |
| **의존성** | 위 → 아래 (단방향) | 모듈 간 의존성 관리 |
| **예시** | Controller → Service → Repository | api/ domain/ infrastructure/ |
| **질문** | "어떤 계층으로 나눌까?" | "어떤 모듈로 나눌까?" |

### 함께 사용 가능

```
Layered Architecture (논리적 구조)
        +
Multi-Module (물리적 구조)
```

**예시:**

```
order-service/
  ├── order-api/              ← Presentation Layer
  ├── order-application/      ← Application Layer
  ├── order-domain/           ← Domain Layer
  └── order-infrastructure/   ← Infrastructure Layer
```

---

## 9. 면접 대비 핵심 질문

### Q1: "Layered Architecture와 Hexagonal Architecture의 차이는?"

**답변:**
- **Layered**: 위에서 아래로 단방향 의존 (Presentation → Domain → Infrastructure)
- **Hexagonal**: 도메인이 중심, 외부는 어댑터로 연결 (의존성 역전)

### Q2: "MSA에서 분산 트랜잭션은 어떻게 관리하나요?"

**답변:**
- **Saga Pattern** 사용
- **Choreography**: 이벤트 기반 (각 서비스가 이벤트 구독)
- **Orchestration**: 중앙 조정자가 순서 제어
- 실패 시 보상 트랜잭션 실행

### Q3: "Repository Pattern을 왜 사용하나요?"

**답변:**
- 데이터 접근 로직을 캡슐화
- 도메인 로직과 데이터 접근 로직 분리
- 테스트 용이 (Mock 객체로 대체 가능)
- DB 변경 시 Repository만 수정

### Q4: "Multi-Module의 장점은?"

**답변:**
- 의존성 관리 명확화
- 빌드 시간 단축 (변경된 모듈만 빌드)
- 코드 재사용성 향상
- 팀 단위 개발 용이

### Q5: "TDD의 장단점은?"

**답변:**
- **장점**: 버그 조기 발견, 리팩토링 안전, 문서화 효과
- **단점**: 초기 개발 시간 증가, 학습 곡선
- **Red-Green-Refactor** 사이클

---

## 10. 참고 자료

- **Books**:
  - "Clean Architecture" by Robert C. Martin
  - "Domain-Driven Design" by Eric Evans
  - "Microservices Patterns" by Chris Richardson
  - "Design Patterns" by Gang of Four

- **Online**:
  - Martin Fowler's Blog (martinfowler.com)
  - Microsoft Architecture Guides
  - AWS Architecture Center
- 
- https://herbertograca.com/2017/07/03/the-software-architecture-chronicles/