## 💡 아키텍처의 전체 분류

```
┌─────────────────────────────────────────────────────────────┐
│  아키텍처의 계층                                              │
└─────────────────────────────────────────────────────────────┘

1. 엔터프라이즈 아키텍처 (Enterprise Architecture)
   └─ 비즈니스 + 기술 전체

2. 시스템 아키텍처 (System Architecture)
   └─ 인프라 + 애플리케이션 전체
   
3. 인프라 아키텍처 (Infrastructure Architecture)
   └─ 물리적/클라우드 인프라
   
4. 소프트웨어 아키텍처 (Software Architecture)
   ├─ 분산 시스템 아키텍처
   └─ 애플리케이션 아키텍처
   
5. 애플리케이션 아키텍처 (Application Architecture)
   └─ 단일 앱 내부 구조
```

---

## 🎯 1. 엔터프라이즈 아키텍처 (Enterprise Architecture)

**"회사 전체의 비즈니스 + 기술 구조"**

```
┌─────────────────────────────────────────────────────────────┐
│  엔터프라이즈 아키텍처 (가장 큰 범위)                          │
└─────────────────────────────────────────────────────────────┘

비즈니스 아키텍처
├─ 비즈니스 프로세스
├─ 조직 구조
└─ 비즈니스 규칙

정보 아키텍처
├─ 데이터 모델
├─ 정보 흐름
└─ 데이터 거버넌스

애플리케이션 아키텍처
├─ 애플리케이션 포트폴리오
├─ 시스템 통합
└─ 애플리케이션 간 관계

기술 아키텍처
├─ 인프라
├─ 네트워크
└─ 보안
```

**예시: 이커머스 회사**

```
┌─────────────────────────────────────────────────────────────┐
│  쿠팡/네이버쇼핑 같은 이커머스 엔터프라이즈 아키텍처            │
└─────────────────────────────────────────────────────────────┘

비즈니스
├─ 주문 프로세스
├─ 배송 프로세스
└─ CS 프로세스

시스템
├─ 주문 시스템
├─ 결제 시스템
├─ 재고 시스템
├─ 배송 시스템
├─ 추천 시스템
└─ 검색 시스템

인프라
├─ AWS/GCP/Azure
├─ CDN
├─ 로드 밸런서
└─ 데이터베이스 클러스터
```

---

## 🎯 2. 시스템 아키텍처 (System Architecture)

**"인프라 + 소프트웨어 전체 구조"**

### 2-1. 인프라 아키텍처 포함

```
┌─────────────────────────────────────────────────────────────┐
│  시스템 아키텍처 (Infrastructure + Software)                  │
└─────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  CDN (CloudFront, CloudFlare)                            │
└────────────────────┬─────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Load Balancer (ALB, NLB)                                │
└────────────────────┬─────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Web Servers (EC2, ECS, Kubernetes)                      │
│  ├─ API Server 1                                         │
│  ├─ API Server 2                                         │
│  └─ API Server 3                                         │
└────────────────────┬─────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Application Layer                                       │
│  ├─ Order Service                                        │
│  ├─ Payment Service                                      │
│  └─ Inventory Service                                    │
└────────────────────┬─────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Data Layer                                              │
│  ├─ PostgreSQL (RDS)                                     │
│  ├─ Redis (ElastiCache)                                  │
│  ├─ S3 (Object Storage)                                  │
│  └─ Elasticsearch                                        │
└──────────────────────────────────────────────────────────┘
```

### 실제 예시: AWS 기반 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│  실전 시스템 아키텍처 (쿠팡 같은 대규모 서비스)                 │
└─────────────────────────────────────────────────────────────┘

                    [사용자]
                       ↓
            ┌──────────────────────┐
            │  Route 53 (DNS)      │
            └──────────┬───────────┘
                       ↓
            ┌──────────────────────┐
            │  CloudFront (CDN)    │
            └──────────┬───────────┘
                       ↓
