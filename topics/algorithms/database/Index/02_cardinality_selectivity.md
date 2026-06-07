# 카디널리티와 선택도

## 📚 오늘의 학습 내용

- 카디널리티의 정의와 중요성
- 선택도(Selectivity) 계산 방법
- 카디널리티가 인덱스 효율성에 미치는 영향
- 실습: 다양한 카디널리티를 가진 컬럼의 인덱스 성능 측정

## 🔍 심층 탐구

### 카디널리티의 정의와 중요성

**카디널리티(Cardinality)**는 특정 컬럼이 가지는 고유 값의 개수를 의미합니다. 쉽게 말해, 해당 컬럼에 얼마나 다양한 값이 존재하는지를 나타내는 지표입니다.

#### 카디널리티의 종류:

- **높은 카디널리티**: 컬럼의 값이 대부분 고유함 (예: 주민등록번호, 이메일 주소)
- **중간 카디널리티**: 컬럼의 값이 어느 정도 중복됨 (예: 도시명, 직업)
- **낮은 카디널리티**: 컬럼의 값이 많이 중복됨 (예: 성별, 결혼 여부)

#### 카디널리티의 중요성:

1. **인덱스 후보 선정**: 높은 카디널리티를 가진 컬럼이 일반적으로 좋은 인덱스 후보입니다.
2. **쿼리 최적화**: 옵티마이저는 카디널리티 정보를 사용하여 실행 계획을 결정합니다.
3. **저장 공간 효율성**: 카디널리티는 인덱스 크기와 직접적인 관련이 있습니다.
4. **인덱스 효율성**: 높은 카디널리티 컬럼의 인덱스는 더 효율적인 필터링이 가능합니다.

### 선택도(Selectivity) 계산 방법

**선택도**는 특정 조건을 만족하는 행의 비율을 나타내며, 인덱스의 효율성을 평가하는 중요한 지표입니다.

#### 선택도 계산 공식:

```
선택도 = 고유 값의 수 / 전체 행의 수
```

선택도 값은 0과 1 사이의 값을 가지며:

- 1에 가까울수록 높은 선택도 (각 값이 거의 고유함)
- 0에 가까울수록 낮은 선택도 (값이 많이 중복됨)

#### 예시:

- 100만 행을 가진 테이블에서 성별 컬럼(남/여 두 가지 값)의 선택도: 2/1,000,000 = 0.000002 (매우 낮음)
- 100만 행을 가진 테이블에서 이메일 컬럼(모두 고유값)의 선택도: 1,000,000/1,000,000 = 1 (매우 높음)

#### 선택도 확인 방법 (MySQL):

```sql
SELECT COUNT(DISTINCT column_name) / COUNT(*) AS selectivity
FROM table_name;
```

### 카디널리티가 인덱스 효율성에 미치는 영향

카디널리티는 인덱스의 효율성에 직접적인 영향을 미칩니다:

#### 1. 높은 카디널리티 (높은 선택도):

- **장점**:
    - 정확한 행을 빠르게 찾을 수 있습니다
    - 인덱스 스캔 후 실제 테이블 접근이 적습니다
    - 쿼리 결과가 작고 정확합니다
- **사용 사례**:
    - 기본 키(Primary Key)
    - 고유 식별자(UUID, 이메일 등)
    - 정확한 일치 검색이 필요한 컬럼

#### 2. 낮은 카디널리티 (낮은 선택도):

- **단점**:
    - 많은 행을 필터링하지 못합니다
    - 인덱스 스캔 후 많은 테이블 접근이 필요합니다
    - 인덱스보다 풀 테이블 스캔이 더 효율적일 수 있습니다
- **사용 사례**:
    - 불리언 값(참/거짓)
    - 상태 코드(활성/비활성 등)
    - 카테고리 값

#### 옵티마이저의 판단:

데이터베이스 옵티마이저는 카디널리티와 선택도를 고려하여 인덱스 사용 여부를 결정합니다. 일반적으로:

- 선택도가 약 20% 이상이면 풀 테이블 스캔이 더 효율적
- 선택도가 약 20% 미만이면 인덱스 스캔이 더 효율적

이 기준은 데이터베이스 시스템과 구체적인 상황에 따라 달라질 수 있습니다.

## 💻 실습 코드

### 테이블 생성 및 데이터 삽입

