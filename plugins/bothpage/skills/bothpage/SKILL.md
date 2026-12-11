---
name: bothpage
description: Local Markdown + Git notes & agent memory co-maintained by developers, ML researchers, and AI coding agents — 30-second pyramid notes, session context recall from local Markdown indexes, and 6-rule project doc hygiene. Use at session start to inspect project notes, when explicitly asked by the user to record concise notes/plans/experiments, and before finishing to check docs/ structure.
---

# NoteButler — Co-Maintained Markdown + Git Notes & Doc Hygiene

> **Hand your notes to the butler. Ask when you need them.**

Keep every engineering decision and ML experiment note readable in under 30 seconds: concise conclusions first, zero fluff, co-maintained in plain local Markdown + Git (`~/Bothpage`).

## Core Rules for Agents

1. **Session Start Context**: Before repeating past investigations, check the project's local note index (`~/Bothpage/projects/<slug>/_index.md` if present) to load prior architectural decisions, active `TODO`s, and verified or ruled-out experiments.
2. **Explicit User Instruction Only for Writes**: Write notes or daily journal entries **ONLY** when the user explicitly asks to record a note, save a decision/plan to notes/NoteButler (formerly BothPage), or log progress. Never auto-create notes or journal entries after routine Q&A, debugging, bug fixes, or releases — and never piggyback NoteButler writes when asked only to update code or rule files (`AGENTS.md` / `CLAUDE.md`).
3. **Self-Polish Into 30-Second Pyramid Notes**:
   - Synthesize into crisp, conclusion-first engineering prose with accurate proper-noun casing and zero process filler ("I have investigated / First / Successfully").
   - **Daily journal** (`~/Bothpage/journal/YYYY-MM-DD.md`): `<= 140` characters, 1 timestamped bullet per entry.
   - **Atomic notes** (`decision`, `bug`, `experiment`, `paper`, `idea`, `til`, `todo`): 1-sentence conclusion + `<= 5` bullets (`<= 150` Chinese characters or `<= 80` English words), linking commits/files instead of pasting raw code blocks.
4. **Human Content Protection**: Never silently overwrite or delete human-authored paragraphs; propose edits clearly for user confirmation when touching human-written sections.
5. **Clean Code Repositories (`docs/` Hygiene)**: Never scatter temporary `.md` scratch files in code repositories (place working plans under `~/Bothpage/work/`). Keep `docs/*.md` structured with a top summary blockquote, scannable headings, tables/lists over walls of text, and accurate relative file links.

## Documentation

Full vault layout, 30-second note specification, and workspace guide: https://zhiyuanv.com/bothpage.html
