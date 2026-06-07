# 면접 빈출 — 자료구조 설계 패턴

라이브코딩 면접에서 자주 등장하는 "자료구조 설계 문제" 카탈로그.
순수 자료구조와 다르게 **여러 자료구조를 조합**하거나 **알고리즘 패턴**, **시스템 컴포넌트**로 분류됨.

---

## 분류

### 1. 자료구조 조합 설계
단일 자료구조가 아닌 **두 개 이상을 조합**해 새 동작을 만든 것.

| 주제 | 핵심 조합 | 문서 |
|---|---|---|
| LRU Cache | HashMap + Doubly Linked List | [lru_cache.md](lru_cache.md) |
| LFU Cache | HashMap×2 + DLL + minFreq | [lfu_cache.md](lfu_cache.md) |
| MinStack | Stack×2 (또는 Stack<Pair>) | [min_stack.md](min_stack.md) |

### 2. 알고리즘 패턴 / 기법
자료구조보다 **문제 해결 방법**에 가까운 것.

| 주제 | 기반 자료구조 | 문서 |
|---|---|---|
| Top-K | MinHeap (크기 K) | [top_k.md](top_k.md) |
| Sliding Window | Two Pointer + Deque/HashMap | [sliding_window.md](sliding_window.md) |
| Consistent Hashing | Hash Ring | [consistent_hashing.md](consistent_hashing.md) |

### 3. 시스템 컴포넌트
실제 서비스의 부품 — 내부에 자료구조 + 정책이 함께 들어감.

| 주제 | 핵심 아이디어 | 문서 |
|---|---|---|
| Rate Limiter | Token Bucket / Sliding Window | [rate_limiter.md](rate_limiter.md) |

### 4. 순수 자료구조 (기존 위치)
이 문서들은 별도 폴더에 있음 → [algorithm_analysis/data_structure/](../algorithm_analysis/data_structure/)

| 주제 | 위치 |
|---|---|
| Trie | [10_trie.md](../algorithm_analysis/data_structure/10_trie.md) |
| Heap | [07_heap.md](../algorithm_analysis/data_structure/07_heap.md) |
| Hash Table | [08_hash_table.md](../algorithm_analysis/data_structure/08_hash_table.md) |
| Tree | [05_tree.md](../algorithm_analysis/data_structure/05_tree.md) |
| Linked List | [02_linked_list.md](../algorithm_analysis/data_structure/02_linked_list.md) |

추가 예정:
- Bloom Filter
- Skip List
- Union-Find
- Circular Buffer

---

## 학습 순서 (8주 커리큘럼 연동)

| 주차 | 주제 | 분류 |
|---|---|---|
| W22 | LRU Cache | 조합 설계 |
| W23 | LFU Cache | 조합 설계 |
| W24 | Trie | 순수 자료구조 |
| W25 | MinStack | 조합 설계 |
| W26 | Top-K (Heap) | 알고리즘 패턴 |
| W27 | Rate Limiter | 시스템 컴포넌트 |
| W28 | Sliding Window | 알고리즘 패턴 |

연동: `msg-ai-context/plans/interview/면접_8주_커리큘럼.md`

---

## 면접 답변 팁

```
면접관: "LRU가 뭐예요?"
나쁜 답: "자료구조요"
좋은 답: "캐시 교체 정책이고, HashMap과 Doubly Linked List를
         조합해서 모든 연산을 O(1)로 만든 설계 패턴입니다."
```

→ **정책(왜) + 구현 자료구조 조합(어떻게) + 복잡도(증명)** 3단으로 답할 것.
