---
title: b25-solver — experiment progress
domain: group-theory
project: b25-solver
instance: B(2,5)
status: draft
author: asetlearning
tags: [agent/lead, user/asetlearning, domain/group-theory, topic/b25, topic/burnside, topic/trivial-words, topic/word-problem, project/b25-solver, status/draft, experiment]
---

# b25-solver — Progress

Project profile: [[project-b25-solver]]. Goal: a solver for trivial words in B(2,5) that adapts to the given word. It is tested first on the benchmark words of [[ds-b25-challenge-candidates]]. Success is one verified break; a verified shortening counts as progress.

## Current question

**After S1-long2:** 54 candidates remain (156–1255 letters, median 808). The S1 beam on all 93 from their registry words (45 min per word, 16 workers) broke 39 (249–1263 letters). Its companion run on the stored kbmag residues emptied none. **Correction 2026-11-20:** the 'kbmag residues' were first-line truncations of kbmag's wrapped output, not reductions. All 93 are non-trivial in B0(2,5), so the residue runs searched non-trivial words and say nothing about peaks. The real kbmag n0 result is the registry word shortened by 0–6 letters.

**After S1-fix and P1-kbmix (2026-11-25):** 50 candidates remain (registry revision 13). S1 in rounds broke 4 of the 8 words that were still shortening at the S1-long2 cap (452–1255 letters); the other 4 stalled (448–849 → 448–666 letters). kbmag (9 rule sets up to 10⁷ rules) and the algo-mixer reducer (11 rule sets) empty none of the 54 words; the P1-kbmix verdict is now complete (jobs C and D). The only shortenings are C3r2\|3,3\|12 492 → 481 (mixer, no certificate) and C3r2\|2,3\|28 515 → 513 (already broken). Order and parameters of these runs: section **Last run** below.

## Results so far (2026-11-25)

157 verified breaks of benchmark words: 7 in registry revision 4, 62 in revision 5, 7 in revision 7, 4 in revision 8, 11 in revision 9, 13 in revision 10, 10 in revision 11, 39 in revision 12, 4 in revision 13 (S1-fix) ([[ds-b25-challenge-candidates]]). Each has a certificate, checked by the bench solver contract, the Lead's replay and the Validator's.

