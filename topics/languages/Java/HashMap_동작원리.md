# HashMap 동작 원리

> Java 기본기 면접. 내부 구조, 해시 충돌 처리, 리사이징.

---

## 기본 구조

```
HashMap 내부 = 배열(bucket) + 연결 리스트(or 트리)

index:  [0]    [1]    [2]    [3]    [4]    ...
         │      │             │
        null   Entry         Entry
                │              │
               Entry          null
                │
               null
```

### 저장 과정

```java
map.put("name", "MSG");

1. key의 hashCode() 계산      → "name".hashCode() = 3373707
2. 배열 인덱스 결정             → 3373707 % 배열크기 = index
3. 해당 index에 Entry(key, value) 저장
```

---

## 해시 충돌 (Hash Collision)

서로 다른 key가 같은 index에 매핑될 때 발생.

### Separate Chaining (Java의 방식)

```
index [3]:  Entry("name", "MSG") → Entry("age", 30) → null
                                    ↑ 같은 버킷에 연결
```

- 같은 index에 **연결 리스트**로 체이닝
- 조회 시: index 찾고 → 리스트 순회하며 key.equals()로 비교

### Java 8 이후: Treeify

```
체이닝 개수 ≤ 8개: 연결 리스트 (O(n))
체이닝 개수 > 8개: Red-Black Tree로 변환 (O(log n))
체이닝 개수 < 6개: 다시 연결 리스트로 복원
```

→ 극단적인 해시 충돌 시에도 성능 보장

---

## 리사이징 (Resize)

```
초기 용량: 16 (DEFAULT_INITIAL_CAPACITY)
Load Factor: 0.75 (DEFAULT_LOAD_FACTOR)

저장된 Entry 수 > 16 * 0.75 = 12개 초과 시
→ 배열 크기를 2배로 확장 (16 → 32)
→ 모든 Entry를 새 배열에 재배치 (rehashing)
```

### 왜 0.75?
- 너무 낮으면 (0.5): 메모리 낭비 (자주 리사이징)
- 너무 높으면 (0.9): 충돌 많아짐 → 성능 저하
- 0.75는 **공간 효율 + 시간 효율의 균형점**

---

## 시간복잡도

| 연산 | 평균 | 최악 (Java 7) | 최악 (Java 8+) |
|------|------|--------------|---------------|
| put() | O(1) | O(n) | O(log n) |
| get() | O(1) | O(n) | O(log n) |
| remove() | O(1) | O(n) | O(log n) |

---

## hashCode()와 equals()의 역할

```java
map.get("name");

1단계: hashCode()로 bucket index 결정   → "어느 버킷?"
2단계: equals()로 정확한 key 찾기        → "이 버킷에서 어느 Entry?"
```

→ hashCode()가 잘 분산되면 충돌이 적어 O(1)에 가까움
→ equals()를 오버라이드하면 hashCode()도 반드시 오버라이드해야 하는 이유

---

## 면접 포인트

- HashMap은 **배열 + 체이닝(연결 리스트/트리)** 구조
- hashCode()로 index 결정 → equals()로 정확한 key 매칭
- Load Factor **0.75** 초과 시 2배 리사이징
- Java 8부터 체이닝 8개 초과 시 **Red-Black Tree**로 변환 (O(n) → O(log n))
- **hashCode()와 equals() 계약**을 지켜야 HashMap이 정상 동작