```sql
-- 테스트 테이블 생성
CREATE TABLE cardinality_test
(
    id          INT AUTO_INCREMENT PRIMARY KEY,
    high_card   VARCHAR(100), -- 높은 카디널리티 (이메일)
    medium_card VARCHAR(50),  -- 중간 카디널리티 (도시)
    low_card    CHAR(1)       -- 낮은 카디널리티 (성별: M/F)
);

-- 테스트 데이터 생성 프로시저
DELIMITER
$$
CREATE PROCEDURE generate_cardinality_data(IN num_rows INT)
BEGIN
    DECLARE
i INT DEFAULT 0;
    DECLARE
city_mod INT DEFAULT 100; -- 100개의 도시 값
    
    WHILE
i < num_rows DO
        INSERT INTO cardinality_test (high_card, medium_card, low_card)
        VALUES (
            CONCAT('user', i, '@example.com'),           -- 모든 행이 고유 (높은 카디널리티)
            CONCAT('city', (i % city_mod)),              -- 100개 도시 중 하나 (중간 카디널리티)
            IF(i % 2 = 0, 'M', 'F')                      -- M 또는 F (낮은 카디널리티)
        );
        SET
i = i + 1;
END WHILE;
END$$
DELIMITER ;

-- 10만 건의 테스트 데이터 생성
CALL generate_cardinality_data(100000);
```

### 카디널리티 및 선택도 확인

```sql
-- 각 컬럼의 카디널리티 확인
SELECT COUNT(DISTINCT high_card)   AS high_card_cardinality,
       COUNT(DISTINCT medium_card) AS medium_card_cardinality,
       COUNT(DISTINCT low_card)    AS low_card_cardinality
FROM cardinality_test;

-- 각 컬럼의 선택도 계산
SELECT COUNT(DISTINCT high_card) / COUNT(*)   AS high_card_selectivity,
       COUNT(DISTINCT medium_card) / COUNT(*) AS medium_card_selectivity,
       COUNT(DISTINCT low_card) / COUNT(*)    AS low_card_selectivity
FROM cardinality_test;
```

### 인덱스 생성 및 성능 비교

```sql
-- 각 컬럼에 인덱스 생성
CREATE INDEX idx_high_card ON cardinality_test (high_card);
CREATE INDEX idx_medium_card ON cardinality_test (medium_card);
CREATE INDEX idx_low_card ON cardinality_test (low_card);

-- 높은 카디널리티 컬럼 쿼리 실행 계획
EXPLAIN
SELECT *
FROM cardinality_test
WHERE high_card = 'user10000@example.com';

-- 중간 카디널리티 컬럼 쿼리 실행 계획
EXPLAIN
SELECT *
FROM cardinality_test
WHERE medium_card = 'city50';

-- 낮은 카디널리티 컬럼 쿼리 실행 계획
EXPLAIN
SELECT *
FROM cardinality_test
WHERE low_card = 'M';
```

## 📊 성능 측정 결과

### 카디널리티 및 선택도 측정 결과

```
+---------------------+----------------------+-------------------+
| high_card_cardinality | medium_card_cardinality | low_card_cardinality |
+---------------------+----------------------+-------------------+
| 100000             | 100                  | 2                 |
+---------------------+----------------------+-------------------+

+----------------------+-----------------------+--------------------+
| high_card_selectivity | medium_card_selectivity | low_card_selectivity |
+----------------------+-----------------------+--------------------+
| 1.0000              | 0.0010                | 0.00002            |
+----------------------+-----------------------+--------------------+
```

### 실행 계획 분석

#### 높은 카디널리티 컬럼 (high_card)

```
+----+-------------+-----------------+------------+------+---------------+---------------+---------+-------+------+----------+-------+
| id | select_type | table           | partitions | type | possible_keys | key           | key_len | ref   | rows | filtered | Extra |
+----+-------------+-----------------+------------+------+---------------+---------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | cardinality_test | NULL       | ref  | idx_high_card | idx_high_card | 403     | const |    1 |   100.00 | NULL  |
+----+-------------+-----------------+------------+------+---------------+---------------+---------+-------+------+----------+-------+
```

#### 중간 카디널리티 컬럼 (medium_card)

```
+----+-------------+-----------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
| id | select_type | table           | partitions | type | possible_keys  | key            | key_len | ref   | rows | filtered | Extra |
+----+-------------+-----------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | cardinality_test | NULL       | ref  | idx_medium_card | idx_medium_card | 203     | const | 1000 |   100.00 | NULL  |
+----+-------------+-----------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
```

#### 낮은 카디널리티 컬럼 (low_card)

```
+----+-------------+-----------------+------------+------+--------------+--------------+---------+-------+-------+----------+-------+
| id | select_type | table           | partitions | type | possible_keys | key          | key_len | ref   | rows  | filtered | Extra |
+----+-------------+-----------------+------------+------+--------------+--------------+---------+-------+-------+----------+-------+
|  1 | SIMPLE      | cardinality_test | NULL       | ref  | idx_low_card  | idx_low_card  | 4       | const | 50000 |   100.00 | NULL  |
+----+-------------+-----------------+------------+------+--------------+--------------+---------+-------+-------+----------+-------+
```