┌──────────────────────────────────────────────────────────┐
│  Region: ap-northeast-2 (서울)                           │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  VPC                                               │ │
│  │                                                    │ │
│  │  ┌──────────────────────────────────────────────┐ │ │
│  │  │  Public Subnet                               │ │ │
│  │  │  ├─ ALB (Application Load Balancer)          │ │ │
│  │  │  └─ NAT Gateway                              │ │ │
│  │  └──────────────────────────────────────────────┘ │ │
│  │                                                    │ │
│  │  ┌──────────────────────────────────────────────┐ │ │
│  │  │  Private Subnet (Application)                │ │ │
│  │  │  ┌────────────────────────────────────────┐  │ │ │
│  │  │  │  EKS (Kubernetes)                      │  │ │ │
│  │  │  │  ├─ Order Service Pods                 │  │ │ │
│  │  │  │  ├─ Payment Service Pods               │  │ │ │
│  │  │  │  ├─ Inventory Service Pods             │  │ │ │
│  │  │  │  └─ User Service Pods                  │  │ │ │
│  │  │  └────────────────────────────────────────┘  │ │ │
│  │  └──────────────────────────────────────────────┘ │ │
│  │                                                    │ │
│  │  ┌──────────────────────────────────────────────┐ │ │
│  │  │  Private Subnet (Data)                       │ │ │
│  │  │  ├─ RDS (PostgreSQL) - Multi-AZ             │ │ │
│  │  │  ├─ ElastiCache (Redis) - Cluster Mode      │ │ │
│  │  │  └─ DocumentDB (MongoDB)                    │ │ │
│  │  └──────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  S3 (Object Storage)                               │ │
│  │  ├─ 상품 이미지                                     │ │
│  │  ├─ 로그 파일                                       │ │
│  │  └─ 백업                                           │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  SQS/SNS (Message Queue)                          │ │
│  │  ├─ 주문 이벤트 큐                                  │ │
│  │  └─ 알림 토픽                                       │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │  CloudWatch (Monitoring)                           │ │
│  │  ├─ 로그 수집                                       │ │
│  │  ├─ 메트릭 모니터링                                 │ │
│  │  └─ 알람                                           │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

## 🎯 3. 인프라 아키텍처 (Infrastructure Architecture)

**"물리적/클라우드 인프라 구조"**

### 3-1. 클라우드 인프라 아키텍처

```ruby
# Terraform으로 인프라 정의 (IaC - Infrastructure as Code)

# VPC 생성
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name = "production-vpc"
  }
}

# Public Subnet
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  
  tags = {
    Name = "public-subnet"
  }
}

# Private Subnet
resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"
  
  tags = {
    Name = "private-subnet"
  }
}

# Load Balancer
resource "aws_lb" "main" {
  name               = "production-alb"
  internal           = false
  load_balancer_type = "application"
  subnets            = [aws_subnet.public.id]
}

# EKS Cluster
resource "aws_eks_cluster" "main" {
  name     = "production-cluster"
  role_arn = aws_iam_role.cluster.arn
  
  vpc_config {
    subnet_ids = [
      aws_subnet.private.id
    ]
  }
}

# RDS Database
resource "aws_db_instance" "main" {
  identifier        = "production-db"
  engine            = "postgres"
  engine_version    = "14.7"
  instance_class    = "db.t3.large"
  allocated_storage = 100
  
  multi_az = true  # 고가용성
  
  vpc_security_group_ids = [aws_security_group.db.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
}

# Redis Cache
resource "aws_elasticache_cluster" "main" {
  cluster_id           = "production-cache"
  engine               = "redis"
  node_type            = "cache.t3.medium"
  num_cache_nodes      = 2
  parameter_group_name = "default.redis7"
}
```

### 3-2. 네트워크 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│  네트워크 아키텍처                                            │
└─────────────────────────────────────────────────────────────┘

Internet
    ↓
┌───────────────────────────────────────┐
│  Internet Gateway                     │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Public Subnet (10.0.1.0/24)          │
│  ├─ ALB (Load Balancer)               │
│  ├─ NAT Gateway                       │
│  └─ Bastion Host                      │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Private Subnet (10.0.2.0/24)         │
│  ├─ Application Servers               │
│  │  ├─ 10.0.2.10                      │
│  │  ├─ 10.0.2.11                      │
│  │  └─ 10.0.2.12                      │
│  └─ Security Group: Allow 80, 443     │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Private Subnet (10.0.3.0/24)         │
│  ├─ Database Servers                  │
│  │  ├─ Primary: 10.0.3.10             │
│  │  └─ Replica: 10.0.3.11             │
│  └─ Security Group: Allow 5432 only   │
│     from App Subnet                   │
└───────────────────────────────────────┘
```

---

## 🎯 4. 소프트웨어 아키텍처 (Software Architecture)

### 4-1. 분산 시스템 아키텍처

**Microservices + Event-Driven**

```
┌─────────────────────────────────────────────────────────────┐
│  분산 시스템 아키텍처 (Microservices + Event-Driven)          │
└─────────────────────────────────────────────────────────────┘

                    [API Gateway]
                          ↓
        ┌─────────────────┼─────────────────┐
        ↓                 ↓                 ↓
   [Order Service]  [Payment Service]  [Inventory Service]
        ↓                 ↓                 ↓
   [Order DB]       [Payment DB]       [Inventory DB]
        ↓                 ↓                 ↓
        └─────────────────┼─────────────────┘
                          ↓
                  [Event Bus (Kafka)]
                          ↓
        ┌─────────────────┼─────────────────┐
        ↓                 ↓                 ↓
  [Email Service]  [Analytics Service]  [Notification Service]
