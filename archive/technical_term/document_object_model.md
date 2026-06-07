<!-- TOC -->
  * [DOM (Document Object Model) - 문서 객체 모델](#dom-document-object-model---문서-객체-모델)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🌳 DOM의 구조: 트리 (Tree Structure)](#-dom의-구조-트리-tree-structure)
    * [⚙️ DOM의 역할 및 중요성](#-dom의-역할-및-중요성)
    * [DOM vs HTML](#dom-vs-html)
    * [💡 관련 개념: Virtual DOM](#-관련-개념-virtual-dom)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## DOM (Document Object Model) - 문서 객체 모델
웹 개발, 특히 프론트엔드 개발에서 매우 핵심적인 개념입니다.

### 📚 요약 (Summary)

**DOM**은 웹 브라우저가 HTML이나 XML 문서를 로드한 후, 해당 문서의 **구조화된 표현(structured representation)**을 메모리에 생성하는 것입니다. 이 모델은 문서를 **객체(Object)의 트리(Tree) 구조**로 표현하며, 각 객체는 문서의 한 부분(요소, 속성, 텍스트 등)을 나타냅니다. DOM은 프로그래밍 언어(주로 JavaScript)가 문서의 **구조, 내용, 스타일**에 접근하고 **동적으로 수정**할 수 있도록 하는 **API(Application Programming Interface)** 역할을 합니다. 즉, 웹 페이지를 살아있는, 상호작용 가능한 개체로 만드는 기반 기술입니다.

### 🌳 DOM의 구조: 트리 (Tree Structure)

브라우저가 HTML 문서를 읽어들일 때, 각 태그와 태그 안의 텍스트 등을 각각의 **노드(Node)** 객체로 변환하여 트리 구조를 만듭니다.

*   **문서 노드 (Document Node):** 전체 문서를 나타내는 최상위 노드 (`document` 객체).
*   **요소 노드 (Element Node):** HTML 태그 (예: `<div>`, `<h1>`, `<p>`)를 나타냅니다. 요소 노드는 다른 요소 노드나 텍스트 노드를 자식으로 가질 수 있습니다.
*   **텍스트 노드 (Text Node):** HTML 요소 내의 실제 텍스트 내용을 나타냅니다. 요소 노드의 자식입니다.
*   **속성 노드 (Attribute Node):** HTML 요소의 속성 (예: `class="abc"`, `id="main"`, `src="image.jpg"`)을 나타냅니다. 속성 노드는 요소 노드에 속하지만, 트리 구조상 자식 노드로 취급되지는 않습니다. (JavaScript에서는 요소 객체의 프로퍼티로 접근하는 경우가 많습니다.)
*   **주석 노드 (Comment Node):** HTML 주석 (`<!-- 주석 -->`)을 나타냅니다.

**예시:**

다음과 같은 HTML 코드가 있다면:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Page</title>
</head>
<body>
  <h1>Welcome!</h1>
  <p>Hello, DOM!</p>
</body>
</html>
```

DOM 트리는 대략 다음과 같은 구조로 표현될 수 있습니다.

```
Document
└── html
    ├── head
    │   ├── #text (공백)
    │   ├── title
    │   │   └── #text ("My Page")
    │   └── #text (공백)
    └── body
        ├── #text (공백)
        ├── h1
        │   └── #text ("Welcome!")
        ├── #text (공백)
        ├── p
        │   └── #text ("Hello, DOM!")
        └── #text (공백)
```

### ⚙️ DOM의 역할 및 중요성

1.  **문서 접근 및 탐색:** JavaScript는 `document` 객체를 통해 DOM 트리의 특정 노드(요소)에 접근할 수 있습니다. (예: `document.getElementById('myId')`, `document.querySelector('.myClass')`)
2.  **문서 내용 및 구조 수정:** JavaScript를 사용하여 노드를 생성, 추가, 삭제하거나 노드의 내용(텍스트), 속성(attribute), 스타일(CSS)을 변경할 수 있습니다. 이를 **DOM 조작(DOM Manipulation)**이라고 합니다.
    *   텍스트 변경: `element.textContent = 'New Text'`
    *   HTML 내용 변경: `element.innerHTML = '<span>New Content</span>'`
    *   속성 변경: `element.setAttribute('class', 'new-class')`
    *   스타일 변경: `element.style.color = 'red'`
    *   요소 추가/삭제: `parentElement.appendChild(newElement)`, `element.remove()`
3.  **이벤트 처리 (Event Handling):** 사용자의 행동(클릭, 키보드 입력 등)이나 브라우저의 상태 변화(페이지 로딩 완료 등) 같은 **이벤트(Event)**를 감지하고, 특정 JavaScript 코드를 실행하여 상호작용을 구현할 수 있습니다. (예: `element.addEventListener('click', function() { ... })`)

결국 DOM은 **정적인 HTML 문서를 동적인 웹 페이지로 만드는 핵심 메커니즘**입니다. JavaScript가 웹 페이지와 상호작용하는 표준적인 방법입니다.

### DOM vs HTML

*   **HTML:** 웹 페이지의 **구조와 내용**을 정의하는 마크업 언어입니다. 브라우저가 읽어들일 **소스 코드**입니다.
*   **DOM:** 브라우저가 HTML 소스 코드를 **해석(parsing)**하여 메모리에 생성한 **객체 모델**입니다. JavaScript가 상호작용하는 **실제 대상**입니다.

DOM은 HTML 문서를 기반으로 만들어지지만, 항상 원본 HTML과 100% 동일하지는 않습니다. 예를 들어, HTML 문법 오류가 있을 경우 브라우저가 이를 교정하여 DOM을 생성할 수 있으며, JavaScript에 의해 DOM이 동적으로 변경될 수도 있습니다.

### 💡 관련 개념: Virtual DOM

React, Vue.js 같은 현대 JavaScript 프레임워크들은 실제 DOM을 직접 조작하는 대신 **Virtual DOM(가상 DOM)**이라는 개념을 사용합니다. Virtual DOM은 실제 DOM의 구조를 모방한 가벼운 JavaScript 객체입니다. 상태(데이터)가 변경되면, 프레임워크는 새로운 Virtual DOM 트리를 생성하고 이전 Virtual DOM 트리와 비교하여 변경된 부분만 실제 DOM에 효율적으로 업데이트합니다. 이는 실제 DOM 조작 비용이 비싸기 때문에 성능을 최적화하기 위한 기법입니다.

---

### 기억해두면 좋은 영어 표현

*   **DOM (Document Object Model):** 문서 객체 모델
*   **Node:** 노드 (트리의 기본 단위)
*   **Element Node:** 요소 노드
*   **Text Node:** 텍스트 노드
*   **Attribute Node:** 속성 노드
*   **Document Node:** 문서 노드
*   **Tree Structure:** 트리 구조
*   **DOM Manipulation:** DOM 조작 (DOM을 변경하는 행위)
*   **Parsing:** 파싱 (문서를 해석하여 구조를 이해하는 과정)
*   **Rendering:** 렌더링 (DOM 트리와 CSS를 기반으로 화면에 그리는 과정)
*   **Event Handling:** 이벤트 처리
*   **Event Listener:** 이벤트 리스너 (특정 이벤트를 감지하는 함수)
*   **`document` object:** `document` 객체 (DOM 트리의 진입점)
*   **`getElementById`, `querySelector`, `querySelectorAll`:** DOM 요소 선택 메서드
*   **`createElement`, `appendChild`, `removeChild`, `remove`:** DOM 구조 변경 메서드
*   **`innerHTML`, `textContent`, `innerText`:** 요소 내용 접근/변경 프로퍼티
*   **`setAttribute`, `getAttribute`:** 요소 속성 접근/변경 메서드
*   **`style` property:** 요소 스타일 접근/변경 프로퍼티
*   **Virtual DOM (VDOM):** 가상 DOM

### 영어로 질문한다면?

*   "What is the DOM (Document Object Model)?"
*   "How does the browser create the DOM tree from HTML?"
*   "Can you explain the tree structure of the DOM (nodes like element, text, attribute)?"
*   "What is DOM manipulation, and how is it done using JavaScript?"
*   "What's the difference between the DOM and the source HTML?"
*   "How does JavaScript interact with the DOM?"
*   "What is the purpose of the Virtual DOM used in frameworks like React?"

### 도움될 만한 정보

*   **프론트엔드 개발의 기본:** DOM에 대한 이해는 프론트엔드 개발의 가장 기초적이면서도 필수적인 지식입니다. JavaScript로 웹 페이지를 동적으로 만들려면 DOM을 반드시 이해해야 합니다.
*   **백엔드 개발자와의 관련성:** 백엔드 개발자라도 Server-Side Rendering (SSR)을 하거나, 웹 크롤링, 또는 프론트엔드 개발자와 협업 시 DOM의 기본 구조와 작동 방식을 이해하는 것이 도움이 됩니다.
*   **성능 고려:** DOM 조작은 비교적 비용이 큰 작업입니다. 불필요하거나 비효율적인 DOM 조작은 웹 페이지 성능 저하의 주요 원인이 될 수 있으므로 주의해야 합니다. (이 때문에 Virtual DOM이 등장했습니다.)
*   **이직 시 어필 포인트:** DOM의 개념, 구조, 조작 방법, 그리고 성능 이슈(예: reflow, repaint)에 대한 이해를 보여주는 것은 탄탄한 웹 개발 기본기를 어필하는 데 중요합니다. Virtual DOM과의 차이점을 설명할 수 있다면 더욱 좋습니다.