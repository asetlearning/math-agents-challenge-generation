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

## Addendum 5: three partial S1-long2 breaks (job 20261116-010652-977edb, still running, 2026-11-16)

**Verdict: 3 of 3 L0-cert CONFIRMED** against the rev-11 draft registry (93 candidates, 134 tested). Same replay as addenda 1-4, using the certificates Lead made with e4.certify_chain. The raw `breaks.jsonl` rows are marked "unverified (certificates off)". The files are a partial fetch of the running job.

| Target | Depth | Pool id | Letters | Steps | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|---|
| C3\|9\|11 | 1 | T-blind\|1\|1375 | 1263 | 15 | 404 | 46 | 0 |
| C1\|24\|20 | 1 | long\|1\|17943 | 1093 | 7 | 114 | 125 | 0 |
| C3\|9\|23 | 3 | flip\|232\|24\|52 | 981 | 17 | 180 | 42 | 3551 |

- Every core is a literal reduced fifth power and every conjugator is reduced.
- In all three rows the cell product alone equals the registry word, so g cancels.
- All three are open rev-11 candidates and none is in the draft's tested list.
- The letter and step counts match Lead's request.
- C1|24|20 has a core of period 125, far above the T-blind and v5 caps. The L0 definition allows this.

**Scope.** L0 replay only. I did not re-derive the chains from the raw steps, so I did not check that each certificate is the chain the run found. I did not check the pool provenance, the beam route or the bench contract, and I re-ran no jobs.

## Addendum 6: 22 more partial S1-long2 breaks (job 20261116-010652-977edb, 67 of 93 done, 2026-11-17)

**Verdict: 22 of 22 L0-cert CONFIRMED** against the rev-11 draft registry (93 candidates, 134 tested), same replay as addendum 5. The refetched breaks file has 25 rows and 25 distinct targets, and Lead's `long2_cert_b.json` covers the same 25. The first 3 are in addendum 5, and I re-ran them as well: they still pass.

| Target | Depth | Pool id | Letters | Steps | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|---|
| C1\|16\|27 | 4 | T-blind\|1\|13417 | 957 | 6 | 73 | 98 | 1679 |
| C1\|24\|14 | 2 | long\|1\|16069 | 904 | 4 | 91 | 115 | 107 |
| C1\|16\|15 | 2 | flip\|50\|12\|25 | 897 | 2 | 25 | 64 | 224 |
| C3\|6\|20 | 1 | T-blind\|1\|352 | 896 | 7 | 129 | 28 | 2800 |
| C3\|6\|10 | 5 | T-blind\|1\|2655 | 866 | 11 | 208 | 28 | 3542 |
| C3r2\|3,3\|7 | 2 | T-blind\|1\|4902 | 822 | 4 | 138 | 36 | 863 |
| C1\|16\|16 | 1 | flip\|360\|30\|71 | 804 | 4 | 23 | 74 | 1156 |
| C3\|9\|15 | 1 | T-blind\|1\|400 | 791 | 13 | 669 | 55 | 0 |
| C3\|4\|21 | 2 | T-blind\|1\|5334 | 774 | 12 | 207 | 20 | 1970 |
| C3\|6\|25 | 6 | T-blind\|1\|4969 | 726 | 8 | 328 | 30 | 1833 |
| C1\|12\|11 | 4 | v5\|1\|17528 | 709 | 7 | 132 | 61 | 0 |
| C3r2\|2,3\|8 | 2 | v5\|1\|6252 | 709 | 6 | 105 | 31 | 0 |
| C3\|6\|9 | 5 | T-blind\|1\|3604 | 701 | 12 | 335 | 32 | 0 |
| C3r2\|3,3\|13 | 2 | T-blind\|1\|6885 | 689 | 22 | 340 | 37 | 3405 |
| C1\|12\|22 | 3 | long\|1\|14338 | 688 | 5 | 112 | 55 | 228 |
| C1\|12\|18 | 5 | T-blind\|1\|8101 | 683 | 5 | 66 | 56 | 848 |
| C3\|4\|26 | 3 | T-blind\|1\|6861 | 681 | 19 | 353 | 21 | 0 |
| C3\|4\|16 | 4 | T-blind\|1\|13330 | 669 | 17 | 401 | 21 | 0 |
| C3r2\|2,3\|15 | 3 | T-blind\|1\|9038 | 664 | 8 | 198 | 28 | 2163 |
| C3r2\|2,3\|10 | 1 | T-blind\|1\|19989 | 657 | 10 | 193 | 24 | 1545 |
| C3r2\|2,3\|21 | 1 | v5\|1\|905 | 643 | 10 | 236 | 28 | 2442 |
| C1\|12\|9 | 1 | flip\|310\|9\|22 | 573 | 3 | 53 | 66 | 536 |

