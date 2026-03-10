---
name: tutor-anki
description: >
  Converts StudyVault practice files (Practice-*.md) into Anki cloze cards and
  merges them into the Anki/ folder. Supports two flows:
  (1) Direct Path — bulk conversion of all Practice-*.md files after StudyVault creation
  (2) Standard Path — prioritize concepts marked wrong (🔴) after a tutor quiz
  Activate for requests such as:
  "Anki 카드 만들어줘", "연습 문제 Anki로 변환해줘", "tutor 결과 카드화해줘",
  "오답 카드로 만들어줘", "/tutor-anki"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# tutor-anki Skill

Convert `[!answer]-` blocks from StudyVault `Practice-*.md` files into Anki cloze
cards and merge them into existing files under `Anki/`.

---

## TARGET DECK Mapping

Refer to the **"TARGET DECK 매핑"** section in `AGENTS.md`. That table is the
single source of truth.

---

## Phase 0: Choose Conversion Path

**MANDATORY**: Ask the user which conversion path to use.

```yaml
header: "Conversion Path"
options:
  - label: "Direct Path"
    description: "Convert all StudyVault Practice-*.md files into Anki cards in bulk"
  - label: "Standard Path"
    description: "Prioritize concepts marked wrong (🔴) from tutor quiz results"
  - label: "Section Select"
    description: "Convert only selected sections"
```

---

## Phase 1: Discover StudyVault Content

1. Use `Glob` to locate `**/StudyVault/`.
   - If no StudyVault exists, inform the user and stop.
2. Enumerate the section directories.
3. Determine target files based on the selected path:
   - **Direct Path**: collect all `Practice-*.md` files across all sections
   - **Standard Path**: identify concepts marked 🔴 under `StudyVault/concepts/`, then collect the matching section `Practice-*.md` files
   - **Section Select**: present section choices to the user and collect only the selected sections

---

## Phase 2: Read Source Practice Files

Read each target `Practice-*.md` file.

Expected `> [!answer]-` structure:

```markdown
**Q. Question text**

> [!answer]- 정답 보기
> Core content. Includes **blank targets** and **another blank target**.
```

---

## Phase 3: Convert to Cloze Cards

### Conversion Rules

**1. Blank selection**
- Convert only **bold text (`**...**`)** and **core numbers** inside `[!answer]-` blocks into `{N:...}` cloze deletions.
- After conversion, the surrounding sentence must not make the answer obvious.
  - BAD: `TCP는 {1:연결}을 먼저 맺는 연결 지향형 프로토콜이다.`
  - GOOD: `TCP는 {1:연결 지향형}이고 UDP는 {2:비연결형}이다.`

**2. Card type variety**

Keep a balanced mix within each section.

| Type | Example |
|------|---------|
| Fact recall | `Kafka's recommended default replication factor is {1:3}.` |
| Concept understanding | `MVCC provides a consistent snapshot {1:without read locks} because of {2:version timestamps}.` |
| Comparison / distinction | `TCP is {1:connection-oriented}, while UDP is {2:connectionless}.` |
| Behavior prediction | `If the number of consumers exceeds the number of partitions, {1:some consumers remain idle}.` |
| Cause / effect | `If offsets are committed before processing, a failure can cause {1:message loss}.` |

**3. Difficulty balance** for bulk section conversion
- Target roughly 40% easy, 40% medium, 20% hard.
- Easy: single fact.
- Medium: comparison between two concepts.
- Hard: cause-effect, exception, or edge-condition reasoning.

**4. Prioritize wrong concepts (🔴) in Standard Path**

<!-- Design intent: Varied Retrieval Practice (Roediger & Karpicke, 2006)
     Retrieving the same knowledge from different contexts improves long-term retention
     more than simple repetition. The tutor quiz diagnoses whether the learner knows
     the concept; the Anki cards reinforce whether the learner can retrieve it from
     multiple angles. These are complementary, not duplicate, forms of practice. -->

- Convert 🔴 concepts from `concepts/{area}.md` first.
- Do not copy the quiz prompt verbatim. Rebuild the same knowledge as a **new cloze sentence in a different context**.
  - Example: confusion between "400 vs 422" becomes `Return {1:422} for an invalid field format and {2:400} for a missing required field.`

**5. Deduplication**
- Read the target `Anki/` file first. If similar cards already exist, merge instead of creating near-duplicates.
- Consolidate overlapping cards on the same topic to keep card volume under control.

---

## Phase 4: User Confirmation

Before writing anything, show a preview and get user approval.

Output format:

```markdown
## Conversion Preview

### Planned additions to Anki/Networking.md (N cards)
- TCP는 {1:연결 지향형}이고 UDP는 {2:비연결형}이다.
- HTTP/2의 스트림 다중화는 {1:HOL blocking}을 {2:스트림 레벨}에서 해결한다.
...

### Planned additions to Anki/Database.md (N cards)
...

Total: N cards. Proceed?
```

**MANDATORY**: Offer `Proceed`, `Cancel`, and `Revise Partially`.

---

## Phase 5: Merge into Anki Files

Only edit files after the user approves.

### If merging into an existing file

1. Read the target `Anki/*.md` file.
2. Append new cards after the last existing card.
3. Separate cards with exactly one blank line.
4. **Do not add IDs to new cards**. Obsidian to Anki will assign them on first export.
5. **Never modify existing `<!--ID: ...-->` comments**.

### If creating a new file

For a brand-new section, create the file in this format:

```markdown
---
tags:
  - {section-tag}
---
TARGET DECK: {DeckName}

{cloze card 1}

{cloze card 2}
```

---

## Phase 6: Completion Report

```markdown
## Done

| File | Cards Added |
|------|-------------|
| Anki/Networking.md | N |
| Anki/Database.md | N |
| ... | ... |

Total: N cards added.
Next step: run Obsidian → "Obsidian to Anki: Export notes"
```

---

## Non-Negotiable Rules

- Never modify or delete `<!--ID: ...-->`
- Add new cards **without IDs**
- If the target file already exists, **always merge**; never overwrite
- **Always get user confirmation** before writing files
- Enforce the Zero-Hint rule: surrounding text must not make the blank trivial
