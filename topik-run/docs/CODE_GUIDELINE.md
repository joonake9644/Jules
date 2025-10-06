# 코딩 가이드라인 (Coding Guideline) - TOPIK RUN

이 문서는 TOPIK RUN 프로젝트의 코드 품질과 일관성을 유지하기 위한 개발 규칙을 정의합니다. 모든 기여자는 이 가이드라인을 따라야 합니다.

## 1. 기본 원칙 (Core Principles)

*   **Clean Code:** 가독성을 최우선으로 합니다. 다른 사람이 내 코드를 쉽게 이해할 수 있도록 작성합니다.
*   **TDD (Test-Driven Development):** 기능 구현 전 테스트 코드를 먼저 작성하는 것을 원칙으로 합니다. 이는 안정적인 소프트웨어 개발을 보장합니다.
*   **DRY (Don't Repeat Yourself):** 중복을 피합니다. 재사용 가능한 로직은 함수나 컴포넌트로 분리하여 사용합니다. (커서룰: 중복 방지)

## 2. 언어 및 스타일 (Language & Style)

*   **언어:** **TypeScript**를 사용합니다. `any` 타입 사용을 최대한 지양하고, 명시적인 타입을 정의합니다.
*   **스타일 가이드:** **Prettier**와 **ESLint**를 사용하여 코드 스타일을 강제합니다.
    *   ESLint 설정은 `eslint-config-airbnb-typescript`를 기반으로 합니다.
    *   IDE에 Prettier, ESLint 플러그인을 설치하고 '저장 시 자동 포맷' 기능을 활성화하는 것을 권장합니다.
*   **들여쓰기:** 2개의 스페이스(space)를 사용합니다.
*   **문자열:** 작은따옴표(`'`) 사용을 원칙으로 하되, JSX 내에서는 큰따옴표(`"`)를 사용합니다.

## 3. 명명 규칙 (Naming Conventions)

*   **변수/함수:** `camelCase` (e.g., `userScore`, `calculateTotal`)
*   **상수:** `UPPER_SNAKE_CASE` (e.g., `MAX_QUIZ_COUNT`)
*   **컴포넌트/클래스/인터페이스:** `PascalCase` (e.g., `QuizCard`, `IUser`)
*   **파일:**
    *   React 컴포넌트 파일: `PascalCase` (e.g., `QuizCard.tsx`)
    *   그 외 파일(유틸리티, 설정 등): `camelCase` (e.g., `dateUtils.ts`)
*   **Boolean 변수:** `is`, `has`, `should` 등의 접두사를 사용합니다. (e.g., `isLoggedIn`, `hasPermissions`)

## 4. 컴포넌트 설계 (Component Design)

*   **원자적 설계 (Atomic Design):** 컴포넌트를 가능한 한 작고 재사용 가능한 단위(Atoms, Molecules, Organisms)로 분리하여 설계합니다.
*   **단일 책임 원칙 (Single Responsibility Principle):** 하나의 컴포넌트는 하나의 기능만 책임지도록 합니다.
*   **Props:**
    *   Props는 3개 이상이 되면 객체로 묶어서 전달하는 것을 고려합니다.
    *   TypeScript 인터페이스를 사용하여 Props의 타입을 명확하게 정의합니다.
*   **디렉토리 구조:** 기능별로 컴포넌트를 그룹화합니다.
    ```
    src/
    ├── components/
    │   ├── common/
    │   │   ├── Button.tsx
    │   │   └── Input.tsx
    │   └── quiz/
    │       ├── QuizCard.tsx
    │       └── QuizResult.tsx
    ```

## 5. Git 사용 규칙 (Git Workflow)

*   **브랜치 전략:** **Git Flow**를 따릅니다.
    *   `main`: 배포 가능한 프로덕션 코드
    *   `develop`: 다음 릴리즈를 위한 개발 브랜치
    *   `feature/기능-요약`: 신규 기능 개발 (`feature/login-page`)
    *   `hotfix/이슈-요약`: 긴급한 버그 수정
*   **커밋 메시지:** **Conventional Commits** 규칙을 준수합니다.
    *   **형식:** `<type>(<scope>): <subject>`
    *   **예시:**
        *   `feat(auth): add email login functionality`
        *   `fix(quiz): correct answer validation logic`
        *   `docs(readme): update project description`
        *   `style(common): apply prettier to all files`
        *   `refactor(user): simplify user data fetching`
        *   `test(auth): add unit tests for login component`

## 6. 테스트 (Testing)

*   **프레임워크:** **Jest**와 **React Testing Library**를 사용합니다.
*   **테스트 대상:**
    *   **Unit Test:** 개별 함수, 유틸리티, 컴포넌트의 동작을 테스트합니다.
    *   **Integration Test:** 여러 컴포넌트가 함께 동작하는 시나리오를 테스트합니다.
*   **규칙:** 모든 새로운 기능과 버그 수정은 반드시 테스트 코드를 동반해야 합니다. 코드 커버리지 80% 이상을 목표로 합니다.

이 가이드라인은 프로젝트의 건강한 성장을 위한 약속입니다. 지속적으로 논의하고 개선해 나갑니다.