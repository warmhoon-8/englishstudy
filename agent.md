# AGENT.md — Roy Reading Lab 구축 지시서

## 0. 문서 목적

이 문서는 Codex가 `Roy Reading Lab` 프로젝트를 처음부터 구현할 수 있도록 제공하는 상세 개발 지시서이다. 프로젝트의 목적, 사용자 컨텍스트, 교육 시나리오, 기술 스택, 데이터 구조, UI/UX, 기능 구현 범위, 테스트 기준, 배포 기준을 모두 포함한다.

Codex는 이 문서를 프로젝트의 최상위 지시서로 간주하고, 구현 중 판단이 필요한 경우 아래 우선순위를 따른다.

1. 초등학생 사용자의 학습 경험을 우선한다.
2. 1~2일 안에 배포 가능한 MVP를 우선한다.
3. PC Chrome/Edge와 iPad Safari/Chrome에서 작동하는 브라우저 기반 구현을 우선한다.
4. 복잡한 백엔드, 로그인, 발음 채점, AI 자동 분석은 MVP 범위에서 제외한다.
5. 퍼블릭 도메인 원문과 정적 JSON 기반 데이터를 우선한다.

---

## 1. 프로젝트 개요

### 1.1 프로젝트명

**Roy Reading Lab**

### 1.2 한 줄 설명

초등학생이 하루 10~15분 동안 퍼블릭 도메인 영어 원서의 짧은 문단을 듣고, 끊어 읽고, 주어·동사를 찾고, 단어 뜻을 확인하고, 직접 녹음해 다시 들어보는 영어 리딩 학습 웹앱.

### 1.3 핵심 목표

이 앱은 단순 번역 앱이나 단어장 앱이 아니다. 목표는 아이가 영어 문장을 다음 순서로 이해하도록 돕는 것이다.

```text
누가? / 무엇이? → 무엇을 했다? → 어디서? 언제? 어떻게? 왜?
```

즉, 문장을 한국어 어순으로 억지로 뒤집기보다, 영어 원문 순서에서 **주어와 동사를 먼저 잡고 나머지 꾸밈 표현을 붙이며 의미를 이해하는 습관**을 만든다.

---

## 2. 사용자 컨텍스트

### 2.1 실제 사용자

- 초등학생 딸아이
- 영어 수준: 초등 교과서 수준 + 영어학원 리딩북 읽는 수준
- 목표 학습 시간: 세션당 10~15분
- 사용 기기: PC와 iPad 병행
- 주요 사용 브라우저: PC Chrome/Edge, iPad Safari/Chrome

### 2.2 학습 목표

다음 목표를 동시에 달성하도록 설계한다.

1. 읽기 유창성 향상
2. 주요 단어 뜻 이해
3. 주어·동사 중심 문장 구조 이해
4. 발음 듣고 따라 읽기
5. 본인 녹음 다시 듣기
6. 원서 읽기 습관 형성

### 2.3 한글 제공 범위

한글은 다음 범위에서 제공한다.

- 단어 뜻 한글 제공
- 주어·동사 중심 구조 설명 한글 제공
- 핵심 의미 한글 제공
- 전체 문단의 완전 번역은 기본 화면에서 제공하지 않는다.

이유: 전체 번역을 먼저 제공하면 아이가 영어 문장 처리보다 한국어 해석 의존을 하게 될 수 있다. MVP에서는 문장 뼈대와 단어 중심 설명을 우선한다.

---

## 3. 핵심 학습 루프

각 세션은 다음 흐름으로 진행된다.

```text
1. 세션 선택
2. 오늘의 문단 보기
3. 전체 문단 듣기
4. 문장별로 듣기
5. 끊어읽기 확인
6. 주어·동사 먼저 찾기
7. 주요 단어 뜻 확인
8. 아이가 직접 문장 단위로 읽고 녹음
9. 자기 녹음 다시 듣기
10. A4 학습지 출력 또는 복습
```

### 3.1 교육적 의도

- 듣기: 원어민/브라우저 TTS 음성으로 리듬과 억양을 먼저 익힌다.
- 끊어읽기: 문장 덩어리를 파악한다.
- 주어·동사: 문장의 중심 의미를 잡는다.
- 단어: 문장 이해에 필요한 어휘를 확인한다.
- 녹음: 스스로 읽고 자기 음성을 들어 유창성을 개선한다.
- 출력: 오프라인 복습과 부모 확인을 가능하게 한다.

