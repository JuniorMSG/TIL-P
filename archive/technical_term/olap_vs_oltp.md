<!-- TOC -->
  * [OLTP (Online Transaction Processing) vs. OLAP (Online Analytical Processing)](#oltp-online-transaction-processing-vs-olap-online-analytical-processing)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 비교 (In-depth Comparison)](#-심층-비교-in-depth-comparison)
    * [🔗 관계 및 데이터 흐름 (Relationship & Data Flow)](#-관계-및-데이터-흐름-relationship--data-flow)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보-)
<!-- TOC -->

## OLTP (Online Transaction Processing) vs. OLAP (Online Analytical Processing)
데이터베이스 시스템을 사용하는 목적과 방식에 따라 구분하는 중요한 개념

### 📚 요약 (Summary)

* **OLTP (Online Transaction Processing):** **온라인 트랜잭션 처리** 시스템입니다. 주로 **실시간으로 발생하는 거래(Transaction) 데이터를 빠르게 처리하고 저장**하는 데 중점을 둡니다. 데이터의 **정확성, 일관성, 빠른 처리 속도**가 중요합니다. (예: 은행 입출금, 주문 처리, 예약 시스템)
* **OLAP (Online Analytical Processing):** **온라인 분석 처리** 시스템입니다. 주로 **대량의 과거 데이터를 다차원적으로 분석하여 비즈니스 인사이트를 얻고 의사결정을 지원**하는 데 중점을 둡니다. **복잡한 쿼리 처리 능력, 다양한 관점에서의 분석**이 중요합니다. (예: 매출 분석, 고객 행동 분석, 재고 분석)

간단히 말해, **OLTP는 비즈니스를 운영(Run the business)**하는 데 사용되고, **OLAP는 비즈니스를 분석(Analyze the business)**하는 데 사용됩니다.

### 🔍 심층 비교 (In-depth Comparison)

| 구분                     | OLTP (Online Transaction Processing)       | OLAP (Online Analytical Processing)                        |
|:-----------------------|:-------------------------------------------|:-----------------------------------------------------------|
| **주요 목적**              | 실시간 거래 처리, 데이터 입력/수정/삭제                    | 데이터 분석, 보고서 작성, 의사결정 지원                                    |
| **데이터 원천**             | 현재 운영 데이터 (Current, Operational Data)      | 과거 데이터, 집계된 데이터 (Historical, Aggregated Data)              |
| **주요 작업 (Operations)** | 짧고 빠른 원자적 트랜잭션 (INSERT, UPDATE, DELETE)    | 복잡하고 긴 쿼리 (SELECT 위주, 집계 함수 - SUM, AVG, COUNT)             |
| **데이터 모델**             | 정규화된(Normalized) 관계형 모델 (주로 3NF)           | 비정규화된(Denormalized) 다차원 모델 (Star Schema, Snowflake Schema) |
| **성능 초점**              | 트랜잭션 처리 속도 (Throughput), 동시성 (Concurrency) | 쿼리 응답 속도 (Query Response Time)                             |
| **사용자**                | 최종 사용자, 고객, 점원, 운영 담당자                     | 데이터 분석가, 경영진, 마케팅 담당자                                      |
| **데이터베이스 설계 우선순위**     | 데이터 무결성, 중복 최소화, 빠른 쓰기/업데이트                | 읽기 성능 최적화, 분석 용이성, 빠른 쿼리 응답                                |
| **데이터 양 (단위 작업)**      | 적은 양의 데이터 처리 (수십 ~ 수백 건)                   | 대량의 데이터 처리 (수백만 ~ 수십억 건)                                   |
| **업데이트 빈도**            | 매우 빈번함 (실시간)                               | 상대적으로 낮음 (주기적 배치 업데이트 - ETL)                               |
| **대표적인 예시**            | 은행 시스템, 온라인 쇼핑몰 주문 시스템, 항공권 예약 시스템         | 데이터 웨어하우스(DW), 데이터 마트(DM), BI(Business Intelligence) 도구    |

### 🔗 관계 및 데이터 흐름 (Relationship & Data Flow)

일반적으로 OLTP 시스템과 OLAP 시스템은 분리되어 운영됩니다.

1. **OLTP 시스템**에서 비즈니스 운영 중에 발생하는 거래 데이터가 실시간으로 생성되고 저장됩니다. (예: 고객 주문 정보가 주문 DB에 저장됨)
2. 주기적으로(예: 매일 밤) **ETL (Extract, Transform, Load)** 프로세스를 통해 OLTP 데이터베이스에서 데이터를 **추출(Extract)**합니다.
3. 추출된 데이터를 분석에 적합한 형태로 **변환(Transform)**합니다. (예: 필요한 데이터만 선택, 정제, 계산, 비정규화 등)
4. 변환된 데이터를 **OLAP 시스템**(주로 데이터 웨어하우스)에 **적재(Load)**합니다.
5. 사용자는 OLAP 시스템에 접속하여 BI 도구나 직접 쿼리를 통해 데이터를 분석하고 인사이트를 얻습니다.

이렇게 분리하는 이유는 다음과 같습니다.

* **성능 영향 방지:** OLAP의 복잡하고 무거운 분석 쿼리가 실시간 거래 처리가 중요한 OLTP 시스템의 성능에 영향을 주는 것을 막기 위함입니다.
* **데이터 모델 최적화:** 각 목적(트랜잭션 처리 vs. 분석)에 맞는 최적화된 데이터 모델(정규화 vs. 비정규화/다차원)을 사용하기 위함입니다.
* **데이터 통합:** 여러 OLTP 시스템의 데이터를 통합하여 전사적인 분석을 가능하게 하기 위함입니다.

### 💡 깨달은 점 (Insights)

OLTP와 OLAP는 상호 보완적인 관계입니다. OLTP는 비즈니스의 현재 상태를 기록하고 운영하는 데 필수적이며, OLAP는 OLTP에서 생성된 데이터를 기반으로 과거의 성과를 분석하고 미래를 예측하여 더 나은 비즈니스 결정을 내리도록 돕습니다.

백엔드 개발자로서 주로 OLTP 시스템 설계 및 개발에 더 많이 관여하게 될 가능성이 높습니다. 이때 데이터 무결성, 정규화, 트랜잭션 관리, 동시성 제어 등을 중요하게 고려해야 합니다. 하지만 데이터가 어떻게 활용되는지 이해하기 위해 OLAP의 기본 개념과 데이터 웨어하우징, ETL 프로세스에 대한 이해도 갖추고 있으면 시스템 전체를 보는 시야를 넓히는 데 도움이 됩니다. 특히 데이터 팀과 협업할 때 유용합니다.

---

### 기억해두면 좋은 영어 표현

* **OLTP (Online Transaction Processing):** 온라인 트랜잭션 처리
* **OLAP (Online Analytical Processing):** 온라인 분석 처리
* **Transaction:** 거래, 트랜잭션
* **Analysis / Analytics:** 분석
* **Normalization:** 정규화
* **Denormalization:** 비정규화 (반정규화)
* **Relational Model:** 관계형 모델
* **Dimensional Model:** 다차원 모델
* **Star Schema / Snowflake Schema:** 스타 스키마 / 눈꽃 스키마 (OLAP 데이터 모델링 기법)
* **Data Warehouse (DW):** 데이터 웨어하우스
* **Data Mart (DM):** 데이터 마트
* **ETL (Extract, Transform, Load):** 추출, 변환, 적재
* **Business Intelligence (BI):** 비즈니스 인텔리전스
* **Concurrency:** 동시성
* **Throughput:** 처리량
* **Data Integrity:** 데이터 무결성
* **Query Response Time:** 쿼리 응답 시간

### 영어로 질문한다면?

* "What is the difference between OLTP and OLAP?"
* "Can you compare OLTP and OLAP systems?"
* "What are the main characteristics of OLTP databases?"
* "What are the main characteristics of OLAP systems?"
* "How do OLTP and OLAP systems typically interact (e.g., via ETL)?"
* "When would you use an OLTP system versus an OLAP system?"

### 도움될 만한 정보 

* **데이터베이스 설계 역량:** OLTP 시스템 설계 경험은 백엔드 개발자의 핵심 역량 중 하나입니다. 특히 관계형 데이터베이스 모델링, 정규화, 인덱싱, 쿼리 튜닝 경험은 중요하게 평가됩니다.
* **시스템 아키텍처 이해:** OLTP와 OLAP의 차이를 이해하는 것은 데이터 중심 애플리케이션의 전체 아키텍처를 이해하는 데 도움이 됩니다. 이는 시스템 설계 역량을 보여주는 좋은 지표가 될 수 있습니다.
* **데이터 관련 직무:** 만약 데이터 엔지니어링이나 분석 관련 직무에 관심이 있다면, OLAP, 데이터 웨어하우징, ETL, BI 도구에 대한 깊이 있는 이해와 경험이 필수적입니다.
* **면접 준비:** 면접에서 OLTP/OLAP의 차이, 각각의 설계 원칙, 사용 사례 등에 대한 질문이 나올 수 있습니다. 자신의 경험(주로 OLTP 설계 경험)과 연결하여 설명할 수 있도록 준비하면 좋습니다.