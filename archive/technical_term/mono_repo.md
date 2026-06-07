<!-- TOC -->
  * [모노레포 (Monorepo)](#모노레포-monorepo)
    * [📚 요약 (Summary)](#-요약-summary)
    * [🔍 심층 탐구 (In-depth Exploration)](#-심층-탐구-in-depth-exploration)
      * [1. 모노레포 vs. 폴리레포](#1-모노레포-vs-폴리레포)
      * [2. 왜 모노레포를 사용하는가? (장점)](#2-왜-모노레포를-사용하는가-장점)
      * [3. 모노레포의 과제 및 고려사항 (단점)](#3-모노레포의-과제-및-고려사항-단점)
      * [4. 모노레포에 적합한 경우](#4-모노레포에-적합한-경우)
    * [💡 깨달은 점 (Insights)](#-깨달은-점-insights)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## 모노레포 (Monorepo)

### 📚 요약 (Summary)
최근 많은 기술 기업(Google, Facebook, Microsoft 등)에서 채택하고 있는 코드 관리 전략 중 하나입니다.
**모노레포(Monorepo)**는 **여러 개의 개별 프로젝트(라이브러리, 애플리케이션 등)의 소스 코드를 단일 버전 관리 시스템(예: Git) 저장소(Repository)에서 관리하는 소프트웨어 개발 전략**입니다. 이는 각 프로젝트마다 별도의 저장소를 가지는 **폴리레포(Polyrepo)** 또는 **멀티레포(Multirepo)** 방식과 대조됩니다.

모노레포의 핵심 아이디어는 코드베이스를 중앙 집중화하여 **코드 공유, 원자적 변경(Atomic Commits), 의존성 관리 단순화, 대규모 리팩토링 용이성, 협업 증진** 등의 이점을 얻는 것입니다. 하지만 동시에 빌드/테스트 시간 증가, 접근 제어 복잡성, 도구 지원 필요성 등의 과제도 안고 있습니다.

### 🔍 심층 탐구 (In-depth Exploration)

#### 1. 모노레포 vs. 폴리레포

*   **모노레포 (Monorepo):**
    *   하나의 저장소 안에 여러 프로젝트/패키지가 디렉토리 구조로 존재합니다.
    *   예: `my-monorepo/packages/project-a`, `my-monorepo/packages/project-b`, `my-monorepo/shared-library`
    *   모든 코드의 변경 이력이 하나의 저장소에서 관리됩니다.
*   **폴리레포 (Polyrepo / Multirepo):**
    *   각 프로젝트/패키지마다 별도의 저장소를 가집니다.
    *   예: `git clone project-a`, `git clone project-b`, `git clone shared-library`
    *   각 저장소는 독립적인 변경 이력과 버전 관리 전략을 가집니다.

#### 2. 왜 모노레포를 사용하는가? (장점)

*   **코드 공유 및 재사용 용이성 (Easy Code Sharing & Reuse):**
    *   공통 라이브러리나 컴포넌트를 쉽게 만들고 여러 프로젝트에서 바로 가져다 쓸 수 있습니다. 별도의 패키지 배포 및 버전 관리의 복잡성이 줄어듭니다.
*   **원자적 커밋/변경 (Atomic Commits/Changes):**
    *   여러 프로젝트에 걸친 변경 사항(예: API 변경과 해당 API를 사용하는 클라이언트 코드 변경)을 **하나의 커밋**으로 묶어서 처리할 수 있습니다. 이는 시스템 전체의 일관성을 유지하는 데 매우 중요하며, 변경 추적 및 롤백을 용이하게 합니다.
*   **간소화된 의존성 관리 (Simplified Dependency Management):**
    *   저장소 내 모든 프로젝트가 동일한 버전의 외부 라이브러리를 사용하도록 강제하기 쉬워 "의존성 지옥(Dependency Hell)" 문제를 완화할 수 있습니다. (물론, 이를 위한 도구 설정이 필요합니다.)
*   **대규모 리팩토링 용이성 (Easier Large-Scale Refactoring):**
    *   API 변경 시 해당 API를 사용하는 모든 코드를 한 번에 검색하고 수정하기 쉽습니다. 폴리레포에서는 각 저장소를 일일이 찾아다니며 수정하고 버전을 맞춰야 하는 번거로움이 있습니다.
*   **통합된 빌드, 테스트, 배포 (Unified Build, Test, Deploy):**
    *   전체 코드베이스에 걸쳐 일관된 CI/CD 파이프라인과 개발 도구를 적용하기 용이합니다. 변경된 부분만 빌드하고 테스트하는 최적화 도구를 활용할 수 있습니다.
*   **향상된 협업 및 가시성 (Improved Collaboration & Visibility):**
    *   모든 코드가 한곳에 있어 다른 팀이나 프로젝트의 코드를 쉽게 탐색하고 이해할 수 있으며, 팀 간 협업이 촉진될 수 있습니다.

#### 3. 모노레포의 과제 및 고려사항 (단점)

*   **빌드 및 테스트 시간 증가 (Increased Build & Test Times):**
    *   저장소의 크기가 커짐에 따라 전체 코드를 빌드하거나 테스트하는 데 시간이 오래 걸릴 수 있습니다. 이를 해결하기 위해 **영향받는 프로젝트만 식별하여 빌드/테스트하는 도구(예: Nx, Bazel, Lerna)**가 필수적입니다.
*   **저장소 크기 및 성능 (Repository Size & Performance):**
    *   모든 코드와 변경 이력이 누적되므로 Git 저장소의 크기가 매우 커질 수 있습니다. 이는 `clone`, `fetch` 등의 Git 작업 속도 저하를 유발할 수 있습니다. (부분 클론(Sparse Checkout), Shallow Clone 등의 기법 활용 필요)
*   **접근 제어 복잡성 (Access Control Complexity):**
    *   기본적으로 모든 개발자가 모든 코드에 접근할 수 있게 됩니다. 특정 프로젝트나 디렉토리에 대한 접근 권한을 세밀하게 제어해야 할 경우, 별도의 설정이나 도구(예: `CODEOWNERS` 파일, Bazel visibility)가 필요합니다.
*   **도구 지원 및 설정 복잡성 (Tooling & Setup Complexity):**
    *   효율적인 모노레포 관리를 위해서는 Yarn Workspaces, Lerna, Nx, Turborepo, Bazel 등 **전용 도구**의 도입과 학습이 거의 필수적입니다. 이러한 도구 설정 자체가 복잡할 수 있습니다.
*   **심리적 소유권 모호성 (Blurred Psychological Ownership):**
    *   개발자들이 특정 프로젝트에 대한 주인의식을 갖기 어려워질 수 있다는 우려도 있습니다. (팀 구조와 문화로 보완 필요)

#### 4. 모노레포에 적합한 경우

*   서로 밀접하게 관련된 여러 프로젝트 또는 마이크로서비스를 개발하는 경우
*   팀 간 코드 공유 및 협업이 매우 중요한 경우
*   대규모 리팩토링이 자주 필요한 경우
*   일관된 개발 환경과 도구 체인을 유지하고 싶은 경우
*   모노레포 관리 도구를 도입하고 운영할 역량이 있는 경우

### 💡 깨달은 점 (Insights)

모노레포는 단순히 모든 코드를 한 저장소에 넣는 것을 넘어, **개발 워크플로우와 협업 방식을 바꾸는 전략적인 선택**입니다. 코드 공유, 원자적 변경, 리팩토링 용이성 등 강력한 이점을 제공하지만, 그만큼 규모가 커졌을 때의 성능 문제나 복잡성을 해결하기 위한 **적절한 도구와 프로세스**가 뒷받침되어야 합니다.

백엔드 개발자로서 모노레포 환경에서 작업하게 된다면, 프로젝트 간의 의존성 관리, 공유 모듈 활용, CI/CD 파이프라인 최적화(변경된 부분만 빌드/테스트) 등에 익숙해지는 것이 중요합니다. 이는 특히 여러 마이크로서비스나 관련 라이브러리를 함께 개발하는 환경에서 생산성을 크게 높일 수 있습니다.

---

### 기억해두면 좋은 영어 표현

*   **Monorepo:** 모노레포 (Single Repository)
*   **Polyrepo / Multirepo:** 폴리레포 / 멀티레포 (Multiple Repositories)
*   **Repository (Repo):** 저장소
*   **Package / Project:** 패키지 / 프로젝트 (모노레포 내의 개별 단위)
*   **Code Sharing:** 코드 공유
*   **Code Reuse:** 코드 재사용
*   **Atomic Commit / Atomic Change:** 원자적 커밋 / 원자적 변경
*   **Dependency Management:** 의존성 관리
*   **Dependency Hell:** 의존성 지옥
*   **Refactoring:** 리팩토링
*   **Visibility:** 가시성
*   **Collaboration:** 협업
*   **Build Time:** 빌드 시간
*   **Test Time:** 테스트 시간
*   **Access Control:** 접근 제어
*   **Tooling:** 도구 (집합)
*   **Workspace:** 워크스페이스 (Yarn/NPM 등에서 모노레포 내 패키지 관리 단위)
*   **Affected Projects:** 영향받는 프로젝트 (변경 사항으로 인해 빌드/테스트가 필요한 프로젝트)

### 영어로 질문한다면?

*   "What is a monorepo and how does it compare to a polyrepo approach?"
*   "What are the main advantages of using a monorepo?"
*   "What are the challenges or disadvantages of adopting a monorepo?"
*   "What kind of tooling is typically required for managing a monorepo effectively?" (e.g., Lerna, Nx, Bazel, Turborepo)
*   "When is it appropriate to use a monorepo strategy?"

### 도움될 만한 정보

*   **모노레포 도구:**
    *   **JavaScript/TypeScript:** Yarn Workspaces, NPM Workspaces, Lerna, Nx, Turborepo
    *   **General Purpose / Multi-language:** Bazel (Google), Buck (Facebook), Pants
    *   이러한 도구들은 의존성 관리, 스크립트 실행, 변경된 패키지 감지, 빌드/테스트 최적화 등의 기능을 제공합니다.
*   **CI/CD 최적화:** 모노레포 환경에서는 전체 코드를 매번 빌드하고 테스트하는 것은 비효율적입니다. CI/CD 파이프라인에서 변경된 프로젝트와 그에 의존하는 프로젝트만 식별하여 처리하는 전략이 중요합니다. (Nx, Turborepo 등이 이 기능 지원)
*   **팀 구조 및 문화:** 모노레포는 기술적인 측면 외에도 팀 간의 소통과 협업 방식에 영향을 미칩니다. 성공적인 도입을 위해서는 조직 문화적인 고려도 필요합니다.
*   **이직 관련:** Google, Meta, Microsoft, Uber 등 많은 대형 기술 기업들이 모노레포를 사용하고 있으며, 스타트업 중에서도 모노레포를 채택하는 경우가 늘고 있습니다. 모노레포 환경에서의 개발 경험이나 관련 도구(특히 Nx, Turborepo, Bazel 등) 사용 경험은 이직 시 긍정적인 요소가 될 수 있습니다.