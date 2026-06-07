## 💡 최종 정리

```
┌─────────────────────────────────────────────────────────────┐
│  "아키텍처"라는 단어의 범위별 의미                             │
└─────────────────────────────────────────────────────────────┘

1. 디자인 패턴
   └─ 범위: 클래스/함수 구조
   └─ 예: Repository, Strategy, Factory

2. 애플리케이션 아키텍처
   └─ 범위: 1개 시스템(서비스) 내부
   └─ 예: Clean, Hexagonal, Layered

3. 시스템 아키텍처
   └─ 범위: 여러 시스템(서비스) 간 관계
   └─ 예: MSA, Event-Driven, CQRS

4. 인프라 아키텍처
   └─ 범위: 물리적/클라우드 인프라
   └─ 예: AWS 구조, Kubernetes
```

---

## 🎯 건축 비유로 완벽 정리

```
┌─────────────────────────────────────────────────────────────┐
│  건축 비유                                                    │
└─────────────────────────────────────────────────────────────┘

인프라 아키텍처
└─ 땅, 기초, 전기/수도
└─ "어디에 지을까? 기반 시설은?"

시스템 아키텍처
└─ 아파트 단지 전체 배치
└─ "몇 개 동? 어떻게 배치? 어떻게 연결?"
└─ MSA, Event-Driven

애플리케이션 아키텍처
└─ 한 채의 집(한 동) 내부 구조
└─ "몇 층? 각 층의 역할?"
└─ Clean, Hexagonal, Layered

디자인 패턴
└─ 방 안의 가구 배치
└─ "소파를 어디에? 옷장은?"
└─ Repository, Strategy, Factory
```

---

## 📊 실전 예시: 쿠팡

```
┌─────────────────────────────────────────────────────────────┐
│  쿠팡 = 대형 복합 단지                                         │
└─────────────────────────────────────────────────────────────┘

# ============================================
# 1. 인프라 아키텍처 (땅과 기초)
# ============================================

AWS 서울 리전
├─ VPC: 10.0.0.0/16
├─ Public Subnet: 10.0.1.0/24
├─ Private Subnet: 10.0.2.0/24
├─ EKS Cluster (Kubernetes)
├─ RDS Multi-AZ
└─ ElastiCache Redis

# ============================================
# 2. 시스템 아키텍처 (아파트 단지)
# ============================================

MSA + Event-Driven

                [API Gateway]
                      ↓
    ┌─────────────────┼─────────────────┐
    ↓                 ↓                 ↓
[101동]           [102동]           [103동]
User Service    Order Service   Payment Service
    ↓                 ↓                 ↓
    └─────────────────┼─────────────────┘
                      ↓
                  [Kafka]

# ============================================
# 3. 애플리케이션 아키텍처 (102동 내부)
# ============================================

Order Service (102동): Clean Architecture

┌───────────────────────────────────┐
│  1층: Presentation                │
│  - OrdersController               │
└───────────────────────────────────┘
              ↓
┌───────────────────────────────────┐
│  2층: Business Logic              │
│  - CreateOrderUseCase             │
│  - Order (Domain)                 │
└───────────────────────────────────┘
              ↓
┌───────────────────────────────────┐
│  지하: Infrastructure             │
│  - OrderRepository                │
│  - Database                       │
└───────────────────────────────────┘

# ============================================
# 4. 디자인 패턴 (각 방의 가구 배치)
# ============================================

2층 거실 (Use Case):
├─ Strategy Pattern (결제 방식 선택)
└─ Factory Pattern (주문 객체 생성)

지하 창고 (Infrastructure):
└─ Repository Pattern (데이터 저장/조회)
```

---

## 💡 코드로 보는 4가지 레벨

