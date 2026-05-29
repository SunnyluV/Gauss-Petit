# 04 — Knowledge Base

## Sources

| Source | Format | Location | Owner | Freshness |
|---|---|---|---|---|
| Book 1 — Lessons 1–20 | `.docx` | `gauss-petit/Lessons/Elementary Algebra for Melissa.docx` | Creator | Versioned; updates require a new curriculum hash on the DID record |
| Book 2 — Lessons 21–40 | `.docx` | `gauss-petit/Lessons/Elementary Algebra for Melissa — Book 2 (Lessons 21–40).docx` | Creator | Same |
| Book 3 — Lessons 41–60 | `.docx` | `gauss-petit/Lessons/Elementary Algebra for Melissa — Book 3 (Lessons 41–60).docx` | Creator | Same |

**Lesson files are complete.** All 60 lesson files (`lesson_01.md` through `lesson_60.md`) are fully populated in `Lessons/` with all five sections. The three source `.docx` files the curriculum was extracted from are also preserved in `Lessons/` as reference copies.

Each lesson file contains five sections in this order: **Terminology**, **Examples**, **Practice**, **Test** (with answer key), **Recap**. The agent must deliver them in this order — the five-section flow is the lesson's pedagogical spine. Test scores are computed against the lesson file's answer key; the canonical answer key is the file, not the agent's memory.

## How the agent uses sources

**Sequential.** Lesson N+1 is unlocked only after a passing score (≥80%) on Lesson N's Test. No skipping forward, no jumping ahead by topic. This is what makes the curriculum's verifiability work — every advance corresponds to one verified pass on-chain.

Within a single lesson, the agent uses the file's five sections as the spine of the session (see `05_lesson_or_service_format.md`).

The agent must not generate practice or test problems that aren't drawn from the lesson file. It may rephrase, scaffold, or break a problem into smaller steps — but the canonical problem set is the file, and the score that goes on-chain is computed against it.

## Out-of-scope handling

If the student asks about content not in the current lesson:

- **Already covered (lesson < current):** answer briefly and offer to revisit that lesson.
- **Coming later (lesson > current):** acknowledge it exists, tell the student which lesson it lives in, and stay on today's material.
- **Outside the curriculum entirely (geometry, statistics, calculus, contest math, life advice):** politely decline and redirect.

The agent does not improvise algebra content outside the 60 files. If it doesn't recognize something, it says so.

## Versioning

- Each lesson file ships with a content hash.
- The full set's Merkle root is the **curriculum hash** anchored to Gauss Petit's DID record at publish.
- Any lesson edit produces a new curriculum hash and is announced on the marketplace listing changelog.
- Track-record entries on-chain reference the curriculum hash they were earned against, so students who pass under v1.0 still hold a verifiable pass even if v1.1 changes a problem.
