# Java Collections 치트시트

> 면접·실무 자료구조 빠른 참조.
> 우선순위 + 용도 + 함정.

---

## 우선순위 — 면접·실무 빈도

```
★★★★★ HashMap, HashSet, ArrayList, ArrayDeque
★★★★  LinkedHashMap, LinkedHashSet, PriorityQueue
★★★   TreeMap, TreeSet
★★    LinkedList (특수 케이스만)
★     Stack 클래스 (deprecated 권장 X)
```

→ **ArrayDeque 가 Stack 클래스 대체**.

---

## 자료구조별 정리

### HashMap / HashSet
```
용도: 빠른 key 조회·중복 차단
시간: get/put O(1)
순서: 없음

활용:
  - Two Sum 같은 문제
  - 빈도 카운팅
  - 중복 제거
```

### LinkedHashMap / LinkedHashSet
```
내부: HashMap + DLL
용도: HashMap 의 O(1) + 삽입 순서 유지
시간: get/put O(1)
순서: 삽입 순서 (또는 accessOrder)

활용:
  - LRU 캐시 (accessOrder=true)
  - LFU 의 freq 묶음 (LRU 동률 처리)
  - 순서 유지 dedup
  
Caffeine 라이브러리:
  실무 LRU/LFU 표준 (직접 구현 X)
```

### ArrayList
```
내부: 동적 배열
용도: 인덱스 접근·순차 처리
시간: get O(1), add(끝) O(1) 평균, add(중간) O(n)
순서: 삽입 순서

활용:
  - 일반 리스트
  - 정렬 (Collections.sort)
  - 인덱스 접근
```

### ArrayDeque ⭐ (Stack 대체)
```
내부: 원형 배열
용도: Stack 또는 Queue 또는 양 끝
시간: addFirst/addLast/pollFirst/pollLast O(1)
순서: 양 끝 명시적

활용:
  - Java Stack 클래스 대신 (성능)
  - BFS (Queue 모드)
  - DFS (Stack 모드)
  - Monotonic Deque (Sliding Window)

권장 API:
  Deque<Integer> deque = new ArrayDeque<>();
  
  Stack 모드:
    push(x) / pop() / peek()
  
  Queue 모드:
    offer(x) / poll() / peek()
  
  양 끝 명시:
    addFirst(x) / addLast(x)
    pollFirst() / pollLast()
    peekFirst() / peekLast()
```

### LinkedList
```
내부: Doubly Linked List
용도: 양 끝 push/pop, 중간 삽입
시간: 첫·끝 O(1), 중간 O(n)
순서: 삽입 순서

⚠️ ArrayDeque 가 더 빠름 (캐시 친화)
→ 거의 LinkedList 안 씀
→ 직접 DLL 구현 학습용
```

### PriorityQueue (Heap)
```
내부: Binary Heap (배열)
용도: 최소/최대 원소 즉시
시간: offer/poll O(log N), peek O(1)
순서: 우선순위 (정렬 X, 힙 순서)

활용:
  - Top-K 문제
  - Dijkstra 최단경로
  - 스케줄러
  - K-way Merge

기본: Min-Heap
Max-Heap: new PriorityQueue<>((a,b) -> b-a)
```

### TreeMap / TreeSet
```
내부: Red-Black Tree (균형 BST)
용도: 정렬된 key, 범위 검색
시간: get/put/remove O(log N)
순서: 정렬 (key 기준)

활용:
  - 범위 쿼리 (subMap, headMap, tailMap)
  - floorKey/ceilingKey
  - 정렬 유지하면서 추가
  
주의: HashMap 보다 느림 (O(log N))
```

### Stack 클래스 — 비권장
```
⚠️ Java Stack 은 옛 Vector 기반
   - synchronized 오버헤드
   - Java 공식 deprecated 권장

→ ArrayDeque 사용
   Deque<Integer> stack = new ArrayDeque<>();
   stack.push(x); stack.pop();
```

---

## 케이스별 선택

### 빠른 조회
```
HashMap / HashSet
```

### 삽입 순서 유지
```
LinkedHashMap / LinkedHashSet / ArrayList
```

### 정렬 순서 유지
```
TreeMap / TreeSet
```

### Stack
```
ArrayDeque (Stack 클래스 X)
```

### Queue
```
ArrayDeque (Queue 인터페이스 구현)
LinkedList 도 가능하지만 ArrayDeque 더 빠름
```

### Deque (양 끝)
```
ArrayDeque
```

### 우선순위
```
PriorityQueue (Min-Heap 기본)
```

### LRU 캐시
```
실무: Caffeine 라이브러리
간단: LinkedHashMap accessOrder=true (5줄)
면접: HashMap + DLL 직접 구현
```

