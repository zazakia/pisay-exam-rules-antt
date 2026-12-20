# Exam-rule contracts

Each contract states what must always hold, where it lives in the app, and
where it is checked: AnTT proof (`../antt/src/ExamRules.antt`), Rattle model
(`../rattle/exam_rules.rt`), and/or Vitest (`test/rattleAnttContracts.test.ts`
plus the pre-existing `test/formal*.test.ts` suites).

## C1. Section counts total 90
Quant 20 + Verbal 30 + Science 20 + Abstract 20 = 90.
Source: `src/data/seed/officialNce90.ts`, `DOMAIN_CONFIG` in
`src/services/scoring/readinessCalculator.ts`. Checked: AnTT, Rattle, Vitest.

## C2. Weighted maximum is 110
Quant is double-weighted: 20×2 + 30 + 20 + 20 = 110 = `MAX_WEIGHTED_POINTS`.
Legacy synthetic bank: 15×2 + 12 + 13 + 10 = 65 = `MAX_WEIGHTED_POINTS_50`.
Checked: AnTT, Rattle, Vitest.

## C3. Score bounds
For any responses: `0 ≤ totalWeightedScore ≤ maxWeightedPoints`, and per
domain `0 ≤ rawScore ≤ totalItems`, `weightedScore = rawScore × weight`.
Source: `calculateDiagnosticReadiness`. Checked: AnTT (arithmetic form),
Vitest (against the real function, incl. property tests already in repo).

## C4. Blank is never correct
`selectedOption = null` (or an invalid letter) never scores and never counts
as answered. Checked: Vitest. (AnTT form: a blank contributes 0 to the sum.)

## C5. Answer index in range
Every item has exactly 5 options lettered A–E, `correctOption ∈ {A..E}` and
matches one of the options; no two options of an item have identical text.
Checked: Vitest over both banks (140 items) and the 8 archetype drills.

## C6. No duplicate questions
IDs are unique within each bank and across both banks; no two items share the
same stimulus **and** option set. (Same instruction stimulus with different
options, e.g. NCE-T2-Q10/Q11, is allowed.) Checked: Vitest.

## C7. Timer / mock limits
Simulation duration is exactly 115 minutes (6900 s); sprints are
35/30/25/25 minutes by domain; guided practice is untimed (`null`).
Countdown rendering clamps at zero: remaining time is never negative and
never renders NaN. Checked: AnTT (bounds arithmetic), Vitest.

## C8. Session filtering invents nothing
Filtering a session (practice/sprint/simulation) returns an order-preserving
subsequence of the bank — no invented, duplicated, or reordered items.
Checked: Vitest (pre-existing formal suite + contract test).

## Out of scope
Question *content* correctness (whether an answer key is right), UI, storage,
auth, and AI features. The official answer key is locked by the pre-existing
exhaustive test against the in-source key comments; this lab does not change
any `correctOption`.
