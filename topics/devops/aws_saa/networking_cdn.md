# AWS 네트워킹 및 CDN (Networking & CDN)

API Gateway, Route 53, CloudFront를 활용한 글로벌 트래픽 관리 전략을 정리한 문서이다.

---

## 1. API Gateway 글로벌 대기 시간 최적화

### 요구사항
- 전 세계 사용자에게 정적 및 동적 콘텐츠 제공
- API 요청에 대한 콘텐츠 전송 대기 시간 최소화

### 권장 솔루션
1. **엣지 최적화(Edge-Optimized) API 엔드포인트** 배포
2. **캐싱** 활성화
3. **콘텐츠 인코딩(압축)** 활성화

### API Gateway 엔드포인트 유형

| 유형 | 특징 | 사용 사례 |
|-----|------|----------|
| Edge-Optimized | CloudFront를 통해 글로벌 배포 | **글로벌 서비스** |
| Regional | 특정 리전에만 배포 | 리전 내부 통신 |
| Private | VPC 내부에서만 접근 가능 | 내부 API |

### 최적화 전략 상세

#### 엣지 최적화 엔드포인트
- Amazon CloudFront 엣지 로케이션에서 트래픽 수신
- 사용자의 지리적 위치와 가까운 엣지에서 응답
- API Gateway에서 기본값

#### API Gateway 캐싱
- 자주 요청되는 API 응답을 캐시
- Lambda 호출 없이 빠르게 응답
- 응답 속도 향상 + 백엔드 호출 비용 절감

#### 콘텐츠 인코딩 (gzip, deflate)
- API Gateway가 응답 데이터를 압축하여 전송
- 네트워크 대역폭 절약
- 전송 대기 시간 추가 단축

### Lambda 예약 동시성과의 차이
- 예약 동시성은 **콜드 스타트** 지연 감소에 효과적
- 네트워크 지연(글로벌 대기 시간)에는 직접적 영향 없음

---

## 2. Route 53 다중 리전 트래픽 분산

### 요구사항
- 두 개 AWS 리전에 웹사이트 운영 (성장 및 재해 복구)
- 비정상 리전에는 트래픽 차단 (헬스 체크 필요)

### 권장 솔루션: Route 53 다중값 응답 라우팅 (Multivalue Answer Routing)

### Route 53 라우팅 정책 비교

| 정책 | 특징 | 헬스 체크 | 다중 리전 |
|-----|------|----------|----------|
| 단순(Simple) | 단일 엔드포인트 응답 | X | X |
| 가중치(Weighted) | 트래픽 비율 지정 | O | O |
| 지연 시간(Latency) | 가장 낮은 지연 시간 우선 | O | O |
| **다중값 응답(Multivalue)** | 여러 엔드포인트 + 헬스 체크 | **O** | **O** |
| 장애 조치(Failover) | Active-Passive | O | O |
| 지리적(Geolocation) | 지역별 라우팅 | O | O |

### 왜 ALB가 아닌 Route 53인가?
- **Application Load Balancer(ALB)는 리전 간 리소스 등록 불가**
- ALB는 같은 리전 내의 리소스만 대상으로 가능
- 다중 리전 분산은 Route 53이 필수

### 다중값 응답 라우팅의 장점
- 여러 리전의 리소스에 트래픽 분산
- 각 엔드포인트의 헬스 체크 수행
- 비정상 리소스는 응답에서 자동 제외
- 글로벌 트래픽 분산 + 장애 복구(DR) 적합

---

## 핵심 영어 표현

- "To minimize latency for global users, deploy the API as an edge-optimized endpoint."
- "Enable caching and content encoding to further reduce response time."
- "Route 53 Multivalue Answer Routing distributes traffic across multiple regions and routes only to healthy endpoints."

---

## 관련 영어 질문

- Why does using an edge-optimized API endpoint reduce latency for global users?
- Which Route 53 routing policy should I use to distribute traffic across two AWS regions?
- How can I ensure traffic is not sent to unhealthy regions?