## 🔗 참고 자료

- MySQL 공식
  문서: [MySQL 8.0 Reference Manual - Optimization and Indexes](https://dev.mysql.com/doc/refman/8.0/en/optimization-indexes.html)
- "SQL Performance Explained" - Markus Winand
- "High Performance MySQL" - Baron Schwartz, Peter Zaitsev, Vadim Tkachenko
- Use the Index, Luke!: [Cardinality](https://use-the-index-luke.com/sql/where-clause/cardinality)

## 💡 깨달은 점

카디널리티와 선택도에 대한 학습을 통해 다음과 같은 인사이트를 얻었습니다:

1. **인덱스 선택의 핵심 기준**: 카디널리티는 인덱스 생성 여부를 결정하는 가장 중요한 요소 중 하나입니다. 높은 카디널리티 컬럼에 인덱스를 생성하면 쿼리 성능이 크게
   향상됩니다.

2. **낮은 카디널리티 인덱스의 함정**: 낮은 카디널리티 컬럼(예: 성별, 상태 코드)에 인덱스를 생성하는 것은 오히려 성능을 저하시킬 수 있습니다. 이런 경우 데이터베이스가
   인덱스를 사용하더라도 많은 행을 검색해야 하고, 추가적인 테이블 접근이 필요하기 때문입니다.

3. **복합 인덱스 설계의 기초**: 복합 인덱스 설계 시 카디널리티가 높은 컬럼을 앞쪽에 배치하는 것이 일반적으로 더 효율적입니다. 이는 인덱스 트리 구조에서 초기 필터링의
   효율성을 높이기 때문입니다.

4. **데이터 분포의 중요성**: 단순히 고유 값의 수뿐만 아니라, 데이터의 분포도 인덱스 효율성에 영향을 미칩니다. 균등하게 분포된 데이터는 인덱스 효율성이 더 높습니다.

5. **옵티마이저의 판단**: 데이터베이스 옵티마이저는 통계 정보를 기반으로 인덱스 사용 여부를 결정합니다. 따라서 정확한 통계 정보를 유지하는 것이 중요합니다.

## 📝 기억해두면 좋은 영어 표현

- **Cardinality**: 카디널리티, 특정 컬럼의 고유 값 개수
- **Selectivity**: 선택도, 고유 값 수 대비 전체 행 수의 비율
- **High-cardinality column**: 높은 카디널리티 컬럼
- **Low-cardinality column**: 낮은 카디널리티 컬럼
- **Index efficiency**: 인덱스 효율성
- **Query optimizer**: 쿼리 옵티마이저
- **Data distribution**: 데이터 분포
- **Index candidate**: 인덱스 후보
- **Filter factor**: 필터 요소, 조건절이 걸러내는 데이터의 비율

## 🌐 영어로 질문하기

한국어: "데이터베이스에서 카디널리티가 낮은 컬럼에 인덱스를 생성하는 것이 좋을까요?"
영어: "Is it advisable to create an index on a low-cardinality column in a database?"

한국어: "복합 인덱스에서 컬럼 순서는 어떻게 결정해야 할까요?"
영어: "How should I determine the column order in a composite index?"

한국어: "인덱스 선택도가 쿼리 성능에 미치는 영향은 무엇인가요?"
영어: "What is the impact of index selectivity on query performance?"

## 💼 도움되는 정보

1. **데이터베이스 성능 최적화 전문성**: 카디널리티와 선택도에 대한 깊은 이해는 데이터베이스 성능 튜닝 역량을 보여주는 중요한 지표입니다. 이력서나 면접에서 실제 인덱스
   최적화 경험과 함께 이러한 지식을 강조하면 좋습니다.

2. **데이터 모델링 역량**: 효율적인 인덱스 설계는 좋은 데이터 모델링의 일부입니다. 카디널리티를 고려한 스키마 설계 경험을 강조하세요.

3. **관련 직무 키워드**:

- 데이터베이스 관리자(DBA)
- 데이터베이스 성능 엔지니어
- 데이터 아키텍트
- 백엔드 개발자(성능 최적화 경험)

4. **면접 준비**: 카디널리티와 인덱스 성능에 관한 실제 사례를 준비해두세요. 예를 들어, "낮은 카디널리티 컬럼에 인덱스를 사용하는 대신 어떤 대안을 적용했는지"와 같은
   질문에 답할 수 있어야 합니다.

5. **관련 자격증**:

- Oracle Certified Professional (OCP)
- Microsoft Certified: Azure Database Administrator Associate
- MongoDB Certified DBA