# Top-K

> 데이터 스트림 또는 배열에서 **상위 K개**를 효율적으로 유지하는 패턴.

## 왜 패턴인가 (자료구조 X)

```
"상위 K개" 자체는 자료구조가 아니라 문제 유형.
해법으로 MinHeap을 쓰지만, MinHeap만으로 자동 해결되진 않음.
→ 알고리즘 패턴.
```

## 핵심 아이디어 — 크기 K짜리 MinHeap

```
전체 정렬 → O(n log n) 낭비
크기 K MinHeap → O(n log K)

루트(최소) < 새 값 → pop + push
루트 > 새 값 → 무시
```

**왜 MinHeap인가** (헷갈리는 부분):
```
상위 K개를 유지하려면 → "가장 작은 후보"를 가장 빨리 알아야
→ 그래야 새 값이 더 클 때 교체 가능
→ MinHeap이 정답 (MaxHeap 아님!)
```

## 복잡도

```
시간: O(n log K)
공간: O(K)
```

## 구현 (W26 작성 예정)

> 8주 커리큘럼 W26에 채울 예정.

## 실무

- 실시간 인기 검색어 (Top 10)
- 광고 CTR 상위 N개
- 로그 분석 (가장 느린 쿼리 Top 100)
- 트렌딩 뉴스피드

## 참고

- LeetCode 347. Top K Frequent Elements (Medium)
- LeetCode 215. Kth Largest Element (Medium)
- 순수 Heap 자료구조 → [../algorithm_analysis/data_structure/07_heap.md](../algorithm_analysis/data_structure/07_heap.md)
