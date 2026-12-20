# Rattle + AnTT verification lab (offline, experimental)

This folder applies Anthropic's **Rattle** language and its **AnTT** proof
assistant/verifier to the Pisay NCE Prep exam rules — **without** rewriting the
app and without any production dependency on Rattle.

- Rattle: Rust-like, dependently-typed, research-preview language. Functions
  declare `requires` / `ensures` contracts written in AnTT; the compiler turns
  them into proof obligations.
- AnTT: the proof assistant that checks those contracts/proofs. A model writes
  code and proof; an independent checker accepts or rejects it.
- Upstream: https://github.com/anthropics/rattle (published 17 Dec 2026).

## Honest limits (read before trusting any of this)

- Research preview: not maintained for production, not security audited, known
  holes. Do not ship Rattle/AnTT in the live app.
- Rattle targets **x86-64 Linux executables only** — not the browser, not
  Cloudflare Pages, not Expo/React Native. That is why the TypeScript app stays
  TypeScript.
- Building AnTT alone: about 15 minutes and **9 GiB RAM** (upstream README),
  needs rustup (pinned Rust 1.99 nightly) and a C compiler. No prebuilt binary.
- Building the full Rattle compiler: **32 GiB RAM, 4–6 hours on 12 cores**,
  AVX2, Bazelisk, ~10 GB disk to run proofs afterwards.
- A proof covers the small model in this folder, not automatically the whole
  TypeScript app. `test/rattleAnttContracts.test.ts` bridges that gap: the live
  TypeScript data/logic must satisfy the same contracts (differential testing).

## What is here

| Path | What it is |
|---|---|
| `contracts/exam-rules.md` | The exam-rule contracts in plain language, with sources in the app code/data. |
| `antt/src/ExamRules.antt` | AnTT proofs of the arithmetic contracts (section totals, weighted max, score bounds, timer bounds, answer-index bounds), using `omega` over native naturals. |
| `antt/src/FalseClaim.antt.example` | A deliberately false claim (`90 ≡ 91`). A working AnTT **must reject** it. Not part of the checked project — copy it in only to test the checker. |
| `rattle/exam_rules.rt` | The same rules as a small Rattle model with `requires`/`ensures` contracts. |
| `../../test/rattleAnttContracts.test.ts` | Vitest contracts enforcing the same rules against the real question banks and scoring/timer logic. This is what runs in normal CI. |

## Question bank (counted from the data, 20 Dec 2026)

| Bank | File | Items | QUANT | VERBAL | SCIENCE | ABSTRACT |
|---|---|---:|---:|---:|---:|---:|
| Official NCE 90 (`OFFICIAL_NCE_90_QUESTIONS`) | `src/data/seed/officialNce90.ts` | 90 | 20 | 30 | 20 | 20 |
| Legacy synthetic 50 (`SYNTHETIC_50_QUESTIONS`) | `src/data/seed/diagnostic50.ts` | 50 | 15 | 12 | 13 | 10 |
| **Total `QuestionItem` bank** | | **140** | 35 | 42 | 33 | 30 |
| Archetype drills (`ARCHETYPE_DRILLS`, separate type) | `src/data/seed/domainArchetypes.ts` | 8 | 5 | 2 | 1 | 0 |

Notes:

- `DIAGNOSTIC_50_QUESTIONS` is an **alias of the official 90** (same array),
  kept for backwards compatibility — it is not 50 extra questions. The app
  (`App.tsx`) runs the official 90.
- The 90-item mock format is the official bank itself: 20 Quant (×2 weight) +
  30 Verbal + 20 Science + 20 Abstract = 90 items, 110 weighted points,
  115-minute simulation (`src/services/exam/examModeService.ts`).
- `generateCyclicExponentVariant(seed)` can generate further drill variants on
  demand; those are generated, not stored bank items.
- Audit result: no duplicate IDs, no missing/duplicate options, every
  `correctOption` matches an option, no empty stimulus/trap explanations in
  either bank. Two items share the same instruction stimulus with different options —
  legitimate, not a duplicate question. (Stimulus text omitted here: this
  public repo is proof-only, with no questions or answer keys.)

## How to run the AnTT proofs (on a machine that can)

Prerequisites: x86-64 Linux, ≥9 GiB free RAM for AnTT, rustup, C compiler.

```sh
git clone https://github.com/anthropics/rattle
cd rattle/antt
cargo build --release -p antt -p antt-core   # ~15 min, ~9 GiB
```

Then point this lab's `antt/antt-project.json` mount `std` at that checkout's
`antt/lib` folder (edit the relative path), and:

```sh
/path/to/rattle/antt/target/release/antt check verification/rattle-antt/antt
```

Expected: exit 0, no holes. Then the negative test: copy
`antt/src/FalseClaim.antt.example` to `antt/src/FalseClaim.antt`, add
`mod FalseClaim` to `antt/src/Lib.antt`, re-check — AnTT must reject it.
Remove it again afterwards.

## Status on the machine where this was prepared (20 Dec 2026)

AnTT was **not built or run** there: the machine is x86-64 with AVX2 but has
only 7.8 GiB total RAM (below AnTT's 9 GiB build requirement) and no Rust
toolchain. The AnTT/Rattle files follow the syntax in the upstream README,
primer, and `OmegaExamples.antt`, but they are **unchecked until someone runs
the commands above on a bigger machine**. The TypeScript contract tests are
the part that actually ran and passed; see the PR description for counts.
