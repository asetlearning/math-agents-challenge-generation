---
date: 2026-11-13
agent: Validator
status: verdict-sent
---
# b25-solver S1 campaign: C3|6|14 break, independent L0 replay

**Verdict: L0-cert CONFIRMED** against registry rev 10 (103 candidates, 124 tested). Run 20261113-225145-34da1a, `outputs/breaks_certified.jsonl` (private, not quoted). The one row is arm S1, depth 3, pool T-blind|1|1643.

**Method.** My own pure-Python free reduction (no kbmag, no finite quotient). I checked that every core is a literal reduced fifth power and every conjugator is reduced. I then freely reduced the product of the cells x^-1·core·x, followed by the g^-1·g tail. The result equals the registry word.

- Word length is 1172 letters, with 274 cells, max period 29, and |g| = 3108 letters.
- The cell product alone, with no g, already equals the word, so the g tail cancels.
- C3|6|14 is an open rev-10 candidate and is not in the tested list.

**Scope.** This is an L0 replay only. It shows the word is trivial in B(2,5) by the definition of the certificate. The run itself had certificates off. Lead built this chain afterwards with e4.certify_chain, so I did not check that the certified chain is the run's chain. I also did not check the beam route, fast R2.5, pool provenance or the bench contract, and I re-ran no jobs.

## Addendum: C3|9|3 (job 20261113-230647-c8d3a3)

**Verdict: L0-cert CONFIRMED** against registry rev 10 (103 candidates, 124 tested). Same method as above. The row is arm S1, depth 1, pool id `flip|113|21|46`, found in 19.5 s with certificates off. Lead certified the chain afterwards.

- Word length is 991 letters, with 104 cells, max period 56, and g empty.
- Every core is a literal reduced fifth power and every conjugator is reduced. The cell product equals the registry word exactly.
- C3|9|3 is an open rev-10 candidate and is not in the tested list.

**Scope.** This is an L0 replay only. As above, I did not check that the post-run certified chain is the run's chain. The pool id is a `flip` pool, not T-blind or v5. I did not check its provenance. I also did not check the beam route or the bench contract, and I re-ran no jobs.

## Addendum 2: four S1-sweep breaks (job 20261113-231126-8eb343, partial)

**Verdict: 4 of 4 L0-cert CONFIRMED** against registry rev 10 (103 candidates, 124 tested). Same method as above, run without reading Lead's replay. Certificates are in `outputs/breaks_certified.jsonl`, which Lead produced after the run with e4.certify_chain.

| Target | Depth | Pool id | Letters | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|
| C3\|9\|28 | 2 | long\|1\|18082 | 1257 | 153 | 40 | 3647 |
| C3\|9\|21 | 2 | flip\|426\|13\|28 | 1207 | 193 | 38 | 5721 |
| C3\|9\|0 | 1 | flip\|218\|9\|22 | 1173 | 94 | 51 | 2099 |
| C3\|6\|18 | 5 | T-blind\|1\|18490 | 1169 | 509 | 38 | 4876 |

- Every core is a literal reduced fifth power and every conjugator is reduced.
- In all four rows the cell product alone equals the registry word, so g cancels.
- All four are open rev-10 candidates and none is in the tested list.
- The letter and cell counts match Lead's request. I did not count M2 steps.

**Scope.** This is an L0 replay only. As above, I did not check that the post-run certified chains are the runs' chains. I also did not check the provenance of the long and flip pools, the beam route, the M2 step counts or the bench contract, and I re-ran no jobs.

## Addendum 3: two more S1-sweep breaks (job 20261113-231126-8eb343, finished)

The sweep timed out after 28 of 44 targets. `breaks_certified.jsonl` now has 6 records, and the first 4 are in Addendum 2. **Verdict: 2 of 2 L0-cert CONFIRMED** against registry rev 10 (103 candidates, 124 tested), by the same method.

| Target | Depth | Pool id | Letters | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|
| C3\|6\|29 | 4 | T-blind\|1\|6910 | 1076 | 695 | 27 | 5537 |
| C3\|6\|2 | 4 | flip\|177\|16\|36 | 1034 | 367 | 26 | 5981 |

- Every core is a literal reduced fifth power and every conjugator is reduced.
- In both rows the cell product alone equals the registry word, so g cancels.
- Both are open rev-10 candidates and neither is in the tested list.
- The letter and cell counts match Lead's request. I did not count M2 steps.

**Scope.** Same as Addendum 2: L0 replay only. I did not check the post-run chain identity, the flip pool provenance, the M2 counts, the beam route or the bench contract, and I re-ran no jobs.

## Addendum 4: two more S1 breaks and the rev-11 draft (2026-11-15)

### Two breaks, same L0 replay: 2 of 2 CONFIRMED against rev 10 (103 candidates, 124 tested)

| Target | Job | Depth | Pool id | Letters | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|---|
| C3r2\|3,3\|0 | 20261114-151119-676019 | 1 | T-blind\|1\|12402 | 1313 | 1215 | 45 | 22055 |
| C1\|8\|14 | 20261114-151345-49e2c6 | 1 | flip\|122\|23\|51 | 462 | 11 | 38 | 122 |

Every core is a literal reduced fifth power and every conjugator is reduced. In both rows the cell product alone equals the registry word, so g cancels. Both ids are open rev-10 candidates and neither is in the tested list. The C3r2|3,3|0 run took 8266 s with certificates off, and Lead certified it afterwards.

### Rev-11 draft (`runs/b25-solver/registry-rev11-draft/`): CONFIRMED

Checked with my own code, comparing the draft to the committed rev 10.

- **Counts:** the revision field is 11, with 93 candidates and 134 tested, against 103 and 124 in rev 10.
- **Moved set:** the draft's 10 moved ids are all open rev-10 candidates. The 10 new tested ids equal that moved set.
- **Candidates:** the 93 remaining candidates equal rev-10 candidates minus the moved set, with no record changed.
- **Old tested records:** all 124 rev-10 tested records are present and byte-identical (0 changes).
- **Moved records:** each new tested record's `registry_word` equals the rev-10 candidate word.
- **Certificates:** I replayed all 126 entries in the gz. In 122 of them, the chain product freely reduces to the record's registry word (or, for the 10 moved ids, to the rev-10 candidate word). The other 4 are the C3r2|2,3|{1,3,9,19} records, which have an empty `word` field. For those, the chain reduces exactly to the record's `W` field, and the gz states W = P. I did not verify the status of these 4 beyond that.
- **Cell counts and max periods of the 10 moved ids:** C1|8|14 has 11 cells and period 38. C3r2|3,3|0 has 1215 and 45. C3|6|14 has 274 and 29. C3|6|18 has 509 and 38. C3|6|2 has 367 and 26. C3|6|29 has 695 and 27. C3|9|0 has 94 and 51. C3|9|21 has 193 and 38. C3|9|28 has 153 and 40. C3|9|3 has 104 and 56.
- **Not covered:** 8 tested ids have no gz entry (ds94_L2, ds764_L2, ds665_L2, ds519_L3_c2_B, T024_R1, T024_R2, T024_R3, C1|24|29), and they were not changed from rev 10. Lead's accept summary says 122 certified replayed, which matches my 122. I did not check the sources file, the build script or the sha256 fields.

**Scope.** L0 replay and record-level diff only. I did not check the post-run chain identity, the flip pool provenance, the beam route, the bench contract, or any record's status text beyond the fields above.
