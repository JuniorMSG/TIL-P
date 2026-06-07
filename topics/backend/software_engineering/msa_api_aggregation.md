
## 💡 문제 상황

```
┌─────────────────────────────────────────────────────────────┐
│  문제: 여러 서비스의 데이터를 조회해야 할 때                    │
└─────────────────────────────────────────────────────────────┘

예시: 주문 상세 조회

필요한 데이터:
├─ 주문 정보 (Order Service)
├─ 사용자 정보 (User Service)
├─ 상품 정보 (Product Service)
├─ 결제 정보 (Payment Service)
└─ 배송 정보 (Delivery Service)

문제:
❌ 5개 서비스를 모두 호출?
❌ 느림 (네트워크 지연)
❌ 장애 전파 (1개 서비스 다운 → 전체 실패)
❌ 복잡한 로직
```

---

## 🎯 해결 방법 (5가지)

### 방법 1: API Gateway (BFF 패턴) ⭐

```
┌─────────────────────────────────────────────────────────────┐
│  API Gateway / BFF (Backend For Frontend)                   │
└─────────────────────────────────────────────────────────────┘

구조:
[Client]
   ↓
[API Gateway / BFF]
   ↓ ↓ ↓ ↓ ↓
[Order] [User] [Product] [Payment] [Delivery]

API Gateway가:
1. 여러 서비스 호출
2. 데이터 조합
3. 클라이언트에 리턴

코드:
// API Gateway (Node.js)
app.get('/api/orders/:id', async (req, res) => {
    const orderId = req.params.id;
    
    // 병렬로 여러 서비스 호출
    const [order, user, product, payment, delivery] = await Promise.all([
        orderService.getOrder(orderId),
        userService.getUser(order.userId),
        productService.getProduct(order.productId),
        paymentService.getPayment(orderId),
        deliveryService.getDelivery(orderId)
    ]);
    
    // 데이터 조합
    const orderDetail = {
        order,
        user,
        product,
        payment,
        delivery
    };
    
    res.json(orderDetail);
});

장점:
✅ 클라이언트는 1번만 호출
✅ 병렬 처리 가능 (빠름)
✅ 클라이언트 로직 간단

단점:
❌ API Gateway 부하 증가
❌ API Gateway가 SPOF (Single Point of Failure)
❌ 여전히 여러 서비스 호출 필요
```

### 방법 2: CQRS (읽기 전용 DB) ⭐⭐⭐

