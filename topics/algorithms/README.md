# Algorithms & Data Structures

알고리즘과 자료구조에 대한 학습 내용을 정리한 디렉토리입니다.

## 목차

### 1. Algorithm Analysis
알고리즘 분석 및 핵심 개념

#### 1.1 Complexity (복잡도)
- [big_o.md](algorithm_analysis/complexity/big_o.md) - O(1) 상수 시간 알고리즘
- [time_complexity.md](algorithm_analysis/complexity/time_complexity.md) - 시간 복잡도 개요

#### 1.2 Data Structure (자료구조)
- [01_array.md](algorithm_analysis/data_structure/01_array.md) - 배열
- [02_linked_list.md](algorithm_analysis/data_structure/02_linked_list.md) - 연결 리스트
- [03_stack.md](algorithm_analysis/data_structure/03_stack.md) - 스택
- [04_queue.md](algorithm_analysis/data_structure/04_queue.md) - 큐
- [05_tree.md](algorithm_analysis/data_structure/05_tree.md) - 트리
- [06_graph.md](algorithm_analysis/data_structure/06_graph.md) - 그래프
- [07_heap.md](algorithm_analysis/data_structure/07_heap.md) - 힙
- [08_hash_table.md](algorithm_analysis/data_structure/08_hash_table.md) - 해시 테이블
- [09_structure_comparison.md](algorithm_analysis/data_structure/09_structure_comparison.md) - 자료구조 비교
- [10_trie.md](algorithm_analysis/data_structure/10_trie.md) - 트라이
- [11_segment_tree.md](algorithm_analysis/data_structure/11_segment_tree.md) - 세그먼트 트리
- [12_balanced_binary_search_trees.md](algorithm_analysis/data_structure/12_balanced_binary_search_trees.md) - 균형 이진 검색 트리

#### 1.3 Algorithms (알고리즘)

##### Sort (정렬)
- [bubble_sort.md](algorithm_analysis/algorithms/sort/bubble_sort.md) - 버블 정렬
- [selection_sort.md](algorithm_analysis/algorithms/sort/selection_sort.md) - 선택 정렬
- [insertion_sort.md](algorithm_analysis/algorithms/sort/insertion_sort.md) - 삽입 정렬
- [merge_sort.md](algorithm_analysis/algorithms/sort/merge_sort.md) - 병합 정렬
- [quick_sort.md](algorithm_analysis/algorithms/sort/quick_sort.md) - 퀵 정렬

##### Search (검색)
- [binary_search.md](algorithm_analysis/algorithms/search/binary_search.md) - 이진 검색
- [sequential_search.md](algorithm_analysis/algorithms/search/sequential_search.md) - 순차 검색

##### Graph (그래프)
- [graph_basics.md](algorithm_analysis/algorithms/graph/graph_basics.md) - 그래프 기초
- [bfs_dfs.md](algorithm_analysis/algorithms/graph/bfs_dfs.md) - BFS/DFS 탐색
- [shortest_path_dijkstra.md](algorithm_analysis/algorithms/graph/shortest_path_dijkstra.md) - 최단 경로 (다익스트라)

##### Greedy (탐욕 알고리즘)
- [greedy_basics.md](algorithm_analysis/algorithms/greedy/greedy_basics.md) - 탐욕 알고리즘 기초
- [greedy_baekjoon_11399.md](algorithm_analysis/algorithms/greedy/greedy_baekjoon_11399.md) - 백준 11399

##### Dynamic Programming (동적 프로그래밍)
- [README.md](algorithm_analysis/algorithms/dynamic_programming/README.md) - DP와 분할 정복

##### Recursive Call (재귀)
- [recursive_call.md](algorithm_analysis/algorithms/recursive_call/recursive_call.md) - 재귀 호출

##### Practice (연습 문제)
- [practice_problems.md](algorithm_analysis/practice_problems.md) - 연습 문제 목록
- [practice/](algorithm_analysis/algorithms/practice/) - 연습 문제 풀이

---

### 2. Database
데이터베이스 관련 학습 내용

#### 2.1 Index (인덱스)
- [01_index_basics.md](database/Index/01_index_basics.md) - 인덱스 기본 원리
- [02_cardinality_selectivity.md](database/Index/02_cardinality_selectivity.md) - 카디널리티와 선택도
- [03_index_scan_types.md](database/Index/03_index_scan_types.md) - 인덱스 스캔 유형
- [04_single_vs_composite_index.md](database/Index/04_single_vs_composite_index.md) - 단일 vs 복합 인덱스
- [05_special_index_types.md](database/Index/05_special_index_types.md) - 특수 인덱스 유형
- [covering_index.md](database/Index/covering_index.md) - 커버링 인덱스
- [index_design_approach.md](database/Index/index_design_approach.md) - 인덱스 설계 접근 방법
- [index_design_optimization.md](database/Index/index_design_optimization.md) - 인덱스 설계 최적화
- [index_cardinality_relation.md](database/Index/index_cardinality_relation.md) - 인덱스와 카디널리티 관계
- [low_cardinality_cases.md](database/Index/low_cardinality_cases.md) - 낮은 카디널리티 케이스

#### 2.2 NoSQL
- [DynamoDB.md](database/NoSQL/DynamoDB.md) - DynamoDB
- [ElasticSearch/](database/NoSQL/ElasticSearch/) - ElasticSearch

#### 2.3 Others
- [database_sync.md](database/database_sync.md) - 데이터베이스 동기화

---

### 3. Interview Design (면접 빈출 자료구조 설계)
라이브코딩 면접 단골 — 조합 설계 / 알고리즘 패턴 / 시스템 컴포넌트.

- [interview_design/README.md](interview_design/README.md) - 카탈로그 인덱스
- [lru_cache.md](interview_design/lru_cache.md) - LRU Cache (HashMap + DLL)
- [lfu_cache.md](interview_design/lfu_cache.md) - LFU Cache
- [min_stack.md](interview_design/min_stack.md) - MinStack
- [top_k.md](interview_design/top_k.md) - Top-K (MinHeap 패턴)
- [sliding_window.md](interview_design/sliding_window.md) - Sliding Window
- [rate_limiter.md](interview_design/rate_limiter.md) - Rate Limiter
- [consistent_hashing.md](interview_design/consistent_hashing.md) - Consistent Hashing

---

## 디렉토리 구조

```
algorithms/
├── README.md
├── algorithm_analysis/
│   ├── complexity/           # 복잡도
│   │   ├── big_o.md
│   │   └── time_complexity.md
│   ├── data_structure/       # 자료구조
│   │   ├── 01_array.md ~ 12_balanced_binary_search_trees.md
│   │   └── README.md
│   ├── algorithms/           # 알고리즘
│   │   ├── sort/             # 정렬
│   │   ├── search/           # 검색
│   │   ├── graph/            # 그래프
│   │   ├── greedy/           # 탐욕
│   │   ├── dynamic_programming/  # DP
│   │   ├── recursive_call/   # 재귀
│   │   └── practice/         # 연습 문제
│   ├── practice_problems.md
│   └── README.md
└── database/                 # 데이터베이스
    ├── Index/
    ├── NoSQL/
    └── database_sync.md
```