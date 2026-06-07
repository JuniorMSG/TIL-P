# 인덱스 스캔 유형

## 📚 오늘의 학습 내용

- 인덱스 풀 스캔 vs 테이블 풀 스캔
- 인덱스 범위 스캔(Index Range Scan)
- 인덱스 룩업(Index Lookup)
- 실습: EXPLAIN을 통한 다양한 스캔 유형 확인

---

## 🔍 심층 탐구

### 1. 인덱스 풀 스캔(Index Full Scan) vs 테이블 풀 스캔(Table Full Scan)

#### 인덱스 풀 스캔 (Index Full Scan)

- **정의**: 인덱스 전체를 처음부터 끝까지 읽는 작업입니다.
- **특징**
    - 인덱스에 저장된 값을 모두 읽지만, 실제 테이블의 데이터는 읽지 않습니다.
    - 주로 `ORDER BY`, `MIN`, `MAX` 등 인덱스 컬럼의 정렬/집계 시 사용됩니다.
    - 인덱스가 테이블보다 작으므로, 전체 테이블을 스캔하는 것보다 빠를 수 있습니다.
- **사용 예시**
    - 인덱스에 포함된 컬럼만 필요한 쿼리
    - `SELECT MIN(price) FROM products;`
- **EXPLAIN에서의 표시**: MySQL에서는 `index` 타입으로 나타납니다.

#### 테이블 풀 스캔 (Table Full Scan, Full Table Scan)

- **정의**: 테이블의 모든 행을 처음부터 끝까지 읽는 작업입니다.
- **특징**
    - 인덱스가 없거나, 인덱스를 사용할 수 없는 조건에서 발생합니다.
    - 소량의 데이터이거나, WHERE 조건이 거의 모든 행을 반환할 때 효율적일 수 있습니다.
- **사용 예시**
    - 인덱스가 없는 컬럼에 대해 검색할 때
    - `SELECT * FROM users;`
- **EXPLAIN에서의 표시**: `ALL` 타입으로 나타납니다.

---

### 2. 인덱스 범위 스캔 (Index Range Scan)

- **정의**: 인덱스의 일부(범위)를 읽는 작업입니다.
- **특징**
    - WHERE 절에 범위 조건(`BETWEEN`, `<`, `>`, `IN`, 등)이 있을 때 사용됩니다.
    - 인덱스 트리 구조에서 조건에 맞는 시작 지점부터 끝 지점까지 순차적으로 탐색합니다.
    - 범위가 넓을수록 읽는 데이터가 많아져 성능 저하가 발생할 수 있습니다.
- **사용 예시**
    - `SELECT * FROM orders WHERE order_date BETWEEN '2024-01-01' AND '2024-01-31';`
    - `SELECT * FROM users WHERE age > 30;`
- **EXPLAIN에서의 표시**: `range` 타입으로 나타납니다.

---

### 3. 인덱스 룩업 (Index Lookup, Index Seek)

- **정의**: 인덱스를 통해 특정 값을 빠르게 찾고, 필요시 해당 행의 실제 데이터를 테이블에서 추가로 조회하는 작업입니다.
- **특징**
    - 일반적으로 고유 값(Primary Key, Unique Index) 검색 시 사용됩니다.
    - 인덱스에서 원하는 값을 찾은 후, 필요하다면 테이블에서 나머지 컬럼을 조회(=Row Lookup, Table Lookup)합니다.
    - "커버링 인덱스"가 아닌 경우, 인덱스 + 테이블을 모두 접근해야 하므로 랜덤 I/O가 발생할 수 있습니다.
- **사용 예시**
    - `SELECT * FROM users WHERE email = 'user123@example.com';`
- **EXPLAIN에서의 표시**: `ref`, `eq_ref` 타입 등으로 나타납니다.

---

## 💻 실습: EXPLAIN을 통한 다양한 스캔 유형 확인

### 1. 예제 테이블 및 인덱스 생성

