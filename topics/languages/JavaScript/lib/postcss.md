# PostCSS

PostCSS는 CSS 후처리기(Post-processor)로, JavaScript를 사용하여 CSS를 변환하는 도구입니다.

## 주요 특징

### 1. 플러그인 기반 아키텍처
- 필요한 기능만 선택적으로 사용 가능
- 수백 개의 플러그인 생태계 보유
- 프로젝트 요구사항에 맞춤 구성 가능

### 2. 대표적인 플러그인들
```markdown
- autoprefixer: 벤더 프리픽스 자동 추가
- postcss-preset-env: 최신 CSS 기능 사용
- cssnano: CSS 최적화
- postcss-nested: CSS 중첩 문법 지원
```

### 3. 사용 예시

```css
/* 입력 CSS */
.example {
  & .child {
    background: #fff;
    display: grid;
  }
}

/* PostCSS 처리 후 */
.example .child {
  background: #fff;
  display: grid;
}
```

## 설정 방법

### 1. 기본 설치
```bash
npm install -D postcss
```

### 2. 설정 파일 생성
```javascript
// postcss.config.js
module.exports = {
  plugins: [
    // 사용할 플러그인들
  ]
}
```

### 3. 빌드 도구와 통합
```javascript
// webpack.config.js 예시
module: {
  rules: [
    {
      test: /\.css$/,
      use: ['style-loader', 'css-loader', 'postcss-loader']
    }
  ]
}
```

## PostCSS의 장점

### 1. 성능
- 필요한 기능만 포함하여 빌드 크기 최적화
- 빠른 처리 속도

### 2. 유연성
- 다양한 플러그인 조합 가능
- 커스텀 플러그인 제작 가능

### 3. 현대적 개발 환경
- 최신 CSS 기능 사용 가능
- 자동화된 최적화

## 실제 사용 사례

### 1. 기본적인 변환
```css
/* 입력 */
.card {
  @media (min-width: 768px) {
    width: 50%;
  }
}

/* 출력 */
@media (min-width: 768px) {
  .card {
    width: 50%;
  }
}
```

### 2. 변수 사용
```css
/* 입력 */
:root {
  --main-color: blue;
}
.button {
  color: var(--main-color);
}

/* 출력 - 브라우저 지원에 따라 처리 */
.button {
  color: blue;
  color: var(--main-color);
}
```

### 3. package.json
~~~json
"browserslist": [
  "> 1%",
  "last 2 versions"
]
~~~
> 1% 이상 점유율을 가진, 최근 2개 버전에 대해서 