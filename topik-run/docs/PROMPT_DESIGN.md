# 프롬프트 디자인 (Prompt Design) - TOPIK RUN with Gemini API

이 문서는 TOPIK RUN의 문제 은행을 확장하기 위해 Gemini API를 활용할 때, 일관되고 양질의 문제를 생성하기 위한 프롬프트 구조를 정의합니다.

## 1. 프롬프트 기본 원칙 (Prompting Principles)

*   **명확한 역할 부여 (Assign a Role):** 프롬프트 시작 시, Gemini API에 "당신은 한국어 교육 전문가이자 TOPIK 시험 출제위원입니다." 와 같이 구체적인 역할을 부여하여 전문성을 유도합니다.
*   **구체적인 지시 (Be Specific):** 생성하고자 하는 문제의 TOPIK 급수, 유형, 주제, 형식 등을 매우 구체적으로 명시합니다.
*   **구조화된 출력 요구 (Request a Structured Output):** 답변을 JSON 형식으로 요청하여 파싱 및 데이터베이스 저장이 용이하도록 합니다.
*   **예시 제공 (Provide Examples):** 원하는 결과물의 예시를 1~2개 제공하여(Few-shot Prompting), API가 결과물의 형식과 스타일을 더 잘 이해하도록 돕습니다.

## 2. 문제 생성 프롬프트 (Prompt for Generating Quizzes)

### 2.1. 읽기 문제 (Reading Comprehension)

**[역할 부여]**
당신은 한국어 교육 전문가이자 TOPIK 시험 출제위원입니다.

**[핵심 임무]**
아래의 조건에 맞춰 TOPIK 읽기 시험 문제를 생성해 주세요.

**[조건]**
1.  **TOPIK 급수:** 3급
2.  **문제 유형:** 내용 일치 (제시된 지문을 읽고 내용과 일치하는 선택지 고르기)
3.  **지문 주제:** 대학교 동아리 활동 안내
4.  **출력 형식:** 아래의 JSON 구조를 반드시 준수해야 합니다.
    *   `level`: (Number) 문제 난이도 (급수)
    *   `type`: (String) "읽기"
    *   `question`: (String) 문제의 지문
    *   `options`: (Array of Strings) 4개의 선택지
    *   `answer`: (Number) 정답 선택지의 인덱스 (0부터 시작)
    *   `explanation_ko`: (String) 정답에 대한 한국어 해설
    *   `explanation_en`: (String) 정답에 대한 영어 해설

**[JSON 출력 예시]**
```json
{
  "level": 3,
  "type": "읽기",
  "question": "다음은 사진 동아리 '찰나'의 신입 부원 모집 안내문입니다. 내용과 같은 것을 고르십시오. (지문 내용...)",
  "options": [
    "작년에 찍은 사진도 출품할 수 있다.",
    "사진 동아리 활동은 주말에만 한다.",
    "사진을 잘 찍지 못해도 가입할 수 있다.",
    "모임은 한 달에 한 번만 한다."
  ],
  "answer": 2,
  "explanation_ko": "'사진에 대한 열정만 있다면 누구나 환영'이라는 부분에서 사진 실력과 관계없이 가입 가능함을 알 수 있습니다.",
  "explanation_en": "The phrase 'Anyone with a passion for photography is welcome' indicates that you can join regardless of your photography skills."
}
```

**[생성 요청]**
위 조건과 예시를 참고하여, 새로운 TOPIK 3급 읽기 문제 1개를 JSON 형식으로 생성해 주세요.

---

### 2.2. 어휘 문제 (Vocabulary)

**[역할 부여]**
당신은 TOPIK 시험의 어휘 및 문법 파트를 담당하는 출제위원입니다.

**[핵심 임무]**
문맥에 맞는 어휘를 찾는 TOPIK 문제를 생성합니다.

**[조건]**
1.  **TOPIK 급수:** 4급
2.  **문제 유형:** 빈칸 채우기 (문장의 빈칸에 들어갈 가장 알맞은 어휘 고르기)
3.  **요구 어휘:** '차근차근', '꼼꼼히' 와 같이 의미가 유사하여 혼동하기 쉬운 부사 활용
4.  **출력 형식:** 이전과 동일한 JSON 형식

**[생성 요청]**
위 조건에 맞춰, 새로운 TOPIK 4급 어휘 문제 1개를 JSON 형식으로 생성해 주세요.