# obsidian-anki

Google, Meta, Naver 급 면접을 준비하는 EECS 관점의 CS 지식 베이스다. 이 저장소는 단순 암기 카드 모음이 아니라, Obsidian에서 개념을 구조화하고 Anki로 장기 기억에 넣기 위한 운영 저장소다.

핵심 목표는 세 가지다.

- 면접에서 자주 나오는 주장만 외우는 것이 아니라, 그 주장을 방어할 수 있는 정의, 전제, 예외, trade-off까지 같이 학습한다.
- `StudyVault/` 에서 개념 노트와 연습 문제를 만들고, `Anki/` 에서 cloze 카드로 압축해 복습 루프를 짧게 만든다.
- 카드 품질을 "시니어 개발자 앞에서 설명 가능한가?" 기준으로 유지한다.

## Why This Repo Exists

시니어 면접관은 보통 "정의"보다 "왜 그런 설계를 했는가", "어떤 상황에서 깨지는가", "운영에서 무엇을 관찰해야 하는가"를 본다. 이 저장소는 그 질문 방식에 맞춰 만들어졌다.

- 개념은 용어 정의, 원리, 장단점, 운영 신호를 한 세트로 정리한다.
- 분류 체계가 있는 주제는 일부만 적지 않고 전체를 닫아 둔다. 예: OSI 7계층, 트랜잭션 격리 수준, Kafka 구성요소.
- 비슷한 카드는 합치고, 블랭크는 핵심 개념과 핵심 수치만 숨겨서 "생각하는 복습"이 되게 한다.

## Repository Layout

```text
.
├── Anki/                  # Obsidian to Anki로 내보내는 최종 카드
│   ├── Networking.md
│   ├── Database.md
│   ├── Kafka.md
│   └── Spring/
├── StudyVault/            # 개념 노트 + Practice 노트 + 대시보드
│   ├── 00-Dashboard/
│   ├── 04-네트워크/
│   ├── 06-시스템설계/
│   └── 17-분산시스템패턴/
├── source-docs/           # 학습 원문을 두는 위치
├── TODO.md                # 아직 카드화하지 않은 고가치 주제
├── AGENTS.md              # 저장소 운영 규칙의 단일 기준 문서
└── .claude/skills/        # tutor, tutor-anki, tutor-setup 스킬 원본
```

## How The System Works

### 1. Author In Obsidian

`Anki/*.md` 파일은 Obsidian 안에서 관리하는 cloze 카드다. 각 파일은 아래 규약을 따른다.

```md
---
tags:
  - kafka
---
TARGET DECK: Kafka

Kafka는 {1:고성능 분산 메시지 스트리밍 플랫폼}이다.
<!--ID: 1772211012913-->
```

불변식은 다음과 같다.

- `TARGET DECK:` 문자열은 유지한다. Obsidian to Anki가 덱 매핑에 사용한다.
- 기존 `<!--ID: ...-->` 는 절대 수정하지 않는다.
- 신규 카드는 ID 없이 추가한다. Export 시 플러그인이 자동 부여한다.
- 용어 정의를 생략하지 않는다. 약어가 나오면 풀어 쓴다.

### 2. Build A StudyVault First When Raw Sources Exist

원문 PDF, 텍스트, 웹 자료가 있으면 먼저 `StudyVault/` 로 구조화한다.

- 개념 노트: 정의, 비교표, 예외, ASCII 다이어그램, 관련 링크
- Practice 노트: 능동 회상형 질문과 답안 블록
- Dashboard: MOC, 빠른 참조, exam traps

이 단계의 목적은 "카드 생성"이 아니라 "지식 구조화"다. 구조가 먼저 잡혀야 카드가 얕아지지 않는다.

### 3. Convert Practice To Anki

`StudyVault/*/Practice-*.md` 를 `Anki/` 로 병합할 때는 핵심만 cloze로 압축한다.

- 굵은 텍스트와 핵심 수치만 블랭크 처리
- 비슷한 질문은 병합
- 오답 개념은 다른 문맥으로 재구성
- 기존 파일은 덮어쓰지 않고 뒤에 병합

### 4. Export To Anki

최종 복습 루프는 아래 순서다.

