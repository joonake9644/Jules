# 디자인 가이드 (Design Guide) - TOPIK RUN

이 문서는 TOPIK RUN 프로젝트의 시각적 정체성과 디자인 시스템의 기초를 정의합니다. 일관되고 직관적인 사용자 경험(UX) 제공을 목표로 합니다.

## 1. 로고 (Logo)

*   **컨셉:** 달리는 사람의 형상과 체크 표시(✓)를 결합하여 '학습 레이스 완주'와 '정답'이라는 중의적 의미를 표현합니다.
*   **색상:** 메인 색상인 `Primary Blue`를 사용합니다.
*   **활용:** 앱 헤더, 로딩 화면, 파비콘(Favicon) 등에 사용됩니다.
    *   (추후 로고 이미지 파일 링크 추가)

## 2. 색상 팔레트 (Color Palette)

색상은 사용자의 행동을 유도하고 정보를 명확하게 전달하는 중요한 역할을 합니다.

| 역할 | 색상명 | HEX 코드 | 설명 |
| :--- | :--- | :--- | :--- |
| **Primary** | `Primary Blue` | `#007AFF` | 핵심 CTA 버튼, 링크, 주요 아이콘 등 |
| **Secondary** | `Light Blue` | `#EAF2FF` | 보조 버튼, 배경 하이라이트 등 |
| **Accent** | `Vibrant Orange` | `#FF9500` | 포인트, 메달, 이벤트 강조 등 |
| **Success** | `Success Green` | `#34C759` | 정답, 성공, 완료 메시지 |
| **Error** | `Error Red` | `#FF3B30` | 오답, 실패, 경고 메시지 |
| **Text** | `Black` | `#1C1C1E` | 본문 텍스트 |
| **Text (Sub)**| `Gray` | `#8E8E93` | 부가 정보, 비활성화된 텍스트 |
| **Background**| `Off-White`| `#F2F2F7` | 앱 전체 배경 |
| **Surface** | `White` | `#FFFFFF` | 카드, 모달 등 콘텐츠 영역 배경 |

## 3. 타이포그래피 (Typography)

가독성 높은 학습 경험을 위해 Pretendard 폰트를 기본으로 사용합니다.

*   **기본 폰트:** `Pretendard` (웹폰트)
*   **언어별 폰트 스택:**
    *   `font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;`

| 사용처 | 크기 (font-size) | 굵기 (font-weight) |
| :--- | :--- | :--- |
| **H1 (페이지 제목)** | 28px | 700 (Bold) |
| **H2 (섹션 제목)** | 22px | 700 (Bold) |
| **H3 (카드 제목)** | 18px | 600 (Semi-bold) |
| **Body (본문)** | 16px | 400 (Regular) |
| **Caption (부가설명)**| 14px | 400 (Regular) |
| **Button (버튼)** | 16px | 500 (Medium) |

## 4. 아이콘 (Icons)

*   **라이브러리:** `react-icons` 또는 `Feather Icons` 사용을 권장합니다.
*   **스타일:** 일관성을 위해 하나의 아이콘 라이브러리에서만 아이콘을 사용합니다. 스타일은 간결하고 명확한 Line 아이콘을 기본으로 합니다.
*   **크기:** 24x24px 를 기본으로 하며, 필요에 따라 16x16, 32x32 크기를 사용합니다.

## 5. 컴포넌트 스타일 (Component Style)

*   **버튼 (Button):**
    *   **Primary:** `Primary Blue` 배경, 흰색 텍스트, `8px` `border-radius`.
    *   **Secondary:** `Light Blue` 배경, `Primary Blue` 텍스트, `8px` `border-radius`.
    *   **Disabled:** `Gray` 배경, `White` 텍스트.
*   **카드 (Card):**
    *   `White` 배경, `16px` `padding`, `12px` `border-radius`.
    *   `box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);` 로 부드러운 그림자 효과를 줍니다.
*   **입력창 (Input):**
    *   `White` 배경, `Gray` 테두리(`border`).
    *   Focus 시 테두리 색상을 `Primary Blue`로 변경하여 사용자에게 시각적 피드백을 줍니다.

이 가이드는 살아있는 문서이며, 프로젝트가 진행됨에 따라 지속적으로 업데이트됩니다.