```

### 4-2. 애플리케이션 아키텍처

**Clean Architecture (단일 서비스 내부)**

```
┌─────────────────────────────────────────────────────────────┐
│  Order Service 내부 (Clean Architecture)                     │
└─────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────┐
│  Controllers (HTTP)                   │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Use Cases                            │
│  ├─ CreateOrderUseCase                │
│  ├─ CancelOrderUseCase                │
│  └─ GetOrderUseCase                   │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Domain (Entities)                    │
│  ├─ Order                             │
│  ├─ OrderItem                         │
│  └─ OrderStatus                       │
└───────────┬───────────────────────────┘
            ↓
┌───────────────────────────────────────┐
│  Infrastructure                       │
│  ├─ PostgreSQL Repository             │
│  ├─ Redis Cache                       │
│  └─ Kafka Event Publisher             │
└───────────────────────────────────────┘
```

---

## 📊 전체 계층 정리

```
┌─────────────────────────────────────────────────────────────┐
│  완전한 아키텍처 계층 구조                                     │
└─────────────────────────────────────────────────────────────┘

1. 엔터프라이즈 아키텍처 (Enterprise Architecture)
   └─ 회사 전체 (비즈니스 + 기술)
   └─ 예: 쿠팡 전체 시스템 구조

2. 시스템 아키텍처 (System Architecture) ⭐
   └─ 인프라 + 소프트웨어 전체
   └─ 예: AWS 인프라 + Microservices

3. 인프라 아키텍처 (Infrastructure Architecture)
   └─ 물리적/클라우드 인프라
   └─ 예: VPC, Load Balancer, Database

4. 소프트웨어 아키텍처 (Software Architecture)
   ├─ 분산 시스템 아키텍처
   │  └─ 예: Microservices, Saga, CQRS
   │
   └─ 애플리케이션 아키텍처
      └─ 예: Clean, Hexagonal, Layered

5. 디자인 패턴 (Design Pattern)
   └─ 클래스/함수 구조
   └─ 예: Strategy, Repository, Factory

6. 언어 (Programming Language)
   └─ 구현 도구
   └─ 예: Java, Kotlin, Ruby
```

---

## 💡 실전 예시: 전체 계층 통합

### 쿠팡 같은 이커머스 시스템

```
┌─────────────────────────────────────────────────────────────┐
│  1. 엔터프라이즈 아키텍처                                      │
└─────────────────────────────────────────────────────────────┘

비즈니스: 주문 → 결제 → 배송 → CS
시스템: 30+ 마이크로서비스
인프라: Multi-Region AWS

┌─────────────────────────────────────────────────────────────┐
│  2. 시스템 아키텍처 (인프라 + 소프트웨어)                       │
└─────────────────────────────────────────────────────────────┘

[CloudFront CDN]
        ↓
[Route 53] → [ALB]
        ↓
[EKS Cluster]
├─ Order Service (100 pods)
├─ Payment Service (50 pods)
├─ Inventory Service (80 pods)
└─ ...
        ↓
[Data Layer]
├─ RDS (PostgreSQL) - Multi-AZ
├─ ElastiCache (Redis) - Cluster
├─ S3 (Images, Logs)
└─ Kafka (Event Bus)

┌─────────────────────────────────────────────────────────────┐
│  3. 인프라 아키텍처                                           │
└─────────────────────────────────────────────────────────────┘

VPC: 10.0.0.0/16
├─ Public Subnet: 10.0.1.0/24 (ALB, NAT)
├─ Private Subnet (App): 10.0.2.0/24 (EKS)
└─ Private Subnet (Data): 10.0.3.0/24 (RDS, Redis)

Security Groups:
├─ ALB: Allow 80, 443 from Internet
├─ App: Allow 8080 from ALB
└─ DB: Allow 5432 from App only

┌─────────────────────────────────────────────────────────────┐
│  4. 소프트웨어 아키텍처                                        │
└─────────────────────────────────────────────────────────────┘

분산 시스템: Microservices + Event-Driven + Saga

Order Service 내부: Clean Architecture
├─ Controllers (HTTP)
├─ Use Cases (비즈니스 로직)
├─ Domain (Entities)
└─ Infrastructure (DB, Cache, Events)

┌─────────────────────────────────────────────────────────────┐
│  5. 디자인 패턴                                               │
└─────────────────────────────────────────────────────────────┘