---

## 4. MVP 범위

### 4.1 반드시 구현할 기능

| 우선순위 | 기능 | 설명 |
|---:|---|---|
| 1 | 세션 목록 | 30개 세션 카드 표시 |
| 2 | 세션 상세 | 한 세션당 한 문단 표시 |
| 3 | 문장 분리 | 문장별 학습 블록 제공 |
| 4 | 전체 문단 듣기 | SpeechSynthesis 기반 전체 읽기 |
| 5 | 문장별 듣기 | 문장 단위 발음 듣기 |
| 6 | 천천히 듣기 | rate 0.75~0.85 |
| 7 | 끊어읽기 | chunks 배열 기반 표시 |
| 8 | 주어·동사 표시 | subject, verb 표시 |
| 9 | 단어장 | 한글 뜻, 품사, 예문 표시 |
| 10 | 녹음/재생 | MediaRecorder 기반 문장별 녹음 후 재생 |
| 11 | A4 출력 | print CSS + window.print() |
| 12 | 오늘의 질문 | 문단 이해 질문 3개 |
| 13 | 부모 확인란 | 출력물에 포함 |

### 4.2 MVP에서 제외할 기능

| 제외 기능 | 제외 이유 |
|---|---|
| 로그인 | 가족용 MVP에는 불필요 |
| 사용자 DB | 구현 기간 증가 |
| 학습 이력 저장 | 추후 Supabase 등으로 확장 가능 |
| 발음 점수 | 아이에게 부담 가능, 구현 난도 증가 |
| AI 자동 채점 | MVP 목적과 다름 |
| AI 자동 문장 분석 | 품질 검수 필요 |
| 실시간 원문 자동 수집 | 난이도 통제 어려움 |
| PDF 라이브러리 | 브라우저 인쇄로 대체 가능 |
| 유료 TTS | 무료 배포 목적에 부적합 |

---

## 5. 기술 스택

### 5.1 최종 선택

| 영역 | 선택 |
|---|---|
| 프레임워크 | Next.js App Router |
| 언어 | TypeScript |
| UI | React + Tailwind CSS |
| 데이터 | 정적 JSON 파일 |
| 배포 | Vercel |
| 문장 발음 | Web Speech API / SpeechSynthesis |
| 녹음 | MediaRecorder API |
| 출력 | CSS print + window.print() |
| 테스트 | Vitest + React Testing Library + Playwright |

### 5.2 선택 이유

- Next.js는 Vercel 배포와 궁합이 좋고, 정적 데이터 기반 앱에 적합하다.
- React 컴포넌트 구조가 음성 버튼, 녹음 컴포넌트, 문장 카드 구현에 적합하다.
- Tailwind CSS는 짧은 기간에 아동 친화적 UI를 만들기 좋다.
- Web Speech API와 MediaRecorder API는 브라우저 내장 기능으로 무료 구현 가능하다.
- 백엔드 없이도 MVP를 완성할 수 있다.

---

## 6. 콘텐츠 전략

### 6.1 원칙

- 퍼블릭 도메인 원문만 사용한다.
- 1차 MVP는 자동 API 수집보다 수동 큐레이션 JSON 내장을 우선한다.
- 세션당 문단 길이는 40~80단어를 기본으로 한다.
- 너무 긴 문장, 고어체, 난해한 문장은 제외한다.
- 문장 구조 설명과 단어 뜻은 수동 검수된 데이터를 우선한다.

### 6.2 추천 원문 소스

- Project Gutenberg
- Gutendex API
- Standard Ebooks

### 6.3 초기 추천 도서

| 우선순위 | 책 | 사용 목적 |
|---:|---|---|
| 1 | The Tale of Peter Rabbit | 쉬운 동물 이야기, Level 1 |
| 2 | The Wonderful Wizard of Oz | 모험 이야기, Level 2 |
| 3 | Alice's Adventures in Wonderland | 상상력, Level 2~3 |
| 4 | The Secret Garden | 묘사·감정 표현, Level 3 |
| 5 | A Little Princess | 감정·상황 표현, Level 3 |

### 6.4 30세션 구성

