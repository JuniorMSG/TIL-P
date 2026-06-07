# 🔍 해시 테이블 (Hash Table)

## 1. 해시 테이블의 기본 개념

### 1.1 정의
해시 테이블은 키(key)를 값(value)에 매핑할 수 있는 자료구조로, 해시 함수를 사용하여 키를 배열의 인덱스로 변환합니다.

### 1.2 구성 요소
```mermaid
graph LR
    A[키] --> B[해시 함수]
    B --> C[인덱스]
    C --> D[값]
```

## 2. 해시 함수

### 2.1 기본 해시 함수 예시
```python
def simple_hash(key, table_size):
    if isinstance(key, str):
        # 문자열 해시
        return sum(ord(c) for c in key) % table_size
    # 숫자 해시
    return key % table_size
```

### 2.2 좋은 해시 함수의 특징
```python
def better_hash(key, table_size):
    if isinstance(key, str):
        hash_value = 0
        for i, char in enumerate(key):
            # 31은 널리 사용되는 소수
            hash_value = (hash_value * 31 + ord(char)) % table_size
        return hash_value
    return key % table_size
```

## 3. 충돌 해결 방법

### 3.1 체이닝 (Chaining)
```python
class HashNode:
    def __init__(self, key, value):
        self.key = key
        self.value = value
        self.next = None

class HashTableChaining:
    def __init__(self, size):
        self.size = size
        self.table = [None] * size
    
    def put(self, key, value):
        index = self.hash_function(key)
        if not self.table[index]:
            self.table[index] = HashNode(key, value)
        else:
            current = self.table[index]
            while current:
                if current.key == key:
                    current.value = value
                    return
                if not current.next:
                    current.next = HashNode(key, value)
                    return
                current = current.next
```

### 3.2 개방 주소법 (Open Addressing)
```python
class HashTableOpenAddressing:
    def __init__(self, size):
        self.size = size
        self.table = [None] * size
        self.keys = [None] * size
    
    def put(self, key, value):
        index = self.hash_function(key)
        original_index = index
        
        while self.table[index] is not None:
            if self.keys[index] == key:
                self.table[index] = value
                return
            index = (index + 1) % self.size
            if index == original_index:
                raise Exception("Hash table is full")
        
        self.keys[index] = key
        self.table[index] = value
```

## 4. 해시 테이블 구현

### 4.1 기본 구현
```python
class HashTable:
    def __init__(self, size=1024):
        self.size = size
        self.table = [[] for _ in range(self.size)]
    
    def _hash(self, key):
        return hash(key) % self.size
    
    def put(self, key, value):
        index = self._hash(key)
        for item in self.table[index]:
            if item[0] == key:
                item[1] = value
                return
        self.table[index].append([key, value])
    
    def get(self, key):
        index = self._hash(key)
        for item in self.table[index]:
            if item[0] == key:
                return item[1]
        raise KeyError(key)
    
    def remove(self, key):
        index = self._hash(key)
        for i, item in enumerate(self.table[index]):
            if item[0] == key:
                del self.table[index][i]
                return
        raise KeyError(key)
```

### 4.2 동적 크기 조정
```python
class DynamicHashTable:
    def __init__(self, initial_size=8):
        self.size = initial_size
        self.count = 0
        self.table = [[] for _ in range(self.size)]
    
    def _resize(self):
        if self.count / self.size > 0.75:  # 로드 팩터가 0.75를 초과하면
            old_table = self.table
            self.size *= 2
            self.table = [[] for _ in range(self.size)]
            self.count = 0
            
            for bucket in old_table:
                for key, value in bucket:
                    self.put(key, value)
```

## 5. 성능 분석

### 5.1 시간 복잡도
- **평균 경우:**
   - 삽입: O(1)
   - 검색: O(1)
   - 삭제: O(1)

- **최악 경우:**
   - 삽입: O(n)
   - 검색: O(n)
   - 삭제: O(n)

### 5.2 공간 복잡도
- O(n) - n은 저장된 키-값 쌍의 수

## 6. 실제 응용 사례

### 6.1 캐시 구현
```python
class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.usage = []
    
    def get(self, key):
        if key in self.cache:
            self.usage.remove(key)
            self.usage.append(key)
            return self.cache[key]
        return -1
    
    def put(self, key, value):
        if key in self.cache:
            self.usage.remove(key)
        elif len(self.cache) >= self.capacity:
            oldest = self.usage.pop(0)
            del self.cache[oldest]
        
        self.cache[key] = value
        self.usage.append(key)
```

### 6.2 데이터베이스 인덱싱
```python
class DBIndex:
    def __init__(self):
        self.index = {}
    
    def add_record(self, key, record_position):
        if key not in self.index:
            self.index[key] = []
        self.index[key].append(record_position)
    
    def find_records(self, key):
        return self.index.get(key, [])
```

## 7. 최적화 기법

### 7.1 로드 팩터 관리
```python
def calculate_load_factor(self):
    return self.count / self.size

def should_resize(self):
    return self.calculate_load_factor() > 0.75
```

### 7.2 해시 함수 최적화
```python
def optimized_hash(self, key):
    if isinstance(key, str):
        # FNV-1a 해시 함수
        hash_value = 2166136261
        for char in key:
            hash_value ^= ord(char)
            hash_value *= 16777619
        return hash_value % self.size
    return hash(key) % self.size
```

## 📌 기억해두면 좋은 영어 표현

- **Hash Function:** 해시 함수
- **Collision Resolution:** 충돌 해결
- **Load Factor:** 로드 팩터
- **Chaining:** 체이닝
- **Open Addressing:** 개방 주소법
- **Probing:** 탐사
- **Bucket:** 버킷

## ❓ 영어로 질문하기

- **한글:** 해시 충돌을 어떻게 해결하나요?
- **영어:** "How do you handle hash collisions?"

- **한글:** 좋은 해시 함수의 특징은 무엇인가요?
- **영어:** "What are the characteristics of a good hash function?"

- **한글:** 해시 테이블의 로드 팩터는 무엇인가요?
- **영어:** "What is the load factor in a hash table?"

## 💡 도움되는 정보

1. **학습 방향:**
   - 해시 함수 설계 원칙
   - 충돌 해결 전략
   - 성능 최적화 기법
   - 실제 응용 사례 연구

2. **실무 활용:**
   - 캐시 시스템 구현
   - 데이터베이스 인덱싱
   - 중복 검사
   - 세션 관리

3. **개발 도구:**
   - 해시 함수 라이브러리
   - 성능 측정 도구
   - 프로파일링 도구
   - 디버깅 도구

4. **핵심 역량:**
   - 알고리즘 설계
   - 성능 최적화
   - 메모리 관리
   - 시스템 설계

5. **면접 준비:**
   - 해시 함수 구현
   - 충돌 해결 방법
   - 시간/공간 복잡도 분석
   - 실제 사용 사례 설명