# Pisay exam-rules AnTT proofs (proof-only)

Unofficial, proof-only verification of public exam-structure rules
(section counts 20+30+20+20=90, weighted maximum 110, 115-minute
simulation) using Anthropic's AnTT proof assistant / Rattle contracts.

**This repository contains no questions, no answer keys, no app code,
and no secrets.** It is not affiliated with or endorsed by DOST, the
Philippine Science High School System, or SEI. The official NCE site
is https://nce.pshs.edu.ph/

The GitHub Actions workflow builds AnTT from anthropics/rattle (pinned
commit) on a free public-repo runner, checks the exam-rule proofs
(must pass), then runs a negative test: a false claim
(20+30+20+20 = 91) must be rejected by the checker.

AnTT/Rattle are research-preview software with known holes; a passing
check is evidence about these arithmetic contracts, not absolute proof
about any app or question content.
