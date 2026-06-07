# 📚 세그먼트 트리 (Segment Tree)

## 1. 기본 개념

### 1.1 정의
세그먼트 트리는 구간 쿼리(range queries)를 효율적으로 처리하기 위한 트리 기반의 자료구조입니다.

### 1.2 주요 특징
- 구간의 정보를 계층적으로 저장
- 구간 합, 최대값, 최소값 등을 빠르게 계산
- 특정 구간의 값을 업데이트할 때도 효율적
- 완전 이진 트리 형태

## 2. 기본 구현

### 2.1 세그먼트 트리 클래스
```python
class SegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        # 트리의 크기는 배열 크기의 4배까지 필요할 수 있음
        self.tree = [0] * (4 * self.n)
        self.arr = arr
        if self.n > 0:
            self._build(0, 0, self.n - 1)
    
    def _build(self, node, start, end):
        if start == end:
            self.tree[node] = self.arr[start]
            return
        
        mid = (start + end) // 2
        left_node = 2 * node + 1
        right_node = 2 * node + 2
        
        self._build(left_node, start, mid)
        self._build(right_node, mid + 1, end)
        
        # 구간 합 계산
        self.tree[node] = self.tree[left_node] + self.tree[right_node]
```

### 2.2 구간 쿼리 구현
```python
def query(self, left, right):
    def _query(node, start, end, left, right):
        # 범위를 벗어난 경우
        if start > right or end < left:
            return 0
            
        # 범위에 완전히 포함된 경우
        if left <= start and end <= right:
            return self.tree[node]
            
        mid = (start + end) // 2
        left_sum = _query(2 * node + 1, start, mid, left, right)
        right_sum = _query(2 * node + 2, mid + 1, end, left, right)
        
        return left_sum + right_sum
        
    if left < 0 or right >= self.n:
        raise ValueError("Invalid range")
        
    return _query(0, 0, self.n - 1, left, right)
```

### 2.3 업데이트 연산
```python
def update(self, index, value):
    def _update(node, start, end, index, value):
        if start == end:
            self.arr[index] = value
            self.tree[node] = value
            return
            
        mid = (start + end) // 2
        if index <= mid:
            _update(2 * node + 1, start, mid, index, value)
        else:
            _update(2 * node + 2, mid + 1, end, index, value)
            
        self.tree[node] = self.tree[2 * node + 1] + self.tree[2 * node + 2]
        
    if index < 0 or index >= self.n:
        raise ValueError("Invalid index")
        
    _update(0, 0, self.n - 1, index, value)
```

## 3. 고급 기능

### 3.1 최소값/최대값 세그먼트 트리
```python
class MinMaxSegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        self.tree_min = [float('inf')] * (4 * self.n)
        self.tree_max = [float('-inf')] * (4 * self.n)
        self.arr = arr
        self._build(0, 0, self.n - 1)
    
    def _build(self, node, start, end):
        if start == end:
            self.tree_min[node] = self.tree_max[node] = self.arr[start]
            return
            
        mid = (start + end) // 2
        self._build(2 * node + 1, start, mid)
        self._build(2 * node + 2, mid + 1, end)
        
        self.tree_min[node] = min(self.tree_min[2 * node + 1], 
                                 self.tree_min[2 * node + 2])
        self.tree_max[node] = max(self.tree_max[2 * node + 1], 
                                 self.tree_max[2 * node + 2])
```

### 3.2 Lazy Propagation
```python
class LazySegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)
        self.arr = arr
        self._build(0, 0, self.n - 1)
    
    def _propagate(self, node, start, end):
        if self.lazy[node] != 0:
            self.tree[node] += (end - start + 1) * self.lazy[node]
            
            if start != end:
                self.lazy[2 * node + 1] += self.lazy[node]
                self.lazy[2 * node + 2] += self.lazy[node]
                
            self.lazy[node] = 0
```

## 4. 성능 분석

### 4.1 시간 복잡도
| 연산 | 복잡도 | 설명 |
|------|--------|------|
| 생성 | O(n) | n은 배열 크기 |
| 쿼리 | O(log n) | 구간 쿼리 |
| 업데이트 | O(log n) | 단일 값 업데이트 |
| 구간 업데이트 | O(log n) | Lazy Propagation 사용 시 |

### 4.2 공간 복잡도
- 기본 세그먼트 트리: O(4n)
- Lazy Propagation: O(4n)

## 5. 실제 응용 사례

### 5.1 구간 합 문제
```python
# 구간 합을 구하는 예제
arr = [1, 3, 5, 7, 9, 11]
segment_tree = SegmentTree(arr)

# 구간 [2, 4] 의 합을 구함
result = segment_tree.query(2, 4)  # 21 (5 + 7 + 9)
```

### 5.2 최소값 찾기
```python
# 특정 구간의 최소값을 찾는 예제
def range_minimum_query(self, left, right):
    def _query(node, start, end, left, right):
        if left > end or right < start:
            return float('inf')
            
        if left <= start and end <= right:
            return self.tree[node]
            
        mid = (start + end) // 2
        return min(_query(2 * node + 1, start, mid, left, right),
                  _query(2 * node + 2, mid + 1, end, left, right))
```

## 6. 최적화 테크닉

### 6.1 메모리 최적화
```python
class CompactSegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        # 2의 거듭제곱으로 크기 조정
        self.size = 1
        while self.size < self.n:
            self.size *= 2
        self.tree = [0] * (2 * self.size)
```

### 6.2 비재귀 구현
```python
def iterative_update(self, index, value):
    pos = index + self.size
    self.tree[pos] = value
    
    while pos > 1:
        pos //= 2
        self.tree[pos] = self.tree[2 * pos] + self.tree[2 * pos + 1]
```

## 7. 실무 활용 예제

### 7.1 범위 통계 시스템
```python
class RangeStatistics:
    def __init__(self, data):
        self.sum_tree = SegmentTree(data)
        self.min_tree = MinMaxSegmentTree(data)
        
    def get_statistics(self, left, right):
        return {
            'sum': self.sum_tree.query(left, right),
            'min': self.min_tree.query_min(left, right),
            'max': self.min_tree.query_max(left, right)
        }
```

### 7.2 실시간 데이터 분석
```python
class RealtimeAnalytics:
    def __init__(self, window_size):
        self.window_size = window_size
        self.data = [0] * window_size
        self.segment_tree = SegmentTree(self.data)
        
    def update_value(self, timestamp, value):
        index = timestamp % self.window_size
        self.segment_tree.update(index, value)
        
    def get_window_stats(self, start_time, end_time):
        start_idx = start_time % self.window_size
        end_idx = end_time % self.window_size
        return self.segment_tree.query(start_idx, end_idx)
```

세그먼트 트리는 구간 쿼리가 빈번한 상황에서 매우 효율적인 자료구조입니다. 특히 실시간 데이터 처리, 통계 계산, 경쟁 프로그래밍 등에서 널리 사용됩니다.