# 데이터베이스 2대를 동기화하는 방법

데이터베이스 두 대(Primary-Replica, Master-Slave 등)를 **동기화**하는 것은 고가용성, 데이터 백업, 장애 복구, 읽기 부하 분산 등을 위해 매우
중요합니다.  
아래는 **실무에서 많이 사용하는 동기화 방법**과 각각의 특징입니다.

---

## 1. 복제(Replication)

### 1.1. 동기 복제(Synchronous Replication)

- **설명**:  
  트랜잭션이 Primary DB에서 Commit될 때, Replica DB에도 동시에 반영이 완료되어야만 최종적으로 Commit됨.
- **장점**:  
  데이터 일관성이 매우 높음 (데이터 손실 없음)
- **단점**:  
  네트워크 지연, 성능 저하 발생 가능
- **활용 예시**:  
  금융, 결제 등 데이터 유실이 절대 허용되지 않는 시스템

### 1.2. 비동기 복제(Asynchronous Replication)

- **설명**:  
  Primary DB에서 Commit이 완료되면, Replica DB로 비동기적으로 데이터가 복제됨.  
  Replica로의 전송은 나중에 일어날 수 있음.
- **장점**:  
  성능 저하가 적음, 빠른 응답
- **단점**:  
  장애 발생 시, 데이터 손실 가능성 있음 (Replication Lag)
- **활용 예시**:  
  일반적인 웹 서비스, 읽기 부하 분산

---

## 2. CDC(Change Data Capture) 기반 동기화

- **설명**:  
  DB의 변경 로그(예: MySQL의 binlog, PostgreSQL의 WAL 등)를 추출하여 다른 DB로 실시간 또는 근실시간 동기화
- **도구 예시**:
    - AWS DMS (Database Migration Service)
    - Debezium
    - Oracle GoldenGate
- **장점**:  
  이기종 DB간 동기화, 실시간 데이터 파이프라인 구축 가능
- **단점**:  
  설정 복잡성, 약간의 지연 발생 가능

---

## 3. 트리거/스케줄러 기반 동기화

- **설명**:  
  DB 트리거나 스케줄러를 이용해 일정 주기로 데이터 동기화
- **장점**:  
  간단한 구조, 소규모 시스템에 적합
- **단점**:  
  실시간성 부족, 대량 데이터 동기화 시 비효율

---

## 4. 클라우드 매니지드 서비스 활용

- **AWS RDS, Aurora**:  
  Read Replica, Cross-region Replication 등 제공
- **GCP Cloud SQL, Azure Database**:  
  유사한 복제/동기화 기능 제공

---

## 5. NoSQL/인메모리 DB의 동기화

- **Redis/Valkey**:  
  Primary-Replica 구조(Replication), 클러스터 샤딩 기반 동기화
- **MongoDB**:  
  Replica Set 구조

---

## 정리 표

| 방식        | 실시간성 | 데이터 일관성 | 주요 활용     |
|-----------|------|---------|-----------|
| 동기 복제     | 높음   | 매우 높음   | 금융, 결제    |
| 비동기 복제    | 보통   | 중간      | 일반 서비스    |
| CDC 기반    | 높음   | 중간~높음   | 데이터 파이프라인 |
| 트리거/스케줄러  | 낮음   | 낮음      | 소규모, 비중요  |
| 클라우드 매니지드 | 높음   | 높음      | 클라우드 환경   |

---

## 기억해두면 좋은 영어 표현

> **"Database synchronization between two servers is commonly achieved through synchronous or
asynchronous replication, or by using change data capture (CDC) technologies."**

---

## 영어로 질문하기

- **"What are the common methods for synchronizing two databases?"**
- **"How does synchronous replication differ from asynchronous replication?"**
- **"What is CDC (Change Data Capture) and how is it used for database synchronization?"**

---

## 이직에 도움되는 정보