```ruby
# ============================================
# 1. 인프라 아키텍처 (DevOps 담당)
# ============================================

# Terraform
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_eks_cluster" "main" {
  name = "production-cluster"
}

# ============================================
# 2. 시스템 아키텍처 (시니어/아키텍트 설계)
# ============================================

# MSA 구조
ecommerce-system/
├─ user-service/         # 101동
├─ order-service/        # 102동
├─ payment-service/      # 103동
└─ api-gateway/          # 정문

# Order Service에서 User Service 호출
class OrdersController < ApplicationController
  def create
    # 다른 서비스 호출 (시스템 레벨)
    user = UserServiceClient.find_user(params[:user_id])
    payment = PaymentServiceClient.charge(params[:amount])
    
    # 자기 서비스 로직
    order = create_order_use_case.execute(params)
    
    # 이벤트 발행 (시스템 레벨)
    EventBus.publish('order.created', order)
    
    render json: order
  end
end

# ============================================
# 3. 애플리케이션 아키텍처 (미들~시니어 설계)
# ============================================

# Order Service 내부: Clean Architecture

# 1층: Presentation
class OrdersController < ApplicationController
  def create
    result = create_order_use_case.execute(order_params)
    render json: result
  end
end

# 2층: Business Logic
class CreateOrderUseCase
  def initialize(order_repository:, payment_strategy:, order_factory:)
    @order_repository = order_repository
    @payment_strategy = payment_strategy
    @order_factory = order_factory
  end
  
  def execute(input)
    # 도메인 로직
    order = @order_factory.create(input)  # Factory Pattern
    order.validate!
    
    # 결제
    @payment_strategy.charge(order.total)  # Strategy Pattern
    
    # 저장
    @order_repository.save(order)  # Repository Pattern
    
    order
  end
end

# 2층: Domain
class Order
  attr_reader :id, :items, :total
  
  def initialize(id:, items:)
    @id = id
    @items = items
    @total = calculate_total
  end
  
  def validate!
    raise "Invalid order" unless @items.any?
  end
  
  private
  
  def calculate_total
    @items.sum { |item| item[:price] * item[:quantity] }
  end
end

# 지하: Infrastructure
class OrderRepository
  def save(order)
    OrderModel.create!(
      id: order.id,
      items: order.items,
      total: order.total
    )
  end
end

# ============================================
# 4. 디자인 패턴 (모든 개발자)
# ============================================

# Repository Pattern
class OrderRepository
  def save(order)
    OrderModel.create!(order)
  end
  
  def find(id)
    OrderModel.find(id)
  end
end

# Strategy Pattern
class PaymentProcessor
  def initialize(strategy)
    @strategy = strategy
  end
  
  def charge(amount)
    @strategy.charge(amount)
  end
end

class CreditCardPayment
  def charge(amount)
    # 신용카드 결제
  end
end

class BankTransferPayment
  def charge(amount)
    # 계좌이체 결제
  end
end

# Factory Pattern
class OrderFactory
  def create(type, data)
    case type
    when 'online'
      OnlineOrder.new(data)
    when 'offline'
      OfflineOrder.new(data)
    end
  end
end
```

---

## 📊 범위별 비교표

```
┌─────────────────────────────────────────────────────────────┐
│  4가지 레벨 완벽 비교                                          │
└─────────────────────────────────────────────────────────────┘

┌──────────┬──────────┬──────────┬──────────┬──────────┐
│          │ 인프라   │ 시스템   │ 애플리   │ 디자인   │
│          │ 아키텍처 │ 아키텍처 │ 케이션   │ 패턴     │
│          │          │          │ 아키텍처 │          │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 범위     │ 인프라   │ 여러     │ 1개      │ 클래스/  │
│          │ 전체     │ 시스템   │ 시스템   │ 함수     │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 건축     │ 땅/기초  │ 아파트   │ 한 채의  │ 가구     │
│ 비유     │          │ 단지     │ 집       │ 배치     │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 질문     │ 어디에?  │ 어떤     │ 내부는?  │ 어떻게   │
│          │ 무엇으로?│ 서비스?  │ 몇 층?   │ 구현?    │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 예시     │ AWS,     │ MSA,     │ Clean,   │ Repo,    │
│          │ K8s,     │ Event-   │ Hexa,    │ Strategy,│
│          │ VPC      │ Driven   │ Layered  │ Factory  │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 담당     │ DevOps,  │ 시니어,  │ 미들~    │ 모든     │
│          │ SRE      │ 아키텍트 │ 시니어   │ 개발자   │
├──────────┼──────────┼──────────┼──────────┼──────────┤
│ 코드     │ Terraform│ Service  │ Layer    │ Class/   │
│ 단위     │ IaC      │ 간 통신  │ 분리     │ Function │
└──────────┴──────────┴──────────┴──────────┴──────────┘
```

---

## 💡 실무에서 "아키텍처"라고 말할 때

```
┌─────────────────────────────────────────────────────────────┐
│  실무 대화에서 "아키텍처"의 의미                               │
└─────────────────────────────────────────────────────────────┘

"우리 아키텍처는 MSA입니다"
└─ 의미: 시스템 아키텍처

"Order Service는 Clean Architecture로 만들었습니다"
└─ 의미: 애플리케이션 아키텍처

"Repository 패턴을 사용합니다"
└─ 의미: 디자인 패턴

"AWS 인프라 아키텍처를 설계했습니다"
└─ 의미: 인프라 아키텍처

"전체 아키텍처를 설명해주세요"
└─ 의미: 보통 시스템 + 애플리케이션 아키텍처
```

---

## 🎯 경력별 담당 범위

```
┌─────────────────────────────────────────────────────────────┐
│  경력별로 다루는 "아키텍처" 범위                               │
└─────────────────────────────────────────────────────────────┘

주니어 (1~3년):
├─ 디자인 패턴 ✅ (일상 업무)
├─ 애플리케이션 아키텍처 △ (주어진 구조 사용)
├─ 시스템 아키텍처 ❌
└─ 인프라 아키텍처 ❌

미들 (3~5년):
├─ 디자인 패턴 ✅ (능숙)
├─ 애플리케이션 아키텍처 ✅ (설계 가능)
├─ 시스템 아키텍처 △ (이해, 부분 참여)
└─ 인프라 아키텍처 ❌

시니어 (5년 이상):
├─ 디자인 패턴 ✅ (전문가)
├─ 애플리케이션 아키텍처 ✅ (전문가)
├─ 시스템 아키텍처 ✅ (설계 주도)
└─ 인프라 아키텍처 △ (요구사항 정의)

아키텍트:
├─ 디자인 패턴 △ (직접 코딩 적음)
├─ 애플리케이션 아키텍처 ✅ (가이드)
├─ 시스템 아키텍처 ✅ (전문가)
└─ 인프라 아키텍처 △ (협업)

DevOps:
├─ 디자인 패턴 ❌
├─ 애플리케이션 아키텍처 ❌
├─ 시스템 아키텍처 △ (협업)
└─ 인프라 아키텍처 ✅ (전문가)
```

