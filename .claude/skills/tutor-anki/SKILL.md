---
name: tutor-anki
description: >
  StudyVault의 연습 문제(Practice-*.md)를 Anki cloze 카드로 변환해 anki/ 폴더에 병합한다.
  두 가지 경로를 지원한다:
  (1) Direct Path — StudyVault 완성 직후 전체 Practice-*.md 일괄 변환
  (2) Standard Path — tutor 퀴즈 후 🔴 오답 개념 우선 변환
  다음과 같이 요청할 때 활성화한다:
  "Anki 카드 만들어줘", "연습 문제 Anki로 변환해줘", "tutor 결과 카드화해줘",
  "오답 카드로 만들어줘", "/tutor-anki"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# tutor-anki Skill

StudyVault Practice-*.md의 `[!answer]-` 블록을 Anki cloze 카드로 변환하고
`anki/` 폴더의 기존 파일에 병합한다.

---

## TARGET DECK 매핑

→ **AGENTS.md의 "TARGET DECK 매핑" 섹션 참조** (단일 진실 공급원)

---

## 경로 선택 (Phase 0)

**MANDATORY**: AskUserQuestion으로 변환 경로를 사용자에게 확인한다.

```
header: "변환 경로"
options:
  - label: "Direct Path"
    description: "StudyVault 전체 Practice-*.md → Anki 일괄 변환"
  - label: "Standard Path"
    description: "tutor 퀴즈 오답(🔴) 개념 우선 변환"
  - label: "섹션 선택"
    description: "특정 섹션만 선택해서 변환"
```

---

## Phase 1: StudyVault 탐색

1. `**/StudyVault/` Glob으로 StudyVault 경로 확인.
   - 없으면 사용자에게 알리고 종료.
2. 섹션 디렉터리 목록 열거.
3. 선택된 경로에 따라 대상 파일 결정:
   - **Direct Path**: 전체 섹션의 `Practice-*.md` 수집
   - **Standard Path**: `StudyVault/concepts/` 아래 🔴 오답 개념 파악 → 해당 섹션의 `Practice-*.md` 수집
   - **섹션 선택**: AskUserQuestion으로 섹션 목록 제시 후 사용자 선택

---

## Phase 2: 변환 대상 파일 읽기

각 `Practice-*.md` 파일을 Read한다.

`> [!answer]-` 블록 구조:

```markdown
**Q. 질문 텍스트**

> [!answer]- 정답 보기
> 핵심 내용. **블랭크 대상** 텍스트와 **또 다른 블랭크** 포함.
```

---

## Phase 3: cloze 카드 변환

### 변환 규칙 (Zero-Hint 준수)

**1. 블랭크 선정**
- `[!answer]-` 블록 내 **굵은 텍스트(`**...**`)** 와 **핵심 수치** 만 `{N:...}` 으로 변환.
- 변환 후 블랭크 주변 문장만 읽어도 정답이 추론되면 안 된다.
  - BAD: `TCP는 {1:연결}을 먼저 맺는 연결 지향형 프로토콜이다.`
  - GOOD: `TCP는 {1:연결 지향형}이고 UDP는 {2:비연결형}이다.`

**2. 카드 유형 다양성** — 섹션 내에서 균형 있게 포함:

| 유형 | 예시 |
|------|------|
| 사실 회상 | `Kafka 기본 복제 팩터 권장값은 {1:3}이다.` |
| 개념 이해 | `MVCC가 {1:읽기 잠금 없이} 일관된 스냅샷을 제공하는 이유는 {2:버전 타임스탬프} 때문이다.` |
| 비교·구분 | `TCP는 {1:연결 지향형}, UDP는 {2:비연결형}이다.` |
| 동작 예측 | `컨슈머 수가 파티션 수를 초과하면 {1:일부 컨슈머는 유휴 상태}가 된다.` |
| 원인·결과 | `Offset을 처리 전에 커밋하면 장애 시 {1:메시지 손실}이 발생한다.` |

**3. 난이도 균형** (섹션 일괄 변환 시)
- 쉬움 40%, 보통 40%, 어려움 20% 목표.
- 쉬움: 단일 사실. 보통: 두 개념 비교. 어려움: 원인·결과 또는 예외 조건.

**4. 🔴 오답 개념 우선 (Standard Path)**

<!-- 설계 의도: Varied Retrieval Practice (Roediger & Karpicke, 2006)
     동일 지식을 다른 맥락에서 인출(retrieval)하면 단순 반복 대비 장기기억 고착화 효율이 높아진다.
     tutor 퀴즈는 "이 개념을 아는가" 진단용, Anki 카드는 "다양한 각도에서 인출할 수 있는가" 강화용.
     두 형태가 같은 지식을 다른 문맥에서 다루므로 중복이 아닌 보완 관계다. -->

- `concepts/{area}.md` 의 🔴 개념을 먼저 카드화.
- 동일 질문 그대로 복사 금지 — 같은 지식을 **다른 맥락의 cloze 문장** 으로 재구성.
  - 예: "400 vs 422" 혼동 → `잘못된 필드 형식에는 {1:422}를, 필수 필드 누락에는 {2:400}을 반환한다.`

**5. 중복 방지**
- 대상 `anki/` 파일을 Read해 기존 카드와 유사한 내용이 있으면 병합하고 신규 생성 금지.
- 동일 주제 유사 카드는 통합해 카드 수를 제어한다.

---

## Phase 4: 사용자 확인

변환 결과를 작성하기 **전에** 사용자에게 미리보기를 보여주고 확인을 받는다.

출력 형식:

```
## 변환 미리보기

### anki/Networking.md 에 추가 예정 (N개)
- TCP는 {1:연결 지향형}이고 UDP는 {2:비연결형}이다.
- HTTP/2의 스트림 다중화는 {1:HOL blocking}을 {2:스트림 레벨}에서 해결한다.
...

### anki/Database.md 에 추가 예정 (N개)
...

총 N개 카드. 진행할까요?
```

**MANDATORY**: AskUserQuestion으로 "진행" / "취소" / "일부 수정" 옵션 제시.

---

## Phase 5: anki/ 파일 병합

사용자가 승인하면 파일을 수정한다.

### 기존 파일에 병합하는 경우

1. 해당 `anki/*.md` 파일 Read.
2. 파일 마지막 카드 뒤에 신규 카드 추가.
3. 각 카드는 빈 줄 하나로 구분.
4. **신규 카드는 ID 없이 작성** — 첫 Export 시 Obsidian to Anki가 자동 할당.
5. **기존 `<!--ID: ...-->` 절대 수정 금지**.

### 신규 파일을 생성하는 경우

신규 섹션이면 다음 형식으로 새 파일 생성:

```markdown
---
tags:
  - {section-tag}
---
TARGET DECK: {DeckName}

{cloze 카드 1}

{cloze 카드 2}
```

---

## Phase 6: 완료 보고

```
## 완료

| 파일 | 추가된 카드 수 |
|------|-------------|
| anki/Networking.md | N개 |
| anki/Database.md   | N개 |
| ...                | ... |

총 N개 카드 추가됨.
다음 단계: Obsidian → "Obsidian to Anki: Export notes" 실행
```

---

## 중요 규칙 (절대 준수)

- `<!--ID: ...-->` 는 **절대 수정·삭제 금지**
- 신규 카드는 **ID 없이** 추가 (플러그인이 Export 시 자동 부여)
- 기존 파일이 있으면 **항상 병합**, 덮어쓰기 금지
- 변환 전 **반드시 사용자 확인** (Phase 4)
- Zero-Hint: 블랭크 주변 문맥이 힌트가 되지 않도록 검수
