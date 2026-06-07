# OLTP vs OLAP

> 운영 트랜잭션과 분석 처리는 별개 시스템. 데이터 분리·파이프라인 패턴.

---

## 한 줄 정의

```
OLTP (Online Transaction Processing) : 운영 트랜잭션 (주문·결제·재고)
OLAP (Online Analytical Processing)  : 분석·집계 (통계·리포트·BI)
```

→ **두 영역은 완전히 다른 시스템**. 한 DB 가 둘 다 잘하긴 어려움.

---

## 차이 표

| | OLTP | OLAP |
|---|---|---|
| 목적 | 운영 트랜잭션 | 분석·집계 |
| 쿼리 | 짧고 단순 (PK 조회) | 길고 복잡 (집계) |
| 데이터 | 최신 (현재 상태) | 누적 (시계열) |
| 정규화 | 정규화 | 비정규화 (Star Schema) |
| 저장 방식 | Row 기반 | Column 기반 |
| 일관성 | Strong | Eventual |
| 처리량 | 초당 1k~10만 | 초당 수~수백 (큰 쿼리) |
| 응답 | ms | 초~분 |
| 사용자 | 앱·사용자 | 분석가·BI |
| 대표 DB | MySQL, PostgreSQL, MongoDB | ClickHouse, BigQuery, Snowflake |

---

## OLTP DB 종류

```
RDB        : MySQL, PostgreSQL, Oracle, SQL Server
NoSQL KV   : DynamoDB (운영), Redis
NoSQL Doc  : MongoDB
```

→ MSG 가 다룬 CAP·Sharding 의 대상이 다 OLTP.

---

## OLAP DB 종류

| 이름 | 정체 | 사용처 |
|---|---|---|
| ClickHouse | 컬럼 기반 OLAP | 실시간 분석, 로그 |
| Redshift (AWS) | 데이터 웨어하우스 | 대기업 분석 |
| BigQuery (GCP) | 서버리스 DW | 페타바이트급 |
| Snowflake | 클라우드 DW | 다중 클라우드 |
| Druid | 실시간 OLAP | 광고·게임 분석 |
| Athena (AWS) | S3 위 쿼리 엔진 | ad-hoc 분석 |
| Spark | 대규모 분산 처리 | ETL + 분석 |

---

## 왜 분리해야 하나

```
OLTP DB 에서 직접 큰 분석 쿼리:
  ❌ 운영 부하 큼 (사용자 응답 느려짐)
  ❌ Lock contention
  ❌ 데이터 모델 미스매치 (정규화는 분석에 비효율)

OLAP 분리:
  ✅ 운영 부하 격리
  ✅ 컬럼 기반 저장 → 집계 빠름
  ✅ 비정규화 → JOIN 없이 빠름
  ✅ 시계열·누적 데이터 보관
```

---

## OLTP → OLAP 연결 — 3가지 방식

### 1. Outbox + Kafka (실시간, 선별)
```
OLTP 트랜잭션:
  INSERT order → Outbox 테이블에 이벤트 기록
  → Kafka publish (별도 프로세스)
  → Consumer → OLAP INSERT

장점: 트랜잭션 안정 + 선별적 전달
단점: 모든 변경 추적 X (Outbox 에 기록한 것만)
```

### 2. CDC (Change Data Capture)
```
DB binlog 를 직접 캡쳐:

[OLTP MySQL] - binlog
   ↓
[Debezium]
   ↓ Kafka
[Sink Connector]
   ↓ 필터·변환
[OLAP ClickHouse]

장점: 모든 변경 자동 추적
단점: 인프라 복잡 (Debezium 운영)
사용: Debezium, AWS DMS, GCP DataStream
```

### 3. ETL 배치
```
야간 배치:
  OLTP DB SELECT → 변환·집계 → OLAP INSERT

도구: Airflow, Spark, dbt
장점: 단순, 대량 처리
단점: 실시간성 없음 (1일 지연)
```

---

## 비교 표

| 방식 | 실시간성 | 데이터량 | 복잡도 | 비용 |
|---|---|---|---|---|
| Outbox + Kafka | 즉시 | 적음 (선별) | 중간 | 낮음 |
| CDC | 거의 실시간 | 많음 (전체 변경) | 높음 | 중간 |
| ETL 배치 | 1일~ 지연 | 매우 많음 | 낮음 | 중간 |

