Lodash는 JavaScript의 유틸리티 라이브러리로, 배열, 숫자, 객체, 문자열 등을 쉽게 다룰 수 있게 도와주는 도구입니다.

## 1. Lodash 설치

```bash
# npm으로 설치
npm install lodash

# yarn으로 설치
yarn add lodash
```

## 2. 기본 사용법

```javascript
// 전체 라이브러리 임포트
import _ from 'lodash';

// 특정 함수만 임포트 (트리쉐이킹)
import { map, filter, find } from 'lodash';
// 또는
import map from 'lodash/map';
```

## 3. 주요 기능 및 사용 예시

### 📌 배열 다루기
```javascript
// 1. 배열 조작
const numbers = [1, 2, 3, 4, 5];

// 청크로 나누기
_.chunk(numbers, 2); 
// => [[1, 2], [3, 4], [5]]

// 차집합
_.difference([2, 1], [2, 3]); 
// => [1]

// 중복 제거
_.uniq([2, 1, 2]); 
// => [2, 1]
```

### 📌 객체 다루기
```javascript
// 1. 객체 조작
const object = { 'a': 1, 'b': '2', 'c': 3 };

// 특정 키 선택
_.pick(object, ['a', 'c']); 
// => { 'a': 1, 'c': 3 }

// 깊은 복사
const newObj = _.cloneDeep(object);

// 객체 병합
_.merge({ 'a': 1 }, { 'b': 2 }); 
// => { 'a': 1, 'b': 2 }
```

### 📌 컬렉션 다루기
```javascript
// 1. 컬렉션 순회
_.forEach([1, 2], value => console.log(value));

// 2. 필터링
_.filter([1, 2, 3, 4], n => n % 2 === 0);
// => [2, 4]

// 3. 매핑
_.map([1, 2, 3], n => n * 2);
// => [2, 4, 6]
```

### 📌 함수형 프로그래밍
```javascript
// 1. 함수 조합
const addThenMultiply = _.flow([
  n => n + 1,
  n => n * 2
]);
addThenMultiply(3); // => 8

// 2. 커링
const greet = _.curry((greeting, name) => `${greeting} ${name}`);
const sayHello = greet('Hello');
sayHello('User'); // => 'Hello User'
```

## 4. 실용적인 예제들

### 🔍 데이터 처리
```javascript
// 1. 중첩 객체에서 값 가져오기
const user = {
  profile: {
    name: {
      firstName: 'John'
    }
  }
};

_.get(user, 'profile.name.firstName', 'default');
// => 'John'

// 2. 컬렉션 그룹핑
const users = [
  { user: 'fred', age: 48 },
  { user: 'barney', age: 34 },
  { user: 'fred', age: 40 }
];

_.groupBy(users, 'user');
// => { 
//   fred: [{ user: 'fred', age: 48 }, { user: 'fred', age: 40 }],
//   barney: [{ user: 'barney', age: 34 }]
// }
```

### 🔄 비동기 처리
```javascript
// 디바운스 - 연속된 호출 중 마지막 것만 실행
const debouncedSave = _.debounce(saveFunction, 1000);

// 쓰로틀 - 일정 시간 간격으로 최대 한 번만 실행
const throttledScroll = _.throttle(scrollHandler, 100);
```

## 🌟 유용한 영어 표현
- "How to handle collections with Lodash"
- "Implementing functional programming with Lodash"
- "Optimizing data manipulation using Lodash"

## 💡 성능 최적화 팁
1. **부분 임포트 사용**
```javascript
// 좋은 예
import map from 'lodash/map';

// 피해야 할 예
import { map } from 'lodash';
```

2. **체이닝 활용**
```javascript
_([1, 2, 3])
  .map(x => x * 2)
  .filter(x => x > 2)
  .value();
```

## 🎯 이직 관련 팁
1. Lodash는 많은 기업에서 표준으로 사용
2. 함수형 프로그래밍 이해도를 보여줄 수 있음
3. 코드 최적화 능력 증명 가능
4. 실무에서 자주 사용되는 유틸리티 라이브러리 경험

## ⚠️ 주의사항
1. 불필요한 전체 임포트 피하기
2. 네이티브 메서드가 있는 경우 고려하기
3. 성능에 민감한 경우 직접 구현 검토
4. 번들 사이즈 고려하기

## 💡 추가 팁
```javascript
// 1. 중첩 배열 평탄화
_.flattenDeep([1, [2, [3, [4]], 5]]);
// => [1, 2, 3, 4, 5]

// 2. 안전한 타입 체크
_.isArray([1, 2, 3]);
_.isObject({ a: 1 });
_.isString('hello');

// 3. 랜덤 값 생성
_.random(1, 100);
_.shuffle([1, 2, 3, 4]);
```
