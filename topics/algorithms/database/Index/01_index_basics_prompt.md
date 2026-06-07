# 데이터베이스 인덱스의 기본 원리

## 📚 학습 내용 요약

데이터베이스 인덱스는 데이터베이스 성능을 향상시키는 중요한 기술로, 대용량 테이블에서 데이터를 빠르게 검색할 수 있게 해줍니다. 인덱스는 책의 색인과 유사한 개념으로, 특정
데이터의 위치를 빠르게 찾아갈 수 있는 포인터 역할을 합니다.

**핵심 개념:**

- 인덱스는 테이블의 하나 이상의 열에 대한 데이터 구조를 별도로 생성합니다.
- 인덱스는 테이블 데이터에 대한 정렬된 참조를 제공하여 검색 속도를 향상시킵니다.
- 일반적으로 B-Tree, Hash, Bitmap 등의 구조로 구현됩니다.
- 읽기 작업은 빨라지지만, 쓰기 작업에는 약간의 오버헤드가 발생합니다.
- 효율적인 인덱스 설계는 데이터베이스 성능 최적화의 핵심입니다.

## 🔍 심층 탐구

### 1. 인덱스 작동 방식

인덱스는 데이터베이스 테이블의 특정 열 값과 해당 레코드의 실제 위치를 매핑하는 자료구조입니다. 일반적인 인덱스 작동 과정은 다음과 같습니다:

1. **인덱스 생성**: 특정 열(들)에 대한 인덱스를 생성하면 DBMS는 해당 열의 값들을 정렬하고, 각 값마다 실제 테이블 행의 위치를 가리키는 포인터를 저장합니다.

2. **검색 과정**:
    - 인덱스가 없는 경우: 테이블의 모든 행을 스캔해야 함 (Full Table Scan)
    - 인덱스가 있는 경우: 인덱스 구조(B-Tree 등)를 통해 조건에 맞는 행을 빠르게 찾음

3. **유지 관리**: 테이블 데이터가 변경될 때(INSERT, UPDATE, DELETE) 인덱스도 함께 업데이트됩니다.

### 2. 주요 인덱스 종류

#### B-Tree 인덱스

- 가장 일반적인 인덱스 유형
- 균형 트리 구조로, 루트-브랜치-리프 노드로 구성
- 범위 검색에 효율적
- MySQL의 InnoDB, PostgreSQL 등에서 기본적으로 사용

#### Hash 인덱스

- 해시 함수를 사용하여 키를 버킷에 매핑
- 등호(=) 검색에 매우 효율적이지만 범위 검색에는 부적합
- MySQL의 MEMORY 테이블에서 사용 가능

#### Bitmap 인덱스

- 카디널리티가 낮은(중복이 많은) 열에 효과적
- 비트맵을 사용하여 각 고유 값의 발생을 표시
- Oracle DB에서 사용 가능

#### 전문(Full-Text) 인덱스

- 텍스트 검색에 최적화된 인덱스
- MySQL, PostgreSQL 등에서 지원

### 3. 인덱스 선택 기준

효율적인 인덱스 생성을 위한 기준:

- **열 선택**: WHERE, JOIN, ORDER BY, GROUP BY에 자주 사용되는 열
- **카디널리티**: 고유 값이 많은(카디널리티가 높은) 열이 인덱스에 적합
- **선택성**: 데이터를 좁게 필터링할 수 있는 열이 좋음
- **열 순서**: 복합 인덱스에서 가장 선택적인 열을 먼저 배치
- **인덱스 크기**: 너무 많은 인덱스는 쓰기 성능과 저장 공간에 영향을 줌

## 💻 실습 코드

### 테이블 및 샘플 데이터 생성

```sql
-- 사용자 테이블 생성
CREATE TABLE users
(
    id         INT AUTO_INCREMENT PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL,
    email      VARCHAR(100) NOT NULL,
    age        INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 샘플 데이터 삽입
INSERT INTO users (username, email, age)
VALUES ('user1', 'user1@example.com', 25),
       ('user2', 'user2@example.com', 30),
       ('user3', 'user3@example.com', 22),
       ('user4', 'user4@example.com', 28),
       ('user5', 'user5@example.com', 35);

-- 더 많은 데이터 생성 (실제 테스트를 위해)
DELIMITER
$$
CREATE PROCEDURE generate_users(IN count INT)
BEGIN
  DECLARE
i INT DEFAULT 0;
  WHILE
i < count DO
    INSERT INTO users (username, email, age) 
    VALUES (
      CONCAT('user', i + 6),
      CONCAT('user', i + 6, '@example.com'),
      FLOOR(18 + RAND() * 50)
    );
    SET
i = i + 1;
END WHILE;
END$$
DELIMITER ;

-- 10,000개 추가 데이터 생성
CALL generate_users(10000);
```