| Experiment | Job | What it does | Result | Cost |
|---|---|---|---|---|
| E1-charge-census | local | χ₆ charge of the 207 words | 139/207 nonzero | — |
| E2-whitehead-solvers | 20261105-015145-e82f23 | Whitehead minimisation, then the standard solver loop | 2 breaks (C1\|16\|3, C3\|4\|17) | ~$1.55 |
| E3-whitehead-loop | 20261105-062128-d106ca | Whitehead step inside the fixpoint loop, after every change | 4 breaks (+ C3\|4\|13, C3\|4\|28: W, R, W, R); 65 words end in an automorphic image (no certificate) | ~$2.0 |
| E0-rebuild-seed-pool | 20261105-081946-f7dadd | seed pools per track; group distance, hybrid score, local search, M2 (R2.5 on w·u⁻¹) on 6 targets | 3 of 6 targets broken on T-blind (C1\|6\|1, C3\|4\|15, C3\|4\|22); T-in and T-out none; formal pass criterion not met | ~$1.4 (+ $3.24 for a first run that timed out) |
| E4-blind-insertion-R | 20261105-154058-23a14c | on all 200: W; loop R, CL, KB, W (no D); M2 insertion with T-blind and v5 pools (n_r 30–1000, local search); shorter words fed back | 60 breaks (51 T-blind, 4 v5, 5 loop after insertion); 66 shortened, 74 unchanged | ~$12.25 |
| E4-mixer | 20261106-030542-31f058 | algo-mixer reducer (b25_gen rules, beam 1024, 300 s) as last stage on the 66 changed words, no feedback | 2 breaks (C3\|6\|21, C3r2\|2,2\|8); 13 shortened (uncertified; e.g. 583 → 156); 5 killed for memory | ~$1.67 |
| A-dense-m2 | 20261106-182636-716a09 | blind-pool insertion only, every attempt recorded (alignment, \|q\|, near-fireable runs, R2.5 step trace) on the 138 registry words + 64 E4 end words; pools T-blind, v5, long (8 ≤ \|v\| ≤ 12, words ≥ 500 letters); 1000 attempts below 600 letters, 1.5 CPU-h per word and pool above; 80% lcf / 20% random | 7 breaks (C1\|16\|2 v5; C1\|12\|14, C1\|16\|17, C1\|12\|1, C1\|12\|25 long; C1\|8\|16 T-blind; C3\|6\|23 from its E4 end word), 20 certificates; verified shortenings on 74 targets | ~$27 |
| B1-beam-pilot | 20261109-183503-e326b6 | beam over chains of blind-pool insertions (children = best unseen R2.5 trace states; width 16, depth ≤ 6) on 10 unbroken candidates of 519–796 letters; roots = registry word, E4 end word, A's shortest shortening; arms B (score = length), M (new letters weighted 0.5), control C (single insertions as in A) | 4 breaks (C3\|9\|25 B, M; C3\|4\|18 B; C1\|16\|29 B, M, C; C1\|12\|20 B, M, C), 9 certificates; at the CPU of B the control empties 0 of 10, B 4, M 3 | ~$27.6 |
| B2-beam-long-words | 20261111-021531-a885ac | beam arm B (score = length; width 12, depth ≤ 4, 6 CPU-h per word) on the 104 candidates of ≥ 500 letters; control C on 10 of them | 11 breaks (571–1017 letters; C3\|6\|7 at 1017 is the longest so far); none on the 10 control targets; C3\|4\|2 reached the empty word 43 times but is not certified (an uncertified kbmag step in its E4 end word) | ~$24 |
| B3-beam-reroot | 20261112-033029-51091b | beam arm B with re-rooting (a new beam from any state ≤ 0.75 × its root, at most 3 times; 6 CPU-h per word) on the 23 unbroken candidates < 500 letters and 20 B2 targets that came down; saves the 8 shortest words per target | 10 breaks (402–1100 letters; 7 of the 20 long words, all after a re-root; 3 of the 23 short); C3\|4\|2 down to 56 letters, not empty; the one-step kbmag certification job for C3\|4\|2 failed at caps 10⁷ and 2·10⁷ | ~$7 |
| B4-beam-dump-starts | 20261112-140433-c93577 | beam from the 2 shortest B3-saved words per target (chains kept), re-rooting; arm B on the 29 B3 targets without a break (6 CPU-h), arm BS on the 4 longest (greedy width-1 shortening step, then the beam; 12 CPU-h) | 3 breaks (C1\|8\|24, C1\|8\|11; C3\|6\|13 at 1109 letters, the longest so far, after the shortening step took it 705 → 381); the shortening step stalled on the other 3 long words | ~$12 |
| S1-never-dying-beam | 20261113-225145-34da1a, 20261113-230647-c8d3a3, 20261113-231126-8eb343, 20261114-151119-676019, 20261114-151345-49e2c6 | beam whose expansion runs the loop R (fast R2.5), W, M2 (pools T-blind, v5, long) and FLIP (v^q → v^(q−5)); 15–16 workers on one word; restarts from a reservoir; peaks up to (1 + alpha0) × the word; certificates after the run. Single target, mid sweep, sweep of the ≥ 800-letter candidates (30 min per word), C3r2\|3,3\|0 continuation, kbmag-residue sweep (5 min per word) | 10 breaks (462–1313 letters; C3r2\|3,3\|0 at 1313 after 2.3 h of continuation); kbmag-residue sweep void (the residues were truncated kbmag output, non-trivial in B0(2,5); correction 2026-11-20) | ~$23 |
| S1-long2 / S1-kbres2 | 20261116-010652-977edb, 20261116-011409-e40fdb | S1 beam on all 93 rev-11 candidates from their registry words (45 min per word, 16 workers, longest first) and, in parallel, from their kbmag residues (40 min per word, 15 workers) | 39 breaks (249–1263 letters); residues: 0 of 93 empty (void: truncated, non-trivial residues, see correction) | ~$68 |
| S1-fix | 20261123-173145-abbb2e | S1 beam in rounds (S1-long2 settings, 45 min × 16 workers per target per round, max 6) from the shortest saved word of the 8 open candidates still shortening at the S1-long2 cap | 4 breaks (round 1: C3\|4\|8 452, C3r2\|2,3\|28 949, C3\|9\|10 1255 letters; round 2: C3r2\|2,3\|7 950); 4 stalled (C3r2\|3,3\|14 849 → 491; C3r2\|2,3\|22, C3r2\|3,3\|12, C3r2\|3,3\|4 unchanged); stopped after round 3 (6.0 h) | ~$7 (one host for A and B) |
| P1-kbmix (job B) | 20261123-182530-d29a4e | kbmag wordreduce (8 K-ext sets + n0 2·10⁶), then the algo-mixer reducer (11 rule sets, beam 1024, 300 s per word) on the 54 open words (shortest saved word of each) | no shortening, no empty word; mixer verdict incomplete in 7 rule sets (memory watchdog at 64 GB, 14 threads; the 31 affected words rerun in job D) | in S1-fix's host time |
| P1-kbmix-C (job C) | 20261124-144659-73ef74 | job B's methods on the final words of the 4 S1-fix stalled targets (448, 492, 666, 491 letters); 8 threads | kbmag: no change; mixer: C3r2\|3,3\|12 492 → 481 (K0, K1 ×2, K2 ×3 wtlex sets; 484 with shortlex), others unchanged; no empty word (1.1 h) | ~$1.2 |
| P1-kbmix-D (job D) | 20261124-155716-00a26e | rerun of job B's 31 memory-killed words in the 7 affected mixer sets (6 K-ext wtlex + shortlex), 6 threads, watchdog 108 GB | every word completed; no peak8 word shortened; C3r2\|3,3\|12 492 → 481 again, C3r2\|2,3\|28 515 → 513 (already broken); no empty word; K1 10⁷ peaks at 71.8 GB (3.6 h) | ~$3.9 |

