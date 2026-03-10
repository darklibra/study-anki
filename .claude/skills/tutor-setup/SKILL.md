---
name: tutor-setup
description: >
  Transforms knowledge sources into an Obsidian StudyVault. Two modes:
  (1) Document Mode — PDF/text/web sources → study notes with practice questions.
  (2) Codebase Mode — source code project → onboarding vault for new developers.
  Mode is auto-detected based on project markers in CWD.
argument-hint: "[source-path-or-url]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch
---

# Tutor Setup — Knowledge to Obsidian StudyVault

## CWD Boundary Rule (ALL MODES)

> **NEVER access files outside the current working directory (CWD).**
> All source scanning, reading, and vault output MUST stay within CWD and its subdirectories.
> **Exception**: if the user explicitly provides a file path or folder path, that resolved path becomes the **input source root** for this run and may be scanned/read even if it is outside CWD.
> When a file is provided, only that file and its parent directory metadata may be accessed. When a folder is provided, only that folder and its descendants may be accessed.
> Generated vault output still stays in CWD unless the user explicitly asks for a different destination.
>
> **Permitted exceptions (strictly limited)**:
> - `/tmp/` — write-only for CLI tool output (e.g., `pdftotext`). Read the result back into CWD immediately; do not store anything in `/tmp/` beyond the session.
> - `WebFetch` — external URLs are OK to fetch; never write the result outside CWD.
> - User-explicit file/folder input paths, subject to the input source root restriction above.
> - All other CWD-external reads or writes are **prohibited** without exception.

## Mode Detection

On invocation, detect mode automatically:

1. **Check for project markers** in CWD:
   - `package.json`, `pom.xml`, `build.gradle`, `Cargo.toml`, `go.mod`, `Makefile`,
     `*.sln`, `pyproject.toml`, `setup.py`, `Gemfile`
2. **If any marker found** → **Codebase Mode**
3. **If no marker found** → **Document Mode**
4. **Tie-break**: If `.git/` is the sole indicator and no source code files (`*.ts`, `*.py`, `*.java`, `*.go`, `*.rs`, etc.) exist, default to Document Mode.
5. Announce detected mode and ask user to confirm or override.

---

## Document Mode

> Transforms knowledge sources (PDF, text, web, epub) into study notes.
> Templates: [templates.md](references/templates.md)

### Phase D1: Source Discovery & Extraction

1. **Prompt user for source path** — ask: "처리할 소스를 입력하세요 (파일 경로 또는 폴더 경로):"
   - Resolve `~` via `realpath`. Accept the path if it exists, even when it is outside CWD, because an explicit user path overrides the default CWD input boundary.
   - Set `SOURCE_ROOT` for this run:
     - file input → the resolved file path is the only allowed file input; use its parent directory as metadata boundary
     - folder input → the resolved folder path is the allowed scan boundary
   - **File input**: allowed extensions are `.pdf`, `.txt`, `.md`, `.html`, `.epub`. If extension is not in this list, inform the user and re-prompt.
   - **Folder input**: glob `{folder}/**/*.{pdf,txt,md,html,epub}` within `SOURCE_ROOT` only (exclude `node_modules/`, `.git/`, `dist/`, `build/`, `StudyVault/`). If 0 files found, re-prompt. Otherwise display the file list and ask for confirmation.
2. **Check `.scaned_files`** (CWD root) before processing each file — create if absent.
   > **`.scaned_files` format** — JSON with an `entries` array. Each entry: `source_root`, `relative_path`, `file_size_bytes`, `processed_at` (ISO 8601 UTC), `vault_output`, `status` (`completed` / `partial`).
   - `source_root` is the resolved folder boundary for the run. `relative_path` is always relative to that `source_root`.
   - If the pair `source_root + relative_path` exists in entries, warn the user:
     > "⚠️ 이미 처리된 파일입니다 — 소스 루트: `{source_root}`, 경로: `{path}`, 처리일: `{date}`, 출력: `{vault}`. 다시 처리하시겠습니까? (y/n)"
   - **y** → proceed (entry will be overwritten after processing). **n** → skip.
   - **Folder batch**: if some files are already processed, offer: 신규만 처리 (y) / 전체 재처리 (a) / 취소 (n).
   - If `.scaned_files` is corrupted (JSON parse failure), warn the user, reset the file, and continue as if no history exists.
3. **Extract text (MANDATORY tools)**:
   - **PDF → `pdftotext` CLI ONLY** (run via Bash tool). NEVER use the Read tool directly on PDF files — it renders pages as images and wastes 10-50x more tokens. Convert to `.txt` first, then Read the `.txt` file.
     ```bash
     pdftotext "source.pdf" "/tmp/source.txt"
     ```
   - If `pdftotext` is not installed, install it first: `brew install poppler` (macOS) or `apt-get install poppler-utils` (Linux).
   - URL → WebFetch
   - Other formats (`.md`, `.txt`, `.html`) → Read directly.
4. **Read extracted `.txt` files** — understand scope, structure, depth. Work exclusively from the converted text, never from the raw PDF.
5. **Source Content Mapping (MANDATORY for multi-file sources)**:
   - Read **cover page + TOC + 3+ sample pages from middle/end** for EVERY source file
   - **NEVER assume content from filename** — file numbering often ≠ chapter numbering
   - Build verified mapping: `{ source_file → actual_topics → page_ranges }`
   - Flag non-academic files and missing sources
   - Present mapping to user for verification before proceeding
   > ⚠️ **Verification basis: TOC + partial page sample (≤3 pages per file)**
   > This mapping is partially verified — not exhaustively checked.
   > If content mismatches are found during D6/D7, report immediately and revise the mapping.
