---
date: 2026-11-24
agent: Validator
status: triage
---
# Triage: 4 b25-solver job A breaks (C3|4|8, C3|9|10, C3r2|2,3|28, C3r2|2,3|7)

**Request.** Lead asks three checks per word: (1) the certificate word equals the rev12 registry word (sha256); (2) an L0 replay with my own checker (not certify_chain); (3) abelianization mod 5 and triviality in B0(2,5) of each registry word.

**Step 2.5 (model = target?).**
- **L0 replay:** a product of conjugates of literal fifth powers in F(a, b). It proves triviality in B(2,5) by definition. My own free reduction models F(a, b) exactly.
- **Abelianization mod 5:** exponent sums of a and b mod 5. It is a necessary condition only.
- **B0(2,5):** the finite quotient B(2,5)/gamma_13 of order 5^34, built here with my own GAP driver (PqEpimorphism, exponent 5, class bound 12). It is also a necessary condition only. It can only refute. Passing it proves nothing about B(2,5).
- **The B0 model needs controls:** the group size must be 5^34 and class 12, and the control words a^5 and (ab)^5 must map to the identity, while a, a^4 and [a, b] must not. The driver also needs a known non-trivial control through the same pipeline.

**Never to be said:** that B0 or abelianization triviality certifies a word. The L0 replay is the proof. The other two are screens (owner rule 2026-11-20).

**Plan.** Own scratch code only. Order: sha256 comparison, L0 replay, abelianization, B0 run with controls.
