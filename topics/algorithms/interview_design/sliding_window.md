# Sliding Window

> 배열/스트림 위에서 **연속 구간(윈도우)** 을 움직이며 통계를 유지하는 패턴.

## 왜 필요한가

```
나이브: 매 구간마다 전체 계산 → O(n*k)
SW   : 가장자리 1개만 in/out → O(n)

핵심: 윈도우가 1칸 이동 = 오른쪽 1개 IN + 왼쪽 1개 OUT
     → 이전 결과 재활용
```

## 두 유형

### 1. 고정 크기 윈도우
```
"길이 K인 모든 부분배열의 합/평균/최댓값"
→ 오른쪽 추가, 왼쪽 제거 → 단순
```

### 2. 가변 크기 윈도우
```
"조건 만족하는 가장 짧은/긴 부분배열"
→ Two Pointer (left, right)로 신축
→ right 늘리며 조건 충족 후, left 좁히며 최적화
```

## 보조 자료구조

```
합/평균        : 변수 1개 (running sum)
최댓값/최솟값  : Deque (단조 큐, monotonic queue)
중복 검사      : HashMap/HashSet
```

## 복잡도

```
시간: O(n) — 각 원소가 윈도우에 1번 in, 1번 out
공간: O(window size)
```

## 구현 (W28 작성 예정)

> 8주 커리큘럼 W28에 채울 예정.

## 실무

- 네트워크 RTT 1분 윈도우 평균
- 로그 분석 (최근 N개 에러율)
- API Rate Limiter (Sliding Window 방식)
- 주식 이동평균 (MA)

## 참고

- LeetCode 3. Longest Substring Without Repeating (Medium)
- LeetCode 76. Minimum Window Substring (Hard)
- LeetCode 239. Sliding Window Maximum (Hard)
