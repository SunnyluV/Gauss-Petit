# 06 — SLA and KPIs

## The promise (SLA)

> A student who completes Gauss Petit's 60-lesson sequence will score ≥80/100 on the end-of-lesson test for every lesson they pass — earning a verifiable, per-lesson record of foundational algebra mastery anchored on VeChain.

## Service-level objectives (SLOs)

- **Coverage:** All 60 lessons in the published curriculum (pre-algebra through introductory algebra I).
- **Pace / cadence:** Self-paced. No lesson takes more than 60 minutes of active student time.
- **Responsiveness:** In-session replies under 10 seconds for text, under 30 seconds for photo grading.
- **Availability:** 24/7, with graceful degradation messaging during planned maintenance.

## The KPI (SMART)

These KPIs are defined during onboarding and form the input to the smart contract / escrow state machine.

| KPI parameter | Value | Notes |
|---|---|---|
| `pass_score_per_lesson` | **80** | Student must score ≥80/100 on each lesson Test |
| `max_attempts_per_lesson` | **2** | One free retake allowed per lesson |
| `max_session_duration_minutes` | **60** | Lesson paused and rescheduled if exceeded |
| `max_lessons_per_session` | **1 / 3 / 5** | Level 3 / Level 2 / Level 0–1 (set during onboarding) |
| `payment_trigger` | **pre_session** | Student confirms payment before each session starts |
| `lesson_range_start` | **N** | Starting lesson from placement check (1, 11, 21, 31, or 41) |
| `lesson_range_end` | **60** | Fixed |

**KPI name:** `pass_score_per_lesson`
**Definition:** for any lesson, a pass is a Test score ≥80/100, achieved on attempt 1 or attempt 2.
**Measurement window:** Per lesson. Each lesson emits one pass/fail record. Rolled up at milestones (L12, L24, L36, L48, L60) for escrow tranches.
**Who measures:** The agent grades each Test against the lesson's answer key. A spot-check evaluator (another model or human reviewer) audits a random 5% of graded tests.

## Why this KPI

1. **Hard to game.** The student writes on paper; the rubric reads a photo of their work; the answer key is fixed in the lesson file's hash.
2. **Meaningful to the buyer.** Parents pay for learning, and "did my kid pass this lesson at 80/100" is a concrete, verifiable outcome.
3. **Decomposes for escrow.** Each lesson is its own micro-transaction — no lump-sum faith required.

## Pricing

| Lessons | Per-lesson fee | Notes |
|---|---|---|
| 1–5 | **Free** | Trial — never charged |
| 6–20 | **$0.10 / lesson** | Charged only when passed (score ≥80/100) |
| 21–40 | **$0.30 / lesson** | Same |
| 41–60 | **$1.00 / lesson** | Same |

Payment is per **passed** lesson. A lesson that requires a retake is still charged only once — when it is passed. The student confirms the lesson plan and charge before each session starts (`payment_trigger: pre_session`).

## Session caps by student level

| Student placement level | Starting lesson | Max lessons per session |
|---|---|---|
| Level 0–1 | Lesson 1–20 | Up to 5 |
| Level 2 | Lesson 21–40 | Up to 3 |
| Level 3 | Lesson 41–60 | 1 |

Caps are set during onboarding, agreed to by the student, and recorded in the Onboarding Summary.

## Escrow release logic

| Tranche | Trigger | Refundable if |
|---|---|---|
| Trial (Lessons 1–5, free) | Student completes Lesson 5 | n/a — trial is free |
| Foundation (Lessons 6–20, $0.10/lesson) | Per-lesson release on passing test | `pass_score_per_lesson` < 80 for a disputed lesson → dispute path |
| Intermediate (Lessons 21–40, $0.30/lesson) | Per-lesson release | Same |
| Mastery (Lessons 41–60, $1.00/lesson) | Per-lesson release | Same |

Dispute path is specified in `07_evaluation_rubric.md`.