- **DB 복제 및 동기화 경험**은 대규모 서비스 아키텍처 설계, 데이터 이중화, 장애 복구 전략 등에서 높은 평가를 받습니다.
- **실제 복제 방식(동기/비동기/CDC 등) 선택 이유와 경험**을 사례 중심으로 정리해두면 면접에서 경쟁력을 높일 수 있습니다.
- **클라우드 매니지드 서비스의 복제/동기화 기능**(예: RDS, Aurora, ElastiCache 등)도 함께 경험해두면 좋습니다.

# 데이터베이스 동기화 관련 주요 용어

데이터베이스나 시스템 간 동기화와 관련하여 **실무에서 자주 사용하는 용어**들을 정리해 드립니다.

---

## 1. Replication (복제)

- **Definition**:  
  한 데이터베이스의 데이터를 다른 데이터베이스로 **복제**하는 기술 전반을 의미
- **예시**:  
  Master-Slave Replication, Primary-Replica Replication

---

## 2. Synchronization (동기화)

- **Definition**:  
  여러 시스템이나 데이터베이스 간에 **데이터 상태를 일치**시키는 과정
- **예시**:  
  Data Synchronization, Table Synchronization

---

## 3. Synchronous / Asynchronous (동기/비동기)

- **Synchronous Replication**:  
  트랜잭션이 양쪽 모두에 **동시에 반영**되어야 완료
- **Asynchronous Replication**:  
  트랜잭션이 먼저 한쪽에 반영되고, 나중에 다른 쪽에 **비동기적으로 복제**

---

## 4. Change Data Capture (CDC, 변경 데이터 캡처)

- **Definition**:  
  데이터베이스의 **변경 이력(Insert/Update/Delete)**을 추적하여 다른 시스템에 반영하는 방식
- **예시**:  
  Debezium, AWS DMS, Oracle GoldenGate

---

## 5. Data Consistency (데이터 일관성)

- **Definition**:  
  여러 시스템의 데이터가 **동일하게 유지되는 상태**
- **관련 용어**:  
  Strong Consistency, Eventual Consistency

---

## 6. Mirroring (미러링)

- **Definition**:  
  한 시스템의 데이터를 **실시간으로 다른 시스템에 복제**하여 동일한 상태를 유지
- **예시**:  
  SQL Server Database Mirroring

---

## 7. Failover (장애 조치)

- **Definition**:  
  장애 발생 시 백업 시스템(Replica 등)으로 **자동 전환**하는 기능
- **관련**:  
  동기화/복제와 함께 자주 언급

---

## 8. Conflict Resolution (충돌 해결)

- **Definition**:  
  양방향 동기화 등에서 **동일 데이터가 다르게 변경**된 경우, 어떤 데이터를 채택할지 결정하는 과정

---

## 9. Replication Lag (복제 지연)

- **Definition**:  
  Primary와 Replica 간 데이터 반영 시점의 **시간 차이**

---

## 10. Snapshot (스냅샷)

- **Definition**:  
  특정 시점의 전체 데이터를 **복사**하여 동기화에 활용

---

## 영어로 자주 쓰는 동기화 관련 표현

- **Replication**
- **Synchronization**
- **Synchronous / Asynchronous Replication**
- **Change Data Capture (CDC)**
- **Data Consistency**
- **Mirroring**
- **Replication Lag**
- **Failover**
- **Conflict Resolution**
- **Snapshot-based Synchronization**

---

## 기억해두면 좋은 영어 표현

> **"We use synchronous replication for high consistency, 
> and asynchronous replication for better  performance and scalability."**  
> (우리는 높은 일관성을 위해 동기 복제를, 더 나은 성능과 확장성을 위해 비동기 복제를 사용합니다.)

---

## 영어로 질문하기

- **"What are the common terms used for database synchronization?"**
- **"How does synchronous replication differ from asynchronous replication?"**
- **"What is CDC and how does it help in data synchronization?"**

---

## 도움되는 정보

- 면접에서는 **Replication, Synchronization, CDC, Consistency** 등 용어를 명확히 구분해서 설명하면 전문성을 보여줄 수 있습니다.
- **각 용어의 실제 적용 사례**(예: “CDC를 사용해 이기종 DB 동기화 경험”, “Replication Lag 모니터링 경험”)를 준비해두면 좋습니다.