| 구간 | 세션 | 내용 | 난이도 |
|---|---:|---|---|
| Level 1 | 1~10 | Peter Rabbit 중심 | 쉬움 |
| Level 2 | 11~20 | Wizard of Oz 중심 | 보통 |
| Level 3 | 21~30 | Alice / Secret Garden 일부 | 약간 어려움 |

---

## 7. 데이터 모델

### 7.1 파일 위치

```text
data/sessions.json
```

### 7.2 TypeScript 타입

```ts
export type SessionLevel = 1 | 2 | 3;

export interface ReadingSession {
  id: number;
  level: SessionLevel;
  bookTitle: string;
  title: string;
  source: string;
  chapter?: string;
  paragraph: string;
  estimatedMinutes: number;
  wordCount: number;
  sentences: ReadingSentence[];
  vocabulary: VocabularyItem[];
  questions: QuestionItem[];
}

export interface ReadingSentence {
  id: number;
  text: string;
  chunks: string[];
  subject: string;
  verb: string;
  coreMeaningKo: string;
  structureNoteKo: string;
}

export interface VocabularyItem {
  word: string;
  meaningKo: string;
  partOfSpeech: string;
  phonetic?: string;
  example: string;
}

export interface QuestionItem {
  questionKo: string;
  answerKo?: string;
}
```

### 7.3 샘플 데이터

```json
[
  {
    "id": 1,
    "level": 1,
    "bookTitle": "The Tale of Peter Rabbit",
    "title": "Four Little Rabbits",
    "source": "Project Gutenberg",
    "chapter": "Opening",
    "paragraph": "Once upon a time there were four little Rabbits, and their names were Flopsy, Mopsy, Cotton-tail, and Peter.",
    "estimatedMinutes": 10,
    "wordCount": 20,
    "sentences": [
      {
        "id": 1,
        "text": "Once upon a time there were four little Rabbits.",
        "chunks": ["Once upon a time", "there were", "four little Rabbits"],
        "subject": "there",
        "verb": "were",
        "coreMeaningKo": "네 마리의 작은 토끼가 있었습니다.",
        "structureNoteKo": "'there were'는 '~이 있었다'라는 뜻입니다."
      },
      {
        "id": 2,
        "text": "Their names were Flopsy, Mopsy, Cotton-tail, and Peter.",
        "chunks": ["Their names", "were", "Flopsy, Mopsy, Cotton-tail, and Peter"],
        "subject": "Their names",
        "verb": "were",
        "coreMeaningKo": "그들의 이름은 Flopsy, Mopsy, Cotton-tail, Peter였습니다.",
        "structureNoteKo": "주어는 'Their names', 동사는 'were'입니다."
      }
    ],
    "vocabulary": [
      {
        "word": "rabbit",
        "meaningKo": "토끼",
        "partOfSpeech": "noun",
        "phonetic": "/ˈræbɪt/",
        "example": "The rabbit is small."
      },
      {
        "word": "little",
        "meaningKo": "작은",
        "partOfSpeech": "adjective",
        "phonetic": "/ˈlɪtl/",
        "example": "A little rabbit runs."
      }
    ],
    "questions": [
      {
        "questionKo": "이 문단에는 몇 마리의 토끼가 나오나요?",
        "answerKo": "네 마리입니다."
      },
      {
        "questionKo": "토끼들의 이름은 무엇인가요?",
        "answerKo": "Flopsy, Mopsy, Cotton-tail, Peter입니다."
      },
      {
        "questionKo": "'were'는 어떤 뜻으로 쓰였나요?",
        "answerKo": "~이었다 또는 ~이 있었다라는 뜻입니다."
      }
    ]
  }
]
```

---

## 8. 페이지 및 컴포넌트 설계

### 8.1 폴더 구조

```text
roy-reading-lab/
  app/
    layout.tsx
    page.tsx
    sessions/
      [id]/
        page.tsx
    globals.css

  components/
    SessionCard.tsx
    ParagraphBlock.tsx
    SentenceBlock.tsx
    VocabularyList.tsx
    AudioButton.tsx
    Recorder.tsx
    PrintButton.tsx
    QuestionList.tsx
    ReadingChecklist.tsx

  data/
    sessions.json

  lib/
    data.ts
    speech.ts
    recorder.ts
    text-utils.ts

  types/
    reading.ts

  tests/
    unit/
    e2e/
```

