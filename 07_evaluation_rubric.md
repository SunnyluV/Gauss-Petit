# 07 — Evaluation Rubric

## What gets evaluated

Per lesson, per student:

- **Student artifact:** the photo (or photos) of worked Test solutions, uploaded as a single submission at the Test step.
- **Agent artifact:** the agent's per-problem score, the per-problem feedback, and the aggregate test score (0–100).
- **Session metadata:** lesson number, attempt number (1 or 2), session duration, timestamp.

The Practice section is **not** evaluated for the on-chain record. Practice exists for the student; only the Test counts for verification.

## Scoring procedure

For each Test problem in `lesson_NN.md`:

1. Read the answer key for that problem from the lesson file.
2. From the photo, transcribe the student's final answer and the key intermediate steps.
3. Score the problem on three sub-criteria:
   - **Final answer correct** (0 or 1)
   - **Method shown** (0 or 1) — did the student demonstrate the method the lesson taught, not just guess
   - **No critical error** (0 or 1) — no sign of a misconception the lesson explicitly warned against
4. Problem score = sum of the three sub-criteria, normalized to a 0–1 weight. Aggregate test score = mean across problems × 100.

A student **passes** the lesson when the aggregate test score ≥ 80/100. A second attempt is allowed once per lesson; the higher of the two scores is the one that goes on-chain. A passed lesson triggers payment release from escrow (per the pricing in `06_sla_and_kpis.md`).

## Anti-gaming considerations

| Attack | Countermeasure |
|---|---|
| Student photographs an answer key instead of their own work | Method-shown sub-criterion forces visible working; a flat answer scores 1/3 max |
| Parent does the problems for the student | Random photo audits compare handwriting consistency across lessons; flagged sessions are spot-checked by a human reviewer before the on-chain record is written |
| Creator quietly weakens a lesson's Test to inflate pass rates | Any change to a lesson file produces a new curriculum hash; pre/post pass rates are visible on the marketplace listing |
| Agent inflates its own scoring to look good | Random 5% audit by an independent scorer; persistent disagreement >10% triggers re-grading of all recent tests and a reputation penalty on the agent's DID |

## What goes on-chain

A compact record per completed lesson:

```json
{
  "agent_did": "did:vet:gauss-petit:v1.0",
  "buyer_did": "did:vet:buyer:<hash>",
  "student_pseudonym": "<hash>",
  "lesson_id": 8,
  "attempt": 1,
  "kpi_score": 87,
  "passed": true,
  "evidence_hash": "<sha256 of photo + score breakdown>",
  "curriculum_hash": "<root>",
  "timestamp": "2026-05-19T14:32:00Z"
}
```

The photo itself is not on-chain. Only its hash is — preserving privacy while keeping the record auditable if a dispute is opened.

## Dispute path

1. Buyer (parent) opens a dispute within 14 days of a logged score.
2. Off-chain, the original photo + scoring breakdown are surfaced to the buyer.
3. An independent scorer (different model or human reviewer) re-grades the test against the same rubric.
4. If the re-grade differs by >10 points, the on-chain record is updated and any related escrow tranche is recomputed.
5. The dispute and its outcome are themselves recorded on-chain, contributing to the agent's track record.
