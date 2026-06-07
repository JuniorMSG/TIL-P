<!-- TOC -->
* [⏱️ 시간 복잡도 (Time Complexity)](#-시간-복잡도-time-complexity)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. 🔄 복잡도 기초 (Complexity Basics)](#1--복잡도-기초-complexity-basics)
    * [2. 📊 빅-O 표기법 (Big-O Notation)](#2--빅-o-표기법-big-o-notation)
    * [3. 📈 알고리즘 복잡도 분석 (Algorithm Complexity Analysis)](#3--알고리즘-복잡도-분석-algorithm-complexity-analysis)
  * [디렉토리 구조](#디렉토리-구조)
  * [복잡도 맵](#복잡도-맵)
<!-- TOC -->

# ⏱️ 시간 복잡도 (Time Complexity)

## 학습 목표

* 알고리즘 복잡도 분석의 기본 개념과 용어 이해
* 빅-O 표기법을 사용하여 알고리즘의 시간 및 공간 복잡도 분석 능력 습득
* 다양한 알고리즘의 복잡도를 비교 분석하고 최적의 알고리즘 선택 능력 개발
* 실제 문제 해결 시 복잡도를 고려한 효율적인 알고리즘 설계 능력 향상
* 복잡도 간의 상호 관계 및 트레이드오프에 대한 이해 심화

## 🧭 네비게이션

### 1. 🔄 복잡도 기초 (Complexity Basics)

* **[복잡도 기초 개념](/compute_science/algorithm_analysis/complexity/complexity_basics.md)**
    * 알고리즘 효율성 측정의 필요성
    * 시간 복잡도와 공간 복잡도의 개념
    * 최선, 평균, 최악의 경우 분석
    * 점근적 분석의 의미와 중요성

* **[복잡도 클래스](/compute_science/algorithm_analysis/complexity/complexity_classes.md)**
    * 상수 시간 (O(1))
    * 로그 시간 (O(log n))
    * 선형 시간 (O(n))
    * 준선형 시간 (O(n log n))
    * 다항 시간 (O(n^k))
    * 지수 시간 (O(2^n))
    * 각 복잡도 클래스의 특징과 예시

### 2. 📊 빅-O 표기법 (Big-O Notation)

* **[빅-O 표기법 소개](/compute_science/algorithm_analysis/complexity/big_o_intro.md)**
    * 빅-O 표기법의 정의와 의미
    * 빅-O, 빅-오메가(Ω), 빅-세타(Θ)의 차이
    * 점근적 상한과 하한의 개념
    * 빅-O 표기법의 수학적 기초

* **[빅-O 계산 방법](/compute_science/algorithm_analysis/complexity/big_o_calculation.md)**
    * 기본 연산 횟수 계산
    * 반복문과 재귀 함수의 시간 복잡도
    * 중첩 루프와 다중 입력의 복잡도
    * 빅-O 표기법의 간소화 규칙

* **[로그 복잡도 심화](/compute_science/algorithm_analysis/complexity/logarithmic_complexity.md)**
    * 로그 복잡도의 특성
    * 이진 검색과 분할 정복의 복잡도
    * 로그 복잡도의 실제 성능 이점
    * 다양한 로그 기반 복잡도 사례

### 3. 📈 알고리즘 복잡도 분석 (Algorithm Complexity Analysis)

* **[정렬 알고리즘 복잡도](/compute_science/algorithm_analysis/complexity/sorting_complexity.md)**
    * 주요 정렬 알고리즘의 시간 및 공간 복잡도 비교
    * 최선, 평균, 최악 케이스 분석
    * 정렬 알고리즘의 하한(lower bound) 증명
    * 실제 성능에 영향을 미치는 요소

* **[자료구조별 연산 복잡도](/compute_science/algorithm_analysis/complexity/data_structure_complexity.md)**
    * 배열, 연결 리스트, 스택, 큐의 복잡도
    * 트리 구조(이진 검색 트리, 힙 등)의 복잡도
    * 해시 테이블과 그래프 구조의 복잡도
    * 자료구조 선택 시 복잡도 고려사항

* **[고급 복잡도 분석](/compute_science/algorithm_analysis/complexity/advanced_complexity.md)**
    * 마스터 정리(Master Theorem)
    * 분할 상환 분석(Amortized Analysis)
    * NP-완전(NP-Complete) 문제와 복잡도
    * 평균 케이스 분석과 확률적 접근법

## 디렉토리 구조

```
complexity/
├── README.md                         # 복잡도 개요 및 네비게이션
│
├── complexity_basics.md              # 복잡도 기초 개념
├── complexity_classes.md             # 복잡도 클래스
│
├── big_o_intro.md                    # 빅-O 표기법 소개
├── big_o_calculation.md              # 빅-O 계산 방법
├── logarithmic_complexity.md         # 로그 복잡도 심화
│
├── sorting_complexity.md             # 정렬 알고리즘 복잡도
├── data_structure_complexity.md      # 자료구조별 연산 복잡도
└── advanced_complexity.md            # 고급 복잡도 분석
```

## 복잡도 맵

```mermaid
graph TD
    A[Time Complexity] --> B[Complexity Basics]
    A --> C[Big-O Notation]
    A --> D[Algorithm Complexity Analysis]
    
    B --> B1[기초 개념<br>complexity_basics.md]
    B --> B2[복잡도 클래스<br>complexity_classes.md]
    
    C --> C1[빅-O 소개<br>big_o_intro.md]
    C --> C2[빅-O 계산<br>big_o_calculation.md]
    C --> C3[로그 복잡도<br>logarithmic_complexity.md]
    
    D --> D1[정렬 알고리즘<br>sorting_complexity.md]
    D --> D2[자료구조별 복잡도<br>data_structure_complexity.md]
    D --> D3[고급 복잡도<br>advanced_complexity.md]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D focus;
```