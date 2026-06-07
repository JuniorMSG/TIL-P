# AWS 아키텍처 설계 (Architecture Design)

고가용성, 보안, 확장성을 고려한 AWS 아키텍처 설계 가이드이다.

---

## 1. 3계층 웹 애플리케이션 아키텍처

### 요구사항
- 고가용성 3계층(웹, 앱, DB) 아키텍처
- HTTPS 콘텐츠를 최대한 에지에 가깝게 전달
- 가장 안전한 솔루션

### 권장 아키텍처
1. **EC2 인스턴스**는 **프라이빗 서브넷**에 배치 → 외부 공격 노출 최소화
2. **퍼블릭 ALB**만 인터넷에 노출
3. **CloudFront**가 ALB를 오리진으로 사용하여 HTTPS 트래픽 처리

### 보안 포인트
- EC2 인스턴스는 외부에서 직접 접근 불가
- CloudFront + ALB 연동으로 WAF 등 추가 보안 적용 가능

---

## 2. 고가용성 및 실수 방지 아키텍처

### 문제 상황
- DB 인스턴스 삭제로 24시간 장애 발생
- 단일 가용 영역에 EC2 인스턴스 배치

### 권장 솔루션
1. **RDS 다중 AZ** 업데이트 + **삭제 방지** 활성화
2. **EC2 Auto Scaling 그룹**을 여러 AZ에 걸쳐 배치
3. **Application Load Balancer** 뒤에 인스턴스 배치

### 핵심 포인트
- 다중 AZ로 장애 시 자동 페일오버
- 삭제 방지로 실수 방지
- Auto Scaling으로 인스턴스 장애 시 자동 대체

---

## 3. 서버리스 아키텍처 (동적 웹사이트)

### 요구사항
- 서버 유지 관리 및 패치 최소화
- 높은 가용성
- 빠른 확장성

### 권장 아키텍처
```
S3 (정적 콘텐츠) + API Gateway + Lambda + DynamoDB (온디맨드) + CloudFront
```

### 장점
- 서버리스 구조로 서버 관리 부담 없음
- DynamoDB 온디맨드로 자동 확장
- CloudFront로 글로벌 캐싱 및 가용성 향상

---

## 4. 마이크로서비스 아키텍처

### 요구사항
- 30초 이내 작업
- RESTful API 제공
- 자동 확장
- 클라이언트 액세스 제어 및 속도 제한
- 운영 오버헤드 최소화

### 권장 아키텍처: Lambda + API Gateway
- 서버리스로 운영 오버헤드 최소
- API Gateway가 액세스 제어, 속도 제한, 자동 확장 지원
- AWS 공식 권장 아키텍처

### 옵션 비교

| 옵션 | 운영 오버헤드 | API 관리 | 적합성 |
|-----|------------|---------|--------|
| Lambda + API Gateway | 낮음 | 자동 | **최적** |
| ECS(EC2) + API Gateway | 중간 | 자동 | 가능 |
| EC2 + ASG + ELB | 높음 | 직접 구현 | 부적합 |

---

## 5. 대용량 이미지 저장 아키텍처 (GIS)

### 요구사항
- 수백만 개 GIS 이미지 저장
- 자연재해 시 수만 장 이미지 빈번히 업데이트
- 가용성, 확장성, 비용 효율성

### 권장 아키텍처
- **S3**: 대용량 이미지 저장 (확장성, 내구성, 비용 효율성)
- **DynamoDB**: 메타데이터 저장 (geo code → S3 URL 매핑)

### 왜 이 조합인가?
- S3는 대용량 바이너리 저장에 최적화
- DynamoDB는 초고속 읽기/쓰기, 무제한 확장성
- RDS보다 대량 업데이트 트래픽 처리에 적합

---

## 핵심 영어 표현

- "Place EC2 instances in private subnets behind a public ALB, and use CloudFront to deliver HTTPS content."
- "Update the DB instance to Multi-AZ and enable deletion protection."
- "Use a serverless architecture with S3, API Gateway, Lambda, and DynamoDB on-demand."
- "For highly scalable storage of large images, use S3 for files and DynamoDB for metadata."

---

## 관련 영어 질문

- What is the most secure AWS architecture for delivering HTTPS content in a three-tier application?
- What AWS architecture should I implement to maximize the reliability of my application infrastructure?
- What AWS architecture should I use to build a highly available, dynamically scalable website?