# AWS 메시지 큐 및 SQS (Messaging & SQS)

Amazon SQS를 활용한 메시지 처리, 순서 보장, 중복 방지 전략을 정리한 문서이다.

---

## 1. 주문 순서 보장 아키텍처

### 요구사항
- 전자상거래 웹 애플리케이션
- 주문이 들어온 순서대로 처리 필요

### 권장 아키텍처
```
API Gateway → SQS FIFO Queue → Lambda
```

### SQS FIFO vs 표준 큐

| 특성 | SQS FIFO | SQS 표준 |
|-----|----------|---------|
| 순서 보장 | O | X |
| 중복 방지 | O (Deduplication) | X |
| 처리량 | 제한적 | 높음 |
| 사용 사례 | 주문 처리, 결제 | 대용량 이벤트 |

### 왜 SNS는 부적합한가?
- SNS는 Pub/Sub 메시징 서비스로 순서 보장 기능 없음
- 팬아웃(fan-out) 패턴에 적합하지만 FIFO 처리에는 부적합

---

## 2. SQS 메시지 중복 처리 방지

### 문제 상황
- 여러 EC2 인스턴스에서 SQS 메시지 수신
- RDS에 중복 레코드 발생 (SQS 큐에는 중복 없음)

### 원인
- **Visibility Timeout**이 짧아 메시지가 다른 인스턴스에서 재처리됨
- 작업 완료 전 타임아웃 만료 → 메시지 재노출

### 해결책: ChangeMessageVisibility API
```
visibility timeout 증가 → 메시지 처리 중 다른 소비자에게 노출 방지
```

### Visibility Timeout 개념
1. 소비자가 메시지 수신 시 해당 메시지는 다른 소비자에게 숨겨짐
2. 타임아웃 내에 메시지 삭제해야 함
3. 타임아웃 만료 시 메시지가 다시 큐에 노출

### API 비교

| API | 용도 | 중복 처리 해결 |
|-----|------|--------------|
| CreateQueue | 새 큐 생성 | X |
| AddPermission | 권한 추가 | X |
| ReceiveMessage | 메시지 수신 | X |
| **ChangeMessageVisibility** | 타임아웃 조정 | **O** |

---

## 3. SQS Best Practices

### Visibility Timeout 설정
- 작업 처리 시간보다 충분히 길게 설정
- 너무 길면 실패 시 재처리 지연
- 동적 조정 가능 (ChangeMessageVisibility)

### 중복 처리 방지 전략
1. **FIFO 큐 사용**: 정확히 한 번 처리 보장
2. **멱등성 구현**: 동일 메시지 여러 번 처리해도 결과 동일
3. **Visibility Timeout 조정**: 충분한 처리 시간 확보

### 메시지 삭제
- 처리 완료 후 반드시 DeleteMessage 호출
- 삭제하지 않으면 visibility timeout 후 재처리

---

## 핵심 영어 표현

- "To guarantee the order of processing, use an Amazon SQS FIFO queue."
- "To prevent duplicate processing, increase the visibility timeout using ChangeMessageVisibility API."
- "FIFO queues support exactly-once processing and message deduplication."

---

## 관련 영어 질문

- How can I ensure that orders are processed in the exact order they are received?
- Is adjusting the visibility timeout the correct way to prevent duplicate processing?
- What is the difference between SQS Standard and FIFO queues?