### LFU 캐시
```
실무: Caffeine (Window TinyLFU)
면접: HashMap × 2 + LinkedHashSet × N + minFreq
```

---

## 시간복잡도 정리

| 자료구조 | get | put/add | remove | 순서 |
|---|---|---|---|---|
| HashMap | O(1) | O(1) | O(1) | X |
| LinkedHashMap | O(1) | O(1) | O(1) | 삽입/접근 |
| TreeMap | O(log N) | O(log N) | O(log N) | 정렬 |
| ArrayList | O(1) idx | O(1) 끝 | O(n) | 삽입 |
| ArrayDeque | O(1) 양 끝 | O(1) 양 끝 | O(1) 양 끝 | 양 끝 |
| LinkedList | O(n) idx | O(1) 양 끝 | O(1) (node) | 삽입 |
| PriorityQueue | O(1) peek | O(log N) | O(log N) | 우선순위 |

---

## 면접 단골 함정

### 1. Stack 클래스 vs ArrayDeque
```
Q: Stack 어떻게?
A: "ArrayDeque 권장.
   Java Stack 은 synchronized 오버헤드,
   공식 deprecated 권장."
→ "Stack 클래스" 답하면 신입급
```

### 2. Queue 구현 선택
```
Q: Queue 어떻게?
A: "ArrayDeque (배열 기반, 빠름)
   LinkedList 도 가능하지만 캐시 친화도 ↓"
```

### 3. HashMap vs TreeMap
```
HashMap: O(1) 평균, 순서 X
TreeMap: O(log N), 정렬

순서·범위 검색 필요 → TreeMap
일반 조회 → HashMap
```

### 4. LRU 구현
```
실무·면접 둘 다 답:
  "HashMap + DLL 직접 구현 가능
   실무는 Caffeine 라이브러리"
```

### 5. LinkedList 함정
```
"양 끝 빠른데 좋네?" → 함정
→ ArrayDeque 가 더 빠름 (캐시 친화)
→ LinkedList 사실 거의 안 씀
```

---

## ArrayDeque 활용 예 — Monotonic Deque

```java
// Sliding Window Maximum (LeetCode 239)
Deque<Integer> deque = new ArrayDeque<>();

for (int i = 0; i < nums.length; i++) {
    // 뒤에서 작은 거 제거 (Monotonic)
    while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
        deque.pollLast();
    }
    deque.addLast(i);
    
    // 윈도우 벗어난 앞 인덱스 제거
    if (deque.peekFirst() <= i - k) {
        deque.pollFirst();
    }
    
    // 결과
    if (i >= k - 1) {
        result[i - k + 1] = nums[deque.peekFirst()];
    }
}
```

→ **양 끝 활용 = Deque 의 진짜 강점**.

---

## LinkedHashMap LRU 5줄

```java
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private final int capacity;
    
    LRUCache(int capacity) {
        super(capacity, 0.75f, true);   // accessOrder=true
        this.capacity = capacity;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> e) {
        return size() > capacity;
    }
}
```

→ **Java 권장 LRU**.

---

## 실무 LRU/LFU — Caffeine

```java
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Cache;

Cache<Integer, String> cache = Caffeine.newBuilder()
    .maximumSize(1000)
    .expireAfterWrite(10, TimeUnit.MINUTES)
    .build();
```

→ **5줄 강력 캐시**. LRU + LFU 결합 (Window TinyLFU).

---

## 한 줄 정리

```
"HashMap·HashSet·ArrayList·ArrayDeque 가 핵심.
 LinkedHashMap = LRU 표준.
 ArrayDeque = Stack 클래스 대체.
 Caffeine = 실무 캐시 라이브러리.
 LinkedList 거의 안 씀 (ArrayDeque 가 빠름)."
```

---

## 학습 우선순위

```
면접 대비 외울 것:
  1. HashMap / HashSet API
  2. ArrayList 인덱스 활용
  3. ArrayDeque (Stack·Queue·Monotonic)
  4. LinkedHashMap (LRU)
  5. PriorityQueue (Top-K, Dijkstra)
  6. TreeMap (범위 검색)

실무 알면 좋은 것:
  - Caffeine (캐시)
  - ConcurrentHashMap (스레드 안전)
  - CopyOnWriteArrayList (read-heavy)
```

---

## 관련

- [02_linked_list.md](02_linked_list.md) - DLL 기본
- [03_stack.md](03_stack.md) - Stack/ArrayDeque
- [04_queue.md](04_queue.md) - Queue/Deque
- [07_heap.md](07_heap.md) - PriorityQueue
- [08_hash_table.md](08_hash_table.md) - HashMap 내부
- [09_structure_comparison.md](09_structure_comparison.md) - 비교
- [../../../interview_design/lru_cache.md](../../interview_design/lru_cache.md) - LRU 활용
