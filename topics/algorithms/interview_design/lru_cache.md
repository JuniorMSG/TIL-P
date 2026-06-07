# LRU Cache

> **L**east **R**ecently **U**sed Cache — 가장 오래 안 쓴 데이터를 제거하는 캐시 교체 정책.

## 왜 필요한가

```
캐시 = 빠른 저장소 (메모리). 용량 제한 있음.
       꽉 차면 누군가는 나가야 함.
       → 누구를 내보내야 효율이 좋을까?
```

**LRU의 가정**: 최근에 쓴 데이터는 또 쓸 가능성이 크다 (**지역성 원리**).
→ 가장 오래 안 쓴 놈을 내보내면 된다.

## 요구사항 (LeetCode 146)

```
LRUCache(int capacity)        // 용량 초기화
int get(int key)              // 존재하면 value 반환 + 최근 사용 표시 / 없으면 -1
void put(int key, int value)  // 갱신/추가 + 최근 사용 표시
                              // 꽉 차면 LRU(가장 오래된 놈) 제거
```

**핵심 제약**: `get`, `put` 모두 **평균 O(1)**.

## 자료구조 선택 — 왜 HashMap + Doubly Linked List?

### 시도 1: 배열만
```
[A, B, C, D]
get(A) → A 찾기 O(n)
A를 맨 앞으로 이동 → 뒤 원소 다 밀어야 함 O(n)
```
❌ 너무 느림.

### 시도 2: HashMap만
```
HashMap → get/put O(1)
근데 "누가 가장 오래됐나" 모름. 순서가 없음.
```
❌ LRU 정책 불가.

### 시도 3: HashMap + Singly Linked List
```
Singly:  A → B → C → D
중간 노드 B 제거하려면 B.prev 필요 → 처음부터 순회 O(n)
```
❌ 여전히 O(n).

### 시도 4: HashMap + Doubly Linked List ✅
```
Doubly:  A ⇄ B ⇄ C ⇄ D
노드 B를 손에 들고 있으면:
  B.prev.next = B.next  (A → C)
  B.next.prev = B.prev  (C → A)
→ O(1) 제거.

HashMap<key, Node> 로 노드 위치 O(1) 조회.
```
✅ 두 연산 모두 O(1) 보장.

## 더미 head/tail 트릭

```
head ⇄ [A] ⇄ [B] ⇄ [C] ⇄ tail
 ↑                          ↑
 더미(데이터 없음)            더미

head 바로 뒤    = 가장 최근 사용
tail 바로 앞    = 가장 오래됨 (제거 대상)
```

**왜 더미?**
- 첫/마지막 노드 제거 시 `node.prev == null` 같은 분기 필요 없음.
- 모든 노드가 prev/next 둘 다 보장됨 → 코드 깔끔.

## 동작 시뮬레이션

용량 3:
```
put(A,1)  → head ⇄ A ⇄ tail
put(B,2)  → head ⇄ B ⇄ A ⇄ tail
put(C,3)  → head ⇄ C ⇄ B ⇄ A ⇄ tail
get(A)    → head ⇄ A ⇄ C ⇄ B ⇄ tail   (A를 head 뒤로)
put(D,4)  → head ⇄ D ⇄ A ⇄ C ⇄ tail   (B 제거 - tail 앞)
```

## 구현 골격 (Java)

```java
class LRUCache {
    private static class Node {
        int key, value;
        Node prev, next;
        Node(int k, int v) { key = k; value = v; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0);   // 더미
    private final Node tail = new Node(0, 0);   // 더미

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        moveToFront(node);
        return node.value;
    }

    public void put(int key, int value) {
        Node node = map.get(key);
        if (node != null) {
            node.value = value;
            moveToFront(node);
            return;
        }
        Node newNode = new Node(key, value);
        map.put(key, newNode);
        addToFront(newNode);
        if (map.size() > capacity) {
            Node lru = tail.prev;
            remove(lru);
            map.remove(lru.key);
        }
    }

    private void addToFront(Node node) {
        node.prev = head;
        node.next = head.next;
        head.next.prev = node;
        head.next = node;
    }

    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void moveToFront(Node node) {
        remove(node);
        addToFront(node);
    }
}
```

## 복잡도

| 연산 | 시간 | 공간 |
|---|---|---|
| get | O(1) | - |
| put | O(1) | - |
| 전체 | - | O(capacity) |

## 실무 활용

| 시스템 | 사용처 |
|---|---|
| Redis | `maxmemory-policy allkeys-lru` |
| MySQL InnoDB | 버퍼풀 페이지 교체 |
| OS | 페이지 교체 알고리즘 (Clock 변형이 더 일반적) |
| 브라우저 | HTTP 캐시 |
| CDN | 엣지 캐시 |

## LRU 약점 → LFU 등장 배경

```
LRU: 시간 기준만 봄
약점: 한 번 매우 자주 쓴 데이터가 잠시 쉬면 → 밀려 나감
     ("스캐닝 공격" — 1회용 데이터로 캐시를 다 채우면 핵심 데이터 다 날아감)
```

→ **빈도까지 보는 LFU**가 보완책. [lfu_cache.md](lfu_cache.md) 참고.

## 면접 단골 후속 질문

```
Q1. 동시성 환경에선? (멀티스레드 LRU)
  A. ReentrantLock 또는 Java LinkedHashMap + Collections.synchronizedMap.
     성능 좋게 하려면 ConcurrentLinkedHashMap (Caffeine 라이브러리).

Q2. LinkedHashMap으로 한 줄 구현 가능한데?
  A. 맞음 (accessOrder=true). 근데 면접에선 직접 짜라는 의도가
     "자료구조 이해도" 보는 것이므로 직접 구현 권장.

Q3. capacity가 매우 크면?
  A. 메모리에 다 못 올림 → 분산 캐시 (Redis Cluster).

Q4. LRU vs LFU 언제 어떤 거?
  A. 액세스 패턴이 시간 지역성 강함 → LRU.
     빈도 지역성 강함(인기 콘텐츠) → LFU.
```

## 참고

- LeetCode 146. LRU Cache (Medium)
- Java `LinkedHashMap` (accessOrder)
- Caffeine 라이브러리 (현대 Java 캐시)
