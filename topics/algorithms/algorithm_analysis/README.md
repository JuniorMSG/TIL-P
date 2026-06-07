<!-- TOC -->
* [🔍 알고리즘 분석 (Algorithm Analysis)](#-알고리즘-분석-algorithm-analysis)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. ⏱️ 복잡도 (Complexity)](#1--복잡도-complexity)
    * [2. 📚 자료구조 (Data Structures)](#2--자료구조-data-structures)
    * [3. 🔍 알고리즘 (Algorithms)](#3--알고리즘-algorithms)
  * [디렉토리 구조](#디렉토리-구조)
  * [알고리즘 분석 맵](#알고리즘-분석-맵)
<!-- TOC -->

# 🔍 알고리즘 분석 (Algorithm Analysis)

## 학습 목표

* 알고리즘과 자료구조의 핵심 개념과 원리 이해
* 시간 및 공간 복잡도 분석 능력 습득과 효율적인 알고리즘 설계 역량 강화
* 다양한 알고리즘 패러다임과 자료구조의 특성 파악 및 적절한 선택 능력 개발
* 실제 문제 해결에 알고리즘과 자료구조를 효과적으로 적용하는 능력 향상
* 코딩 테스트와 기술 면접에 대비한 알고리즘적 사고력 개발

## 🧭 네비게이션

### 1. ⏱️ 복잡도 (Complexity)

* **[복잡도 기초 개념](/compute_science/algorithm_analysis/complexity/complexity_basics.md)**
    * 알고리즘 효율성 측정의 필요성
    * 시간 복잡도와 공간 복잡도의 개념
    * 최선, 평균, 최악의 경우 분석

* **[빅-O 표기법](/compute_science/algorithm_analysis/complexity/big_o_intro.md)**
    * 빅-O 표기법의 정의와 의미
    * 빅-O, 빅-오메가(Ω), 빅-세타(Θ)의 차이
    * 다양한 복잡도 클래스와 예시

* **[알고리즘 복잡도 분석](/compute_science/algorithm_analysis/complexity/sorting_complexity.md)**
    * 주요 정렬 알고리즘의 복잡도 비교
    * 자료구조별 연산 복잡도
    * 고급 복잡도 분석 기법

### 2. 📚 자료구조 (Data Structures)

* **[기본 자료구조](/compute_science/algorithm_analysis/data_structure/01_array.md)**
    * 배열과 연결 리스트
    * 스택과 큐
    * 기본 자료구조의 구현과 활용

* **[트리와 그래프](/compute_science/algorithm_analysis/data_structure/05_tree.md)**
    * 트리의 기본 개념과 구현
    * 이진 검색 트리와 균형 트리
    * 그래프 표현 및 순회 알고리즘

* **[고급 자료구조](/compute_science/algorithm_analysis/data_structure/10_trie.md)**
    * 해시 테이블과 집합
    * 트라이와 세그먼트 트리
    * 특수 목적 자료구조

### 3. 🔍 알고리즘 (Algorithms)

* **[정렬과 검색](/compute_science/algorithm_analysis/algorithms/sorting/basic_sorting.md)**
    * 기본 및 고급 정렬 알고리즘
    * 선형 및 이진 검색
    * 정렬 알고리즘의 최적화

* **[그래프 알고리즘](/compute_science/algorithm_analysis/algorithms/graph/traversal.md)**
    * 그래프 순회(DFS, BFS)
    * 최단 경로 알고리즘
    * 최소 신장 트리와 네트워크 흐름

* **[알고리즘 패러다임](/compute_science/algorithm_analysis/algorithms/divide_conquer/basics.md)**
    * 분할 정복
    * 탐욕 알고리즘
    * 동적 프로그래밍
    * 기하 및 수학 알고리즘

## 디렉토리 구조

```
algorithm_analysis/
├── README.md                    # 알고리즘 분석 개요 및 네비게이션
│
├── complexity/                  # 복잡도 관련 내용
│   ├── README.md                # 복잡도 개요 및 목차
│   ├── complexity_basics.md     # 복잡도 기초 개념
│   ├── big_o_intro.md           # 빅-O 표기법 소개
│   ├── big_o_calculation.md     # 빅-O 계산 방법
│   └── ...                      # 기타 복잡도 관련 문서
│
├── data_structure/              # 자료구조 관련 내용
│   ├── README.md                # 자료구조 개요 및 목차
│   ├── 01_array.md              # 배열
│   ├── 02_linked_list.md        # 연결 리스트
│   ├── 03_stack.md              # 스택
│   └── ...                      # 기타 자료구조 관련 문서
│
└── algorithms/                  # 알고리즘 관련 내용
    ├── README.md                # 알고리즘 개요 및 목차
    ├── sorting/                 # 정렬 알고리즘
    ├── searching/               # 검색 알고리즘
    ├── graph/                   # 그래프 알고리즘
    └── ...                      # 기타 알고리즘 관련 디렉토리
```

## 알고리즘 분석 맵

```mermaid
graph TD
    A[Algorithm Analysis] --> B[Complexity]
    A --> C[Data Structures]
    A --> D[Algorithms]
    
    B --> B1[복잡도 기초<br>complexity_basics.md]
    B --> B2[빅-O 표기법<br>big_o_intro.md]
    B --> B3[알고리즘 복잡도 분석<br>sorting_complexity.md]
    
    C --> C1[기본 자료구조<br>01_array.md ...]
    C --> C2[트리와 그래프<br>05_tree.md ...]
    C --> C3[고급 자료구조<br>10_trie.md ...]
    
    D --> D1[정렬과 검색<br>sorting/, searching/]
    D --> D2[그래프 알고리즘<br>graph/]
    D --> D3[알고리즘 패러다임<br>divide_conquer/, greedy/]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D focus;
``` 