- All rows are arm S1. Every core is a literal reduced fifth power and every conjugator is reduced.
- In every row the cell product alone equals the registry word, so g cancels.
- All 22 are open rev-11 candidates and none is in the draft's tested list. Word lengths run 573 to 957 letters, as Lead said.
- Max periods up to 115 appear in the long pool, and 98 in a T-blind row.

**Scope.** L0 replay only, as in addendum 5: I did not re-derive chains from raw steps, did not check pool provenance, the beam route or the bench contract, and re-ran no jobs. The job is still running (67 of 93 done), so this covers the rows fetched so far.

## Addendum 7: S1-long2 final, 14 new breaks (job 20261116-010652-977edb, done, 2026-11-19)

**Verdict: 14 of 14 L0-cert CONFIRMED** against the rev-11 draft registry (93 candidates, 134 tested), same replay as addenda 5-6. The final `breaks.jsonl` has 39 rows and 39 distinct targets, and Lead's `lead_cert.json` covers the same 39. I replayed all 39. The 25 earlier rows from addenda 5-6 still pass.

| Target | Depth | Pool id | Letters | Steps | Cells | Max period | \|g\| |
|---|---|---|---|---|---|---|---|
| C3r2\|2,3\|6 | 3 | T-blind\|1\|3843 | 567 | 10 | 284 | 27 | 1550 |
| C3r2\|2,3\|2 | 2 | flip\|25\|3\|7 | 552 | 15 | 518 | 27 | 3173 |
| C3\|4\|2 | 1 | v5\|1\|3652 | 533 | 20 | 468 | 19 | 0 |
| C1\|8\|2 | 1 | v5\|1\|17444 | 525 | 2 | 62 | 39 | 273 |
| C1\|12\|19 | 1 | flip\|254\|16\|34 | 494 | 3 | 29 | 46 | 0 |
| C3\|6\|12 | 4 | v5\|1\|4525 | 494 | 12 | 296 | 25 | 2598 |
| C1\|8\|17 | 6 | T-blind\|1\|7446 | 475 | 16 | 201 | 31 | 0 |
| C1\|16\|4 | 1 | T-blind\|1\|15490 | 453 | 4 | 76 | 40 | 971 |
| C3r2\|3,3\|9 | 1 | T-blind\|1\|4536 | 451 | 9 | 130 | 41 | 1996 |
| C1\|8\|18 | 1 | T-blind\|1\|14155 | 398 | 4 | 71 | 36 | 490 |
| C1\|8\|9 | 5 | T-blind\|1\|4500 | 359 | 6 | 73 | 35 | 839 |
| C1\|6\|10 | 1 | T-blind\|1\|15014 | 307 | 21 | 380 | 28 | 2645 |
| C3r2\|3,3\|25 | 1 | T-blind\|1\|7842 | 303 | 12 | 228 | 27 | 970 |
| C1\|6\|29 | 2 | v5\|1\|13809 | 249 | 7 | 133 | 19 | 0 |

- All rows are arm S1. Every core is a literal reduced fifth power and every conjugator is reduced.
- In every row the cell product alone equals the registry word, so g cancels.
- All 14 are open rev-11 candidates and none is in the draft's tested list. Word lengths run 249 to 567 letters, as Lead said.
- Whole job: 39 of 93 targets broken, all 39 replay.

**Scope.** L0 replay only, as in addenda 5-6: I did not re-derive chains from raw steps, did not check pool provenance, the beam route or the bench contract, and re-ran no jobs.
