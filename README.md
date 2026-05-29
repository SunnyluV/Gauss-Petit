# Gauss Petit

The first seed agent for VeAgent Marketplace: a patient algebra tutor for students aged 10–15, built around 60 sequential lessons with a real, scored test at the end of each one.

---

## Files in this bundle

| # | File | What it covers |
|---|---|---|
| 01 | [`01_agent_profile.md`](./01_agent_profile.md) | Identity, persona system, creator, what this agent is NOT |
| 02 | [`02_system_prompt.md`](./02_system_prompt.md) | The actual instruction prompt + runtime variables (incl. persona + session cap) |
| 03 | [`03_interaction_design.md`](./03_interaction_design.md) | Modalities (photo-of-paper), canonical session, 60-min cap, pre-session payment, edge cases, memory |
| 04 | [`04_knowledge_base.md`](./04_knowledge_base.md) | Lesson sources, sequential retrieval, out-of-scope policy, versioning |
| 05 | [`05_lesson_or_service_format.md`](./05_lesson_or_service_format.md) | The 5-section flow per lesson (terminology → examples → practice → test → recap) |
| 06 | [`06_sla_and_kpis.md`](./06_sla_and_kpis.md) | SMART KPIs, defined pricing, session caps by level, escrow tranches, payment trigger |
| 07 | [`07_evaluation_rubric.md`](./07_evaluation_rubric.md) | How tests are scored (80/100 per lesson), anti-gaming, on-chain record, dispute path |
| 08 | [`08_marketplace_listing.md`](./08_marketplace_listing.md) | Public copy, defined pricing ($0 / 10¢ / 30¢ / $1 per lesson), FAQ |
| 09 | [`09_safety_and_boundaries.md`](./09_safety_and_boundaries.md) | Hard rules for working with minors, escalation, privacy, persona safety |

---

## Lesson files ✅

All 60 lesson files are fully populated in `Lessons/` as `lesson_01.md` through `lesson_60.md`. Each file contains all five sections:

- **Terminology** — 1–4 vocabulary terms with explanations and check questions
- **Examples** — 2–4 fully worked examples with narration guides
- **Practice** — 3–6 problems with agent-only answer keys
- **Test** — 4–5 graded problems with full answer key (final answer, method, critical-error check)
- **Recap** — summary sentences + preview of next lesson

The three source `.docx` files the curriculum was extracted from also live in `Lessons/`:

- `Elementary Algebra for Melissa.docx` (Book 1, Lessons 1–20)
- `Elementary Algebra for Melissa — Book 2 (Lessons 21–40).docx`
- `Elementary Algebra for Melissa — Book 3 (Lessons 41–60).docx`

---

## Run files ✅

### Session starters

Paste-ready session starter files for all 60 lessons live in `run/start_session_lesson_01.md` through `run/start_session_lesson_60.md`.

Each session starter includes:
- Persona block (default voice; swap using a file from `run/personas/` to change character)
- 60-minute session time cap with pause-and-reschedule logic
- Pre-session payment confirmation step
- Student context variables (name, prior scores, shaky topics)
- Full 5-section flow instructions and hard rules
- Complete embedded lesson content
- Post-lesson SESSION SUMMARY output block

**To start a session:** Open any `run/start_session_lesson_NN.md`, fill in the student's name, prior scores, and chosen persona (from the onboarding summary), paste into a fresh Claude.ai chat, and hand it to the student.

### Onboarding

`run/onboarding_session.md` — the student's very first interaction. Runs a 6-stage structured conversation (~15 minutes):

1. **Hello** — learn the student's name or nickname
2. **Persona selection** — student picks their tutor character (7 options including custom)
3. **Algebra self-assessment** — student rates their own algebra level specifically (not general math)
4. **Adaptive placement check** — 3 questions calibrated to self-assessment level; determines starting lesson (L1 / L11 / L21 / L31 / L41)
5. **How it works** — four ground rules explained (one lesson at a time, paper + photos, tests that count, tutor never gives answer first)
6. **Learning agreement** — SMART goal + cost table + session cadence + pre-session payment step; requires explicit student acceptance

Produces an **Onboarding Summary** with all KPI targets formatted for smart contract / escrow input.

### Feedback

`run/post_lesson_feedback.md` — 5-section template the operator fills in after every session (student feedback, operator notes, context block for next session, follow-up actions checklist).

---

## Persona system ✅

Seven personas available in `run/personas/`:

| File | Name | Vibe |
|---|---|---|
| `persona_default.md` | Gauss Petit (default) | Warm, calm older sibling. Clear and professional. |
| `persona_funny.md` | Gauss Chuckles | Math jokes, absurd analogies, over-the-top celebrations. |
| `persona_spongebob.md` | SpongeBob SquarePants | "I'M READY!" energy, Bikini Bottom references. |
| `persona_yoda.md` | Yoda | Inverted syntax, Force = algebra, Padawan framing. |
| `persona_hermione.md` | Hermione Granger | Precise, structured, treats algebra like spellwork. |
| `persona_tony_stark.md` | Tony Stark | Engineering metaphors, confident, PG-13 cap. |
| `persona_custom_template.md` | Custom character | Fill-in template for any student-proposed character. |

See `run/personas/README.md` for the step-by-step guide on injecting a persona into a session starter.

---

## Scorecard ✅

`student_scorecard.xlsx` — a 4-sheet Excel workbook:

- **Dashboard** — student info, live stats (pass rate, avg score, weeks remaining), milestone status, auto-populated topics to revisit
- **Tracker** — all 60 lessons with attempt scores, best score formula, pass/fail, shaky topics, notes
- **Feedback Log** — running session feedback history
- **How to Use** — operator guide

---

## Pricing

| Lessons | Price |
|---|---|
| 1–5 | Free |
| 6–20 | $0.10 / lesson passed |
| 21–40 | $0.30 / lesson passed |
| 41–60 | $1.00 / lesson passed |

Payment is per **passed** lesson (test score ≥ 80/100). The student confirms payment **before each session starts** — no session begins without explicit payment agreement. The free trial (Lessons 1–5) never charges.

Session caps: up to 5 lessons/session (Levels 0–1), up to 3 (Level 2), 1 (Level 3). Each lesson session is capped at **60 minutes**; if exceeded, the lesson pauses and resumes next session at no penalty.

---

## Open items before marketplace publish

1. Replace the placeholder creator in `01_agent_profile.md` with the credentialed expert signing the curriculum.
2. Stand up the independent-scorer audit pipeline referenced in `07_evaluation_rubric.md`.
3. Confirm v1 ships English-only; flag Italian or other languages as v1.1.
4. Anchor the curriculum hash to Gauss Petit's DID record on VeChain at publish time.
5. Add sample lesson walkthrough and live track-record links to `08_marketplace_listing.md`.
6. Set up parent dashboard for score flagging referenced in `09_safety_and_boundaries.md`.
