# TDDGUIDE.MD — Roy Reading Lab 테스트 주도 개발 가이드

## 0. 문서 목적

이 문서는 Codex가 `Roy Reading Lab`을 구현할 때 테스트 주도 개발 방식으로 안정적으로 진행하도록 돕는 가이드이다. 이 프로젝트는 초등학생이 사용하는 교육용 앱이므로, UI가 단순해 보여도 다음 기능은 반드시 안정적으로 검증되어야 한다.

- 세션 데이터 로딩
- 문장/단어/질문 렌더링
- 음성 듣기 버튼 동작
- 녹음 기능의 지원 여부 및 오류 처리
- A4 출력 화면 구성
- PC 및 iPad 대응

---

## 1. 테스트 전략 요약

### 1.1 테스트 계층

| 계층 | 도구 | 목적 |
|---|---|---|
| 타입 검증 | TypeScript | 데이터 구조와 컴포넌트 props 안정성 |
| 단위 테스트 | Vitest | 유틸 함수, 데이터 로딩, 텍스트 처리 검증 |
| 컴포넌트 테스트 | React Testing Library | UI 렌더링 및 사용자 이벤트 검증 |
| E2E 테스트 | Playwright | 실제 사용 흐름 검증 |
| 수동 테스트 | PC/iPad 브라우저 | 음성·녹음·인쇄 호환성 확인 |

### 1.2 TDD 기본 루프

```text
Red → Green → Refactor
```

1. 실패하는 테스트를 먼저 작성한다.
2. 테스트를 통과하는 최소 코드를 작성한다.
3. 구조와 가독성을 개선한다.
4. 다음 기능으로 이동한다.

---

## 2. 테스트 도구 설치 권장안

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
npm install -D @playwright/test
```

`package.json` scripts 예시:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "vitest",
    "test:watch": "vitest --watch",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

---

## 3. 타입 테스트 및 데이터 검증

### 3.1 핵심 타입

`types/reading.ts`에 다음 타입을 정의한다.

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

### 3.2 데이터 검증 테스트

테스트 파일: `tests/unit/sessions.test.ts`

검증 항목:

1. 모든 세션은 `id`를 가진다.
2. 모든 세션은 `paragraph`가 비어 있지 않다.
3. 모든 세션은 최소 1개 이상의 문장을 가진다.
4. 모든 문장은 `subject`, `verb`, `chunks`를 가진다.
5. 모든 세션은 최소 3개의 질문을 가진다.
6. 모든 세션의 단어장은 최소 3개 이상이다.
7. `wordCount`와 실제 paragraph 단어 수가 크게 어긋나지 않는다.

예시:

```ts
import sessions from '@/data/sessions.json';

describe('sessions data', () => {
  it('has at least one session', () => {
    expect(sessions.length).toBeGreaterThan(0);
  });

  it('each session has required learning fields', () => {
    for (const session of sessions) {
      expect(session.id).toBeTruthy();
      expect(session.bookTitle).toBeTruthy();
      expect(session.title).toBeTruthy();
      expect(session.paragraph.length).toBeGreaterThan(10);
      expect(session.sentences.length).toBeGreaterThan(0);
      expect(session.vocabulary.length).toBeGreaterThanOrEqual(3);
      expect(session.questions.length).toBeGreaterThanOrEqual(3);
    }
  });

  it('each sentence has structure fields', () => {
    for (const session of sessions) {
      for (const sentence of session.sentences) {
        expect(sentence.text).toBeTruthy();
        expect(sentence.chunks.length).toBeGreaterThan(0);
        expect(sentence.subject).toBeTruthy();
        expect(sentence.verb).toBeTruthy();
        expect(sentence.coreMeaningKo).toBeTruthy();
      }
    }
  });
});
```

---

## 4. 유틸 함수 테스트

### 4.1 `lib/text-utils.ts`

필요 함수:

```ts
export function countWords(text: string): number;
export function getLevelLabel(level: 1 | 2 | 3): string;
export function formatChunks(chunks: string[]): string;
```

테스트 항목:

- 빈 문자열은 0단어로 처리한다.
- 구두점이 있어도 단어 수를 정상 계산한다.
- Level 1, 2, 3 라벨을 정상 반환한다.
- chunk 배열을 `/`로 연결한다.

예시:

```ts
import { countWords, formatChunks, getLevelLabel } from '@/lib/text-utils';

