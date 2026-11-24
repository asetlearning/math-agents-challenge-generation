---
date: 2026-11-24
agent: Validator
status: verdict-sent
---
# b25-solver job A: independent check of 4 breaks

**Verdict: PASS for all 4 words** (C3|9|10, C3r2|2,3|28, C3|4|8, C3r2|2,3|7). Registry: the rev12 draft (sha256 7d732834…, revision 12). Certificates: `A_certs.json` (private, not quoted). All four are open rev-12 candidates.

| Word | Letters | Cells | Max period | \|g\| | (1) sha256 = registry word | (2) L0 replay | (3) abelianization mod 5 (a, b) | (3) B0(2,5) |
|---|---|---|---|---|---|---|---|---|
| C3\|9\|10 | 1255 | 425 | 42 | 6007 | PASS | PASS | (0, 0) PASS | trivial, PASS |
| C3r2\|2,3\|28 | 949 | 552 | 32 | 0 | PASS | PASS | (0, 0) PASS | trivial, PASS |
| C3\|4\|8 | 452 | 272 | 23 | 0 | PASS | PASS | (0, 0) PASS | trivial, PASS |
| C3r2\|2,3\|7 | 950 | 984 | 28 | 10396 | PASS | PASS | (0, 0) PASS | trivial, PASS |

**Method.**
- **(1) and (2).** The certificate file stores cells and g, not the word, so I took the product. For each word I freely reduced the product of the cells x^-1·core·x followed by g^-1·g, and compared its sha256 with the sha256 of the rev12 registry word. They are equal. Every core is a literal reduced fifth power and every conjugator is reduced. The cell product alone equals the word, so g cancels. The cell counts match the file's claims. I used my own pure-Python free reduction, not certify_chain.
- **(3) abelianization.** The exponent sums of a and b are both 0 mod 5 for each registry word.
- **(3) B0(2,5).** B0(2,5) is the finite quotient B(2,5)/gamma_13. I built it with my own GAP driver (anupq, PqEpimorphism, prime 5, exponent 5, class bound 12) and evaluated each word under capjob (2G, 2 CPUs). The model controls passed. The group has order 5^34 and class 12. The words a^5, (ab)^5 and [a,b]^5 map to the identity. The words a, a^4, [a,b] and [[a,b],a] do not. All four registry words map to the identity.

**C3r2|2,3|28 is an open record with `certified = False` and `d_steps = 2`.** It is one of the 5 open words I listed as uncertified in the peak-benchmark check. This L0 certificate now proves it trivial in B(2,5) directly. Whether the registry record gets updated is Lead's decision (owner approval).

**Scope.** The L0 replay is the proof of triviality in B(2,5). The abelianization and B0 results are screens: they can refute and cannot prove. I did not check how the chains were found, the 20 to 42 step chains (only the product), or the run's search code. The first GAP launch hung because of an error in my own script (it waited on stdin). I killed it and re-ran the corrected script.
