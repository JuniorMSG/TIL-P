# HashMap 내부 구조 — Java

> Java HashMap 의 메모리 구조·동작·시간복잡도 정리.
> 면접 단골 + 실무 운영 사고.

---

## 핵심 한 줄

```
HashMap = 배열 (table) + 연결 리스트 (충돌) + 트리 (Java 8+ 폭주)
         + load factor 0.75 자동확장
         평균 O(1), 최악 O(log N)
```

---

## 메모리 구조

### HashMap 객체 (필드)
```
HashMap 객체 자체: 약 48 byte
  ├── 헤더 (16 byte)
  ├── table        (4 byte, 참조)
  ├── size         (4 byte, int)
  ├── modCount     (4 byte)
  ├── threshold    (4 byte)
  ├── loadFactor   (4 byte, float)
  └── padding
```

### table 배열 (버킷)
```
table = Node[16]  (초기, lazy init - 첫 put 시)
  └── 16 슬롯 × 4 byte (참조) + 헤더 16 byte
  → 약 80 byte
```

### Node (entry) — 32 byte
```
Node 객체:
  ├── 헤더 12 byte
  ├── hash  (4 byte, int)
  ├── key   (4 byte, 참조)
  ├── value (4 byte, 참조)
  ├── next  (4 byte, 참조 → 다른 Node)
  └── padding (4 byte)
```

### Integer 박싱 — 16 byte 각자
```
HashMap<Integer, Integer>:
  key Integer 박싱:   16 byte
  value Integer 박싱: 16 byte
```

→ **entry 1개 = Node 32 + 박싱 32 = 64 byte**.

---

## 용어 정리

```
table:    내부 배열 (Node[])
슬롯 = 버킷 = 칸: 배열의 한 인덱스
Node = entry: 한 (key, value) 쌍

→ 슬롯·버킷·칸 = 같은 의미
→ Node·entry = 같은 의미
```

---

## 동작 — put

```
put(key, value):
  1. hashCode(key) 계산
  2. hash & (table.length - 1) → 인덱스 (비트 연산)
  3. table[인덱스] 의 버킷 접근
  4. 같은 key 있으면 value 갱신
  5. 없으면 새 Node 추가 (연결 리스트 끝)
  6. size++
  7. size > threshold (capacity × 0.75) → resize 트리거
```

## 동작 — get

```
get(key):
  1. hashCode(key) 계산
  2. table[인덱스] 의 버킷 접근
  3. 연결 리스트 순회 → key.equals 비교
  4. 찾으면 value 반환, 못 찾으면 null
```

---

## 자동확장 (Resize) — Load Factor 0.75

```
조건:
  size > capacity × loadFactor

디폴트:
  loadFactor = 0.75
  
초기 capacity 16 × 0.75 = 12
  → 12 entry 도달 시 확장

확장:
  새 table[capacity × 2] 생성
  모든 entry 재해시 (rehash)
  → O(N) 비용
  → 옛 table GC
```

### 확장 흐름
```
16 → 32 → 64 → 128 → ...
12 entry → 24 → 48 → 96 → ...
```

### 왜 빈 공간?
```
가득 채우면 충돌 폭주 → 성능 ↓
0.75 = 충돌 적음 + 메모리 균형
→ 통계적 최적값
```

---

## 해시 충돌 처리 — 3 단계

### 1. 빈 버킷 (평소)
```
버킷[i] = null
또는 Node 1개
→ O(1)
```

### 2. 연결 리스트 (1~7 Node)
```
버킷[i] → Node → Node → Node → null
→ 같은 버킷에 다른 key 들
→ 검색 O(K) (K=버킷 entry 수)
```

### 3. Red-Black Tree (Java 8+, 8 Node 초과)
```
조건:
  TREEIFY_THRESHOLD = 8
  + MIN_TREEIFY_CAPACITY = 64 (table 크기)
  
변환:
  연결 리스트 → Red-Black Tree
  → 검색 O(log N) 보장

역변환:
  UNTREEIFY_THRESHOLD = 6
  → 트리 → 연결 리스트
```

---

## 시간복잡도

```
평균:  O(1)
충돌 1~7 Node:  O(K) (K 작음)
충돌 폭주 (Java 8+):  O(log N) ← 트리 변환

최악:
  Java 7 이하: O(N) (연결 리스트)
  Java 8+: O(log N) (트리)
```

---

## 자동확장 vs 트리 변환 — 다른 메커니즘

```
자동확장 (resize):
  트리거: size > capacity × 0.75
  목적: 충돌 빈도 감소 → O(1) 유지
  효과: table 크기 2배

트리 변환:
  트리거: 한 버킷 8+ Node
  목적: 충돌 폭주 방어 → O(log N) 보장
  효과: 연결 리스트 → Red-Black Tree

→ 두 메커니즘 별개
→ 함께 작동
```

---

## 박싱·언박싱

```
HashMap<Integer, Integer>.put(1, 100):
  int 1 → Integer(1) 박싱 (16 byte)
  int 100 → Integer(100) 박싱 (16 byte)

Integer Cache:
  -128 ~ 127 미리 캐시
  → 박싱 비용 거의 0 (재사용)
  → 그 밖 범위는 새 객체

함정:
  Integer a = 200, b = 200
  a == b → false (캐시 밖)
  → .equals() 사용
```