describe('text-utils', () => {
  it('counts words', () => {
    expect(countWords('Once upon a time.')).toBe(4);
  });

  it('returns 0 for empty text', () => {
    expect(countWords('')).toBe(0);
  });

  it('formats chunks', () => {
    expect(formatChunks(['Once upon a time', 'there were'])).toBe('Once upon a time / there were');
  });

  it('returns Korean level label', () => {
    expect(getLevelLabel(1)).toContain('Level 1');
  });
});
```

---

## 5. 음성 기능 테스트

### 5.1 `lib/speech.ts`

필요 함수:

```ts
export function canUseSpeechSynthesis(): boolean;
export function speakText(text: string, options?: { rate?: number; lang?: string }): void;
export function stopSpeaking(): void;
```

### 5.2 테스트 전략

브라우저 API는 Node 테스트 환경에 없으므로 mock을 사용한다.

검증 항목:

1. `window.speechSynthesis`가 없으면 false를 반환한다.
2. `speakText` 호출 시 `SpeechSynthesisUtterance`가 생성된다.
3. 기본 lang은 `en-US`이다.
4. 기본 rate는 `0.9`이다.
5. slow 버튼은 rate `0.75` 또는 지정 rate로 호출한다.
6. 새 음성 실행 전 기존 음성을 cancel한다.

예시:

```ts
import { speakText } from '@/lib/speech';

describe('speech', () => {
  beforeEach(() => {
    vi.stubGlobal('speechSynthesis', {
      speak: vi.fn(),
      cancel: vi.fn()
    });

    vi.stubGlobal('SpeechSynthesisUtterance', function (text: string) {
      return { text, lang: '', rate: 1 };
    });
  });

  it('speaks text with default options', () => {
    speakText('Hello');
    expect(window.speechSynthesis.cancel).toHaveBeenCalled();
    expect(window.speechSynthesis.speak).toHaveBeenCalled();
  });
});
```

---

## 6. 녹음 기능 테스트

### 6.1 테스트 범위

`MediaRecorder` 자체는 브라우저 구현체이므로 단위 테스트에서는 지원 여부와 상태 흐름을 중심으로 검증한다.

검증 항목:

1. `MediaRecorder`가 없으면 미지원 메시지를 보여준다.
2. 마이크 권한 거부 시 오류 메시지를 보여준다.
3. 녹음 시작 버튼을 누르면 상태가 recording으로 바뀐다.
4. 녹음 종료 후 오디오 재생 버튼이 표시된다.
5. 다시 녹음할 수 있다.

### 6.2 컴포넌트 테스트 예시

```ts
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Recorder from '@/components/Recorder';

describe('Recorder', () => {
  it('shows unsupported message when MediaRecorder is unavailable', () => {
    vi.stubGlobal('MediaRecorder', undefined);
    render(<Recorder sentenceId={1} />);
    expect(screen.getByText(/녹음 기능/)).toBeInTheDocument();
  });
});
```

### 6.3 수동 테스트 필수

녹음 기능은 반드시 실제 브라우저에서 확인한다.

- PC Chrome
- PC Edge
- iPad Safari
- iPad Chrome

수동 테스트 체크:

```text
□ 마이크 권한 요청이 뜬다.
□ 권한 허용 후 녹음 시작이 된다.
□ 녹음 종료 후 재생된다.
□ 다시 녹음할 수 있다.
□ 권한 거부 시 안내 메시지가 나온다.
```

---

## 7. 컴포넌트 테스트

### 7.1 `SessionCard`

검증 항목:

- 세션 제목 표시
- 책 제목 표시
- Level 표시
- 예상 시간 표시
- 시작하기 링크가 올바른 URL로 연결

### 7.2 `SentenceBlock`

검증 항목:

- 문장 텍스트 표시
- 끊어읽기 chunks 표시
- subject 표시
- verb 표시
- coreMeaningKo 표시
- 문장 듣기 버튼 표시
- 녹음 컴포넌트 표시

### 7.3 `VocabularyList`

검증 항목:

- 단어 표시
- 한글 뜻 표시
- 품사 표시
- 예문 표시
- 단어 듣기 버튼 표시

### 7.4 `QuestionList`

검증 항목:

- 질문 3개 표시
- 답은 기본적으로 숨기거나 접을 수 있어야 함

---

## 8. E2E 테스트 시나리오

### 8.1 기본 학습 흐름

테스트 파일: `tests/e2e/learning-flow.spec.ts`

시나리오:

```text
1. 사용자가 홈 화면에 접속한다.
2. 세션 1 카드가 보인다.
3. 시작하기를 클릭한다.
4. 세션 상세 화면으로 이동한다.
5. 오늘의 문단이 보인다.
6. 문장 듣기 버튼이 보인다.
7. 단어장이 보인다.
8. 오늘의 질문이 보인다.
9. A4 출력 버튼이 보인다.
```

예시:

```ts
import { test, expect } from '@playwright/test';