```
┌─────────────────────────────────────────────────────────────┐
│  CQRS (Command Query Responsibility Segregation)            │
└─────────────────────────────────────────────────────────────┘

개념:
쓰기(Command)와 읽기(Query)를 분리!

구조:
[Order Service] ──이벤트──→ [Kafka]
[User Service]  ──이벤트──→ [Kafka]
[Product Service] ──이벤트→ [Kafka]
                              ↓
                    [Order Query Service]
                              ↓
                    [Read DB (통합)]
                    ┌─────────────────┐
                    │ order_id        │
                    │ user_name       │ ← User Service 데이터
                    │ user_email      │
                    │ product_name    │ ← Product Service 데이터
                    │ product_price   │
                    │ payment_status  │ ← Payment Service 데이터
                    │ delivery_status │ ← Delivery Service 데이터
                    └─────────────────┘

흐름:
1. 주문 생성 → Order Service
2. Order Service → 이벤트 발행
3. Query Service → 이벤트 구독
4. Query Service → Read DB 업데이트 (통합 데이터)
5. 조회 → Query Service → Read DB (1번 조회!)

코드:
// Order Service (쓰기)
@PostMapping("/orders")
public Order createOrder(@RequestBody CreateOrderRequest request) {
    Order order = orderService.createOrder(request);
    
    // 이벤트 발행
    eventPublisher.publish(new OrderCreatedEvent(
        order.getId(),
        order.getUserId(),
        order.getProductId(),
        order.getTotal()
    ));
    
    return order;
}

// Order Query Service (읽기 전용)
@Component
public class OrderQueryEventConsumer {
    
    @Autowired
    private OrderQueryRepository orderQueryRepository;
    
    // 주문 생성 이벤트 구독
    @KafkaListener(topics = "order.created")
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Read DB에 저장
        OrderQuery orderQuery = new OrderQuery();
        orderQuery.setOrderId(event.getOrderId());
        orderQuery.setUserId(event.getUserId());
        orderQuery.setProductId(event.getProductId());
        orderQuery.setTotal(event.getTotal());
        
        orderQueryRepository.save(orderQuery);
    }
    
    // 사용자 정보 업데이트 이벤트 구독
    @KafkaListener(topics = "user.updated")
    public void handleUserUpdated(UserUpdatedEvent event) {
        // Read DB 업데이트 (사용자 정보)
        List<OrderQuery> orders = orderQueryRepository.findByUserId(event.getUserId());
        orders.forEach(order -> {
            order.setUserName(event.getName());
            order.setUserEmail(event.getEmail());
        });
        orderQueryRepository.saveAll(orders);
    }
    
    // 상품 정보 업데이트 이벤트 구독
    @KafkaListener(topics = "product.updated")
    public void handleProductUpdated(ProductUpdatedEvent event) {
        // Read DB 업데이트 (상품 정보)
        List<OrderQuery> orders = orderQueryRepository.findByProductId(event.getProductId());
        orders.forEach(order -> {
            order.setProductName(event.getName());
            order.setProductPrice(event.getPrice());
        });
        orderQueryRepository.saveAll(orders);
    }
    
    // 결제 완료 이벤트 구독
    @KafkaListener(topics = "payment.completed")
    public void handlePaymentCompleted(PaymentCompletedEvent event) {
        // Read DB 업데이트 (결제 정보)
        OrderQuery order = orderQueryRepository.findByOrderId(event.getOrderId());
        order.setPaymentStatus("PAID");
        order.setPaymentMethod(event.getPaymentMethod());
        orderQueryRepository.save(order);
    }
}

// 조회 API (1번만 조회!)
@RestController
public class OrderQueryController {
    
    @Autowired
    private OrderQueryRepository orderQueryRepository;
    
    @GetMapping("/orders/{id}")
    public OrderDetail getOrder(@PathVariable Long id) {
        // Read DB에서 1번만 조회!
        OrderQuery orderQuery = orderQueryRepository.findByOrderId(id);
        
        // 모든 데이터가 이미 통합되어 있음!
        return new OrderDetail(
            orderQuery.getOrderId(),
            orderQuery.getUserName(),      // User Service 데이터
            orderQuery.getUserEmail(),     // User Service 데이터
            orderQuery.getProductName(),   // Product Service 데이터
            orderQuery.getProductPrice(),  // Product Service 데이터
            orderQuery.getPaymentStatus(), // Payment Service 데이터
            orderQuery.getDeliveryStatus() // Delivery Service 데이터
        );
    }
}

장점:
✅ 조회 빠름 (1번만 조회!)
✅ 여러 서비스 호출 불필요
✅ 장애 격리 (다른 서비스 다운 → 조회 가능)
✅ 조회 최적화 가능

단점:
❌ 복잡도 증가
❌ 데이터 일관성 (Eventual Consistency)
❌ 저장 공간 증가 (중복 데이터)
```

### 방법 3: GraphQL Federation

```
┌─────────────────────────────────────────────────────────────┐
│  GraphQL Federation                                          │
└─────────────────────────────────────────────────────────────┘

구조:
[Client]
   ↓
[GraphQL Gateway]
   ↓ ↓ ↓ ↓ ↓
[Order] [User] [Product] [Payment] [Delivery]

클라이언트 요청:
query {
  order(id: 123) {
    id
    total
    user {           # User Service
      name
      email
    }
    product {        # Product Service
      name
      price
    }
    payment {        # Payment Service
      status
      method
    }
    delivery {       # Delivery Service
      status
      address
    }
  }
}

GraphQL Gateway가:
1. 쿼리 분석
2. 필요한 서비스만 호출
3. 데이터 조합
4. 리턴

장점:
✅ 클라이언트가 필요한 데이터만 요청
✅ 오버페칭/언더페칭 방지
✅ 유연한 쿼리

단점:
❌ 러닝 커브 높음
❌ 복잡도 증가
❌ 여전히 여러 서비스 호출
```

### 방법 4: Data Duplication (데이터 복제)

