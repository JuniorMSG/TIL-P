<!-- TOC -->
  * [RDBMS (Relational Database Management System)](#rdbms-relational-database-management-system)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. 핵심 개념 (Core Concepts)](#1-핵심-개념-core-concepts)
      * [2. 관계형 모델 (Relational Model)](#2-관계형-모델-relational-model)
      * [3. 주요 특징 (Key Characteristics)](#3-주요-특징-key-characteristics)
      * [4. 장점 (Pros)](#4-장점-pros)
      * [5. 단점 (Cons)](#5-단점-cons)
    * [💡 대표적인 RDBMS (Examples)](#-대표적인-rdbms-examples)
    * [🆚 RDBMS vs. NoSQL](#-rdbms-vs-nosql)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## RDBMS (Relational Database Management System)
현대 소프트웨어 개발, 특히 백엔드 시스템에서 데이터를 저장하고 관리하는 가장 보편적인 방법 중 하나입니다.

### 📚 요약 (Summary)

**RDBMS**는 **관계형 모델(Relational Model)**에 기반하여 데이터를 **테이블(Table)** 형태로 구성하고, 이 테이블들 간의 **관계(Relationship)**를 이용하여 데이터를 저장, 관리, 검색하는 **데이터베이스 관리 시스템(DBMS)**입니다. 데이터는 미리 정의된 구조(스키마)에 따라 행(Row)과 열(Column)으로 이루어진 테이블에 저장됩니다. **SQL(Structured Query Language)**이라는 표준 질의 언어를 사용하여 데이터를 조작하고 관리합니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. 핵심 개념 (Core Concepts)

*   **테이블 (Table):** 데이터를 저장하는 기본 단위로, 관계(Relation)라고도 불립니다. 행과 열의 2차원 구조를 가집니다. (예: `users` 테이블, `products` 테이블)
*   **행 (Row):** 테이블의 각 레코드(Record) 또는 튜플(Tuple)을 나타냅니다. 테이블 내에서 고유한 데이터 항목 하나를 의미합니다. (예: 특정 사용자 정보 한 줄)
*   **열 (Column):** 테이블의 속성(Attribute) 또는 필드(Field)를 나타냅니다. 특정 데이터 타입(정수, 문자열, 날짜 등)을 가지며, 해당 열에 저장될 데이터의 종류를 정의합니다. (예: `user_id`, `username`, `email` 열)
*   **기본 키 (Primary Key, PK):** 테이블 내의 각 행을 고유하게 식별할 수 있는 하나 이상의 열(들)입니다. 중복될 수 없으며 NULL 값을 가질 수 없습니다 (개체 무결성).
*   **외래 키 (Foreign Key, FK):** 한 테이블의 열이 다른 테이블의 기본 키를 참조하는 것을 말합니다. 테이블 간의 관계를 설정하고 데이터의 일관성(참조 무결성)을 유지하는 데 사용됩니다.
*   **관계 (Relationship):** 테이블 간의 논리적인 연결을 의미합니다. 외래 키를 통해 구현되며, 주로 일대일(1:1), 일대다(1:N), 다대다(M:N) 관계가 있습니다.
*   **스키마 (Schema):** 데이터베이스의 구조, 즉 테이블, 열, 데이터 타입, 제약 조건(Constraints) 등에 대한 명세를 의미합니다. 데이터가 저장되기 전에 스키마가 정의되어야 합니다.
*   **SQL (Structured Query Language):** RDBMS에서 데이터를 정의(DDL: `CREATE`, `ALTER`, `DROP`), 조작(DML: `SELECT`, `INSERT`, `UPDATE`, `DELETE`), 제어(DCL: `GRANT`, `REVOKE`)하기 위해 사용하는 표준 언어입니다.

#### 2. 관계형 모델 (Relational Model)

1970년 E. F. Codd 박사가 제안한 모델로, 데이터를 논리적인 구조인 테이블로 표현하고 테이블 간의 관계를 통해 데이터를 연결하는 방식입니다. 수학의 집합 이론과 관계 대수에 기반을 두고 있습니다. 이 모델의 핵심은 데이터의 중복을 최소화하고(정규화), 데이터의 무결성을 보장하는 것입니다.

#### 3. 주요 특징 (Key Characteristics)

*   **데이터 무결성 (Data Integrity):** 다양한 제약 조건(기본 키, 외래 키, 고유(Unique) 제약, Not Null, Check 제약 등)을 통해 데이터의 정확성, 일관성, 유효성을 보장합니다.
    *   **개체 무결성 (Entity Integrity):** 기본 키는 NULL이거나 중복될 수 없습니다.
    *   **참조 무결성 (Referential Integrity):** 외래 키 값은 참조하는 테이블의 기본 키 값이거나 NULL이어야 합니다.
    *   **도메인 무결성 (Domain Integrity):** 열에 정의된 데이터 타입과 제약 조건에 맞는 값만 저장될 수 있습니다.
*   **구조화된 데이터 (Structured Data):** 데이터가 미리 정의된 엄격한 스키마(테이블 구조)에 따라 저장됩니다.
*   **SQL 사용:** 데이터 관리를 위한 강력하고 표준화된 언어인 SQL을 사용합니다.
*   **트랜잭션 관리 (ACID 속성):** 데이터베이스 작업을 논리적인 단위인 트랜잭션으로 묶어 처리하며, **ACID**(원자성, 일관성, 고립성, 지속성) 속성을 보장하여 데이터 변경의 안정성과 신뢰성을 높입니다.
    *   **원자성 (Atomicity):** 트랜잭션의 모든 작업이 성공하거나 모두 실패해야 합니다.
    *   **일관성 (Consistency):** 트랜잭션이 성공적으로 완료되면 데이터베이스는 항상 일관된 상태를 유지해야 합니다.
    *   **고립성 (Isolation):** 여러 트랜잭션이 동시에 실행될 때 서로 영향을 주지 않아야 합니다. (마치 순차적으로 실행되는 것처럼 보여야 함)
    *   **지속성 (Durability):** 성공적으로 완료된 트랜잭션의 결과는 시스템 장애가 발생하더라도 영구적으로 저장되어야 합니다.
*   **정규화 (Normalization):** 데이터 중복을 최소화하고 데이터 구조를 개선하기 위한 설계 과정입니다.

#### 4. 장점 (Pros)

*   데이터의 일관성과 무결성을 강력하게 보장합니다.
*   명확하고 이해하기 쉬운 구조를 가집니다.
*   표준 SQL을 사용하여 데이터를 쉽게 쿼리하고 조작할 수 있습니다.
*   ACID 트랜잭션을 지원하여 안정적인 데이터 처리가 가능합니다.
*   수십 년간 발전해 온 성숙한 기술이며, 관련 자료와 커뮤니티 지원이 풍부합니다.

#### 5. 단점 (Cons)

*   미리 정의된 스키마로 인해 데이터 구조 변경이 상대적으로 유연하지 못합니다. (Schema-on-write)
*   대규모 분산 환경에서의 수평적 확장(Scale-out)이 NoSQL 데이터베이스에 비해 복잡하고 어려울 수 있습니다.
*   비정형 또는 반정형 데이터(JSON, XML, 로그 데이터 등)를 저장하고 처리하는 데 비효율적일 수 있습니다.
*   복잡한 관계(많은 JOIN 연산)는 성능 저하를 유발할 수 있습니다.

### 💡 대표적인 RDBMS (Examples)

*   **MySQL:** 가장 널리 사용되는 오픈 소스 RDBMS 중 하나입니다. 웹 애플리케이션 백엔드로 많이 사용됩니다.
*   **PostgreSQL:** 기능이 풍부하고 확장성이 뛰어난 오픈 소스 RDBMS입니다. 복잡한 쿼리와 데이터 타입을 잘 지원합니다.
*   **Oracle Database:** 대규모 기업 환경에서 많이 사용되는 상용 RDBMS입니다. 강력한 기능과 안정성을 제공합니다.
*   **Microsoft SQL Server:** Microsoft 환경에서 주로 사용되는 상용 RDBMS입니다.
*   **SQLite:** 서버 없이 파일 기반으로 동작하는 경량 RDBMS입니다. 모바일 앱이나 임베디드 시스템, 간단한 데스크톱 앱에서 많이 사용됩니다.

### 🆚 RDBMS vs. NoSQL

RDBMS는 정형 데이터를 다루고 데이터 일관성이 매우 중요할 때 강력한 성능을 발휘합니다. 반면, NoSQL 데이터베이스는 비정형/반정형 데이터를 유연하게 처리하고 대규모 분산 환경에서의 확장성이 중요할 때 주로 사용됩니다. 최근에는 두 가지를 함께 사용하는 폴리글랏 퍼시스턴스(Polyglot Persistence) 접근 방식도 많이 사용됩니다.

---

### 기억해두면 좋은 영어 표현

*   **RDBMS (Relational Database Management System):** 관계형 데이터베이스 관리 시스템
*   **Relational Model:** 관계형 모델
*   **Table / Relation:** 테이블 / 릴레이션
*   **Row / Record / Tuple:** 행 / 레코드 / 튜플
*   **Column / Attribute / Field:** 열 / 속성 / 필드
*   **Primary Key (PK):** 기본 키
*   **Foreign Key (FK):** 외래 키
*   **Relationship:** 관계
*   **Schema:** 스키마
*   **SQL (Structured Query Language):** 구조화된 질의 언어
*   **Data Integrity:** 데이터 무결성 (Entity, Referential, Domain Integrity)
*   **Constraints:** 제약 조건
*   **Transaction:** 트랜잭션
*   **ACID Properties:** ACID 속성 (Atomicity, Consistency, Isolation, Durability)
*   **Normalization:** 정규화
*   **Structured Data:** 정형 데이터
*   **Scale-up:** 수직적 확장 (서버 성능 향상)
*   **Scale-out:** 수평적 확장 (서버 대수 증가)

### 영어로 질문한다면?

*   "What is an RDBMS?"
*   "Can you explain the core concepts of the relational model (tables, rows, columns, keys)?"
*   "What are the main characteristics of RDBMS?"
*   "What does ACID stand for in the context of databases?"
*   "What are the advantages and disadvantages of using RDBMS?"
*   "Could you give some examples of popular RDBMS?"
*   "How does RDBMS differ from NoSQL databases?"

### 도움될 만한 정보

*   **백엔드 개발의 기본:** 대부분의 백엔드 시스템은 데이터를 저장하기 위해 데이터베이스를 사용하며, RDBMS는 가장 기본적이고 널리 사용되는 선택지입니다. 따라서 RDBMS에 대한 깊은 이해는 백엔드 개발자에게 필수적입니다.
*   **데이터 모델링 능력:** 비즈니스 요구사항을 분석하여 효율적이고 확장 가능한 데이터베이스 스키마(테이블 구조, 관계, 제약 조건 등)를 설계하는 능력은 매우 중요합니다. 정규화 개념을 이해하고 적용할 수 있어야 합니다.
*   **SQL 활용 능력:** ORM을 사용하더라도 복잡한 데이터 조회나 성능 최적화를 위해서는 SQL을 직접 작성하고 이해할 수 있어야 합니다. 효율적인 SQL 쿼리 작성 능력은 개발 생산성과 애플리케이션 성능에 직접적인 영향을 미칩니다.
*   **데이터베이스 선택:** 프로젝트의 특성(데이터의 구조, 양, 일관성 요구 수준, 확장성 요구 등)에 맞는 적절한 데이터베이스(RDBMS 또는 NoSQL)를 선택하고 그 이유를 설명할 수 있는 능력도 중요합니다.