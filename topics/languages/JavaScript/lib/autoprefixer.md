# Autoprefixer

Autoprefixer는 PostCSS의 플러그인으로, CSS에 자동으로 벤더 프리픽스(Vendor Prefix)를 추가해주는 도구입니다.

## 주요 특징

### 1. 자동 벤더 프리픽스 관리
```css
/* 작성하는 CSS */
.example {
    display: flex;
    user-select: none;
}

/* Autoprefixer 적용 후 */
.example {
    display: -webkit-box;
    display: -ms-flexbox;
    display: flex;
    -webkit-user-select: none;
       -moz-user-select: none;
        -ms-user-select: none;
            user-select: none;
}
```

### 2. Can I Use 데이터베이스 활용
- 실제 브라우저 점유율 데이터 기반
- 필요한 프리픽스만 추가
- 불필요한 프리픽스 자동 제거

## 설정 방법

### 1. 설치
```bash
npm install -D autoprefixer
```

### 2. PostCSS 설정에 추가
```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('autoprefixer')
  ]
}
```

### 3. 브라우저 타겟 설정
```json
// package.json
{
  "browserslist": [
    "> 1%",           // 전 세계 점유율 1% 이상
    "last 2 versions", // 최신 2개 버전
    "not dead",       // 아직 사용되는 브라우저
    "not IE 11"       // IE 11 제외
  ]
}
```

## 자주 사용되는 속성 예시

### 1. Flexbox
```css
/* 입력 */
.container {
  display: flex;
  flex-direction: column;
}

/* 출력 */
.container {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-orient: vertical;
  -webkit-box-direction: normal;
      -ms-flex-direction: column;
          flex-direction: column;
}
```

### 2. Grid
```css
/* 입력 */
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

/* 출력 */
.grid {
  display: -ms-grid;
  display: grid;
  -ms-grid-columns: 1fr 1fr 1fr;
  grid-template-columns: repeat(3, 1fr);
}
```

## 실무 활용 팁

### 1. 개발 시 주의사항
- 순수 CSS 속성만 작성
- 프리픽스는 Autoprefixer가 자동 처리
- 불필요한 수동 프리픽스 작성 금지

### 2. 성능 최적화
```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('autoprefixer')({
      // 필요한 경우 캐시 활성화
      cascade: false
    })
  ]
}
```

### 3. 디버깅
```bash
# 터미널에서 지원 브라우저 확인
npx autoprefixer --info
```