### 8.2 첫 화면: `/`

역할:

- 앱 소개
- 학습 루프 안내
- 세션 목록 표시
- Level 필터 또는 배지 표시
- 각 세션의 책 제목, 세션 제목, 단어 수, 예상 시간 표시

UI 예시:

```text
Roy Reading Lab
하루 10분, 한 문단을 듣고 읽고 녹음해요.

[Session 1] Four Little Rabbits
The Tale of Peter Rabbit · Level 1 · 20 words · 10 min
[시작하기]
```

### 8.3 세션 상세 화면: `/sessions/[id]`

역할:

- 오늘의 문단 표시
- 전체 듣기 / 천천히 듣기 / A4 출력 버튼
- 문장별 카드 표시
- 단어장 표시
- 오늘의 질문 표시
- 읽기 체크리스트 표시

---

## 9. 주요 컴포넌트 상세

### 9.1 `AudioButton.tsx`

역할:

- 텍스트를 브라우저 TTS로 읽어준다.
- 기본 속도와 느린 속도를 지원한다.
- iPad에서 음성이 없거나 실패할 경우 친절한 안내를 보여준다.

요구사항:

```ts
interface AudioButtonProps {
  text: string;
  label?: string;
  rate?: number;
  lang?: string;
}
```

기본값:

- lang: `en-US`
- rate: `0.9`
- slow rate: `0.75`

구현 고려사항:

- `typeof window === 'undefined'`인 SSR 환경에서는 실행하지 않는다.
- `window.speechSynthesis.cancel()`로 중복 재생을 방지한다.
- 사용자가 버튼을 누른 이벤트 안에서 실행되도록 한다. 모바일 브라우저 자동재생 제약을 피하기 위함이다.

### 9.2 `Recorder.tsx`

역할:

- 문장별 녹음 시작
- 녹음 종료
- 녹음 재생
- 다시 녹음

요구사항:

```ts
interface RecorderProps {
  sentenceId: number;
}
```

상태:

```ts
isRecording: boolean;
audioUrl: string | null;
errorMessage: string | null;
```

구현 고려사항:

- `navigator.mediaDevices.getUserMedia({ audio: true })` 사용
- `MediaRecorder` 지원 여부 확인
- iPad Safari에서 포맷 호환성 이슈가 있을 수 있으므로 MIME type은 브라우저 지원 여부를 확인해 선택한다.
- 녹음 파일은 서버에 저장하지 않는다. 브라우저 세션 내 임시 Blob URL만 사용한다.

### 9.3 `SentenceBlock.tsx`

역할:

- 문장 텍스트 표시
- chunks를 `/` 구분 또는 pill 형태로 표시
- 주어·동사 표시
- 핵심 의미와 구조 노트 표시
- 문장 듣기, 천천히 듣기, 녹음 컴포넌트 포함

### 9.4 `VocabularyList.tsx`

역할:

- 단어, 품사, 한글 뜻, 예문 표시
- 단어 듣기 버튼 제공

### 9.5 `PrintButton.tsx`

역할:

- `window.print()` 실행
- 화면용 UI 중 버튼·녹음 UI는 인쇄 시 숨김

---

## 10. A4 출력 요구사항

### 10.1 출력물 포함 항목

- 앱명
- 세션 번호
- 책 제목
- 세션 제목
- 오늘의 문단
- 끊어읽기
- 주어·동사 표시
- 단어장
- 오늘의 질문 3개
- 읽기 체크리스트
- 부모 확인란

### 10.2 인쇄 CSS 요구사항

- A4 기준 여백: 12~16mm
- 버튼, 네비게이션, 녹음 UI는 print에서 숨김
- 본문은 큰 글씨로 출력
- 단어장은 표 형태 또는 2열 카드 형태
- 부모 확인란은 맨 아래 표시

CSS 예시:

```css
@media print {
  @page {
    size: A4;
    margin: 14mm;
  }

  .no-print {
    display: none !important;
  }

  body {
    background: white;
    color: black;
  }
}
```

---

## 11. 접근성 및 아동 친화 UX

### 11.1 UX 원칙

- 버튼은 크게 만든다.
- 학습 순서를 시각적으로 명확하게 보여준다.
- 한 화면에 너무 많은 설명을 넣지 않는다.
- 아이가 혼자 눌러도 이해할 수 있는 라벨을 사용한다.
- 색상은 부드럽고 대비가 충분해야 한다.