---

## 📝 최종 완벽 정리

```markdown
┌─────────────────────────────────────────────────────────────┐
│  "아키텍처"는 범위에 따라 4가지 의미                           │
└─────────────────────────────────────────────────────────────┘

## 핵심

모두 "아키텍처"라고 부르지만 범위가 다름!

1. 디자인 패턴
   - 범위: 클래스/함수 구조
   - 예: Repository, Strategy, Factory
   - 담당: 모든 개발자

2. 애플리케이션 아키텍처
   - 범위: 1개 시스템 내부
   - 예: Clean, Hexagonal, Layered
   - 담당: 미들~시니어 개발자

3. 시스템 아키텍처
   - 범위: 여러 시스템 간 관계
   - 예: MSA, Event-Driven, CQRS
   - 담당: 시니어 개발자, 아키텍트

4. 인프라 아키텍처
   - 범위: 물리적/클라우드 인프라
   - 예: AWS, Kubernetes, VPC
   - 담당: DevOps, SRE

## 관계

인프라 아키텍처 (땅)
└─ 시스템 아키텍처 (아파트 단지)
   └─ 애플리케이션 아키텍처 (한 채의 집)
      └─ 디자인 패턴 (가구 배치)

## 실무

"MSA Clean Architecture"라고 말하면:
- MSA: 시스템 아키텍처
- Clean: 애플리케이션 아키텍처
- 둘 다 "아키텍처"지만 범위가 다름!

대부분의 개발자:
- 디자인 패턴: 매일 사용 ⭐⭐⭐
- 애플리케이션 아키텍처: 자주 다룸 ⭐⭐
- 시스템 아키텍처: 시니어부터
- 인프라 아키텍처: DevOps 담당
```

---

## 🎯 기억해두면 좋은 영어 표현

- **"Architecture has different scopes"** - 아키텍처는 다양한 범위를 가집니다
- **"MSA and Clean are both architectures but at different levels"** - MSA와 Clean은 둘 다 아키텍처지만 다른 레벨입니다
- **Design pattern** - 디자인 패턴 (클래스/함수 레벨)
- **Application architecture** - 애플리케이션 아키텍처 (단일 서비스)
- **System architecture** - 시스템 아키텍처 (여러 서비스)
- **Infrastructure architecture** - 인프라 아키텍처 (물리적 인프라)
- **"It's all about scope"** - 범위의 문제입니다
- **Macro vs Micro** - 거시적 vs 미시적
- **"System-level vs Application-level"** - 시스템 레벨 vs 애플리케이션 레벨

## 💬 영어로 질문하기

- "What's the scope difference between MSA and Clean Architecture?"
- "Are they both architectures but at different levels?"
- "What level of architecture do most developers work with?"
- "How do the four architecture levels relate to each other?"
- "Which architecture level is most important for backend developers?"

## 💼 이직에 도움되는 정보

### 면접 질문 대응

**질문**: "아키텍처 경험을 설명해주세요"

**✅ 완벽한 답변**:
```
"아키텍처는 범위에 따라 4가지로 나눌 수 있습니다:

1. 디자인 패턴 (클래스/함수):
   - Repository, Strategy, Factory 패턴
   - 일상 업무에서 매일 사용

2. 애플리케이션 아키텍처 (1개 서비스):
   - Order Service를 Clean Architecture로 설계
   - Presentation, Business, Data 레이어 분리
   - 제가 주도적으로 설계

3. 시스템 아키텍처 (여러 서비스):
   - 전체는 MSA + Event-Driven
   - 5개 서비스로 분리
   - 시니어가 설계, 저는 구현 참여

4. 인프라 아키텍처:
   - AWS EKS, RDS 사용
   - DevOps 팀이 담당
   - 저는 요구사항 전달

제 경험은 주로 2번(애플리케이션)과 1번(패턴)이며,
3번(시스템)은 이해하고 부분 참여했습니다.

구체적으로 Order Service에서:
- 시스템 레벨: MSA의 한 서비스로 동작
- 애플리케이션 레벨: Clean Architecture 적용
- 패턴 레벨: Repository, Strategy 패턴 사용

이렇게 각 레벨에서 적절한 아키텍처를 적용했습니다."
```

**핵심**: 범위를 명확히 구분하고 본인의 경험을 정확히 표현! 🎯

---
