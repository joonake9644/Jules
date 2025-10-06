# 기술 요구사항 명세서 (Technical Requirements Document) - TOPIK RUN

## 1. 시스템 아키텍처 (System Architecture)

TOPIK RUN은 서버리스 아키텍처를 기반으로 구축됩니다. 클라이언트는 Next.js를 사용하여 Vercel에 배포하고, 백엔드 로직, 데이터베이스, 인증은 Google Firebase 서비스를 활용합니다.

*   **Client (Frontend):** Next.js (React Framework)
    *   **Deployment:** Vercel (CI/CD 자동화)
*   **Backend as a Service (BaaS):** Firebase
    *   **Authentication:** Firebase Authentication (이메일/비밀번호, 소셜 로그인)
    *   **Database:** Firestore (NoSQL 데이터베이스)
    *   **Serverless Functions:** Firebase Functions (API 로직, 백그라운드 작업)
    *   **Storage:** Firebase Storage (이미지 등 정적 파일 저장)

이 아키텍처는 초기 개발 속도가 빠르고, 트래픽 증가에 따른 확장성이 뛰어나며, 인프라 관리 부담을 최소화하는 장점이 있습니다.

## 2. 데이터베이스 설계 (ERD - Entity-Relationship Diagram)

Firestore는 NoSQL 데이터베이스이므로 관계형 데이터베이스의 전통적인 ERD와는 다소 차이가 있습니다. 여기서는 주요 컬렉션(Collection)과 문서(Document) 구조를 중심으로 설계합니다.

*   **`users` 컬렉션**
    *   `{userId}` (문서 ID)
        *   `email`: String (인증 이메일)
        *   `name`: String (이름)
        *   `nationality`: String (국적, e.g., "RU", "VN")
        *   `initialLevel`: Number (초기 레벨, 1-6)
        *   `currentPoints`: Number (현재 포인트)
        *   `createdAt`: Timestamp

*   **`quizzes` 컬렉션**
    *   `{quizId}` (문서 ID)
        *   `level`: Number (문제 난이도, 1-6)
        *   `type`: String (e.g., "읽기", "듣기")
        *   `question`: String (문제)
        *   `options`: Array<String> (선택지)
        *   `answer`: Number (정답 인덱스)
        *   `explanation_ko`: String (한국어 해설)
        *   `explanation_en`: String (영어 해설)
        *   `explanation_...`: String (기타 언어 해설)

*   **`userQuizHistory` 컬렉션**
    *   `{historyId}` (문서 ID)
        *   `userId`: String (사용자 ID)
        *   `quizId`: String (문제 ID)
        *   `userAnswer`: Number (사용자 제출 답안)
        *   `isCorrect`: Boolean (정답 여부)
        *   `solvedAt`: Timestamp

## 3. API 명세 (API Specification) - Firebase Functions

향후 필요한 서버 측 로직은 Firebase Functions를 통해 구현합니다.

*   **`POST /submitQuiz`**
    *   **설명:** 사용자가 제출한 퀴즈 답안을 채점하고 결과를 저장합니다.
    *   **Request Body:** `{ userId: string, quizId: string, answer: number }`
    *   **Response:** `{ isCorrect: boolean, newPoints: number }`

*   **`GET /getDailyQuizzes`**
    *   **설명:** 사용자의 레벨에 맞는 오늘의 퀴즈 5개를 가져옵니다.
    *   **Request Query:** `?level=3`
    *   **Response:** `Array<Quiz>`

*   **`POST /calculateMonthlyResult`**
    *   **설명:** (스케줄링 함수) 월간 테스트 결과를 집계하고 우승자를 선정합니다.
    *   **실행:** 매월 1일 자정에 자동으로 실행.

## 4. 프레임워크 및 라이브러리 (Frameworks & Libraries)

*   **Frontend:**
    *   `next`: ^13.0.0
    *   `react`: ^18.0.0
    *   `react-dom`: ^18.0.0
    *   `typescript`: ^5.0.0
    *   `styled-components` 또는 `tailwindcss`: (UI 스타일링)
*   **Backend (Firebase):**
    *   `firebase`: ^9.0.0
    *   `firebase-admin`: ^11.0.0

## 5. 코드 품질 및 개발 규칙 (Code Quality & Conventions)

*   **언어:** TypeScript
*   **스타일 가이드:** ESLint, Prettier (Airbnb 스타일 가이드 기반)
*   **커밋 메시지:** Conventional Commits 규칙 준수 (e.g., `feat: Add login page`)
*   **브랜치 전략:** Git Flow (feature -> develop -> release -> main)
*   **테스트:** Jest, React Testing Library를 사용한 TDD(Test-Driven Development) 접근. 컴포넌트 단위 테스트 및 통합 테스트 작성.

## 6. 배포 (Deployment)

*   **플랫폼:** Vercel
*   **프로세스:** `develop` 브랜치에 push/merge 시 자동으로 개발 환경에 배포. `main` 브랜치에 push/merge 시 자동으로 프로덕션 환경에 배포. Vercel의 CI/CD 기능을 최대한 활용합니다.