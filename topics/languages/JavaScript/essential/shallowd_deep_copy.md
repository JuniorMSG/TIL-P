JavaScript의 얕은 복사(Shallow Copy)와 깊은 복사(Deep Copy)에 대해 설명해드리겠습니다.

# JavaScript 얕은 복사 vs 깊은 복사

## 1. 얕은 복사 (Shallow Copy)
얕은 복사는 객체의 첫 번째 레벨에 있는 값만 새로운 메모리에 복사하는 방식입니다. 중첩된 객체는 참조값만 복사됩니다.

### 얕은 복사 방법들
```javascript
// 1. Object.assign()
const original = { name: 'John', age: 30 };
const shallowCopy1 = Object.assign({}, original);

// 2. 전개 연산자(Spread Operator)
const shallowCopy2 = { ...original };

// 3. Array.slice() (배열의 경우)
const originalArray = [1, 2, 3];
const shallowCopyArray = originalArray.slice();
```

### 얕은 복사의 한계
```javascript
// 중첩 객체의 경우 참조가 복사됨
const original = {
    name: 'John',
    address: {
        city: 'Seoul',
        country: 'Korea'
    }
};

const shallowCopy = { ...original };
shallowCopy.address.city = 'Busan';

console.log(original.address.city);    // 'Busan' - 원본도 변경됨
console.log(shallowCopy.address.city); // 'Busan'
```

## 2. 깊은 복사 (Deep Copy)
깊은 복사는 객체의 모든 레벨을 새로운 메모리에 완전히 복사하는 방식입니다.

### 깊은 복사 방법들
```javascript
// 1. JSON.parse() + JSON.stringify()
const original = {
    name: 'John',
    address: {
        city: 'Seoul',
        country: 'Korea'
    }
};

const deepCopy1 = JSON.parse(JSON.stringify(original));

// 2. 재귀 함수를 사용한 깊은 복사
function deepCopy(obj) {
    if (obj === null || typeof obj !== 'object') {
        return obj;
    }

    let copy = Array.isArray(obj) ? [] : {};

    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            copy[key] = deepCopy(obj[key]);
        }
    }

    return copy;
}

const deepCopy2 = deepCopy(original);
```

## 3. 실제 사용 예제

```javascript
// 복잡한 객체 예제
const company = {
    name: 'Tech Corp',
    employees: [
        {
            id: 1,
            name: 'John',
            department: {
                name: 'IT',
                floor: 5
            }
        },
        {
            id: 2,
            name: 'Jane',
            department: {
                name: 'HR',
                floor: 2
            }
        }
    ],
    address: {
        street: '123 Tech St',
        city: 'Seoul',
        country: 'Korea'
    }
};

// 얕은 복사
const shallowCopyCompany = { ...company };

// 깊은 복사
const deepCopyCompany = JSON.parse(JSON.stringify(company));

// 변경 테스트
shallowCopyCompany.employees[0].department.name = 'Development';
deepCopyCompany.employees[0].department.name = 'Research';

console.log('원본:', company.employees[0].department.name);        // 'Development'
console.log('얕은 복사:', shallowCopyCompany.employees[0].department.name);  // 'Development'
console.log('깊은 복사:', deepCopyCompany.employees[0].department.name);     // 'Research'
```

## 4. 주의사항

### JSON.stringify/parse 방식의 한계
```javascript
const original = {
    func: function() { console.log('Hello'); },
    date: new Date(),
    regexp: /test/,
    undefined: undefined,
    infinity: Infinity
};

// 다음 데이터들은 제대로 복사되지 않음
const deepCopy = JSON.parse(JSON.stringify(original));
console.log(deepCopy);
// {
//    date: "2025-07-20T13:09:00.000Z", // 문자열로 변환됨
//    infinity: null,                    // null로 변환됨
//    regexp: {}                         // 빈 객체로 변환됨
//    // function과 undefined는 완전히 사라짐
// }
```

# Lodash를 사용한 깊은 복사 (Deep Copy)

## 1. Lodash 설치 및 기본 사용
```javascript
// npm으로 설치
npm install lodash

// 모듈 import
const _ = require('lodash');
// 또는 ES6 문법
import _ from 'lodash';
```