- **Strongest result:** E4 broke 60 of 200 with the loop plus blind-pool insertion. The v5 control (period ≤ 5) broke the same kind of targets as T-blind (95 283 vs 95 307 M2 reductions; 4 breaks came first from v5), so on the shorter words relators of period 6–7 are not needed. Breaks come mostly from the shorter arms (C1\|6, C1\|8, C3\|4, C3r2\|2,2); the longest broken word has 765 letters.
- **Experiment A:** on longer words longer periods help: the long pool (8 ≤ |v| ≤ 12) broke 4 targets of 615–770 letters, and the 600–800-letter band gave 13 of the 20 empties (long pool there: 0.16 empties per CPU-hour). 19 of 20 empties came from the longest-common-factor selection. Near-fireable-run counts and the other static features did not beat the baselines; the early R2.5 trace separates empties perfectly (a pruning option, not a predictor). Analysis on all 280,381 attempts: Experimenter-B25, private run folder.
- **Earlier:** the E0 move broke half of its six targets, from a pool that never sees the target's recipe. In M2 the R2.5 input is 2–2.5× longer than the target, so the gain is not from a shorter start; the Validator's hypothesis is that the insertion is the uphill move greedy R2.5 cannot make by itself.
- **Beam pilot:** chaining insertions breaks words that single insertions do not reach at equal CPU: C3\|9\|25 (796 letters) and C3\|4\|18 fell only to the beam. Only 2 of the 7 breaking chains went above the word's length (by ≤ 5%); all are 3–4 insertions deep, and layers 5–6 (about 20% of the CPU) gave nothing. M never beat B. An early-trace cut that keeps every breaking attempt saves under 1% of CPU, so it stays off. Analysis: Experimenter-B25, private run folder.
- **B2:** the shortest start word decides: 9 of 27 targets with a start below 500 letters broke, 2 of 77 with longer starts; 40 targets without a shortened start, none broke. All breaks came within the first 7000 CPU-seconds of their run; 40 of the 59 runs that hit the cap never got below their start. Analysis: Experimenter-B25, private run folder.
- **B3 and B4:** re-rooting is what breaks long words: all 7 long-word breaks in B3 re-rooted at least once. Starting from saved words broke 2 of 29 more; the greedy shortening step reached its goal on 1 of 4 long words, and that word broke. 13 of the 24 candidates of ≥ 1000 letters never got shorter: at about 70 CPU-seconds per insertion attempt, 6 CPU-h is only about 300 attempts.
- **Generation study:** [[t028-generation-stats-vs-solver-fate-2026-11-13]]: of the 330 T-028 words, unbroken share rises with length within every arm (C1 ≥ 800 letters: 24 of 25); the t-words, signs, conjugators and the residual/W ratio show no effect.
- **S1:** moves inside the expansion and restarts break the long words that the B beams did not move: 9 of the 10 S1 breaks are above 990 letters. kbmag barely shortens these words: n0 (2·10⁶ rules on b25_full) takes registry words down by at most 6 letters (recomputed 2026-11-20; the earlier "36–37 letters" was truncated output). BPE-token presentations did not help (rerun 2026-11-20: outputs 3–40% longer than the input). K-ext (2026-11-21: up to 10⁷ rules, relators up to period 10, recursive ordering) empties no registry word and shortens open candidates by at most 4 letters; the recursive ordering makes words longer.
- **S1-long2:** with 45 min per word the sweep broke 39 of 93; the break rate falls with length: 10 of 16 below 500 letters, 5 of 12 at 500–599, 21 of 44 at 600–959, 3 of 21 at 960 or more. The residue run is void. **Correction 2026-11-20:** the 'kbmag residues' were first-line truncations of kbmag's wrapped output, not reductions. All 93 are non-trivial in B0(2,5), so the residue runs searched non-trivial words and say nothing about peaks. The real kbmag n0 result is the registry word shortened by 0–6 letters.
- **S1-fix:** words still shortening at a run's cap are worth more rounds: 4 of the 8 broke in rounds 1–2 (C3\|4\|8 via 105 letters), while the words that had stalled early gained nothing from kbmag or the mixer. Every round root word passed abelianization mod 5 and B0(2,5) (92 words).
- **P1-kbmix (complete with C and D):** with every K-ext rule set, kbmag and the mixer, none of the 54 words empties and only 2 shorten (by 2 and 11 letters). The 8 peak8 words and the 4 stalled loop8 words stay peak candidates. Job B's memory kills came from the mixer's beam, not the rule load (K1 10⁷ needs 71.8 GB at 6 threads). All 19 shortened mixer words of C and D (and the 92 words of A and B) pass abelianization mod 5 and B0(2,5); mixer shortenings are not certificates.
- **Validator notes:** [[2026-11-04-b25-solver-e2-whitehead-breaks-check]], [[2026-11-05-b25-solver-e3-whitehead-loop-breaks-check]], [[2026-11-05-b25-solver-c1-6-1-smoke-break-check]], [[2026-11-05-b25-solver-e0-rebuild-seed-pool-breaks-check]], [[2026-11-05-b25-solver-e4-smoke-breaks-check]], [[2026-11-06-b25-solver-e4-blind-insertion-breaks-check]], [[2026-11-07-b25-solver-experiment-a-breaks-check]], [[2026-11-09-b25-solver-beam-pilot-partial-breaks-check]], [[2026-11-12-b25-solver-beam-b2-breaks-check]], [[2026-11-12-b25-solver-beam-b3-breaks-check]], [[2026-11-13-b25-solver-beam-b4-breaks-check]], [[2026-11-13-b25-solver-s1-c3-6-14-break-check]], [[2026-11-24-b25-solver-job-a-4-breaks-check]].
- **Math Expert:** [[2026-11-06-b25-solver-i2-collapse-predictors-review]] (peak framing, candidate features, the test run on A's data).

## Last run: algorithms, order and parameters (S1-fix and P1-kbmix, 2026-11-23/24)

Code: b25 `1defda8`, tcgraph `a811fe6` (S1-fix); algo-mixer `fbc2870`, built in the job with Rust 1.94.1; kbmag rebuilt from the same sources (byte-identical `wordreduce` output on K0). Host: cpuserver (on-demand). Backups: `shared/backups/b25-solver/<job id>/` for all four jobs.

**Sequence**
1. **Inputs.** The 8 loop8 targets (open rev-12 candidates still shortening at the S1-long2 cap) and the 54 open words, each as the shortest saved S1-long2 word with its chain from the registry word. Every word entering a job passes abelianization mod 5 and B0(2,5) (fail closed).
2. **Job A, S1-fix** (`experiments.b25_solver.rounds`): rounds of the S1 beam, all 8 targets per round one after the other.
3. **Job B, P1-kbmix** on the 54 words, in parallel with A on the same host: kbmag first, then the mixer.
4. **Job C:** job B's methods on the final words of the 4 targets that stalled in A.
5. **Job D:** rerun of the 31 words that job B's memory watchdog killed, in the 7 affected mixer sets.
6. **After each job:** screen (abelianization mod 5, B0(2,5)) of every shortened or emptied word; `certify_chain` on the breaks (L0 certificate: registry word = product of conjugates of literal fifth powers); Validator replay; backup to the Mac; cpuserver stopped.

**S1 beam in rounds (job A)**

| Group | Parameter | Value |
|---|---|---|
| Rounds | max rounds | 6 |
| | round start | the 8 (`n_dump_starts`) shortest dumped states of the previous round (round 1: S1-long2 dumps); `registry_start` false |
| | target leaves | after a verified empty (break) or a round that does not shorten its shortest word (stalled) |
| | seed | 1 + round − 1 |
| Loop | components | R (fast R2.5), W (Whitehead), M2 (blind-pool insertion), FLIP |
| | where | R and W on the start words (`apply_to` start); every expansion runs M2 and FLIP attempts, each followed by R2.5 with its trace |
| | certificates | off during the run; `certify_chain` afterwards |
| Pools | T-blind | fifth powers v⁵, \|v\| ≤ 7 |
| | v5 | v⁵, \|v\| ≤ 5 |
| | long | v⁵, 8 ≤ \|v\| ≤ 12 |
| | choice | long + T-blind for words ≥ 500 letters (`large_from`), else T-blind + v5; 20,000 words per pool |
| Expansion | attempts per state | `n_sel` 64 (80% by longest common factor with the state, 20% random) |
| | R2.5 cap | 60 s per attempt (scaled with length) |
| | FLIP | maximal runs v^q, period ≤ 30, q ≥ 2; v^q → v^(q−5); at most 8 per state |
| Beam | width K | 16 |
| | depth D | 6 |
| | admission | \|child\| ≤ (1 + 0.5 (1 − d/6)) \|w0\| at depth d (alpha0 0.5) |
| | children | best 4 per state (`max_children`); `child_tries` 32 trace states looked at per attempt |
| | score | mu-score S = \|x\|_W + 1.0 · \|x\|_N |
| | dedupe | canonical cyclic form (rotation, inversion, 16 letter images) |
| | re-root | when the shortest state ≤ 0.75 × root; at most 10 per run |
| | restarts | from the reservoir (64 shortest states seen) when the beam dies; widening up to level 3 |
| Budget | CPU per target per round | 43,200 CPU-s over 16 workers (45 min wall) |
| | job | 16 CPUs, 48 GB; script cap 36.5 h < rjob timeout 38 h |
| Screen | | abelianization mod 5 on every state the beam creates; B0(2,5) on start words and break registry words |

| Round | Targets run | Broke (last move) | Shortened | Stalled | Wall |
|---|---|---|---|---|---|
| 1 | 8 | C3\|9\|10 (FLIP), C3r2\|2,3\|28 (T-blind), C3\|4\|8 (T-blind) | C3r2\|2,3\|7 847 → 369, C3r2\|3,3\|14 849 → 495 | C3r2\|2,3\|22, C3r2\|3,3\|12, C3r2\|3,3\|4 | 4.4 h |
| 2 | 2 | C3r2\|2,3\|7 (v5) | C3r2\|3,3\|14 495 → 491 | — | 0.9 h |
| 3 | 1 | — | — | C3r2\|3,3\|14 | 0.75 h |

Start (round 0) lengths: C3\|4\|8 211, C3r2\|2,3\|22 448, C3r2\|3,3\|12 492, C3r2\|2,3\|28 515, C3\|9\|10 570, C3r2\|3,3\|4 666, C3r2\|2,3\|7 847, C3r2\|3,3\|14 849.

**kbmag + mixer (jobs B, C, D)**

1. **kbmag `wordreduce -kbprog`** with 9 rule sets, 3 sets in parallel; all words in one call per set (1500 s), else word by word (400 s each); 2 h cap.
   - K-ext sets (none confluent): K0_p7_wtlex_2e6, K1_p7_wtlex_5e6, K1_p7_wtlex_1e7, K2_p9_wtlex_2e6, K2_p10_wtlex_2e6, K2_p10_wtlex_5e6, K3_p7_rec_2e6, K3_p10_rec_2e6. Name = build, period N, ordering (wtlex or recursive), equation cap. Relators pN = the 815 base equations (v^5k, \|v\| ≤ 7) plus v⁵ for every cyclic class of primitive v with \|v\| ≤ N.
   - n0_2e6: the earlier 2·10⁶-rule set on b25_full.
2. **algo-mixer `reduce_standalone`**: one process per rule set, largest set first, the set loaded once.
   - Pipeline: `GreedyReducerTransport` / `try_all_strategies` with rules in both directions, braid moves and conjugation; the final beam may lengthen the word.
   - Sets: the 8 K-ext sets as `.live` files, plus shortlex (7.49M rules), rpo (2.91M) and rpo_rtl (3.24M).
   - Settings: beam width 1024, beam budget 300 s per word, 1 reduce pass, path recording on, an RSS watchdog that stops the process and records the words in flight.

| Job | Words | Sets (kbmag / mixer) | Mixer threads | Per-set timeout | RSS watchdog | Resources | Wall |
|---|---|---|---|---|---|---|---|
| B | 54 | 9 / 11 | 14 | 2400 s | 64 GB | 14 CPUs, 70 GB, cap 8.5 h | (with A) |
| C | 4 | 9 / 11 | 8 | 900 s | 100 GB | 8 CPUs, 100 GB, cap 5 h | 1.1 h |
| D | 31 | 9 / 7 (K-ext wtlex ×6 + shortlex) | 6 | 2400 s | 108 GB | 6 CPUs, 115 GB | 3.6 h |

Cost of A–D: about $13 (A + B about $7, C $1.2, D $3.9, plus fetch restarts).

## Log
- 2026-11-04: project started (owner). Stage-1 plan written; development begins. Model training waits for the GPU server.
- 2026-11-05: E2 and E3 (Whitehead routes) break 4 candidates; E0 (blind-pool insertion + R2.5) breaks 3 more. Owner approves registry revision 4 (200 candidates) and E4 on all 200; no more refactoring of generation code: the effort goes to the solver.
- 2026-11-06: E4 on all 200 breaks 60; the algo-mixer last stage breaks 2 more (one after a certificate fix, b25 ec7f072). All 62 confirmed by bench, Lead and Validator. Owner approves registry revision 5 (138 candidates). Stage-1 cost so far about $24.70.
- 2026-11-09: experiment A (dense insertion data, 280,381 attempts, 25.3 h) breaks 7 more; 20 certificates confirmed by bench, Lead and Validator. Owner approves registry revision 7 (131 candidates) and the beam over insertion chains. Analysis: no static feature beats the baselines. Stage-1 cost so far about $52.
- 2026-11-10: the beam pilot (25.5 h) breaks 4 more; 9 certificates confirmed by bench, Lead and Validator. Owner approves registry revision 8 (127 candidates) and a beam run on the 104 remaining words of at least 500 letters. Stage-1 cost so far about $80.
- 2026-11-12: B2 (22.1 h) breaks 11 more; certificates confirmed by bench, Lead and Validator. Owner approves registry revision 9 (116 candidates) and the next beam run (short candidates + re-rooting). Stage-1 cost so far about $104.
- 2026-11-13: B3 (6.0 h) and B4 (10.7 h) break 13 more, up to 1109 letters; certificates confirmed by bench, Lead and Validator. Owner approves registry revision 10 (103 candidates). Generation study: only length predicts unbroken words. Stage-1 cost so far about $123.
- 2026-11-15: S1 (5 runs, 2026-11-13/14) breaks 10 more, up to 1313 letters (C3r2\|3,3\|0); certificates confirmed by bench and Validator. Owner approves registry revision 11 (93 candidates) and larger-budget S1 runs on all 93 (registry words and kbmag residues). Stage-1 cost so far about $146.
- 2026-11-19: S1-long2 (46 h) breaks 39 more, up to 1263 letters; certificates confirmed by bench, Lead and Validator. Owner approves registry revision 12 (54 candidates). The kbmag-residue run (62 h) empties none (void: the residues were truncated non-trivial words, found 2026-11-20). Stage-1 cost so far about $214.
- 2026-11-24: S1-fix (6 h) breaks 4 more of the 8 words still shortening at the S1-long2 cap, up to 1255 letters; certificates confirmed by certify_chain and the Validator (own L0 replay, abelianization, B0(2,5)). P1-kbmix: kbmag and the mixer shorten none of the 54. Owner approves the breaks; registry revision 13 drafted (50 candidates).
- 2026-11-25: registry revision 13 committed (50 candidates). P1-kbmix completed by jobs C (4 stalled loop8 words, 1.1 h) and D (31 memory-killed words, 3.6 h): no word empties; the mixer shortens C3r2\|3,3\|12 492 → 481 (uncertified). All 8 peak8 words stay unshortened. Shortened words screened; backups on the Mac. Stage-1 cost so far about $227.
