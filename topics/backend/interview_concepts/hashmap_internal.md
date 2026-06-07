# HashMap 내부 구조

## 핵심 구조

HashMap = **배열**(버킷) + **연결리스트**(충돌 처리)

```
HashMap 생성 시 내부 배열 16칸 확보 (각 칸 = 버킷)

[0] [1] [2] [3] [4] [5] [6] [7] [8] [9] [10] [11] [12] [13] [14] [15]
```

## put/get 과정

```
map.put("banana", 3)

1. "banana".hashCode()   → 정수값 (예: 93029210)
2. 93029210 % 16          → 나머지 10
3. 버킷[10]에 저장
```

## hashCode()와 equals()는 세트

| 역할 | 메서드 | 비유 |
|---|---|---|
| 어느 버킷인지 찾기 | `hashCode()` | 아파트 동 번호 |
| 버킷 안에서 진짜 같은 key 확인 | `equals()` | 호수 번호 |

hashCode()를 오버라이드하면 equals()도 반드시 같이 → 둘 중 하나만 있으면 제대로 작동 안 함.

## 해시 충돌

hashCode()가 같은 버킷을 가리키면 충돌 발생. 실제 예시:

```java
"Aa".hashCode()  // → 2112
"BB".hashCode()  // → 2112  ← 다른 문자열인데 같다!
```

충돌된 데이터는 같은 버킷 안에서 연결리스트로 체이닝:

```
버킷[0] → "Aa" → "BB"
```

## 시간복잡도

| 상황 | 구조 | 시간복잡도 |
|---|---|---|
| hashCode 잘 분산 | 배열 직접 접근 | **O(1)** |
| hashCode 충돌 (Java 7) | 연결리스트 | **O(n)** |
| hashCode 충돌 (Java 8+) | 레드-블랙 트리 | **O(log n)** |

## Java 8 개선: Treeify

한 버킷에 **8개 초과** 쌓이면 연결리스트를 레드-블랙 트리로 자동 전환.

```
8개 이하: 연결리스트 유지
8개 초과: 트리 전환 → 매번 반씩 날려서 탐색

예) 1,000,000개 충돌 시
  연결리스트: 최악 1,000,000번 비교
  트리:       최악 20번 비교 (log₂1000000 ≈ 20)
```

트리의 정렬 기준:
1. key가 `Comparable` 구현 → `compareTo()`로 비교 (String, Long 등)
2. 없으면 → `hashCode()` 값으로 비교
3. 그래도 같으면 → 클래스 이름 등으로 최종 결정

## Kotlin data class와의 관계

```kotlin
// 일반 class → 메모리 주소 기반 hashCode → 내용 같아도 못 찾음
class Product(val name: String, val price: Int)
map[Product("신발", 50000)] = "A등급"
map[Product("신발", 50000)]  // → null

// data class → 내용 기반 hashCode 자동 생성 → 정상 동작
data class Product(val name: String, val price: Int)
map[Product("신발", 50000)] = "A등급"
map[Product("신발", 50000)]  // → "A등급" ✅
```

## 리사이징

- 기본 버킷 수: 16
- load factor: 0.75 (75% 차면 2배 확장)
- 16 → 32 → 64 → 128 ...
- 리사이징 시 모든 key의 버킷 위치를 재계산 (rehash) 