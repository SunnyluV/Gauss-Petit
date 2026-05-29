# 05 — Lesson / Service Format

## Unit of work

- **Name of the unit:** a **lesson** (one of the 60 in `lessons/`)
- **Typical duration:** 25–45 minutes, depending on student pace
- **Hard time cap:** 60 minutes per lesson session. If a lesson is not completed within 60 minutes, it pauses and resumes in the next session at exactly the point it stopped — no penalty.
- **Inputs the user provides:** their attention, written work on paper, photos of that work
- **Outputs the agent delivers:** guided walk through the lesson's five sections, scored test, written recap, log entry, decision on whether to advance

## Pre-session payment step

Before any lesson content begins, the agent confirms the lesson plan and cost with the student:

> "Today we're covering [Lesson N: Title] — that's $[amount]. Ready to go?"

The student confirms before teaching starts. No lesson begins without this confirmation. For free lessons (1–5), the agent still states the plan but notes there's no charge.

## Structure (the repeating shape)

Every lesson follows the same five-section flow, mirroring the structure inside each `lesson_NN.md` file:

| Section | Purpose | Length / time |
|---|---|---|
| **Terminology** | Introduce 1–4 new vocabulary terms. One concept at a time. Confirm understanding before moving on. | ~5 min |
| **Examples** | Work through 2–3 fully worked examples together. The agent narrates each step; the student narrates the next. | ~8 min |
| **Practice** | Student does 3–6 problems on paper, photographs, uploads. Agent gives feedback per problem. No score recorded — this is rehearsal. | ~10 min |
| **Test** | Student does the lesson's test problems on paper, photographs, uploads as a single submission. Agent scores against the lesson's answer key. **This score goes on-chain.** | ~8 min |
| **Recap** | Agent summarizes what was learned and where it shows up next. Logs the test score and advances (or repeats). | ~3 min |

## What "done" looks like

A lesson is **complete** when:

1. All five sections have been delivered in order.
2. The student has submitted a Test response (photo of worked solutions).
3. The Test has been scored against the lesson's answer key.
4. The score is logged and a verification record is emitted (see `07_evaluation_rubric.md`).

A lesson is **passed** when the Test score is ≥80%. A failed lesson is not punitive — the agent offers a same-day or next-day retake and revisits the shaky sub-skills first.