```sql
CREATE TABLE users
(
    id         INT AUTO_INCREMENT PRIMARY KEY,
    username   VARCHAR(50),
    email      VARCHAR(100),
    age        INT,
    created_at DATE
);

-- 인덱스 생성
CREATE INDEX idx_email ON users (email);
CREATE INDEX idx_age ON users (age);
```

### 2. EXPLAIN으로 스캔 유형 확인

#### (1) 테이블 풀 스캔

```sql
EXPLAIN
SELECT *
FROM users;
```

- **결과**: type = ALL

#### (2) 인덱스 풀 스캔

```sql
EXPLAIN
SELECT email
FROM users;
```

- **결과**: type = index (인덱스만 읽음, 테이블 접근 없음)

#### (3) 인덱스 범위 스캔

```sql
EXPLAIN
SELECT *
FROM users
WHERE age BETWEEN 20 AND 29;
```

- **결과**: type = range

#### (4) 인덱스 룩업

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'user123@example.com';
```

- **결과**: type = ref

---

## 📊 결과 해석

| 쿼리 예시                                                   | 스캔 유형(type) | 특징 및 의미               |
|---------------------------------------------------------|-------------|-----------------------|
| SELECT * FROM users                                     | ALL         | 테이블 풀 스캔, 인덱스 미사용     |
| SELECT email FROM users                                 | index       | 인덱스 풀 스캔, 테이블 미접근     |
| SELECT * FROM users WHERE age BETWEEN 20 AND 29         | range       | 인덱스 범위 스캔, age 인덱스 사용 |
| SELECT * FROM users WHERE email = 'user123@example.com' | ref         | 인덱스 룩업, email 인덱스 사용  |

---

## 🔗 참고 자료

- [MySQL 공식 문서 - EXPLAIN Syntax](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html)
- Use the Index,
  Luke!: [How MySQL Uses Indexes](https://use-the-index-luke.com/sql/explain-plan/mysql-index-usage-types)
- "SQL Performance Explained" - Markus Winand

---

## 💡 깨달은 점

- 인덱스 스캔 유형을 이해하면 쿼리 성능을 예측하고, 인덱스 설계와 튜닝에 효과적으로 활용할 수 있습니다.
- 단순 조회는 인덱스 풀 스캔, 범위 조건은 인덱스 범위 스캔, 고유 값 검색은 인덱스 룩업이 주로 사용됩니다.
- EXPLAIN 명령어를 통해 쿼리가 실제로 어떤 방식으로 실행되는지 꼭 확인해야 합니다.
- 불필요한 테이블 풀 스캔이 발생한다면, 적절한 인덱스 추가를 고려해야 합니다.

---

## 📝 기억해두면 좋은 영어 표현

- **Index Full Scan**: 인덱스 전체 스캔
- **Table Full Scan**: 테이블 전체 스캔
- **Index Range Scan**: 인덱스 범위 스캔
- **Index Lookup / Index Seek**: 인덱스 룩업(탐색)
- **Covering Index**: 커버링 인덱스
- **Row Lookup**: 행(레코드) 룩업
- **Query Execution Plan**: 쿼리 실행 계획

---

## 🌐 영어로 질문하기

- "What is the difference between an index full scan and a table full scan in a database?"
- "How does an index range scan work in MySQL?"
- "When does the query optimizer choose an index lookup over a full scan?"
- "How can I check the scan type of my query using EXPLAIN?"

---

## 💼 도움되는 정보

- 쿼리 실행 계획(EXPLAIN) 해석과 인덱스 스캔 유형 이해는 백엔드 개발자 및 데이터베이스 엔지니어의 필수 역량입니다.
- 면접에서 "EXPLAIN 결과를 보고 쿼리와 인덱스를 어떻게 개선했는지" 구체적으로 설명할 수 있으면 좋습니다.
- 실무에서 성능 이슈가 발생했을 때, 스캔 유형을 근거로 원인 분석 및 개선 방안을 제시할 수 있다면 강점이 됩니다.