---

## 메모리 계산

```
HashMap<Integer, Integer> N entry 시:

table 슬롯: N × 4 byte = 4N
Node:       N × 32 byte = 32N
Integer 박싱 (key+value): N × 32 byte = 32N

총: 약 64N + 오버헤드

예:
  1,000 entry:    ~64 KB
  100,000 entry:  ~6.4 MB
  1,000,000:      ~64 MB
  10,000,000:     ~640 MB
  100,000,000:    ~6.4 GB  ← JVM 한계 근접
```

→ **대용량 시 메모리 폭증**.

---

## 운영 — 대용량 시 위험

### OOM (OutOfMemoryError) 위험
```
ETL 대량 처리:
  Map<Long, Order> = new HashMap<>();
  for (Order o : repository.findAll()) {   // 1억 row
      map.put(o.getId(), o);
  }
  → ~6.4 GB → OOM
```

### 해결
```
1. 스트리밍 (한 row 씩)
   repository.streamAll().forEach(...)

2. 배치 처리
   findBatch(offset, 1000)

3. DB GROUP BY 위임 (집계)

4. 외부 메모리 (Redis·Disk)

5. primitive 컬렉션 (Eclipse Collections)
   TLongObjectHashMap (박싱 X)
```

---

## 초기 capacity 명시 — resize 회피

```
디폴트 (16):
  16 → 32 → 64 → 128 → ... 점진 확장
  → 여러 번 resize (O(N) 비용)

명시:
  new HashMap<>(1_000_000)
  → 2의 거듭제곱 (1,048,576) 로 시작
  → resize 거의 안 발생

대용량 예측 시:
  초기 capacity 명시 권장
```

---

## 2의 거듭제곱 — 비트 연산

```
capacity 가 2의 거듭제곱이면:
  hash % capacity 대신
  hash & (capacity - 1) 사용
  
  비트 연산 (훨씬 빠름)
  → 디폴트 16, 32, 64, 128...

→ 성능 최적화
```

---

## 면접 단골 5개

### Q1. HashMap 시간복잡도?
```
평균 O(1)
충돌 시 연결 리스트 O(K)
Java 8+ 8 Node 초과 트리 변환 → O(log N)

→ 최악 O(log N) (Java 8+)
```

### Q2. 자동확장 시점?
```
size > capacity × 0.75 (load factor)
초기 16 → 12 entry 도달 시 32 로 확장
모든 entry 재해시 (rehash)
```

### Q3. 왜 0.75?
```
충돌 vs 메모리 균형값
1.0: 충돌 폭주 (느림)
0.5: 메모리 2배 (낭비)
0.75: 통계적 최적
```

### Q4. Integer 비교 함정?
```
Integer a = 100, b = 100 → a == b: true (cache)
Integer c = 200, d = 200 → c == d: false (다른 객체)

→ 항상 .equals() 사용
→ Integer Cache 범위 -128 ~ 127
```

### Q5. 대용량 HashMap 위험?
```
1M entry ≈ 64 MB
1억 entry ≈ 6.4 GB → OOM 위험

해결:
  스트리밍 / 배치 / DB 집계 / Redis / primitive 컬렉션
```

---

## 한 줄 정리

```
"HashMap:
  내부 table 배열 (초기 16 슬롯)
  entry 1개 = 64 byte (Node 32 + 박싱 32)
  load 0.75 자동확장 → O(1) 유지
  충돌 폭주 시 트리 변환 (Java 8+) → O(log N)
  대용량 시 OOM 위험 → 스트리밍·외부 메모리"
```

---

## 시니어 답안 — 종합

```
"HashMap 은 배열 (table) + 연결 리스트 (충돌) + 트리 (Java 8+) 구조.

 평균 O(1):
  hash → 인덱스 → 슬롯 직접

 자동확장:
  size > capacity × 0.75 → 2배 resize
  충돌 빈도 줄여 O(1) 유지

 충돌 폭주 방어 (Java 8+):
  한 버킷 8 Node 초과 → Red-Black Tree
  최악 O(log N) 보장

 메모리:
  entry 1개 ≈ 64 byte (박싱 포함)
  1M entry ≈ 64 MB
  1억 entry ≈ 6.4 GB → OOM 위험
  
 대용량 = 스트리밍·배치·외부 메모리 권장"
```

→ "구조 + 안전망 2가지 + 메모리 + OOM 대비" = 시니어.

---

## 관련

- [13_java_collections_cheatsheet.md](13_java_collections_cheatsheet.md) - 전체 컬렉션
- [08_hash_table.md](08_hash_table.md) - 해시 테이블 기본
- [02_linked_list.md](02_linked_list.md) - 연결 리스트
- [12_balanced_binary_search_trees.md](12_balanced_binary_search_trees.md) - Red-Black Tree
- [../../interview_design/lru_cache.md](../../interview_design/lru_cache.md) - HashMap 활용
