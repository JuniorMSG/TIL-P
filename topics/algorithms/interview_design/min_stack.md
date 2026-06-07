# MinStack

> 일반 Stack 동작(push/pop/top) + `getMin()`까지 **모두 O(1)** 지원하는 자료구조.

## 왜 필요한가

```
일반 Stack: getMin() = O(n) — 전체 순회 필요
MinStack : getMin() = O(1) — 보조 자료구조로 최솟값 추적
```

## 자료구조 조합

### 방식 1: Stack 2개
```
dataStack : 실제 데이터
minStack  : 같은 인덱스까지의 최솟값

push(3) → data=[3]    min=[3]
push(5) → data=[3,5]  min=[3,3]   (5 < 3? No → 3 유지)
push(2) → data=[3,5,2] min=[3,3,2] (2 < 3 → 2 push)
pop()   → 둘 다 pop
```

### 방식 2: Stack<Pair<value, currentMin>>
```
한 스택에 (값, 그 시점 최솟값) 쌍을 저장.
공간 같음, 동기화 안전.
```

## 복잡도

```
push/pop/top/getMin = O(1)
공간 O(n)
```

## 구현 (W25 작성 예정)

> 8주 커리큘럼 W25에 채울 예정.

## 실무

- 슬라이딩 윈도우 최솟값
- 주식 차트 (구간 최저가)
- 컴파일러 구문 분석

## 참고

- LeetCode 155. Min Stack (Easy~Medium)
