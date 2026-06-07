# 특수 인덱스 유형

## 📚 오늘의 학습 내용

- 유니크 인덱스(Unique Index)
- 함수 기반 인덱스(Function-based Index)
- 부분 인덱스(Partial Index)
- 비트맵 인덱스(Bitmap Index)
- 실습: 각 인덱스 유형 생성 및 활용

---

## 1. 유니크 인덱스 (Unique Index)

### 특징

- **정의**: 인덱스 대상 컬럼의 값이 중복되지 않도록 보장하는 인덱스입니다.
- **장점**
    - 데이터 무결성(uniqueness) 보장
    - 검색 성능 향상(중복이 없으므로 인덱스 탐색이 빠름)
- **사용 사례**
    - 이메일, 주민등록번호, 핸드폰 번호 등 고유 값이 필요한 컬럼

### 생성 예시

```sql
-- 유니크 인덱스 생성
CREATE UNIQUE INDEX idx_unique_email ON users (email);

-- 테이블 생성 시 유니크 제약조건과 함께 인덱스 자동 생성
CREATE TABLE users
(
    id    INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

---

## 2. 함수 기반 인덱스 (Function-based Index)

### 특징

- **정의**: 컬럼에 함수를 적용한 결과값에 인덱스를 만드는 방식입니다.
- **장점**
    - WHERE 절에서 함수나 연산을 자주 사용하는 경우, 인덱스 사용이 가능해짐
- **사용 사례**
    - 소문자/대문자 변환, 날짜 포맷 변경 등

### 생성 예시 (MySQL 8.0 이상, Oracle 등 지원)

```sql
-- MySQL 8.0 이상
CREATE INDEX idx_lower_email ON users ((LOWER (email)) );

-- Oracle
CREATE INDEX idx_upper_name ON users (UPPER(name));
```

- **주의**: 함수 기반 인덱스는 지원 여부와 문법이 DBMS마다 다릅니다.

---

## 3. 부분 인덱스 (Partial Index)

### 특징

- **정의**: 테이블의 일부 행(특정 조건을 만족하는 행)에만 적용되는 인덱스입니다.
- **장점**
    - 불필요한 데이터에 대한 인덱스 생성 방지 → 저장 공간 및 성능 최적화
- **사용 사례**
    - 상태(status)가 ‘active’인 데이터만 자주 조회되는 경우

### 생성 예시

```sql
-- PostgreSQL 예시
CREATE INDEX idx_active_users ON users (email) WHERE status = 'active';

-- MySQL은 공식적으로 Partial Index를 지원하지 않으며, 대신 Prefix Index(문자열 일부만 인덱싱) 가능
CREATE INDEX idx_email_prefix ON users (email(10));
```

---

## 4. 비트맵 인덱스 (Bitmap Index)

### 특징

- **정의**: 각 인덱스 값을 비트맵(0/1) 형태로 저장하는 방식입니다.
- **장점**
    - 낮은 카디널리티(중복이 많은) 컬럼에 매우 효율적
    - 다중 조건 쿼리에서 빠른 집합 연산 가능
- **단점**
    - 트랜잭션이 많은 환경(OLTP)에서는 비효율적(주로 데이터웨어하우스, OLAP에서 사용)
- **사용 사례**
    - 성별, 상태, 지역 등 값의 종류가 적은 컬럼

### 생성 예시

```sql
-- Oracle 예시
CREATE
BITMAP INDEX idx_gender ON users(gender);
```

- **MySQL, PostgreSQL**에서는 비트맵 인덱스를 기본적으로 지원하지 않습니다.

---

## 5. 실습: 각 인덱스 유형 생성 및 활용

### 예제 테이블

```sql
CREATE TABLE users
(
    id     INT PRIMARY KEY,
    email  VARCHAR(100),
    name   VARCHAR(50),
    status VARCHAR(20),
    gender CHAR(1)
);
```

### 1) 유니크 인덱스

```sql
CREATE UNIQUE INDEX idx_unique_email ON users (email);
-- 중복 이메일 입력 시 에러 발생
```

### 2) 함수 기반 인덱스

```sql
-- MySQL 8.0 이상
CREATE INDEX idx_lower_email ON users ((LOWER (email)) );
-- SELECT * FROM users WHERE LOWER(email) = 'test@example.com';
```

### 3) 부분 인덱스

```sql
-- PostgreSQL
CREATE INDEX idx_active_users ON users (email) WHERE status = 'active';
-- SELECT * FROM users WHERE status = 'active' AND email = 'test@example.com';
```

### 4) 비트맵 인덱스

```sql
-- Oracle
CREATE
BITMAP INDEX idx_gender ON users(gender);
```

---

## 📊 실습 결과 요약

| 인덱스 유형    | 지원 DBMS                   | 주요 효과/특징             | 활용 예시                     |
|-----------|---------------------------|----------------------|---------------------------|
| 유니크 인덱스   | MySQL, PostgreSQL, Oracle | 중복 방지, 빠른 탐색         | 이메일, 주민번호                 |
| 함수 기반 인덱스 | MySQL(8+), Oracle         | 함수/연산 결과로 인덱스 생성     | LOWER(email), UPPER(name) |
| 부분 인덱스    | PostgreSQL                | 일부 행만 인덱싱, 공간/성능 최적화 | status='active'           |
| 비트맵 인덱스   | Oracle                    | 낮은 카디널리티, 집합 연산에 강점  | 성별, 상태, 지역                |

---

## 🔗 참고 자료

- [MySQL 8.0 Function-based Indexes](https://dev.mysql.com/doc/refman/8.0/en/create-index.html#create-index-functional-key-parts)
- [PostgreSQL Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [Oracle Bitmap Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/indexes.html#GUID-DFE8D5B6-6E9C-4E43-9A1B-0A6E2DCA8B35)
- Use the Index,
  Luke!: [Special Index Types](https://use-the-index-luke.com/sql/where-clause/special-indexes)

---

## 💡 깨달은 점

- 유니크 인덱스는 데이터 무결성과 성능 모두에 중요합니다.
- 함수 기반 인덱스와 부분 인덱스는 상황에 따라 매우 강력한 성능 최적화 수단이 될 수 있습니다.
- 비트맵 인덱스는 데이터웨어하우스 등 특수한 환경에서만 사용해야 하며, OLTP에서는 주의가 필요합니다.
- DBMS마다 지원하는 인덱스 유형과 문법이 다르니, 실무에 적용할 때 반드시 공식 문서를 확인해야 합니다.

---

## 📝 기억해두면 좋은 영어 표현

- **Unique index**: 유니크 인덱스
- **Function-based index**: 함수 기반 인덱스
- **Partial index**: 부분 인덱스
- **Bitmap index**: 비트맵 인덱스
- **Index constraint**: 인덱스 제약조건
- **Index scan**: 인덱스 스캔

---

## 🌐 영어로 질문하기

- "What is a function-based index and when should I use it?"
- "How can I create a partial index in PostgreSQL?"
- "In which scenarios is a bitmap index more efficient than a B-tree index?"
- "How do unique indexes help maintain data integrity?"

---

## 💼 도움되는 정보

- 다양한 인덱스 유형의 활용 경험은 데이터베이스 설계 및 성능 최적화 역량을 강조할 수 있는 좋은 포인트입니다.
- 실제 프로젝트에서 특수 인덱스를 적용했던 사례(예: 부분 인덱스로 쿼리 성능을 개선한 경험 등)를 준비해 두면 면접에서 강점이 됩니다.
- 지원하는 DBMS별 인덱스 지원 범위와 차이점을 이해하고 있으면 실무에서 문제 해결 능력을 높일 수 있습니다.