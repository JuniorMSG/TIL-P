# 헥사고날 아키텍처에서 Facade와 UseCase 이해하기

## 핵심 요약

**Facade와 UseCase는 전통적인 Service 계층을 역할별로 분리한 개념이다.**

---

## 계층 구조

```
[Adapter (Inbound)] → [Application (Facade/UseCase)] → [Domain]
     Controller              Facade → UseCase            Entity
                                  ↓
                          Domain Port (out) → Adapter (out)
```

---

## 전통적인 Service vs 분리된 구조

### 기존 레이어드 아키텍처

```
Controller → Service (모든 것 처리) → Repository
```

Service가 비대해지는 문제 발생 (God Service)

### 헥사고날/클린 아키텍처

```
기존 Service = Facade + UseCase + Domain Service
```

---

## 각 계층의 역할

| 계층 | 위치 | 책임 |
|------|------|------|
| **Facade** | Application | 여러 UseCase 조합, 오케스트레이션, 트랜잭션 경계 |
| **UseCase** | Application | 단일 비즈니스 유스케이스 처리 (하나의 행위) |
| **Domain Port (out)** | Application | 외부 의존성 추상화 (Repository, External API 등) |
| **Domain Service** | Domain | 여러 Aggregate에 걸친 도메인 로직 |

---

## 코드 예시

### 기존 뚱뚱한 Service

```kotlin
class InboundService {
    fun confirm(id: Long) { /* 검증 + 확정 + 재고 + 알림 */ }
    fun cancel(id: Long) { /* ... */ }
    fun modify(id: Long) { /* ... */ }
    // 계속 늘어남...
}
```

### 분리 후 구조

```kotlin
// Facade - 여러 UseCase 조합
class ConfirmInboundFacade(
    private val confirmUseCase: ConfirmInboundUseCase,
    private val notifyUseCase: NotifyInboundUseCase
) {
    fun execute(command: ConfirmCommand) {
        confirmUseCase.execute(command)
        notifyUseCase.execute(command)
    }
}

// UseCase - 단일 책임
class ConfirmInboundUseCase(
    private val inboundRepository: InboundRepository  // Out Port
) {
    fun execute(command: ConfirmCommand) {
        val inbound = inboundRepository.findById(command.id)
        inbound.confirm()  // 도메인 로직
        inboundRepository.save(inbound)
    }
}

// Out Port (인터페이스)
interface InboundRepository {
    fun findById(id: Long): Inbound
    fun save(inbound: Inbound)
}
```

---

## 호출 흐름

```
Controller 
    → Facade (여러 UseCase 조합이 필요할 때)
        → UseCase (단일 유스케이스)
            → Domain (비즈니스 로직)
            → Domain Port/Out Port (외부 의존성 추상화)
                → Adapter/Out (실제 구현체)
```

---

## 주의할 점

- Facade가 **단순히 UseCase 하나만 호출**한다면 불필요한 계층
- 조합이 필요할 때만 Facade 도입
- Facade가 도메인 객체를 직접 조작하면 계층 경계가 모호해지는 신호
  - 해당 로직은 UseCase나 Domain Service로 이동 필요

---

## 이점

- **테스트 용이**: UseCase 단위 테스트 가능
- **단일 책임 원칙(SRP)**: 각 클래스가 하나의 역할만 담당
- **변경 영향 범위 축소**: 수정 시 영향 받는 코드 최소화