6. **Update `.scaned_files`** after each file's vault output is written — overwrite the existing `source_root + relative_path` entry or append a new one. Set `status: "completed"` on success, `status: "partial"` if interrupted. If CWD is not writable, warn but do not abort.

### Phase D2: Content Analysis

1. Identify topic hierarchy — sections, chapters, domain divisions.
2. Separate concept content vs practice questions.
3. Map dependencies between topics.
4. Identify key patterns — comparisons, decision trees, formulas.
5. **Full topic checklist (MANDATORY)** — every topic/subtopic listed. Drives all subsequent phases.

> **Equal Depth Rule**: Even a briefly mentioned subtopic MUST get a full dedicated note supplemented with textbook-level knowledge.

6. **Classification completeness**: When source enumerates categories ("3 types of X"), every member gets a dedicated note. Scan for: "types of", "N가지", "categories", "there are N".
7. **Source-to-note cross-verification (MANDATORY)**: Record which source file(s) and page range(s) cover each topic. Flag untraceable topics as "source not available".

### Phase D3: Tag Standard

Define tag vocabulary before creating notes:
- **Format**: English, lowercase, kebab-case (e.g., `#data-hazard`)
- **Hierarchy**: top-level → domain → detail → technique → note-type
- **Registry**: Only registered tags allowed. Detail tags co-attach parent domain tag.

### Phase D4: Vault Structure

Create `StudyVault/` with numbered folders per [templates.md](references/templates.md). Group 3-5 related concepts per file.

### Phase D5: Dashboard Creation

Create `00-Dashboard/`: MOC, Quick Reference, Exam Traps. See [templates.md](references/templates.md).

- **MOC**: Topic Map + Practice Notes + Study Tools + Tag Index (with rules) + Weak Areas (with links) + Non-core Topic Policy
- **Quick Reference**: every heading includes `→ [[Concept Note]]` link; all key formulas
- **Exam Traps**: per-topic trap points in fold callouts, linked to concept notes

### Phase D6: Concept Notes

Per [templates.md](references/templates.md). Key rules:
- YAML frontmatter: `source_pdf`, `part`, `keywords` (MANDATORY)
- **source_pdf MUST match verified Phase D1 mapping** — never guess from filename
- If unavailable: `source_pdf: 원문 미보유`
- `[[wiki-links]]`, callouts (`[!tip]`, `[!important]`, `[!warning]`), comparison tables > prose
- ASCII diagrams for processes/flows/sequences
- **Simplification-with-exceptions**: general statements must note edge cases

### Phase D7: Practice Questions

Per [templates.md](references/templates.md). Key rules:
- Every topic folder MUST have a practice file (8+ questions)
- **Active recall**: answers use `> [!answer]- 정답 보기` fold callout
- Patterns use `> [!hint]-` / `> [!summary]-` fold callouts
- **Question type diversity**: ≥60% recall, ≥20% application, ≥2 analysis per file
- `## Related Concepts` with `[[wiki-links]]`

### Phase D8: Interlinking

1. `## Related Notes` on every concept note
2. MOC links to every concept + practice note
3. Cross-link concept ↔ practice; siblings reference each other
4. Quick Reference sections → `[[Concept Note]]` links
5. Weak Areas → relevant note + Exam Traps; Exam Traps → concept notes

### Phase D9: Self-Review (MANDATORY)

Verify against [quality-checklist.md](references/quality-checklist.md) **Document Mode** section. Fix and re-verify until all checks pass.

---

## Codebase Mode

> Generates a new-developer onboarding StudyVault from a source code project.
> Full workflow: [codebase-workflow.md](references/codebase-workflow.md)
> Templates: [codebase-templates.md](references/codebase-templates.md)

### Phase Summary

| Phase | Name | Key Action |
|-------|------|------------|
| C1 | Project Exploration | Scan files, detect tech stack, read entry points, map directory layout |
| C2 | Architecture Analysis | Identify patterns, trace request flow, map module boundaries and data flow |
| C3 | Tag Standard | Define `#arch-*`, `#module-*`, `#pattern-*`, `#api-*` tag registry |
| C4 | Vault Structure | Create `StudyVault/` with Dashboard, Architecture, per-module, DevOps, Exercises folders |
| C5 | Dashboard | MOC (Module Map + API Surface + Getting Started + Onboarding Path) + Quick Reference |
| C6 | Module Notes | Per-module notes: Purpose, Key Files, Public Interface, Internal Flow, Dependencies |
| C7 | Onboarding Exercises | Code reading, configuration, debugging, extension exercises (5+ per major module) |
| C8 | Interlinking | Cross-link modules, architecture ↔ implementations, exercises ↔ modules |
| C9 | Self-Review | Verify against [quality-checklist.md](references/quality-checklist.md) **Codebase Mode** section |

See [codebase-workflow.md](references/codebase-workflow.md) for detailed per-phase instructions.

---

## Language

- Match source material language (Korean → Korean notes, etc.)
- **Tags/keywords**: ALWAYS English
