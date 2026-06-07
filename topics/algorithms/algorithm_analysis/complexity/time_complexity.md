# Time Complexity (시간 복잡도) 개요

## 1. 기본 개념

시간 복잡도는 알고리즘의 성능을 평가하는 중요한 지표로, 입력 크기에 따른 실행 시간의 증가율을 나타냅니다. [1]

### Big-O 표기법의 주요 복잡도 순서 (성능 좋은 순)

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)
```

## 2. 주요 시간 복잡도 분석

### O(1) - Constant Time

```python
def get_first_element(arr):
    return arr[0] if arr else None
```

- 입력 크기와 관계없이 항상 동일한 시간 소요
- 예: 배열의 첫 요소 접근, 해시맵 조회 [2]

### O(log n) - Logarithmic Time

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

- 입력이 커질수록 처리 시간이 로그함수처럼 증가
- 예: 이진 탐색, 균형 이진 트리 연산 [3]

### O(n) - Linear Time

```python
def find_maximum(arr):
    max_val = float('-inf')
    for num in arr:
        if num > max_val:
            max_val = num
    return max_val
```

- 입력 크기에 비례하여 시간 증가
- 예: 선형 탐색, 배열 순회 [1]

### O(n log n) - Linearithmic Time

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    return merge(left, right)
```

- 대부분의 효율적인 정렬 알고리즘의 시간 복잡도
- 예: 병합 정렬, 퀵 정렬(평균) [2]

### O(n²) - Quadratic Time

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
```

- 중첩 반복문에서 주로 발생
- 예: 버블 정렬, 선택 정렬 [3]

## 3. 실제 적용 사례

### 데이터 구조별 시간 복잡도

| 자료구조     | 접근       | 검색       | 삽입       | 삭제       |
|----------|----------|----------|----------|----------|
| 배열       | O(1)     | O(n)     | O(n)     | O(n)     |
| 연결 리스트   | O(n)     | O(n)     | O(1)     | O(1)     |
| 이진 검색 트리 | O(log n) | O(log n) | O(log n) | O(log n) |
| 해시 테이블   | O(1)     | O(1)     | O(1)     | O(1)     |

[1]

## 4. 최적화 팁

1. **해시 테이블 활용**
    - 검색이 빈번한 경우 O(1) 접근 가능
    - 공간복잡도와 트레이드오프 고려 [2]

2. **이진 검색 활용**
    - 정렬된 데이터에서 O(log n) 검색 가능
    - 정렬 비용 고려 필요 [3]

3. **적절한 자료구조 선택**
    - 사용 패턴에 따른 최적의 자료구조 선택
    - 시간복잡도와 공간복잡도의 균형 고려 [1]

### 참고 문헌

[1]: "Introduction to Algorithms" - Thomas H. Cormen
[2]: "Cracking the Coding Interview" - Gayle Laakmann McDowell
[3]: "Algorithm Design Manual" - Steven S. Skiena

이러한 시간 복잡도의 이해는 효율적인 알고리즘 설계와 최적화에 매우 중요합니다. 실제 개발에서는 입력 크기와 사용 패턴을 고려하여 적절한 알고리즘과 자료구조를 선택하는 것이 핵심입니다.