Order Service에서 사용:
├─ Repository Pattern (데이터 접근)
├─ Strategy Pattern (결제 방식)
├─ Factory Pattern (주문 생성)
├─ Observer Pattern (이벤트)
└─ Saga Pattern (분산 트랜잭션)

┌─────────────────────────────────────────────────────────────┐
│  6. 언어                                                      │
└─────────────────────────────────────────────────────────────┘

Order Service: Kotlin + Spring Boot
Payment Service: Java + Spring Boot
Inventory Service: Go
Frontend: React + TypeScript
```

---

## 🎯 용어 정리

| 용어 | 범위 | 포함 내용 | 예시 |
|------|------|----------|------|
| **엔터프라이즈 아키텍처** | 회사 전체 | 비즈니스 + 모든 시스템 + 인프라 | 쿠팡 전체 |
| **시스템 아키텍처** ⭐ | 인프라 + 소프트웨어 | 클라우드 + 애플리케이션 | AWS + Microservices |
| **인프라 아키텍처** | 인프라만 | VPC, LB, DB, Network | AWS 인프라 설계 |
| **소프트웨어 아키텍처** | 소프트웨어만 | 분산 시스템 + 애플리케이션 | Microservices + Clean |
| **애플리케이션 아키텍처** | 단일 앱 | 앱 내부 구조 | Clean, Hexagonal |

---

## 📝 실무에서 사용하는 표현

```markdown
## 상황별 용어 사용

### 인프라 포함 전체를 말할 때
✅ "시스템 아키텍처"
✅ "전체 아키텍처"
✅ "인프라 아키텍처 + 소프트웨어 아키텍처"

예: "우리 시스템 아키텍처는 AWS 기반의 Microservices입니다"

### 인프라만 말할 때
✅ "인프라 아키텍처"
✅ "클라우드 아키텍처"

예: "인프라 아키텍처는 Multi-AZ로 구성했습니다"

### 소프트웨어만 말할 때
✅ "소프트웨어 아키텍처"
✅ "애플리케이션 아키텍처"

예: "소프트웨어 아키텍처는 Clean Architecture를 따릅니다"

### 회사 전체를 말할 때
✅ "엔터프라이즈 아키텍처"
✅ "전사 아키텍처"

예: "엔터프라이즈 아키텍처 관점에서 시스템 통합을 검토합니다"
```

---

## 🎯 기억해두면 좋은 영어 표현

- **System Architecture** - 시스템 아키텍처 (인프라 + 소프트웨어)
- **Infrastructure Architecture** - 인프라 아키텍처
- **Enterprise Architecture** - 엔터프라이즈 아키텍처
- **"System architecture includes both infrastructure and software"** - 시스템 아키텍처는 인프라와 소프트웨어를 모두 포함합니다
- **Cloud architecture** - 클라우드 아키텍처
- **Network architecture** - 네트워크 아키텍처
- **Infrastructure as Code (IaC)** - 코드형 인프라
- **"We use Terraform for infrastructure architecture"** - 인프라 아키텍처에 Terraform을 사용합니다
- **Multi-region deployment** - 멀티 리전 배포
- **High availability (HA)** - 고가용성
- **Disaster recovery (DR)** - 재해 복구

## 💬 영어로 질문하기

- "What's the difference between system architecture and software architecture?"
- "How do you design infrastructure architecture for high availability?"
- "Can you explain your system architecture including infrastructure?"
- "What cloud architecture patterns do you use?"
- "How do you implement disaster recovery in your infrastructure?"
- "What's your approach to multi-region deployment?"

## 💼 이직에 도움되는 정보

### 면접 질문 대응

**질문**: "현재 시스템 아키텍처를 설명해주세요"

**✅ 강한 답변**:
```
"시스템 아키텍처는 인프라와 소프트웨어를 모두 포함합니다.

인프라 아키텍처:
- AWS 기반 Multi-AZ 구성
- VPC: Public/Private Subnet 분리
- EKS로 Kubernetes 클러스터 운영
- RDS Multi-AZ로 고가용성 확보
- ElastiCache로 캐싱 레이어
- CloudFront CDN으로 정적 자원 제공

소프트웨어 아키텍처:
- Microservices 패턴
- Event-Driven (Kafka)
- 각 서비스는 Clean Architecture

예를 들어 Order Service:
- 인프라: EKS Pod 50개, RDS, Redis
- 소프트웨어: Clean Architecture
- 통신: REST API + Kafka Events

이렇게 인프라와 소프트웨어가 함께
전체 시스템 아키텍처를 구성합니다."
```
