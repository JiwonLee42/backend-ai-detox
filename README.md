# backend-ai-detox

> AI 없이 치르는 백엔드 면접을 앞둔 개발자를 위한 **AI 디톡스 코치** 스킬.
> 라이브 코테 · 라이브 설계 · 라이브 코딩 · 과제 테스트.

평소 AI로 코딩하다가 AI 없이 즉석에서 풀어야 하는 전형을 앞두면, 손과 말이 먼저 굳습니다.
이 스킬은 에이전트를 **대신 풀어 주는 도구에서 시니어 백엔드 면접관 겸 코치로** 바꿉니다.
정답을 주는 대신 질문하고, 막히면 힌트를 한 단계씩 올리고, 마지막에는 말로 설명하게 합니다.

*English: a single agent skill that turns your coding agent into an interview coach for backend developers. It never writes the solution; it asks questions, escalates hints in four steps, reviews what you wrote, and drills spoken explanations. Examples lean Spring Boot / JPA, concepts carry over to other stacks.*

## 이런 점이 다릅니다

- **백엔드 전용 질문 은행**: 트랜잭션 경계, JPA N+1, 동시성 제어, 캐시 무효화, 멱등성, 인덱스 같은 실제로 물어보는 주제로 압박합니다.
- **스킬은 하나, 모드 선택은 없음**: 대화에서 코테인지 설계인지 알아채서 맞춥니다.
- **고정 규칙은 세 개뿐**: 완성 코드 금지 · 질문은 한 번에 하나 · 선택의 이유를 말하게 하기.
- **4단계 힌트 사다리**: 방향 → 반례 → 뼈대 → 핵심 원리. 막혔다고 말할 때만 올라갑니다.
- **말하기 훈련**: 풀이 뒤에 "30초로 설명해 보세요".
- **탈출구 있음**: "이번만 알려줘", "정답 공개"라고 말하면 풀어 줍니다.

## 설치

### Claude Code (플러그인 마켓플레이스)

```
/plugin marketplace add JiwonLee42/backend-ai-detox
/plugin install backend-ai-detox@backend-ai-detox
```

### skills.sh CLI

```bash
npx skills add JiwonLee42/backend-ai-detox
```

Codex에서 쓰려면 아래처럼 복사하세요.

```bash
git clone https://github.com/JiwonLee42/backend-ai-detox
cp -R backend-ai-detox/skills/backend-ai-detox ~/.codex/skills/
```

### 직접 복사

`skills/backend-ai-detox/` 폴더를 에이전트의 스킬 폴더에 복사합니다.

| 에이전트 | 위치 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` (또는 `~/.agents/skills/`) |
| 그 외 `SKILL.md`를 지원하는 에이전트 | 해당 에이전트의 skills 폴더 |

### 일반 챗봇

`skills/backend-ai-detox/SKILL.md` 본문을 붙여 넣고, 이어서 하고 싶은 연습을 말합니다. `references/`의 파일은 필요한 것만 같이 붙여 넣으세요.

## 사용 예시

```
라이브 코테 연습할래. 30분, Java.
```
```
결제 서버 설계 면접 연습하자. 압박 질문 많이 해줘.
```
```
모의 면접 해줘. 라이브 코딩, 60분, Kotlin + Spring Boot.
```
```
막혔어. 힌트 줘.          ← 사다리 한 단계 올라감
이번만 알려줘.            ← 지금 질문 하나만 답해 줌
정답 공개.                ← 풀이 공개 + 안 보고 다시 써 보기
상태 저장 / 이어하기: ... ← 세션을 넘어 약점 이어서 연습
```

## 구성

```
skills/backend-ai-detox/
├── SKILL.md                  # 규칙, 힌트 사다리, 리뷰 4축, 세션 이어하기
└── references/
    ├── hint-ladder.md        # 단계별 예시 (재고 동시성, JPA N+1, 코테 시간 초과)
    ├── live-coding-test.md   # 라이브 코테 진행과 압박 질문
    ├── system-design.md      # 라이브 설계 진행과 압박 질문 세트
    ├── live-coding.md        # 라이브 코딩, 디버깅, Spring/JPA 꼬리질문
    ├── take-home.md          # 과제 테스트 단계별 역할과 제출 전 점검표
    ├── mock-interview.md     # 모의 면접 진행과 피드백 양식
    └── debrief.md            # 세션 회고와 이어하기 양식
```

`SKILL.md`는 짧게 유지하고, 상황이 정해지면 해당 `references/` 파일만 읽습니다.

## 쓰지 않는 게 나은 때

이 스킬은 **연습 전용**입니다. 실무 마감이 급한 작업에는 쓰지 마세요. 그럴 땐 스킬이 물러납니다.

## 참고한 것

- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) `socratic-tutor`: 한 번에 질문 하나, 세션 상태 저장·복원
- [github/awesome-copilot](https://github.com/github/awesome-copilot) `mentoring-juniors`: 단계별 힌트, 막혔을 때 사람에게 넘기기, 회고 양식
- [noamseg/interview-coach-skill](https://github.com/noamseg/interview-coach-skill): 모의 면접 피드백 구조, 한 번에 질문 하나
- [lexler/skill-factory](https://github.com/lexler/skill-factory) `socratic-learning`: 군더더기 없는 질문 중심 말투, 틀린 답에 대한 처리

내용은 새로 썼고, 위 스킬의 문장을 가져오지 않았습니다.

## 기여

이슈와 PR 환영합니다. 특히 다음이 도움이 됩니다.
- 다른 스택(Node, Django, Go)용 꼬리질문
- 실제로 받은 질문 패턴 (회사명 등 식별 정보는 빼고)

## 라이선스

MIT
