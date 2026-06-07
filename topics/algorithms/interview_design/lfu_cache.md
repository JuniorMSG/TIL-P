# LFU Cache

> **L**east **F**requently **U**sed — "가장 적게 호출된 노드"를 제거하는 캐시 교체 정책.
> LeetCode 460 (Hard).

---

## 왜 필요한가 — LRU 약점

```
LRU 약점:
  한 번 자주 쓴 핵심 데이터가 잠시 안 쓰이면 → 밀려 나감
  스캐닝 공격(1회용 데이터 N개)에 캐시 오염

LFU 보완:
  호출 빈도(freq) 추적
  → 핵심 데이터는 freq 높음 → 보호
  → 1회용은 freq=1 → 즉시 제거
```

→ **빈도 기반 보호**.

---

## 자료구조 조합

```
HashMap<key, Node>                   : O(1) 노드 조회
HashMap<freq, LinkedHashSet<Node>>   : 빈도별 노드 묶음 (LRU 순서 유지)
int minFreq                          : 현재 최소 빈도 추적
```

### Node
```
key, value, freq
(LRU 의 prev/next 없음 — LinkedHashSet 이 순서 관리)
```

### LinkedHashSet 활용 트릭
```
LinkedHashSet:
  HashSet + DLL (삽입 순서 유지)
  O(1) add / remove / contains
  iterator().next() = 가장 옛것 (LRU 순서)

→ DLL 직접 구현 X
→ 같은 freq 묶음에서 자동 LRU 순서
```

---

## 동작 — touch (핵심 헬퍼)

```
"노드 호출 시 freq 증가 처리"

1. 옛 freq 묶음에서 노드 제거
2. 옛 묶음 비었고 == minFreq 면 minFreq++
3. node.freq++
4. 새 freq 묶음에 추가 (LinkedHashSet)
```

---

## 동작 — get

```
1. keyToNode 에서 노드 찾기
2. 없으면 -1
3. 있으면 touch + value 반환
```

---

## 동작 — put (3 case)

```
엣지: capacity <= 0 → return

case 1 (이미 있음):
  value 갱신
  touch (freq 증가)
  return

case 2 (신규):
  - size >= capacity 면 LFU 제거:
    freqToList[minFreq] 의 iterator().next() = 가장 옛것
    제거 (keyToNode, freqToList 둘 다)
  - 새 Node (freq=1) 생성
  - keyToNode 추가
  - freqToList[1] 에 추가
  - minFreq = 1 reset
  - size++
```

---

## 구현 (Java)

```java
public class LFUCache {
    private static class Node {
        int key, value, freq;
        Node(int key, int value) {
            this.key = key; this.value = value; this.freq = 1;
        }
    }

    private final int capacity;
    private int size;
    private int minFreq;
    private final Map<Integer, Node> keyToNode = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Node>> freqToList = new HashMap<>();

    public LFUCache(int capacity) {
        this.capacity = capacity;
    }

    public int get(int key) {
        Node node = keyToNode.get(key);
        if (node == null) return -1;
        touch(node);
        return node.value;
    }

    public void put(int key, int value) {
        if (capacity <= 0) return;
        
        // case 1: 이미 있음
        Node existing = keyToNode.get(key);
        if (existing != null) {
            existing.value = value;
            touch(existing);
            return;
        }
        
        // case 2: 신규 + capacity 초과 시 LFU 제거
        if (size >= capacity) {
            LinkedHashSet<Node> minList = freqToList.get(minFreq);
            Node victim = minList.iterator().next();
            minList.remove(victim);
            keyToNode.remove(victim.key);
            if (minList.isEmpty()) freqToList.remove(minFreq);
            size--;
        }
        
        Node newNode = new Node(key, value);
        keyToNode.put(key, newNode);
        freqToList.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(newNode);
        minFreq = 1;
        size++;
    }

    private void touch(Node node) {
        int oldFreq = node.freq;
        LinkedHashSet<Node> oldList = freqToList.get(oldFreq);
        oldList.remove(node);
        if (oldList.isEmpty()) {
            freqToList.remove(oldFreq);
            if (minFreq == oldFreq) minFreq++;
        }
        node.freq++;
        freqToList.computeIfAbsent(node.freq, k -> new LinkedHashSet<>()).add(node);
    }
}
```

---

## 복잡도

```
get / put : O(1) 평균
공간      : O(capacity)
```

---

## LRU vs LFU 비교

| | LRU | LFU |
|---|---|---|
| 기준 | 시간 (최근) | 빈도 (자주) |
| 자료구조 | HashMap + DLL 1개 | HashMap × 2 + LinkedHashSet N개 |
| 추적 | 마지막 사용 시점 | 호출 횟수 |
| 추가 변수 | - | minFreq |
| 복잡도 | 간단 | 복잡 |
| 동률 처리 | (단일 순서) | LRU 적용 (LinkedHashSet) |

