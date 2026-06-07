# 📚 트라이 (Trie) 자료구조

## 1. 트라이의 기본 개념

### 1.1 정의

트라이(Trie)는 문자열을 저장하고 효율적으로 검색하기 위한 트리 기반의 자료구조입니다. 접두사 트리(Prefix Tree)라고도 불립니다.

### 1.2 특징

- 각 노드는 문자를 저장
- 루트에서 특정 노드까지의 경로가 문자열을 표현
- 공통 접두사를 가진 문자열들은 동일한 경로를 공유
- 주로 자동완성, 사전 검색 등에 사용

## 2. 트라이 구현

### 2.1 기본 구조

```python
class TrieNode:
    def __init__(self):
        self.children = {}  # 자식 노드를 저장하는 딕셔너리
        self.is_end = False  # 단어의 끝을 표시

class Trie:
    def __init__(self):
        self.root = TrieNode()
```

### 2.2 주요 연산 구현

```python
class Trie:
    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def starts_with(self, prefix: str) -> bool:
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

## 3. 실제 활용 사례

### 3.1 자동 완성 시스템

```python
class AutocompleteSystem:
    def __init__(self):
        self.trie = Trie()
        
    def get_suggestions(self, prefix: str) -> list:
        node = self.trie.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        
        suggestions = []
        self._find_words(node, prefix, suggestions)
        return suggestions
    
    def _find_words(self, node, prefix, suggestions):
        if node.is_end:
            suggestions.append(prefix)
        
        for char, child in node.children.items():
            self._find_words(child, prefix + char, suggestions)
```

### 3.2 사전 검색 최적화

```python
class Dictionary:
    def __init__(self):
        self.trie = Trie()
        
    def add_word(self, word: str) -> None:
        self.trie.insert(word)
        
    def search_partial(self, pattern: str) -> list:
        # 와일드카드 패턴 검색 구현
        results = []
        self._search_pattern(self.trie.root, pattern, "", results)
        return results
```

## 4. 성능 분석

### 4.1 시간 복잡도

| 연산     | 복잡도                      | 설명        |
|--------|--------------------------|-----------|
| 삽입     | O(m)                     | m은 문자열 길이 |
| 검색     | O(m)                     | m은 문자열 길이 |
| 접두사 검색 | O(p)                     | p는 접두사 길이 |
| 공간 복잡도 | O(ALPHABET_SIZE * m * n) | n은 문자열 개수 |

### 4.2 메모리 최적화 버전

```python
class CompressedTrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.value = ""  # 압축된 문자열 저장
```

## 5. 고급 기능 구현

### 5.1 삭제 연산

```python
def delete(self, word: str) -> bool:
    def _delete_helper(node, word, depth):
        if depth == len(word):
            if not node.is_end:
                return False
            node.is_end = False
            return len(node.children) == 0

        char = word[depth]
        if char not in node.children:
            return False

        should_delete = _delete_helper(node.children[char], word, depth + 1)
        if should_delete:
            del node.children[char]
            return len(node.children) == 0
        return False

    return _delete_helper(self.root, word, 0)
```

### 5.2 와일드카드 검색

```python
def search_wildcard(self, pattern: str) -> list:
    def _search_helper(node, pattern, index, current, results):
        if index == len(pattern):
            if node.is_end:
                results.append(current)
            return

        if pattern[index] == '.':
            for char in node.children:
                _search_helper(node.children[char], pattern, 
                             index + 1, current + char, results)
        else:
            if pattern[index] in node.children:
                _search_helper(node.children[pattern[index]], pattern,
                             index + 1, current + pattern[index], results)

    results = []
    _search_helper(self.root, pattern, 0, "", results)
    return results
```

## 6. 최적화 테크닉

### 6.1 메모리 사용 최적화

```python
class OptimizedTrieNode:
    def __init__(self):
        self.children = None  # 필요할 때만 딕셔너리 생성
        self.is_end = False

    def add_child(self, char):
        if self.children is None:
            self.children = {}
        if char not in self.children:
            self.children[char] = OptimizedTrieNode()
```

### 6.2 검색 성능 최적화

```python
class CachedTrie(Trie):
    def __init__(self):
        super().__init__()
        self.cache = {}  # 자주 검색되는 결과 캐싱

    def search(self, word: str) -> bool:
        if word in self.cache:
            return self.cache[word]
        
        result = super().search(word)
        self.cache[word] = result
        return result
```

## 7. 실무 응용 예제

### 7.1 URL 라우터

```python
class UrlRouter:
    def __init__(self):
        self.trie = Trie()
        
    def add_route(self, path: str, handler: callable):
        self.trie.insert(path)
        
    def find_handler(self, path: str) -> callable:
        # URL 패턴 매칭 및 핸들러 반환
        return self.trie.search(path)
```

### 7.2 검색어 자동완성

```python
class SearchAutocomplete:
    def __init__(self):
        self.trie = Trie()
        self.frequencies = {}  # 검색어 빈도수 저장
        
    def add_search_term(self, term: str, frequency: int):
        self.trie.insert(term)
        self.frequencies[term] = frequency
        
    def get_suggestions(self, prefix: str, limit: int = 5):
        # 빈도수 기반 상위 검색어 반환
        suggestions = []
        # ... 구현 ...
        return sorted(suggestions, 
                     key=lambda x: self.frequencies[x], 
                     reverse=True)[:limit]
```