### 11.2 버튼 라벨 예시

```text
전체 듣기
천천히 듣기
문장 듣기
녹음 시작
녹음 끝
내 목소리 듣기
다시 녹음
A4 학습지 출력
```

### 11.3 오류 메시지 예시

```text
마이크 권한이 필요해요. 브라우저 주소창 옆의 마이크 권한을 허용해 주세요.
이 브라우저에서는 녹음 기능이 불안정할 수 있어요. PC Chrome에서 다시 시도해 주세요.
음성 읽기 기능을 사용할 수 없어요. 다른 브라우저에서 시도해 주세요.
```

---

## 12. 개발 단계 계획

### 12.1 Day 1 목표

Day 1 종료 시점에는 다음이 가능해야 한다.

```text
세션 목록 → 세션 상세 → 문단 보기 → 문장 듣기 → 단어 뜻 보기 → A4 출력
```

작업 목록:

1. Next.js 프로젝트 생성
2. Tailwind CSS 설정
3. TypeScript 타입 정의
4. `sessions.json` 샘플 3개 작성
5. 세션 목록 페이지 구현
6. 세션 상세 페이지 구현
7. AudioButton 구현
8. SentenceBlock 구현
9. VocabularyList 구현
10. PrintButton 및 print CSS 구현
11. Vercel 배포 확인

### 12.2 Day 2 목표

Day 2 종료 시점에는 다음이 가능해야 한다.

```text
문장 듣기 → 아이가 직접 녹음 → 내 녹음 재생 → A4 학습지 출력 → PC/iPad 테스트
```

작업 목록:

1. Recorder 구현
2. 녹음 오류 처리
3. iPad Safari/Chrome 수동 테스트
4. 30세션 데이터 확장
5. 오늘의 질문 표시
6. 읽기 체크리스트 추가
7. UI polish
8. Playwright E2E smoke test 추가

---

## 13. 구현 시 중요한 판단 기준

### 13.1 자동 API 수집은 나중에

초기 MVP에서는 Gutendex API를 직접 앱에서 호출하지 않는다. 대신 다음 단계로 남겨둔다.

- `scripts/import-gutendex.ts`
- 책 검색
- plain text URL 확인
- 문단 후보 추출
- 사람이 난이도 검수
- `sessions.json`에 반영

### 13.2 발음 평가는 하지 않는다

녹음 기능의 목적은 점수화가 아니라 자기 목소리 확인이다.

### 13.3 서버 저장은 하지 않는다

녹음 파일은 브라우저에만 임시 보관한다. 개인정보·아동 음성 데이터 저장 리스크를 피한다.

### 13.4 iPad 대응

- 버튼은 터치하기 쉽게 만든다.
- 녹음 실패 시 대체 안내를 제공한다.
- 음성 재생은 반드시 사용자 클릭 이벤트에서 실행한다.

---

## 14. 완료 기준

MVP 완료 조건:

1. Vercel에서 앱이 정상 접속된다.
2. 세션 목록이 표시된다.
3. 세션 상세 화면이 표시된다.
4. 전체 문단 듣기가 작동한다.
5. 문장별 듣기가 작동한다.
6. 끊어읽기, 주어·동사, 단어장이 표시된다.
7. 문장별 녹음과 재생이 작동한다.
8. A4 출력 화면이 깔끔하게 나온다.
9. PC Chrome에서 정상 작동한다.
10. iPad Safari 또는 Chrome에서 최소한 문장 듣기와 출력이 작동한다.
11. 녹음 미지원 또는 오류 시 친절한 안내가 나온다.

---

## 15. 참고 자료

- Next.js App Router 공식 문서: https://nextjs.org/docs/app
- Next.js Static Export 공식 문서: https://nextjs.org/docs/app/guides/static-exports
- MDN SpeechSynthesis: https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis
- MDN Web Speech API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API
- MDN MediaRecorder: https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder
- Gutendex API: https://gutendex.com/
- Gutendex GitHub: https://github.com/garethbjohnson/gutendex
- Project Gutenberg: https://www.gutenberg.org/
- Playwright MCP: https://playwright.dev/docs/getting-started-mcp