1. Obsidian에서 노트 수정
2. `Obsidian to Anki: Export notes` 실행
3. Anki 데스크톱과 모바일 동기화
4. 약점 주제는 필터 덱 또는 태그로 재복습

## Environment Setup

필수 도구:

- Obsidian
- Obsidian to Anki 플러그인
- Anki Desktop
- AnkiConnect (`http://localhost:8765`)

권장 도구:

- `pdftotext` from Poppler: PDF를 `StudyVault/` 로 변환할 때 사용
- `nlm` CLI: NotebookLM 조사/정리 자동화에 사용

설정 체크리스트:

1. 이 저장소 루트를 Obsidian vault로 연다.
2. Obsidian to Anki에서 `TARGET DECK` 라인이 올바르게 인식되는지 확인한다.
3. AnkiConnect가 `8765` 포트에서 응답하는지 확인한다.
4. Export dry-run으로 덱 이름과 ID 유지 여부를 먼저 검증한다.

## Quality Bar

좋은 카드는 짧기만 한 카드가 아니다. 좋은 카드는 면접에서 후속 질문이 들어와도 연결이 끊기지 않는 카드다.

- 정의와 이유를 함께 적는다.
- 비교 대상이 있으면 같은 문장 안에서 대비시킨다.
- 수치가 중요한 주제는 숫자를 남긴다.
- 추론의 뼈대는 숨기지 않고, 핵심 결론만 cloze 처리한다.
- 자료가 불충분하면 카드부터 쓰지 말고 출처를 보강한다.

예를 들어 `MVCC` 를 적을 때는 "MVCC가 무엇인지", "왜 읽기 잠금을 줄이는지", "어떤 대가를 치르는지"가 같이 보여야 한다.

## Core Domains

현재 저장소는 다음 축을 중심으로 자란다.

- CS fundamentals: 운영체제, 네트워크, 데이터베이스, 자료구조, 알고리즘, 컴퓨터 구조
- backend platform: Java, Spring, Web, WebSocket, Protocol Buffers
- distributed systems: Kafka, MSA, 시스템 설계, 소프트웨어 아키텍처, 분산시스템패턴

대표 파일:

- `Anki/Kafka.md`
- `Anki/MSA(MicroServices Architecture).md`
- `Anki/Networking.md`
- `Anki/Database.md`
- `Anki/Spring/Spring IoC-DI.md`
- `StudyVault/06-시스템설계/`
- `StudyVault/17-분산시스템패턴/`

## AI-Assisted Workflow

이 저장소에는 세 가지 로컬 스킬이 연결돼 있다.

- `tutor-setup`: 원문 자료를 `StudyVault/` 로 구조화
- `tutor`: 개념 단위 퀴즈와 약점 추적
- `tutor-anki`: `Practice-*.md` 를 `Anki/` 카드로 병합

Codex에서는 `.codex/skills/` 가 `.claude/skills/` 원본을 심볼릭 링크로 참조한다. 새 스킬을 추가할 때도 같은 방식으로 맞춘다.

NotebookLM도 공식 참고 흐름 중 하나다. 관련 사실을 가져올 때는 노트북 자체보다, 그 안에 정리된 실제 출처와 근거를 함께 확인한다.

## Working Agreement

이 저장소를 수정할 때는 다음을 지킨다.

- `AGENTS.md` 를 운영 기준의 단일 진실 공급원으로 본다.
- 중복 카드가 생기면 신규 생성보다 병합을 우선한다.
- 대형 테크 면접에 직접 도움이 되는 내용인지 확인한다.
- Markdown 외 산출물은 가능하면 만들지 않는다.
- 새 주제는 관련 노트와 내부 링크를 같이 추가한다.

## Recommended Loop

가장 효율적인 루프는 아래다.

1. `source-docs/` 또는 외부 자료로 `StudyVault/` 생성
2. 개념 노트와 Practice 노트 검수
3. `tutor` 로 약점 확인
4. `tutor-anki` 로 오답 우선 카드화
5. Obsidian to Anki export
6. Anki 복습 후 빈약한 주제는 `TODO.md` 와 원문 자료로 다시 보강

이 저장소는 "많이 적는 곳"이 아니라 "오래 남는 지식을 압축하는 곳"이다. 기준은 항상 같다. 짧아도 방어 가능해야 하고, 면접에서 설명 가능한 수준으로 정확해야 한다.
