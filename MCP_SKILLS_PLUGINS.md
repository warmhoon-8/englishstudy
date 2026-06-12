# MCP_SKILLS_PLUGINS.md — MCP, Skills, 플러그인 필요성 검토

## 0. 결론 요약

`Roy Reading Lab` 1차 MVP는 **MCP, 외부 플러그인, 복잡한 Skills 없이 자체 구현하는 것이 가장 적합하다.**

이유는 다음과 같다.

1. 앱의 핵심 기능이 브라우저 내장 API로 구현 가능하다.
2. 데이터는 정적 JSON으로 충분하다.
3. 음성 듣기는 Web Speech API로 가능하다.
4. 녹음은 MediaRecorder API로 가능하다.
5. 출력은 CSS print로 가능하다.
6. 로그인, DB, AI 채점, 외부 에이전트 연동이 MVP 범위가 아니다.

다만 개발 보조와 테스트 자동화를 위해 다음 도구는 선택적으로 사용할 수 있다.

| 구분 | 권장 여부 | 설명 |
|---|---:|---|
| Playwright MCP | 선택 권장 | Codex/AI 개발 도구가 브라우저 자동 테스트를 수행할 때 유용 |
| GitHub MCP | 선택 | 저장소 이슈/PR 자동화가 필요할 때만 |
| Vercel MCP | 보류 | 배포 자동화가 필요할 때만, 초기에는 Vercel Git 연동으로 충분 |
| Gutendex MCP | 비권장 | 직접 REST API 또는 수동 큐레이션이 단순함 |
| Dictionary API 플러그인 | 비권장 | MVP에서는 단어 뜻을 JSON에 내장하는 편이 안정적 |
| TTS 외부 API | 비권장 | 유료/키 관리/개인정보 이슈 발생 가능 |
| STT/발음평가 API | 제외 | 이번 MVP 범위가 아님 |

---

## 1. 기능별 외부 도구 필요성 판단

### 1.1 문단 데이터 가져오기

#### 요구사항

- 퍼블릭 도메인 원문 기반
- 30개 세션 탑재
- 종료 후 새 데이터 확장 가능

#### 후보

1. Project Gutenberg 직접 사용
2. Gutendex API 사용
3. Standard Ebooks 사용
4. Gutendex MCP 사용

#### 판단

MVP에서는 **직접 API 연동보다 수동 큐레이션 JSON 내장**이 적합하다.

이유:

- 초등학생 난이도에 맞는 문단 선별이 중요하다.
- 자동 API 수집은 문단 난이도와 문장 구조 검수가 어렵다.
- 30개 세션은 수동 구성 가능하다.
- API 호출 없이 정적 배포가 가능해 안정적이다.

#### 추후 확장

`/scripts/import-gutendex.ts`를 만들어 다음 흐름을 지원할 수 있다.

```text
Gutendex 검색
→ 책 metadata 확인
→ plain text URL 확인
→ 원문 다운로드
→ 문단 후보 추출
→ 사람이 난이도 검수
→ sessions.json에 반영
```

---

### 1.2 발음 듣기

#### 요구사항

- 단어 발음 듣기
- 문장 발음 듣기
- PC와 iPad에서 사용

#### 후보

1. Web Speech API / SpeechSynthesis
2. 외부 TTS API
3. 사전 audio URL

#### 판단

MVP에서는 **Web Speech API / SpeechSynthesis**를 사용한다.

장점:

- 무료
- API key 불필요
- 서버 불필요
- 문장 단위 읽기에 적합
- 브라우저 내장 기능

주의사항:

- 브라우저와 OS에 따라 음성 품질이 다를 수 있다.
- 모바일에서는 사용자 클릭 이벤트 안에서 실행해야 안정적이다.
- SSML 같은 고급 제어는 MVP에서 사용하지 않는다.

---

### 1.3 녹음 기능

#### 요구사항

- 아이가 문장 단위로 직접 녹음
- 자기 녹음 다시 듣기
- 발음 평가는 하지 않음
- 서버 저장 없음

#### 후보

1. MediaRecorder API
2. 외부 녹음 라이브러리
3. STT/발음평가 API

#### 판단

MVP에서는 **MediaRecorder API**를 사용한다.

장점:

- 브라우저 내장
- 무료
- 서버 저장 필요 없음
- 녹음 후 Blob URL로 바로 재생 가능

주의사항:

- Safari/iPad에서 MIME type 호환성 테스트 필요
- 마이크 권한 오류 처리 필요
- 서버 업로드 금지

---

### 1.4 A4 출력

#### 요구사항

- 본문
- 단어장
- 주어·동사 표시
- 끊어읽기 표시
- 오늘의 질문 3개
- 부모 확인란

#### 후보

1. CSS print + window.print()
2. jsPDF
3. react-pdf
4. 서버 PDF 생성

#### 판단

MVP에서는 **CSS print + window.print()**를 사용한다.

장점:

- 구현이 가장 빠름
- 별도 라이브러리 불필요
- 브라우저 인쇄 기능 사용
- PC에서 안정적

추후 PDF 다운로드가 꼭 필요하면 `react-pdf` 또는 서버 PDF 생성을 검토한다.

---

## 2. MCP 검토

### 2.1 MCP가 필요한 경우

MCP는 AI 개발 도구가 외부 도구나 데이터 소스와 상호작용해야 할 때 유용하다. 예를 들어 다음과 같은 경우에 의미가 있다.