---

## 무엇을 OLAP 으로 보내나

```
보내는 것:
  - 분석 컬럼 (주문 금액, 사용자 ID, 시간)
  - 이벤트 로그 (클릭, 구매, 가입)
  - 집계 가능한 메트릭

안 보내는 것:
  - 비밀번호·결제 카드 (보안)
  - 개인정보 (마스킹·해싱 필요)
  - 임시 데이터, 캐시
  - bytes/blob (큰 파일은 S3 등)
```

→ **변환 + 마스킹 + 필터링** 거쳐 선별 전달.

---

## 데이터 모델 — Star Schema

### OLTP (정규화)
```sql
orders (id, user_id, total, created_at)
order_items (id, order_id, product_id, quantity, price)
products (id, name, category_id)
categories (id, name)
```

### OLAP (비정규화 Star Schema)
```sql
fact_orders (
  order_id, user_id, total, created_at,
  product_id, product_name, category_name,  -- 미리 JOIN 풀어둠
  quantity, price
)
dim_users    (user_id, name, region, ...)
dim_products (product_id, name, category, ...)
dim_date     (date, day_of_week, month, quarter)
```

→ **OLTP 의 JOIN 결과를 미리 풀어 OLAP 에 적재**. 쿼리 빠름.

---

## CQRS 패턴 — 분리의 이름

```
CQRS = Command Query Responsibility Segregation
     = 쓰기(Command) / 읽기(Query) 책임 분리

Command 측 : OLTP (정확도)
Query 측   : OLAP (속도)

→ OLTP 와 OLAP 분리가 곧 CQRS 의 한 형태
```

→ 면접에서 "CQRS" 한 단어 = +1.

---

## 데이터 인프라 계층

```
[애플리케이션]
     ↓ ↑
[OLTP DB]           ← 운영 데이터 (MySQL)
     ↓ ETL/CDC
[Data Lake]         ← 원본 보관 (S3, HDFS)
     ↓ 변환
[Data Warehouse]    ← 정제 분석 (BigQuery, Redshift)
     ↓ 집계
[Data Mart]         ← 특정 팀용 (영업·마케팅)
     ↓
[BI 대시보드]      ← 사용자 (Tableau, Looker)
```

---

## Replica 와 OLAP 의 차이

```
Replica (OLTP 복제본):
  - OLTP DB 그대로 복사
  - 같은 스키마·데이터
  - 읽기 부하 분산 용도

OLAP DB:
  - 완전 다른 스키마 (분석 최적화)
  - 정제·선별된 데이터
  - 분석 쿼리 전용

→ Replica ≠ OLAP. Replica 위 분석은 비효율.
```

---

## 면접 답 — 분석 DB 질문

```
"OLTP DB 에서 직접 분석 쿼리는 운영 부하 큼.
 OLAP DB (ClickHouse, BigQuery 등) 로 분리합니다.

 연결 방식:
 - Outbox + Kafka : 실시간 이벤트
 - CDC (Debezium): 모든 변경 추적
 - ETL 배치     : 야간 대량

 OLTP 는 정규화, OLAP 는 Star Schema 비정규화.
 쓰기·읽기 책임 분리하는 CQRS 패턴의 한 형태입니다."
```

→ "OLTP/OLAP + CDC + Star Schema + CQRS" = 시니어.

---

## 한 줄 정리

```
"OLTP = 운영, OLAP = 분석. 별개 시스템.
 OLTP → OLAP 연결은 Outbox/CDC/ETL.
 OLAP 모델은 Star Schema 비정규화. 패턴 이름은 CQRS."
```

---

## 면접 출제 빈도

```
"통계·분석 어떻게?" 질문 시 자주 등장.
백엔드 면접에선 OLTP·OLAP 존재 + 연결 패턴 만 알면 충분.
OLAP 내부 디테일은 데이터 엔지니어 트랙.
```

---

## 관련

- [README.md](README.md)
- [cap_pacelc.md](cap_pacelc.md) - OLTP/OLAP 의 PACELC
- [sharding.md](sharding.md) - 샤드 걸친 분석 → OLAP 분리
- [async_counter.md](async_counter.md) - 비동기 카운터로 OLAP 부담 감소
- TIL `backend/` Outbox 패턴
- 후속: CDC / Debezium 깊게
- 후속: Star Schema 데이터 모델링