## 2. 기본 사용 예제
```javascript
const _ = require('lodash');

// 간단한 객체 복사
const user = {
    name: 'John',
    age: 30,
    address: {
        city: 'Seoul',
        country: 'Korea'
    }
};

// cloneDeep을 사용한 깊은 복사
const deepCopiedUser = _.cloneDeep(user);

// 변경 테스트
deepCopiedUser.address.city = 'Busan';

console.log(user.address.city);        // 'Seoul'  (원본 유지)
console.log(deepCopiedUser.address.city); // 'Busan' (복사본만 변경)
```

## 3. 복잡한 구조의 예제
```javascript
const _ = require('lodash');

// 복잡한 데이터 구조
const company = {
    name: 'Tech Corp',
    founded: new Date('2020-01-01'),
    employees: [
        {
            id: 1,
            name: 'John',
            department: {
                name: 'IT',
                floor: 5
            },
            skills: ['JavaScript', 'Python', 'React'],
            contact: {
                email: 'john@tech.com',
                phone: {
                    office: '02-1234-5678',
                    mobile: '010-1234-5678'
                }
            },
            startDate: new Date('2021-03-15')
        },
        {
            id: 2,
            name: 'Jane',
            department: {
                name: 'HR',
                floor: 2
            },
            skills: ['Communication', 'Management'],
            contact: {
                email: 'jane@tech.com',
                phone: {
                    office: '02-1234-5679',
                    mobile: '010-2345-6789'
                }
            },
            startDate: new Date('2021-06-01')
        }
    ],
    policies: {
        workHours: {
            start: '9:00',
            end: '18:00',
            flexible: true
        },
        benefits: ['Health Insurance', '401K', 'Stock Options'],
        locations: new Map([
            ['HQ', 'Seoul'],
            ['Branch', 'Busan']
        ])
    },
    calculateSalary: function(base, bonus) {
        return base + bonus;
    }
};

// lodash를 사용한 깊은 복사
const clonedCompany = _.cloneDeep(company);

// 변경 테스트
clonedCompany.employees[0].department.name = 'Development';
clonedCompany.policies.workHours.start = '10:00';
clonedCompany.employees[0].skills.push('TypeScript');

// 원본과 복사본 비교
console.log('원본 부서:', company.employees[0].department.name);  // 'IT'
console.log('복사본 부서:', clonedCompany.employees[0].department.name);  // 'Development'

console.log('원본 출근시간:', company.policies.workHours.start);  // '9:00'
console.log('복사본 출근시간:', clonedCompany.policies.workHours.start);  // '10:00'

console.log('원본 스킬:', company.employees[0].skills);  // ['JavaScript', 'Python', 'React']
console.log('복사본 스킬:', clonedCompany.employees[0].skills);  // ['JavaScript', 'Python', 'React', 'TypeScript']
```

## 4. Lodash의 장점
```javascript
const _ = require('lodash');

// 1. 특수한 객체 타입도 올바르게 복사
const specialObject = {
    date: new Date(),
    regexp: /test/,
    map: new Map([['key', 'value']]),
    set: new Set([1, 2, 3]),
    func: function() { return 'Hello'; },
    symbol: Symbol('test')
};

const clonedSpecial = _.cloneDeep(specialObject);

// 2. 순환 참조도 처리 가능
const circular = {
    prop: 'value'
};
circular.self = circular;

const clonedCircular = _.cloneDeep(circular); // 에러 없이 처리됨
```

## 5. JSON.stringify vs Lodash cloneDeep 비교
```javascript
const complexObject = {
    date: new Date(),
    regexp: /test/,
    function: function() { return 'test'; },
    undefined: undefined,
    null: null,
    nan: NaN,
    infinity: Infinity,
    map: new Map([['key', 'value']]),
    set: new Set([1, 2, 3])
};

// JSON.stringify/parse 방식
const jsonCopy = JSON.parse(JSON.stringify(complexObject));
// 많은 데이터 타입이 손실되거나 변환됨

// Lodash cloneDeep
const lodashCopy = _.cloneDeep(complexObject);
// 모든 데이터 타입이 올바르게 복사됨
```