```
┌─────────────────────────────────────────────────────────────┐
│  Data Duplication (필요한 데이터만 복제)                       │
└─────────────────────────────────────────────────────────────┘

개념:
각 서비스가 필요한 데이터를 복제해서 저장

예시: Order Service
┌─────────────────────────────────────┐
│ orders 테이블                        │
├─────────────────────────────────────┤
│ id                                  │
│ user_id                             │
│ user_name          ← User 복제      │
│ user_email         ← User 복제      │
│ product_id                          │
│ product_name       ← Product 복제   │
│ product_price      ← Product 복제   │
│ total                               │
│ status                              │
└─────────────────────────────────────┘

코드:
// Order Service
@PostMapping("/orders")
public Order createOrder(@RequestBody CreateOrderRequest request) {
    // 1. User 정보 조회 (1번만)
    User user = userServiceClient.getUser(request.getUserId());
    
    // 2. Product 정보 조회 (1번만)
    Product product = productServiceClient.getProduct(request.getProductId());
    
    // 3. 주문 생성 (필요한 정보 복제)
    Order order = new Order();
    order.setUserId(user.getId());
    order.setUserName(user.getName());        // 복제!
    order.setUserEmail(user.getEmail());      // 복제!
    order.setProductId(product.getId());
    order.setProductName(product.getName());  // 복제!
    order.setProductPrice(product.getPrice()); // 복제!
    order.setTotal(product.getPrice() * request.getQuantity());
    
    return orderRepository.save(order);
}

// 조회 (1번만!)
@GetMapping("/orders/{id}")
public Order getOrder(@PathVariable Long id) {
    // Order Service DB에서 1번만 조회!
    // 모든 정보가 이미 있음!
    return orderRepository.findById(id);
}

// User 정보 업데이트 시 (이벤트 구독)
@KafkaListener(topics = "user.updated")
public void handleUserUpdated(UserUpdatedEvent event) {
    // Order Service의 복제된 User 정보 업데이트
    List<Order> orders = orderRepository.findByUserId(event.getUserId());
    orders.forEach(order -> {
        order.setUserName(event.getName());
        order.setUserEmail(event.getEmail());
    });
    orderRepository.saveAll(orders);
}

장점:
✅ 조회 빠름 (1번만!)
✅ 간단한 구현
✅ 장애 격리

단점:
❌ 데이터 중복
❌ 동기화 필요
❌ 저장 공간 증가
```

### 방법 5: Materialized View (물리적 뷰)

```
┌─────────────────────────────────────────────────────────────┐
│  Materialized View (DB 레벨 통합)                            │
└─────────────────────────────────────────────────────────────┘

개념:
여러 서비스의 DB를 읽기 전용으로 연결
Materialized View로 통합

구조:
[Order DB] ──┐
[User DB]  ──┼──→ [Read Replica]
[Product DB]─┘         ↓
                [Materialized View]
                (통합 뷰)

SQL:
CREATE MATERIALIZED VIEW order_detail_view AS
SELECT 
    o.id as order_id,
    o.total,
    u.name as user_name,
    u.email as user_email,
    p.name as product_name,
    p.price as product_price
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN products p ON o.product_id = p.id;

-- 주기적 갱신
REFRESH MATERIALIZED VIEW order_detail_view;

장점:
✅ 조회 빠름
✅ SQL로 간단히 구현

단점:
❌ DB 결합도 증가
❌ MSA 원칙 위배
❌ 실시간 동기화 어려움
```

---

## 📊 방법 비교표

```
┌─────────────────────────────────────────────────────────────┐
│  5가지 방법 비교                                              │
└─────────────────────────────────────────────────────────────┘

┌──────────┬──────┬──────┬──────┬──────┬──────┐
│          │API   │CQRS  │Graph │Data  │Materi│
│          │Gate  │      │QL    │Dupli │alized│
│          │way   │      │      │cation│View  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│조회 속도 │중간  │빠름  │중간  │빠름  │빠름  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│복잡도    │낮음  │높음  │중간  │중간  │낮음  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│데이터    │최신  │약간  │최신  │약간  │약간  │
│일관성    │      │지연  │      │지연  │지연  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│장애 격리 │낮음  │높음  │낮음  │높음  │낮음  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│저장 공간 │적음  │많음  │적음  │많음  │많음  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│MSA 원칙  │준수  │준수  │준수  │준수  │위배  │
├──────────┼──────┼──────┼──────┼──────┼──────┤
│실무 사용 │많음  │많음  │적음  │많음  │적음  │
│          │⭐   │⭐⭐ │      │⭐   │      │
└──────────┴──────┴──────┴──────┴──────┴──────┘
```