### 인덱스 생성 및 성능 테스트

```sql
-- 인덱스 없이 쿼리 실행 및 성능 측정
EXPLAIN
SELECT *
FROM users
WHERE age BETWEEN 25 AND 30;

-- age 열에 인덱스 생성
CREATE INDEX idx_users_age ON users (age);

-- 인덱스 생성 후 동일 쿼리 실행 및 성능 측정
EXPLAIN
SELECT *
FROM users
WHERE age BETWEEN 25 AND 30;

-- 복합 인덱스 생성
CREATE INDEX idx_users_age_email ON users (age, email);

-- 복합 인덱스 활용 쿼리
EXPLAIN
SELECT *
FROM users
WHERE age = 25
  AND email LIKE 'user%@example.com';

-- 인덱스 삭제
DROP INDEX idx_users_age ON users;
DROP INDEX idx_users_age_email ON users;
```

### 다양한 인덱스 타입 실험

```sql
-- MEMORY 테이블을 사용한 해시 인덱스 실험
CREATE TABLE users_memory
(
    id       INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50)  NOT NULL,
    email    VARCHAR(100) NOT NULL,
    age      INT,
    INDEX USING HASH (age)
) ENGINE=MEMORY;

-- 전문 검색 인덱스
CREATE TABLE articles
(
    id       INT AUTO_INCREMENT PRIMARY KEY,
    title    VARCHAR(200),
    content  TEXT,
    FULLTEXT INDEX ft_content (content)
);

-- 전문 검색 사용
INSERT INTO articles (title, content)
VALUES ('MySQL 인덱스', '데이터베이스 인덱스는 검색 속도를 향상시킵니다'),
       ('최적화 기법', '쿼리 최적화는 성능 향상에 필수적입니다'),
       ('B-Tree 구조', 'B-Tree는 가장 널리 사용되는 인덱스 구조입니다');

-- 전문 검색 쿼리
SELECT *
FROM articles
WHERE MATCH (content) AGAINST('인덱스' IN NATURAL LANGUAGE MODE);
```

## 📊 성능/결과 분석

### 인덱스 유무에 따른 성능 차이

10,000여 개의 데이터가 있는 상황에서 인덱스 유무에 따른 성능 차이:

| 쿼리 유형             | 인덱스 없음          | 인덱스 있음     | 성능 향상 |
|-------------------|-----------------|------------|-------|
| 단일 값 검색 (age=25)  | Full Table Scan | Index Seek | ~100배 |
| 범위 검색 (25≤age≤30) | Full Table Scan | Range Scan | ~20배  |
| 정렬 (ORDER BY age) | 파일 정렬 필요        | 인덱스 사용 정렬  | ~10배  |

*주의사항*:

- 인덱스가 많을수록 INSERT, UPDATE, DELETE 작업의 성능은 저하됨
- 대용량 데이터일수록 인덱스의 성능 향상 효과는 극대화됨
- 인덱스가 효과적으로 사용되려면 쿼리가 인덱스를 활용할 수 있도록 작성되어야 함

## 🔗 참고 자료

1. [MySQL 공식 문서: 인덱스 최적화](https://dev.mysql.com/doc/refman/8.0/en/optimization-indexes.html)
2. [데이터베이스 인덱싱 전략 - Use The Index, Luke!](https://use-the-index-luke.com/)
3. [PostgreSQL 인덱스 유형](https://www.postgresql.org/docs/current/indexes-types.html)
4. [SQL Server 인덱스 아키텍처 및 디자인 가이드](https://docs.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
5. 도서: "고성능 MySQL" (O'Reilly)

## 💡 깨달은 점

1. **인덱스는 양날의 검**: 읽기 작업은 빨라지지만 쓰기 작업은 느려질 수 있음. 데이터의 용도와 접근 패턴에 따라 적절한 인덱스 전략 수립이 중요함

2. **모든 열에 인덱스를 생성하는 것은 비효율적**: 인덱스는 공간과 유지보수 비용이 발생하므로, 꼭 필요한 열에만 생성해야 함

3. **쿼리 실행 계획 분석의 중요성**: EXPLAIN 명령어를 통해 쿼리가 인덱스를 효율적으로 사용하는지 확인해야 함

4. **정규화와 인덱스의 관계**: 잘 정규화된 스키마는 효율적인 인덱싱을 가능하게 함

5. **인덱스 커버링 쿼리의 강력함**: 인덱스만으로 쿼리를 완전히 처리할 수 있는 경우(인덱스 커버링) 성능이 극대화됨

6. **인덱스 튜닝은 지속적인 과정**: 데이터 증가와 패턴 변화에 따라 인덱스 전략도 조정해야 함
