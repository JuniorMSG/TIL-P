# AWS 모니터링 (Monitoring)

CloudWatch를 활용한 중앙 집중식 모니터링 전략을 정리한 문서이다.

---

## 1. CloudWatch 교차 계정 관찰 기능

### 요구사항
- AWS Organizations 내 여러 계정 운영
- 전용 모니터링 계정에서 모든 계정의 데이터를 중앙에서 쿼리 및 시각화

### 권장 솔루션: CloudWatch Cross-Account Observability

### 구현 방법
1. **모니터링 계정**에서 CloudWatch 교차 계정 관찰 기능 활성화
2. 모니터링 계정에서 제공하는 **CloudFormation 템플릿**을 각 소스 계정에 배포
3. 각 계정이 모니터링 계정과 데이터 공유 설정

### 장점
- AWS 공식 권장 방식
- CloudFormation으로 자동화 가능
- 여러 계정의 CloudWatch 데이터를 중앙에서 쿼리/시각화

### 다른 옵션이 부적합한 이유

| 옵션 | 문제점 |
|-----|--------|
| SCP 설정 | 권한 제한/허용만 가능, 데이터 쿼리 불가 |
| IAM 사용자와 정책 | 교차 계정 데이터 집계 불가 |

---

## 2. CloudWatch 주요 메트릭

### EC2 인스턴스 모니터링
- CPUUtilization
- NetworkIn/NetworkOut
- DiskReadOps/DiskWriteOps
- StatusCheckFailed

### RDS 모니터링
- DatabaseConnections
- ReadIOPS/WriteIOPS
- FreeableMemory
- CPUUtilization

### Lambda 모니터링
- Invocations
- Duration
- Errors
- ConcurrentExecutions
- Throttles

### ALB/NLB 모니터링
- RequestCount
- TargetResponseTime
- HealthyHostCount
- HTTPCode_Target_5XX_Count

---

## 3. CloudWatch 알람 설정 Best Practices

### 알람 설정 원칙
1. **임계값 설정**: 서비스 특성에 맞는 적절한 임계값
2. **평가 기간**: 일시적 스파이크 vs 지속적 문제 구분
3. **알림 채널**: SNS 토픽을 통한 다중 알림

### 복합 알람 (Composite Alarms)
- 여러 알람을 AND/OR 로직으로 조합
- 알람 노이즈 감소
- 보다 정확한 이슈 탐지

---

## 핵심 영어 표현

- "Enable CloudWatch cross-account observability to centrally query and visualize monitoring data from multiple AWS accounts."
- "Deploy the CloudFormation template provided by the monitoring account to each source account."

---

## 관련 영어 질문

- How can I centrally monitor and visualize CloudWatch data from multiple AWS accounts within an AWS Organizations environment?
- What is CloudWatch Cross-Account Observability?