- 브라우저를 자동으로 열어 테스트해야 함
- GitHub 이슈/PR을 자동으로 관리해야 함
- 배포 플랫폼을 AI가 직접 조회/조작해야 함
- 외부 데이터베이스나 문서 저장소를 AI가 직접 읽어야 함

### 2.2 이 프로젝트의 MVP 판단

이 앱은 정적 JSON + 브라우저 API 기반이므로 MCP 없이도 구현 가능하다.

MCP를 붙이면 오히려 다음 리스크가 생긴다.

- 초기 설정 시간이 늘어난다.
- 보안 권한 관리가 필요하다.
- Codex가 불필요하게 외부 도구 호출에 의존할 수 있다.
- 1~2일 MVP 목표와 맞지 않는다.

따라서 1차 개발에서는 MCP를 필수로 두지 않는다.

---

## 3. 선택적으로 유용한 MCP

### 3.1 Playwright MCP

#### 용도

- AI 개발 도구가 실제 브라우저에서 앱을 열고 테스트할 때 사용
- 접근성 스냅샷 기반으로 페이지와 상호작용 가능
- PC/iPad 대응 전의 기본 E2E 흐름 검증에 도움

#### 권장도

**선택 권장**

이유:

- 이 앱은 버튼, 페이지 이동, 인쇄 버튼, 녹음 버튼 등 브라우저 UI 상호작용이 중요하다.
- Playwright 기반 E2E 테스트는 MVP 품질을 높인다.
- 다만 MCP가 없어도 Playwright CLI 테스트로 충분하다.

#### 적용 시점

- Day 2 후반
- 기본 기능 구현 후 E2E 테스트 자동화가 필요할 때

---

### 3.2 GitHub MCP

#### 용도

- GitHub issue 생성
- PR 요약
- 코드 리뷰 자동화
- 작업 진행 관리

#### 권장도

**초기 비필수**

이유:

- 개인 MVP 프로젝트라면 GitHub 웹 또는 CLI로 충분하다.
- MCP 설정보다 구현 속도가 더 중요하다.

---

### 3.3 Vercel MCP

#### 용도

- 배포 상태 조회
- 프로젝트 환경 변수 확인
- 배포 로그 확인

#### 권장도

**초기 비필수**

이유:

- Vercel은 GitHub 연동으로 push 시 자동 배포 가능하다.
- 이 프로젝트는 API key나 환경변수가 거의 없다.
- 초기에는 Vercel Dashboard 확인만으로 충분하다.

---

## 4. Skills 또는 플러그인 검토

### 4.1 필요할 수 있는 개발 Skill

| Skill | 필요성 | 판단 |
|---|---:|---|
| Next.js App Router | 높음 | 필수 개발 지식 |
| Tailwind CSS | 높음 | 빠른 UI 구현에 유용 |
| Web Speech API | 높음 | 문장/단어 듣기 핵심 |
| MediaRecorder API | 높음 | 녹음 핵심 |
| Print CSS | 높음 | A4 출력 핵심 |
| Playwright | 중간 | E2E 테스트에 유용 |
| Gutendex API | 낮음~중간 | 2차 데이터 확장용 |
| Supabase | 낮음 | 학습 이력 저장 시 2차 도입 |

### 4.2 외부 플러그인 비권장 항목

| 플러그인/서비스 | 비권장 이유 |
|---|---|
| 외부 발음평가 API | 이번 MVP 범위 아님, 비용/키/개인정보 이슈 |
| 외부 TTS API | 무료 브라우저 TTS로 충분 |
| 외부 STT API | 발음 평가 제외로 필요 없음 |
| PDF 생성 라이브러리 | print CSS로 충분 |
| DB 서비스 | 학습 이력 저장 제외 |
| 인증 서비스 | 가족용 MVP라 로그인 불필요 |

---

## 5. 권장 개발 운영 방식

### 5.1 1차 개발

```text
MCP 없음
외부 API 없음
정적 sessions.json
브라우저 내장 SpeechSynthesis
브라우저 내장 MediaRecorder
CSS print
Vercel 배포
```

### 5.2 2차 개발

```text
Playwright E2E 강화
Gutendex import script 추가
세션 데이터 관리자 도구 추가
학습 완료 체크 localStorage 저장
```

### 5.3 3차 개발

```text
Supabase 학습 이력 저장
부모 대시보드
문장 난이도 자동 분석
새 책 가져오기 워크플로우
선택적 AI 문장 구조 초안 생성 후 사람 검수
```

---

## 6. Codex에게 주는 최종 판단

Codex는 다음 원칙으로 구현한다.

1. MCP나 외부 플러그인부터 붙이지 않는다.
2. 먼저 정적 앱으로 완성한다.
3. 음성 듣기와 녹음은 브라우저 API로 구현한다.
4. API 기반 데이터 수집은 2차 기능으로 남긴다.
5. Playwright MCP는 선택 사항이며, 기본 Playwright 테스트가 먼저다.
6. 사용자에게 필요한 것은 기술 과시가 아니라 매일 쓸 수 있는 안정적인 학습 루프다.

---

## 7. 참고 자료

- Playwright MCP: https://playwright.dev/docs/getting-started-mcp
- Playwright MCP GitHub: https://github.com/microsoft/playwright-mcp
- MDN SpeechSynthesis: https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis
- MDN MediaRecorder: https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder
- Gutendex: https://gutendex.com/
- Project Gutenberg: https://www.gutenberg.org/
