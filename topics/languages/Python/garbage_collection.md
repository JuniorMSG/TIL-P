# Python Garbage Collection

> 메모리 관리 기법 - Reference Counting과 Cyclic Garbage Collector

---

## 1. GC (Garbage Collection)란?

메모리 관리 기법 중 하나로, 프로그램이 동적으로 할당했던 메모리 영역 중에서 필요 없게 된 영역을 해제하는 기능이다.
동적 할당된 메모리 영역 가운데 어떤 변수도 가리키지 않는 메모리 영역을 탐지하여 자동으로 해제하는 기법이다.

### 장점
- 프로그래머가 동적으로 할당한 메모리 영역 전체를 완벽하게 관리하지 않아도 됨
- 유효하지 않은 Call By Reference 객체 접근 방지
- 이중 해제 방지
- 메모리 누수 방지

### 단점
- 어떤 메모리를 해제해야 할지 결정하는 알고리즘에 비용이 발생
- 객체가 필요 없어지는 시점을 알아도 GC 알고리즘이 언제 해제하는지 추적해야 함
- GC의 타이밍 및 점유 시간을 사전에 예측하기 어려워 실시간 시스템에는 부적합

---

## 2. Python의 메모리 관리

Python은 기본적으로 **Reference Counting**과 **Garbage Collection** 두 가지 방식을 사용한다.

### 2.1 Reference Counting (참조 카운팅)

객체의 참조 횟수가 0이 되면 메모리에서 해제하는 방식.

```python
import sys

a = "hello"
print(sys.getrefcount(a))  # 참조 카운트 확인

b = a  # 참조 카운트 증가
del b  # 참조 카운트 감소
```

- CPython 구현의 핵심 요소
- `sys.getrefcount()` 함수로 특정 객체의 참조 카운트 확인 가능
- 일반적인 Python 코드에서는 직접 볼 수 없음

### 2.2 Cyclic Garbage Collector (순환 참조 해결)

참조 횟수가 0은 아니지만 도달할 수 없는 상태인 **순환 참조(Reference Cycles)**가 발생했을 때 사용.

```python
import gc

# 순환 참조 예시
a = []
b = []
a.append(b)
b.append(a)

# gc 모듈로 제어
gc.collect()  # 수동으로 GC 실행
gc.disable()  # GC 비활성화
gc.enable()   # GC 활성화
```

---

## 3. 참고 자료

- [Python 공식 문서 - gc 모듈](https://docs.python.org/3/library/gc.html)
- [CPython의 Garbage Collection 동작 방식](https://www.gdsanadevlog.com/planguages/python/aboutpython/about-python-cpython-%EC%9D%98-garbage-collection-%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%8F%99%EC%9E%91%ED%95%98%EB%8A%94%EA%B0%80/)