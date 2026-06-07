Parcel은 설정이 필요 없는(zero-configuration) 웹 애플리케이션 번들러입니다. 특히 초보자들이 쉽게 사용할 수 있도록 설계되었습니다.

## 1. Parcel 설치 및 설정

```bash
# 1. Node.js 설치 확인
nvm install node  # 최신 버전
# 또는 
nvm install 18    # LTS 버전

# 2. Parcel 설치
npm install -g parcel-bundler    # 전역 설치
# 또는
npm install parcel --save-dev    # 프로젝트에만 설치
```

## 2. 프로젝트 설정

```bash
# 1. 프로젝트 초기화
mkdir my-parcel-project
cd my-parcel-project
npm init -y

# 2. package.json 스크립트 추가
```

```json
{
  "scripts": {
    "start": "parcel index.html",
    "build": "parcel build index.html"
  }
}
```

## 3. 기본 파일 구조
```
my-parcel-project/
├── src/
│   ├── index.js
│   └── styles.css
├── index.html
├── package.json
└── node_modules/
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Parcel Project</title>
    <link rel="stylesheet" href="./src/styles.css">
</head>
<body>
    <div id="app"></div>
    <script src="./src/index.js"></script>
</body>
</html>
```

## 4. Parcel의 주요 특징

### 📦 자동 변환 지원
- JavaScript (ES6+)
- CSS, SCSS, LESS
- JSX
- TypeScript
- 이미지 파일
- JSON

### 🚀 주요 기능
1. **빠른 빌드 속도**
   ```bash
   npm run start  # 개발 서버 실행
   npm run build  # 프로덕션 빌드
   ```

2. **자동 변환과 번들링**
   ```javascript
   // 이미지 import
   import imageUrl from './image.jpg'

   // CSS import
   import './styles.css'
   ```

3. **자동 환경 설정**
    - Babel
    - PostCSS
    - HMR (Hot Module Replacement)

## 5. 실제 사용 예시

```javascript
// index.js
import { greeting } from './greeting'
import './styles.css'

document.getElementById('app').innerHTML = greeting('World')
```

```css
/* styles.css */
.greeting {
    color: blue;
    font-size: 24px;
}
```

```javascript
// greeting.js
export const greeting = (name) => {
    return `<h1 class="greeting">Hello, ${name}!</h1>`
}
```

## 🌟 유용한 영어 표현
- "Setting up a zero-configuration bundler"
- "How to use Parcel bundler"
- "Quick start with Parcel"

## 💡 개발 팁
1. **개발 서버 사용**
   ```bash
   parcel index.html --open  # 브라우저 자동 열기
   ```

2. **프로덕션 빌드**
   ```bash
   parcel build index.html --no-source-maps  # 소스맵 제외
   ```

3. **포트 변경**
   ```bash
   parcel index.html -p 3000
   ```

## 🎯 이직 관련 팁
1. Parcel은 빠른 프로토타이핑에 적합
2. Webpack 대비 설정이 간단하여 소규모 프로젝트에 이상적
3. 모던 웹 개발 도구 경험으로 어필 가능
4. 번들러 이해도는 프론트엔드 개발자의 필수 역량

## ⚠️ 주의사항
1. 대규모 프로젝트는 Webpack 고려
2. 특별한 최적화가 필요한 경우 추가 설정 필요
3. 빌드 크기 모니터링 필요

## 💡 추가 설정 예시
```javascript
// .postcssrc
{
  "plugins": {
    "autoprefixer": {
      "browsers": ["> 1%", "last 2 versions"]
    }
  }
}
```

```javascript
// .babelrc
{
  "presets": ["@babel/preset-env"]
}
```
