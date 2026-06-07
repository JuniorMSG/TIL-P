<!-- TOC -->

* [📚 자료구조 (Data Structures)](#-자료구조-data-structures)
    * [학습 목표](#학습-목표)
    * [🧭 네비게이션](#-네비게이션)
        * [1. 📋 기본 자료구조 (Basic Data Structures)](#1--기본-자료구조-basic-data-structures)
        * [2. 🌳 트리 자료구조 (Tree Structures)](#2--트리-자료구조-tree-structures)
        * [3. 📊 해시 테이블과 집합 (Hash Tables and Sets)](#3--해시-테이블과-집합-hash-tables-and-sets)
        * [4. 📈 그래프 자료구조 (Graph Structures)](#4--그래프-자료구조-graph-structures)
        * [5. 🔍 고급 자료구조 (Advanced Data Structures)](#5--고급-자료구조-advanced-data-structures)
    * [디렉토리 구조](#디렉토리-구조)
    * [자료구조 맵](#자료구조-맵)
    * [📌 기억해두면 좋은 영어 표현](#-기억해두면-좋은-영어-표현)
    * [❓ 영어로 질문하기](#-영어로-질문하기)
    * [🚀 도움되는 정보](#-도움되는-정보)

<!-- TOC -->

# 📚 자료구조 (Data Structures)

## 학습 목표

* 다양한 자료구조의 개념, 특징 및 동작 원리 이해
* 각 자료구조의 구현 방법 및 실제 적용 능력 습득
* 자료구조별 시간/공간 복잡도를 분석하고 비교하는 능력 향상
* 문제 상황에 따른 최적의 자료구조 선택 능력 개발
* 자료구조를 활용한 효율적인 알고리즘 설계 및 구현 능력 습득

## 🧭 네비게이션

### 1. 📋 기본 자료구조 (Basic Data Structures)

* **[배열 (Array)](/compute_science/algorithm_analysis/data_structure/01_array.md)**
    * 정적 배열과 동적 배열
    * 다차원 배열
    * 배열의 기본 연산 및 복잡도
    * 메모리 관점에서의 배열

* **[연결 리스트 (Linked List)](/compute_science/algorithm_analysis/data_structure/02_linked_list.md)**
    * 단일 연결 리스트
    * 이중 연결 리스트
    * 원형 연결 리스트
    * 연결 리스트의 기본 연산 및 구현

* **[스택 (Stack)](/compute_science/algorithm_analysis/data_structure/03_stack.md)**
    * 스택의 핵심 개념 및 특성
    * 스택의 기본 연산 (push, pop)
    * 스택 기반 알고리즘 및 응용
    * 배열 및 연결 리스트로 구현

* **[큐 (Queue)](/compute_science/algorithm_analysis/data_structure/04_queue.md)**
    * 큐의 핵심 개념 및 특성
    * 큐의 기본 연산 (enqueue, dequeue)
    * 원형 큐, 우선순위 큐
    * 큐 기반 알고리즘 및 응용

### 2. 🌳 트리 자료구조 (Tree Structures)

* **[트리 기초 (Tree Basics)](/compute_science/algorithm_analysis/data_structure/05_tree.md)**
    * 트리의 핵심 개념 및 용어
    * 트리 순회 알고리즘 (전위, 중위, 후위)
    * 이진 트리와 특수 트리
    * 트리의 기본 연산 및 구현

* **[이진 검색 트리 (Binary Search Tree)](/compute_science/algorithm_analysis/data_structure/12_balanced_binary_search_trees.md)**
    * 이진 검색 트리의 속성
    * 기본 연산 (삽입, 삭제, 검색)
    * 균형 이진 검색 트리 (AVL, 레드-블랙 트리)
    * 자가 균형 트리의 로테이션 및 리밸런싱

* **[힙 (Heap)](/compute_science/algorithm_analysis/data_structure/07_heap.md)**
    * 이진 힙의 특성
    * 최대 힙과 최소 힙
    * 힙의 기본 연산 (삽입, 추출)
    * 우선순위 큐 구현
    * 힙 정렬

### 3. 📊 해시 테이블과 집합 (Hash Tables and Sets)

* **[해시 테이블 (Hash Table)](/compute_science/algorithm_analysis/data_structure/08_hash_table.md)**
    * 해시 함수와 해싱
    * 충돌 해결 기법 (체이닝, 개방 주소법)
    * 해시 테이블의 성능 분석
    * 해시 맵의 구현 및 최적화

* **[집합 자료구조 (Set Structures)](/compute_science/algorithm_analysis/data_structure/set_structures.md)**
    * 집합의 기본 연산 (합집합, 교집합, 차집합)
    * 비트 집합 (Bit Set)
    * 불룸 필터 (Bloom Filter)
    * 디스조인트 집합 (Disjoint-set)

### 4. 📈 그래프 자료구조 (Graph Structures)

* **[그래프 기초 (Graph Basics)](/compute_science/algorithm_analysis/data_structure/06_graph.md)**
    * 그래프의 핵심 개념 및 용어
    * 그래프 표현 방법 (인접 행렬, 인접 리스트)
    * 그래프 순회 (DFS, BFS)
    * 그래프의 기본 연산 및 구현

* **[특수 그래프 (Special Graphs)](/compute_science/algorithm_analysis/data_structure/special_graphs.md)**
    * 방향 그래프 (Directed Graph)
    * 가중치 그래프 (Weighted Graph)
    * 이중 연결 요소 (Biconnected Components)
    * 강연결 요소 (Strongly Connected Components)

### 5. 🔍 고급 자료구조 (Advanced Data Structures)

* **[트라이 (Trie)](/compute_science/algorithm_analysis/data_structure/10_trie.md)**
    * 트라이의 구조 및 특성
    * 트라이의 기본 연산 (삽입, 검색, 삭제)
    * 압축 트라이 (Compressed Trie)
    * 트라이의 실용적 응용

* **[세그먼트 트리 (Segment Tree)](/compute_science/algorithm_analysis/data_structure/11_segment_tree.md)**
    * 세그먼트 트리의 구조 및 목적
    * 구간 쿼리 및 업데이트
    * 세그먼트 트리 구현
    * 레이지 프로퍼게이션 (Lazy Propagation)

* **[자료구조 비교 분석](/compute_science/algorithm_analysis/data_structure/09_structure_comparison.md)**
    * 다양한 자료구조의 시간/공간 복잡도 비교
    * 상황별 최적 자료구조 선택 가이드
    * 실제 애플리케이션에서의 자료구조 선택 사례
    * 성능과 구현 복잡성 간의 트레이드오프

## 디렉토리 구조

```
data_structure/
├── README.md                     # 자료구조 개요 및 네비게이션
│
├── 01_array.md                   # 배열 자료구조
├── 02_linked_list.md             # 연결 리스트
├── 03_stack.md                   # 스택
├── 04_queue.md                   # 큐
│
├── 05_tree.md                    # 트리 기초
├── 12_balanced_binary_search_trees.md  # 이진 검색 트리
├── 07_heap.md                    # 힙
│
├── 08_hash_table.md              # 해시 테이블
├── set_structures.md             # 집합 자료구조
│
├── 06_graph.md                   # 그래프 기초
├── special_graphs.md             # 특수 그래프
│
├── 10_trie.md                    # 트라이
├── 11_segment_tree.md            # 세그먼트 트리
└── 09_structure_comparison.md    # 자료구조 비교 분석
```

## 자료구조 맵

```mermaid
graph TD
    A[Data Structures] --> B[Basic Data Structures]
    A --> C[Tree Structures]
    A --> D[Hash Tables and Sets]
    A --> E[Graph Structures]
    A --> F[Advanced Data Structures]
    
    B --> B1[배열<br>01_array.md]
    B --> B2[연결 리스트<br>02_linked_list.md]
    B --> B3[스택<br>03_stack.md]
    B --> B4[큐<br>04_queue.md]
    
    C --> C1[트리 기초<br>05_tree.md]
    C --> C2[이진 검색 트리<br>12_balanced_binary_search_trees.md]
    C --> C3[힙<br>07_heap.md]
    
    D --> D1[해시 테이블<br>08_hash_table.md]
    D --> D2[집합 자료구조<br>set_structures.md]
    
    E --> E1[그래프 기초<br>06_graph.md]
    E --> E2[특수 그래프<br>special_graphs.md]
    
    F --> F1[트라이<br>10_trie.md]
    F --> F2[세그먼트 트리<br>11_segment_tree.md]
    F --> F3[자료구조 비교<br>09_structure_comparison.md]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D,E,F focus;
```

## 📌 기억해두면 좋은 영어 표현

* **Data Structure:** 자료구조
* **Time Complexity:** 시간 복잡도
* **Space Complexity:** 공간 복잡도
* **Big O Notation:** 빅오 표기법
* **Array:** 배열
* **Linked List:** 연결 리스트
* **Stack:** 스택
* **Queue:** 큐
* **Tree:** 트리
    * **Binary Tree:** 이진 트리
    * **Binary Search Tree (BST):** 이진 검색 트리
    * **Traversal (Pre-order, In-order, Post-order):** 순회 (전위, 중위, 후위)
* **Graph:** 그래프
    * **Node / Vertex:** 노드 / 정점
    * **Edge:** 간선
    * **Breadth-First Search (BFS):** 너비 우선 탐색
    * **Depth-First Search (DFS):** 깊이 우선 탐색
* **Heap:** 힙
    * **Priority Queue:** 우선순위 큐
* **Hash Table / Hash Map:** 해시 테이블 / 해시 맵
    * **Hash Function:** 해시 함수
    * **Collision:** 충돌
* **Trie:** 트라이
* **Segment Tree:** 세그먼트 트리
* **Self-balancing Binary Search Tree (e.g., AVL Tree, Red-Black Tree):** 자가 균형 이진 검색 트리

## ❓ 영어로 질문하기

* **한글:** 배열과 연결 리스트의 주요 차이점과 각각의 장단점은 무엇인가요?
* **영어:** **"What are the main differences and trade-offs between arrays and linked lists?"**
* **한글:** 해시 테이블에서 충돌이 발생했을 때 해결하는 일반적인 방법들은 무엇인가요?
* **영어:** **"What are the common methods for resolving collisions in a hash table?"**
* **한글:** 너비 우선 탐색(BFS)과 깊이 우선 탐색(DFS)은 어떤 경우에 각각 더 유용하게 사용될 수 있나요?
* **영어:** **"In what scenarios might Breadth-First Search (BFS) be more useful than Depth-First Search (DFS), and vice versa?"**

## 🚀 도움되는 정보

* **코딩 테스트의 핵심:** 자료구조와 알고리즘 지식은 대부분의 IT 기업 **코딩 테스트**에서 핵심적으로 평가하는 역량입니다. 문제 해결 능력의 기반이 되기 때문입니다. 이직을 준비한다면 자료구조/알고리즘 문제 풀이 연습은 필수입니다.
* **기술 면접 단골 질문:** 특정 자료구조의 내부 동작 원리, 시간/공간 복잡도, 특정 상황에 적합한 자료구조 선택 이유 등은 **기술 면접**에서 자주 등장하는 질문입니다. 면접관은 지원자가 기본 CS 지식을 얼마나 탄탄하게 갖추고 있는지 확인하고 싶어 합니다.
* **시스템 설계의 기초:** 대규모 시스템을 설계할 때 데이터 저장 및 접근 방식의 효율성은 매우 중요합니다. 적절한 자료구조 선택은 시스템 성능과 확장성에 직접적인 영향을 미칩니다. **시스템 디자인 면접**에서도 관련 지식이 요구될 수 있습니다.
* **탄탄한 기본기의 증명:** 자료구조에 대한 깊이 있는 이해는 개발자로서 **탄탄한 컴퓨터 과학(CS) 기본기**를 갖추고 있음을 보여주는 중요한 지표입니다. 이는 단순히 특정 프레임워크 사용법을 아는 것을 넘어, 문제 해결 능력과 장기적인 성장 가능성을 어필하는 데 도움이 됩니다. 이직 시 강력한 무기가 될 수 있습니다.
* **포트폴리오/경력 기술서:** 자료구조 지식을 활용하여 성능을 개선하거나 특정 문제를 해결한 경험이 있다면, **이력서나 경력 기술서에 구체적인 수치와 함께 명시**하는 것이 좋습니다. (예: "해시 테이블을 활용하여 O(N)이던 검색 로직을 평균 O(1)로 개선하여 응답 시간 50% 단축")

---