→ **LFU 가 더 복잡**.

---

## 단순 LFU 의 함정 — 3가지 약점

### 1. 신규 데이터 회전문 (Cache Pollution)
```
새 노드 freq=1
→ 다음 put 시 즉시 victim
→ 충분히 호출되기 전 evicted
→ "검증 기간 없음"
```

### 2. 옛 인기 영원 유지
```
freq=1000 데이터:
  지금 안 쓰여도 영원히 유지
  새 인기 데이터 진입 어려움
  → 시간 가중치 없음
```

### 3. 절대값 무시 (상대 비교)
```
모두 자주 호출 시:
  A freq=1억, B freq=2억
  → A 도 희생 가능 (B 보다 적음)
  → "절대 호출 수" 무관, 상대 비교만
```

---

## 실무 — Caffeine Window TinyLFU

```
단순 LFU 면접용, 실무 X
실무 표준 = Caffeine 라이브러리

Window TinyLFU:
  Window (LRU 1%) + Probationary (LFU 20%) + Protected (LFU 79%)
  
  새 데이터 → Window 에서 검증
  자주 호출 → Probationary 승격
  더 자주 → Protected 승격

→ 신규 진입 + 옛 인기 + 시간 가중치 모두 해결
→ hit ratio 가 LRU·LFU 단독 보다 높음
```

---

## 면접 단골

### Q1. LRU 와 차이?
```
LRU: 시간 기준 (최근 안 쓴 거)
LFU: 빈도 기준 (적게 쓴 거) + 동률 시 LRU 적용
```

### Q2. minFreq 왜 필요?
```
제거 시 "최소 freq 묶음" 즉시 접근 → O(1) 보장
없으면 매번 모든 freq 스캔 → O(N)
```

### Q3. LinkedHashSet 대신 DLL?
```
LinkedHashSet = HashSet + DLL 내장
→ 삽입 순서 자동 (= LRU 순서)
→ DLL 직접 구현 X
→ 면접에선 DLL 직접도 OK
```

### Q4. LFU 단점?
```
1. 신규 데이터 회전문 (즉시 evict)
2. 옛 인기 영원 (시간 가중치 X)
3. 절대값 무시 (상대 비교만)

→ 실무 = Caffeine Window TinyLFU
```

### Q5. 어디 사용?
```
실무:
  CDN 캐시 (인기 콘텐츠 보호)
  광고 CTR 캐싱
  
근데 단순 LFU 거의 X
→ Caffeine 같은 W-TinyLFU 표준
```

---

## 캐시 사이즈 vs 정책

```
LRU·LFU 정책 변경:
  hit ratio 10~30% 개선 정도

캐시 사이즈 2배:
  hit ratio 폭증 가능 (근본 해결)

→ 정책보다 사이즈가 더 본질적
→ 모니터링 (hit ratio, eviction rate) 기반 결정
```

---

## 한 줄 정리

```
"LFU = 빈도 기준 캐시, 동률 시 LRU
 자료구조: HashMap × 2 + LinkedHashSet × N + minFreq
 평균 O(1)
 
 단점: 신규 회전문, 옛 인기 영원, 상대 비교만
 실무: Caffeine W-TinyLFU (LRU+LFU 결합)"
```

---

## 면접 답 — 시니어

```
"LFU 는 빈도 기준 캐시 교체.
 단순 LFU 구현은 HashMap × 2 + LinkedHashSet × N + minFreq.

 약점:
  - 신규 데이터 회전문 (즉시 evict)
  - 옛 인기 영원 유지
  - 절대값 무시 (상대 비교)

 실무 표준은 Caffeine 의 Window TinyLFU.
 신규 검증 + 옛 인기 + 시간 가중치 모두 해결."
```

→ "구현 + 약점 + 실무 도구" = 시니어.

---

## 학습 진척도

```
✅ 단순 LFU 구현 (LeetCode 460)
✅ LinkedHashSet 활용 (DLL 직접 X)
✅ touch 헬퍼 패턴
✅ 3가지 함정 인식
✅ 실무 = Caffeine W-TinyLFU
```

---

## 관련

- [lru_cache.md](lru_cache.md) - LRU 비교
- [../algorithm_analysis/data_structure/14_hashmap_internals.md](../algorithm_analysis/data_structure/14_hashmap_internals.md) - HashMap 내부
- [../algorithm_analysis/data_structure/13_java_collections_cheatsheet.md](../algorithm_analysis/data_structure/13_java_collections_cheatsheet.md) - Java Collections
- LeetCode 460 솔루션: `dev-practice/java/src/leetcode/LFUCache_1.java`

---

## 참고

- LeetCode 460. LFU Cache (Hard)
- Caffeine: github.com/ben-manes/caffeine
- Window TinyLFU 논문: Einziger et al., 2017
