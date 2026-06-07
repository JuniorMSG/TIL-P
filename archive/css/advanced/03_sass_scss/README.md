SCSS(Sass)에 대한 설명과 학습 로드맵을 체계적으로 정리해드리겠습니다:

```markdown
# SCSS/Sass 학습 가이드

## 📚 개요
SCSS(Sass)는 CSS의 전처리기(preprocessor)로, CSS를 더 효율적이고 유지보수하기 쉽게 작성할 수 있게 해주는 확장 언어입니다.

## 🎯 학습 로드맵

### 1단계: 기초 문법
#### 1.1 변수(Variables)
```scss
$primary-color: #3498db;
$font-stack: 'Helvetica', sans-serif;

body {
    color: $primary-color;
    font-family: $font-stack;
}
```

#### 1.2 중첩(Nesting)
```scss
nav {
    ul {
        margin: 0;
        padding: 0;
        
        li {
            display: inline-block;
        }
    }
}
```

#### 1.3 부모 선택자 참조(&)
```scss
.button {
    &:hover {
        background: blue;
    }
    
    &--primary {
        color: white;
    }
}
```

### 2단계: 중급 기능
#### 2.1 믹스인(Mixins)
```scss
@mixin flex-center {
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    @include flex-center;
}
```

#### 2.2 확장/상속(@extend)
```scss
%message-shared {
    border: 1px solid #ccc;
    padding: 10px;
    color: #333;
}

.success {
    @extend %message-shared;
    border-color: green;
}

.error {
    @extend %message-shared;
    border-color: red;
}
```

#### 2.3 함수와 연산
```scss
@function calculate-width($n) {
    @return $n * 100px;
}

.container {
    width: calculate-width(3); // 300px
}
```

### 3단계: 고급 기능
#### 3.1 조건문과 반복문
```scss
// 조건문
@mixin theme($dark: true) {
    @if $dark {
        background: black;
        color: white;
    } @else {
        background: white;
        color: black;
    }
}

// 반복문
@for $i from 1 through 3 {
    .item-#{$i} {
        width: 2em * $i;
    }
}
```

#### 3.2 모듈화와 파일 구조
```
styles/
├── abstracts/
│   ├── _variables.scss
│   ├── _functions.scss
│   └── _mixins.scss
├── base/
│   ├── _reset.scss
│   └── _typography.scss
├── components/
│   ├── _buttons.scss
│   └── _cards.scss
├── layout/
│   ├── _header.scss
│   └── _footer.scss
└── main.scss
```

## 📝 학습 순서

### 1. 기초 단계 (1-2주)
- SCSS 설치 및 환경 설정
- 변수 사용법
- 기본 중첩 규칙
- 부모 선택자 참조
- 주석 작성법

### 2. 중급 단계 (2-3주)
- Mixins 생성과 활용
- Extend/Inheritance 패턴
- 파일 분할과 @import
- 함수 사용법
- 컬러 함수와 내장 함수

### 3. 고급 단계 (3-4주)
- 조건문과 반복문
- Maps와 Lists 활용
- 커스텀 함수 작성
- 모듈화 전략
- 성능 최적화

## 💻 실습 프로젝트 제안

### 1. 기초 프로젝트
- 간단한 버튼 컴포넌트 제작
- 반응형 내비게이션 바
- 카드 레이아웃 구현

### 2. 중급 프로젝트
- 테마 시스템 구현
- 그리드 시스템 제작
- 폼 컴포넌트 라이브러리

### 3. 고급 프로젝트
- UI 컴포넌트 라이브러리 제작
- 반응형 대시보드 구현
- CSS 프레임워크 커스터마이징

## 🛠 개발 도구

### 필수 도구
1. **컴파일러**
   - node-sass
   - Dart Sass
   - LibSass

2. **개발 환경**
   - VS Code + Live Sass Compiler
   - Prepros
   - Webpack + sass-loader

### 추천 확장 프로그램
- SCSS IntelliSense
- SCSS Formatter
- SCSS Lint

## 📚 학습 리소스

### 공식 문서
- [Sass 공식 문서](https://sass-lang.com/documentation)
- [Sass Guidelines](https://sass-guidelin.es/)

### 온라인 강좌
- Udemy SCSS 강좌
- YouTube 튜토리얼
- Frontend Masters

## ✅ 체크리스트

### 기초 개념
- [ ] 변수 선언과 사용
- [ ] 중첩 규칙 이해
- [ ] 부모 선택자 참조
- [ ] 기본 믹스인 생성

### 중급 개념
- [ ] 복잡한 믹스인 작성
- [ ] Extend 패턴 활용
- [ ] 함수 사용법 숙지
- [ ] 모듈화 구현

### 고급 개념
- [ ] 조건문/반복문 활용
- [ ] 커스텀 함수 작성
- [ ] 성능 최적화
- [ ] 대규모 프로젝트 구조화
```

이 로드맵을 따라가면서 중요한 점:

1. **단계별 학습**
   - 기초부터 차근차근 진행
   - 각 단계별 실습 필수
   - 개념 이해 후 다음 단계로 진행

2. **실전 프로젝트 병행**
   - 배운 내용 즉시 적용
   - 점진적으로 복잡한 프로젝트 시도
   - 실제 사례 분석과 적용

3. **코드 리뷰와 리팩토링**
   - 작성한 코드 주기적 검토
   - 더 나은 방법 찾기
   - 커뮤니티 피드백 활용

이 내용은 `advanced/03_sass_scss.md`에 추가하면 좋을 것 같습니다.