test('child can open first reading session', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByText('Roy Reading Lab')).toBeVisible();
  await page.getByRole('link', { name: /시작하기|Start/i }).first().click();
  await expect(page.getByText(/오늘의 문단|Today's Paragraph/)).toBeVisible();
  await expect(page.getByText(/단어장|Vocabulary/)).toBeVisible();
  await expect(page.getByText(/오늘의 질문|Questions/)).toBeVisible();
});
```

### 8.2 출력 화면 테스트

자동 테스트에서는 실제 인쇄 다이얼로그를 열지 않는다. 대신 print 전용 클래스와 출력물 요소 존재 여부를 확인한다.

검증 항목:

- `A4 학습지 출력` 버튼 존재
- print 영역 존재
- 부모 확인란 존재
- 체크리스트 존재

### 8.3 음성 버튼 테스트

실제 음성 재생은 브라우저 환경 의존성이 높으므로 E2E에서는 버튼 클릭 시 오류 없이 동작하는지만 확인한다.

---

## 9. 회귀 테스트 기준

새 기능을 추가할 때 반드시 확인할 항목:

```text
□ 홈 화면이 정상 로드된다.
□ 세션 상세 페이지가 정상 로드된다.
□ sessions.json 변경 후 빌드가 깨지지 않는다.
□ 문장 듣기 버튼이 사라지지 않는다.
□ 녹음 버튼이 사라지지 않는다.
□ A4 출력 버튼이 사라지지 않는다.
□ print CSS가 화면 UI를 망가뜨리지 않는다.
□ 모바일/태블릿 폭에서 버튼이 너무 작아지지 않는다.
```

---

## 10. Definition of Done

각 기능의 완료 기준은 다음과 같다.

### 10.1 세션 목록 완료 기준

- 모든 세션이 카드로 표시된다.
- Level, 책 제목, 세션 제목, 단어 수, 예상 시간이 보인다.
- 세션 상세로 이동 가능하다.
- 테스트가 통과한다.

### 10.2 세션 상세 완료 기준

- 문단이 표시된다.
- 문장별 카드가 표시된다.
- 단어장이 표시된다.
- 오늘의 질문이 표시된다.
- A4 출력 버튼이 있다.
- 테스트가 통과한다.

### 10.3 음성 기능 완료 기준

- 전체 문단 듣기가 작동한다.
- 문장별 듣기가 작동한다.
- 천천히 듣기가 작동한다.
- 미지원 브라우저에서 오류 메시지가 나온다.

### 10.4 녹음 기능 완료 기준

- 녹음 시작/종료가 가능하다.
- 녹음 후 재생이 가능하다.
- 마이크 권한 오류가 처리된다.
- 서버 저장을 하지 않는다.

### 10.5 출력 기능 완료 기준

- A4 출력 레이아웃이 구성된다.
- 버튼과 녹음 UI는 인쇄 시 숨겨진다.
- 본문, 단어장, 주어·동사, 질문, 부모 확인란이 포함된다.

---

## 11. 개발 순서 제안

Codex는 다음 순서로 구현한다.

```text
1. 타입 정의
2. 샘플 sessions.json 작성
3. 데이터 로딩 유틸 작성 및 테스트
4. 홈 화면 구현 및 테스트
5. 세션 상세 구현 및 테스트
6. speech 유틸 작성 및 테스트
7. AudioButton 구현 및 테스트
8. SentenceBlock 구현 및 테스트
9. VocabularyList 구현 및 테스트
10. PrintButton 및 print CSS 구현
11. Recorder 구현 및 테스트
12. E2E 기본 흐름 테스트
13. 데이터 30세션 확장
14. PC/iPad 수동 QA
15. Vercel 배포
```

---

## 12. 주의사항

- 녹음 파일을 서버에 업로드하지 않는다.
- 아이 음성 데이터를 저장하지 않는다.
- 발음 점수를 만들지 않는다.
- 퍼블릭 도메인 여부가 불명확한 텍스트는 넣지 않는다.
- 전체 한글 번역을 과도하게 제공하지 않는다.
- UI는 아이가 직접 사용할 수 있게 단순하게 유지한다.