---

## 💡 실무에서 가장 많이 쓰는 방법

```
┌─────────────────────────────────────────────────────────────┐
│  실무 Best Practice: CQRS + API Gateway 조합 ⭐⭐⭐          │
└─────────────────────────────────────────────────────────────┘

패턴 1: 간단한 조회 (API Gateway)
├─ 2~3개 서비스 조합
├─ 실시간성 중요
└─ 예: 사용자 프로필 (User + Order 개수)

패턴 2: 복잡한 조회 (CQRS)
├─ 5개 이상 서비스 조합
├─ 자주 조회되는 데이터
└─ 예: 주문 상세, 대시보드

패턴 3: 검색 (Elasticsearch)
├─ 전체 텍스트 검색
├─ 복잡한 필터링
└─ 예: 상품 검색, 주문 검색
```

---

## 🎯 실제 예시: 쿠팡

```java
// ============================================
// 실제 예시: 쿠팡 주문 시스템
// ============================================

// 패턴 1: API Gateway (간단한 조회)
// 사용자 프로필 조회
@GetMapping("/users/{id}/profile")
public UserProfile getUserProfile(@PathVariable Long id) {
    // 2개 서비스만 조합
    User user = userService.getUser(id);
    int orderCount = orderService.getOrderCount(id);
    
    return new UserProfile(user, orderCount);
}

// 패턴 2: CQRS (복잡한 조회)
// 주문 상세 조회
@GetMapping("/orders/{id}")
public OrderDetail getOrderDetail(@PathVariable Long id) {
    // Read DB에서 1번만 조회!
    // 모든 정보가 이미 통합되어 있음
    return orderQueryRepository.findByOrderId(id);
}

// Order Query Service (이벤트 구독)
@Component
public class OrderQueryService {
    
    // 주문 생성 이벤트
    @KafkaListener(topics = "order.created")
    public void handleOrderCreated(OrderCreatedEvent event) {
        OrderQuery query = new OrderQuery();
        query.setOrderId(event.getOrderId());
        // ... 초기 데이터 저장
        orderQueryRepository.save(query);
    }
    
    // 사용자 정보 업데이트 이벤트
    @KafkaListener(topics = "user.updated")
    public void handleUserUpdated(UserUpdatedEvent event) {
        // Read DB 업데이트
        orderQueryRepository.updateUserInfo(
            event.getUserId(),
            event.getName(),
            event.getEmail()
        );
    }
    
    // 상품 정보 업데이트 이벤트
    @KafkaListener(topics = "product.updated")
    public void handleProductUpdated(ProductUpdatedEvent event) {
        // Read DB 업데이트
        orderQueryRepository.updateProductInfo(
            event.getProductId(),
            event.getName(),
            event.getPrice()
        );
    }
    
    // 결제 완료 이벤트
    @KafkaListener(topics = "payment.completed")
    public void handlePaymentCompleted(PaymentCompletedEvent event) {
        // Read DB 업데이트
        orderQueryRepository.updatePaymentStatus(
            event.getOrderId(),
            "PAID"
        );
    }
    
    // 배송 시작 이벤트
    @KafkaListener(topics = "delivery.started")
    public void handleDeliveryStarted(DeliveryStartedEvent event) {
        // Read DB 업데이트
        orderQueryRepository.updateDeliveryStatus(
            event.getOrderId(),
            "IN_TRANSIT"
        );
    }
}

// 패턴 3: Elasticsearch (검색)
// 주문 검색
@GetMapping("/orders/search")
public List<OrderSummary> searchOrders(
    @RequestParam String keyword,
    @RequestParam String status,
    @RequestParam LocalDate startDate,
    @RequestParam LocalDate endDate
) {
    // Elasticsearch에서 검색
    return orderSearchService.search(keyword, status, startDate, endDate);
}

// Order Search Service (이벤트 구독)
@Component
public class OrderSearchService {
    
    @Autowired
    private ElasticsearchOperations elasticsearchOperations;
    
    // 주문 생성 이벤트
    @KafkaListener(topics = "order.created")
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Elasticsearch에 인덱싱
        OrderDocument doc = new OrderDocument();
        doc.setOrderId(event.getOrderId());
        doc.setUserName(event.getUserName());
        doc.setProductName(event.getProductName());
        // ...
        elasticsearchOperations.save(doc);
    }
    
    // 검색
    public List<OrderSummary> search(String keyword, String status, 
                                     LocalDate startDate, LocalDate endDate) {
        // Elasticsearch 쿼리
        NativeSearchQuery query = new NativeSearchQueryBuilder()
            .withQuery(QueryBuilders.multiMatchQuery(keyword, "userName", "productName"))
            .withFilter(QueryBuilders.termQuery("status", status))
            .withFilter(QueryBuilders.rangeQuery("createdAt")
                .gte(startDate)
                .lte(endDate))
            .build();
            
        return elasticsearchOperations.search(query, OrderDocument.class)
            .stream()
            .map(hit -> hit.getContent())
            .collect(Collectors.toList());
    }
}
```

---

## 📝 최종 정리

```markdown
┌─────────────────────────────────────────────────────────────┐
│  여러 서비스 데이터 조회 방법                                  │
└─────────────────────────────────────────────────────────────┘

## 문제

여러 서비스의 데이터를 조회해야 할 때
어떻게 하나?

## 해결 방법

1. API Gateway (BFF)
   - 여러 서비스 호출 → 조합
   - 간단한 조회에 적합

2. CQRS (읽기 전용 DB) ⭐⭐⭐
   - 이벤트로 Read DB 구축
   - 1번만 조회!
   - 복잡한 조회에 적합

3. GraphQL Federation
   - 유연한 쿼리
   - 러닝 커브 높음

4. Data Duplication
   - 필요한 데이터만 복제
   - 간단한 구현

5. Materialized View
   - DB 레벨 통합
   - MSA 원칙 위배

## 실무 Best Practice

CQRS + API Gateway 조합! ⭐

- 간단한 조회: API Gateway
- 복잡한 조회: CQRS
- 검색: Elasticsearch

## 핵심

MSA에서는 데이터 조회가 복잡!
Read DB를 별도로 구축하는 게 일반적!
```

---

## 🎯 기억해두면 좋은 영어 표현

- **"Use CQRS for complex queries across multiple services"** - 여러 서비스에 걸친 복잡한 쿼리에는 CQRS를 사용하세요
- **"Build a read-only database for queries"** - 쿼리용 읽기 전용 데이터베이스를 구축하세요
- **"API Gateway aggregates data from multiple services"** - API Gateway가 여러 서비스의 데이터를 집계합니다
- **"Event-driven approach keeps read database in sync"** - 이벤트 주도 방식이 읽기 데이터베이스를 동기화합니다
- **"Eventual consistency is acceptable for read models"** - 읽기 모델에서는 최종 일관성이 허용됩니다
- **"Duplicate data to avoid cross-service queries"** - 서비스 간 쿼리를 피하기 위해 데이터를 복제하세요

## 💬 영어로 질문하기

- "How do you query data across multiple services?"
- "What's the difference between CQRS and API Gateway?"
- "Do you use read-only databases for queries?"
- "How do you handle data consistency in CQRS?"
- "What's the best practice for complex queries in MSA?"

## 💼 이직에 도움되는 정보

### 면접 답변

**질문**: "MSA에서 여러 서비스의 데이터를 조회할 때 어떻게 하나요?"

**✅ 완벽한 답변**:
```
"실무에서는 CQRS 패턴을 주로 사용합니다.

문제 상황:
주문 상세 조회 시 5개 서비스 필요
- Order, User, Product, Payment, Delivery

해결 방법:

1. CQRS (복잡한 조회) ⭐
   - Read DB 별도 구축
   - 이벤트로 데이터 동기화
   - 1번만 조회!
   
   흐름:
   - Order 생성 → 이벤트 발행
   - Query Service → 이벤트 구독
   - Read DB 업데이트 (통합 데이터)
   - 조회 → Read DB (1번!)

2. API Gateway (간단한 조회)
   - 2~3개 서비스 조합
   - 병렬 호출로 성능 개선

실제 프로젝트:
- 주문 상세: CQRS (5개 서비스 통합)
- 사용자 프로필: API Gateway (2개 서비스)
- 검색: Elasticsearch (별도 인덱싱)

장점:
- 조회 빠름 (1번만!)
- 장애 격리
- 확장성

단점:
- 복잡도 증가
- 데이터 일관성 (Eventual Consistency)

핵심은 Read DB를 별도로 구축해서
여러 서비스 호출을 피하는 것입니다."
```

