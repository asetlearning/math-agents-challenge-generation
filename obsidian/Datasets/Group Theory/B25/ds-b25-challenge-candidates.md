---
title: B(2,5) challenge-candidate registry — approved candidates and tested words, with certificates
dataset_id: ds-b25-challenge-candidates   # living registry (owner, 2026-10-20): one file, revisions tracked below
date: 2026-10-20
domain: group-theory
project: challenge-gen
instance: B(2,5)
kind: trivial-words
format: "JSON (schema b25-challenge-candidates v1); letters a A b B (A = a⁻¹, B = b⁻¹); certificates as lists of [relator index, conjugator] over the R7 table, with the used relators included; from revision 3 certificate_chain as [core, conjugator] cells over literal fifth powers; from revision 6 those chains are in the gzip JSON file b25_challenge_certificates.json.gz (schema b25-challenge-certificates v1)"
records: "revision 13: 50 candidates (T-028), 177 tested (7 from revision 1 + 5 broken T-028 words + 8 broken by the algo-mixer reducer + 157 broken by the b25-solver: 7 in revision 4, 62 in revision 5, 7 in revision 7, 4 in revision 8, 11 in revision 9, 13 in revision 10, 10 in revision 11, 39 in revision 12, 4 in revision 13)"
files:
  - path: "math-agents-challenge-generation:data/b25_challenge_candidates.json"
    sha256: 2d5418d6b0a9c6be7f17336ee51f3b4e6b8c74cc8b92dc7790d0fa3cf70acdb5   # revision 13
    bytes: 1959811
    role: data (candidates, tested records; certificate_chain_ref pointers into the certificates file)
  - path: "math-agents-challenge-generation:data/b25_challenge_certificates.json.gz"
    sha256: 9d6ff30743bebd6cf6f29ea5fce8d886f5aec700db58675e503658069d487def   # gzip -9, mtime 0; uncompressed sha256 1796a9b2d3acebb0fc7094d84f9b83bb198db8f949b23f410a549f8da10dffd8
    bytes: 752937
    role: certificate_chain of the 169 tested records that have one (revision 13)
  - path: "math-agents-challenge-generation:data/b25_t028_survivors_220_rev4.json.gz"
    sha256: 2c321be52a1e6506cebbd251392eed76698ba84df1e9746ac2e4c4fbc4a7e5fa   # gzip -9 -n; uncompressed sha256 c0e22bb0837b82e163649387690913184a7b7cc322ad0faacfd71637f3fac78e, 117355550 bytes
    bytes: 2867414
    role: full records of the T-028 candidates (certificates, every reduction step, history)
storage: git (math-agents-challenge-generation data/)
derived_from:
  - "T-028 survivors file revision 4 (Lead's private run folder), sha256 c0e22bb0837b82e163649387690913184a7b7cc322ad0faacfd71637f3fac78e; published unchanged as the .gz file above (revision 2)"
  - "Lead's private results file of the 12 Validator-confirmed T-024 words with R7 certificates (gitignored), sha256 cd1ae09d3a0455ac45dff22950f066cb3fd76c92dc1df4069555a668ba1c17be — origin: T-024 onion pilot, [[t024-challenge-census-and-onion-probe-2026-10-17]] §10.6"
  - "the owner's residual-words file of 2026-10-19 (gitignored shared/ folder), sha256 890d6de4cee833109fb2e462462623bb9e9116f5ea549e47711addebaabab75e — origin: the owner's solver chain on the 12 words"
produced_by: "revision 13: rev-12 file plus a revision-13 script in the Lead's run folder (stdlib only: the 4 certified chains from certify_chain on job A, one certificate per target, revision fields set to 13, solver_identity.beam_s1_fix added); breaks from S1-fix (experiments.b25_solver.rounds, b25 1defda8, tcgraph a811fe6) ([[project-b25-solver]]). Revision 12: b25_pyproject_agentic branch b25solver-s1-policy 4022524 (tcgraph 014e801), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-12 script in the Lead's run folder (revision fields set to 12, one certificate per target); breaks from S1-long2 (experiments/b25_solver/beam.py, b25 4022524) ([[project-b25-solver]]). Revision 11: b25_pyproject_agentic branch b25solver-s1-policy 5c554b8 (tcgraph 014e801), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-11 script in the Lead's run folder (revision fields set to 11, one certificate per target, fewest cells); breaks from the S1 beam (experiments/b25_solver/beam.py, b25 e94bb61) ([[project-b25-solver]]). Revision 10: b25_pyproject_agentic main 2406ce1 (tcgraph c0087d9), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-10 script in the Lead's run folder (revision fields set to 10, one certificate per target, fewest cells); breaks from B3-beam-reroot (b25 8177b6f) and B4-beam-dump-starts (b25 4707acb), experiments/b25_solver/beam.py ([[project-b25-solver]]). Revision 9: b25_pyproject_agentic main 697d0c5 (tcgraph c0087d9), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-9 script in the Lead's run folder (revision fields set to 9, one certificate per target, fewest cells); breaks from B2-beam-long-words (experiments/b25_solver/beam.py, b25 a16dfe3) ([[project-b25-solver]]). Revision 8: b25_pyproject_agentic main f036926 (tcgraph c0087d9), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-8 script in the Lead's run folder (revision fields set to 8, one certificate per target, fewest cells); breaks from B1-beam-pilot (experiments/b25_solver/beam.py, b25 a49314f) ([[project-b25-solver]]). Revision 7: b25_pyproject_agentic main 0ecaad5 (tcgraph 859448b), experiments/b25_solver/registry_rev4.build and registry_io (split), driven by a revision-7 script in the Lead's run folder (revision fields set to 7, one certificate per target); breaks from A-dense-m2 (experiments/b25_solver/expa.py, b25 47ccdae) ([[project-b25-solver]]). Revision 6: b25_pyproject_agentic b25solver-registry-certs edd5426, experiments/challenge_gen/bench/registry_io.py (split; load restores the chains). Revision 5: b25_pyproject_agentic b25solver-mixer-bridge ec7f072 (tcgraph ba72168), experiments/b25_solver/registry_rev4.build driven by a revision-5 script in the Lead's run folder (revision fields set to 5); breaks from E4-blind-insertion-R (b25 89d8bda) and E4-mixer (b25 4a4cf7c, certificates rebuilt with the mixer_replay bridge fix ec7f072) ([[project-b25-solver]]). Revision 4: b25_pyproject_agentic b25solver-stage1 f693f81 (tcgraph ba72168), experiments/b25_solver/registry_rev4.py; breaks from E2-whitehead-solvers, E3-whitehead-loop and E0-rebuild-seed-pool ([[project-b25-solver]]). Revision 3: b25_pyproject_agentic t028-pilot ad87d88, experiments/challenge_gen/t028/mixer_registry_rev3.py (builder and validation) and mixer_chain_cert.py (chained certificates); mixer runs via experiments/challenge_gen/t028/mixer_rung.py and jobs/run_t028_mixer*.sh. Revision 2: b25_pyproject_agentic t028-pilot ae6ca36, experiments/challenge_gen/t028/build_public_registry.py (sha256 ff0d7124457afcfeacebf7ca84c286f5b3439e5c8bc167a72dc755ddc1240d13). Revision 1: b25_pyproject_agentic, branch t027-candidates-solvers: experiments/challenge_gen/solvers/build_candidates.py (sha256 63118b080b9a4702f568d6bc58c57cbf693cadcfd3189dea1273d725dfb1418e; solver harness, 13 files, sha256 b826ff9852b97549b7c65cee0405485d509ef9c5ab4ebecfb5b1075cdf55fb26); repo@sha added when the branch is committed"
property_claimed: "Revision 1 records: trivial in free B(2,5), proved by an R7 certificate that re-expands exactly to its word (L0-cert). T-028 candidates (revision 2): W is trivial by construction (a product of conjugated images of certified trivial words); 200 of the 215 words are proved equal to W in the free group modulo fifth powers (certificate chain, L0); 15 reach their word through a coset-enumeration step (equality in a finitely presented cover, reproduction block in the .gz file). Revision 3: the 8 words broken by the algo-mixer reducer carry a certificate_chain proving the registry word is a product of conjugates of literal fifth powers (free B(2,5) proof; some fifth powers have period > 7, so these are not G_7 relators). Revision 4: the 7 words broken by the b25-solver carry a certificate_chain of the same kind (registry word = product of conjugates of literal fifth powers). Revision 5: the 62 words broken by the b25-solver E4 loop carry a certificate_chain of the same kind. Revision 7: the 7 words broken by experiment A carry a certificate_chain of the same kind. Revision 8: the 4 words broken by the beam pilot carry a certificate_chain of the same kind. Revision 9: the 11 words broken by the B2 beam run carry a certificate_chain of the same kind. Revision 11: the 10 words broken by the S1 beam carry a certificate_chain of the same kind. Revision 12: the 39 words broken by the S1-long2 sweep carry a certificate_chain of the same kind. Revision 13: the 4 words broken by S1-fix carry a certificate_chain of the same kind. Revision 10: the 13 words broken by the B3 and B4 beam runs carry a certificate_chain of the same kind. 'shortest_known' words equal the registry word only by the solver steps that produced them (not certified). 'candidates' holds human-approved challenge candidates; 'tested' holds evaluated words that are not candidates, with their solver verdicts."
vetting:
  - check: "L0 of every certificate against its word, R7 only; words equal their sources; reproduction chains equal the Validator's"
    tool: "Validator's independent expander and chain (b25 d1b5d0f, tcgraph 63564c3)"
    scope: "free B(2,5) — proof"
    result: "7/7 certificates L0; 7/7 words; 4/4 chains; 65 relator entries = R7"
    date: 2026-10-20
    by: agent/validator (asetlearning)
  - check: "kbmag reduction to IdWord"
    tool: "kbmag kbprog + wordreduce, b25_full, rec and slx, -me 100000"
    scope: "free B(2,5) — proof"
    result: "7/7"
    date: 2026-10-20
    by: agent/validator (asetlearning)
  - check: "trivial in B₀(2,5)"
    tool: "GAP 4.15.1 + anupq 3.3.2, PqEpimorphism class 12, order 5^34"
    scope: "finite quotient — consistency only"
    result: "7/7"
    date: 2026-10-20
    by: agent/validator (asetlearning)
  - check: "T-028 survivors rev 4: changed words carry the fixpoint finals, certificates replay (chain and L0), B0-trivial, counts 215 T3u / 5 broken / 200 certified live"
    tool: "Validator's own replay and diff code"
    scope: "free B(2,5) — proof (certificates); finite quotient — consistency only (B0)"
    result: "PASS, [[2026-10-27-t028-survivors-rev4-check]]"
    date: 2026-10-27
    by: agent/validator (asetlearning)
  - check: "independent rebuild of all 220 W from the construction, W and t certificates, R + D(20M, rml 5) re-reduction"
    tool: "owner's own code (tcgraph 26f4f5a)"
    scope: "free B(2,5) — proof (certificates)"
    result: "W 220/220, certificates 220/220; never shorter than the stored word (160 equal, 60 longer); empties only the 3 known broken words it can reach"
    date: 2026-10-27
    by: agent/human (asetlearning)
  - check: "W rebuilt from the public compact construction only; candidate words equal the benchmark; no two candidates equivalent under rotation, inverse or the 8 letter automorphisms; no proper powers; no machine paths"
    tool: "Lead's own script (and the builder's self-check)"
    scope: "syntactic"
    result: "220/220; 215 distinct classes; 0 paths"
    date: 2026-10-28
    by: agent/lead (asetlearning)
  - check: "8 algo-mixer breaks: every cell a conjugate of a literal fifth power; product free-reduces to the registry word; route ends empty"
    tool: "Validator's own replay (7 on 2026-10-28..29, C3r2|3,3|23 on 2026-10-30)"
    scope: "free B(2,5) — proof"
    result: "8/8 CONFIRMED, [[2026-10-28-t028-mixer-c3r2-2-2-1-check]], [[2026-10-29-t028-mixer-r1-six-breaks-check]], [[2026-10-30-t028-mixer-c3r2-3-3-23-check]]"
    date: 2026-10-30
    by: agent/validator (asetlearning)
  - check: "revision 3 file: the 8 certificate_chain fields replay to their registry words (x^-1 r x, r a literal fifth power); 207 candidates, 20 tested, ids unique, no broken id among candidates, no machine paths"
    tool: "Lead's own replay script (independent of the builder) and the builder's validation"
    scope: "free B(2,5) — proof (certificates); syntactic"
    result: "8/8; counts as stated; 0 paths"
    date: 2026-10-30
    by: agent/lead (asetlearning)
  - check: "7 b25-solver breaks: every cell a conjugate of a literal fifth power; product free-reduces to the registry word; Whitehead routes pulled back step by step; no recipe used"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "7/7 CONFIRMED, [[2026-11-04-b25-solver-e2-whitehead-breaks-check]], [[2026-11-05-b25-solver-e3-whitehead-loop-breaks-check]], [[2026-11-05-b25-solver-c1-6-1-smoke-break-check]], [[2026-11-05-b25-solver-e0-rebuild-seed-pool-breaks-check]]"
    date: 2026-11-05
    by: agent/validator (asetlearning)
  - check: "revision 4 file: the 7 new certificate_chain fields replay to their registry words; 200 candidates, 27 tested; bench accept ok (15 broken with certificate, 15 replayed, ids unique); candidate and tested records otherwise equal to revision 3"
    tool: "Lead's own replay script; bench accept"
    scope: "free B(2,5) — proof (certificates); syntactic"
    result: "7/7; counts as stated"
    date: 2026-11-05
    by: agent/lead (asetlearning)
  - check: "62 b25-solver E4 breaks (60 E4-blind-insertion-R, 2 E4-mixer): every cell a conjugate of a literal reduced fifth power; product free-reduces to the registry word; ids open rev-4 candidates, distinct; all 8263 pool attack lines trace to m2_inputs with period <= 7 (T-blind) or <= 5 (v5), conjugators <= 4"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "62/62 CONFIRMED, [[2026-11-05-b25-solver-e4-smoke-breaks-check]], [[2026-11-06-b25-solver-e4-blind-insertion-breaks-check]]"
    date: 2026-11-06
    by: agent/validator (asetlearning)
  - check: "revision 5 file: the 62 moved ids equal the confirmed set; 138 remaining candidates byte-identical to revision 4; 27 old tested records unchanged; 62 new certificate_chain fields replay to their registry words; bench accept ok (77 broken with certificate, 77 replayed, ids unique); no machine paths"
    tool: "Validator's own diff and replay; bench accept; Lead's path grep"
    scope: "free B(2,5) — proof (certificates); syntactic"
    result: "62/62; counts as stated; 0 paths, [[2026-11-06-b25-solver-e4-blind-insertion-breaks-check]]"
    date: 2026-11-06
    by: agent/validator (asetlearning)
  - check: "revision 6 split: chains restored from the gz equal revision 5 record for record; gz, uncompressed and 81 per-record sha256 match; top-level differences only certificates_file, revision, change_log (and approval); no machine paths; bench accept on the loaded file"
    tool: "Lead's own merge script (independent of registry_io.load); bench accept via registry_io.load"
    scope: "syntactic; free B(2,5) — proof (certificates replayed by accept)"
    result: "identical; accept ok (77 broken with certificate, 138 candidates, 24 shortest_known)"
    date: 2026-11-06
    by: agent/lead (asetlearning)
  - check: "20 experiment A breaks (7 targets; 6 on the registry word, end-word rows as E4 chain + insertion): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-6 registry word; ids open rev-6 candidates"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "20/20 CONFIRMED, [[2026-11-07-b25-solver-experiment-a-breaks-check]]"
    date: 2026-11-09
    by: agent/validator (asetlearning)
  - check: "revision 7 file: 7 moved ids equal the confirmed targets; bench accept ok (84 broken with certificate, 84 replayed, 131 candidates, ids unique); split round trip equal; no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-09
    by: agent/lead (asetlearning)
  - check: "9 beam pilot breaks (4 targets; arms B, M and control C): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-7 registry word; ids open rev-7 candidates"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "9/9 PASS, [[2026-11-09-b25-solver-beam-pilot-partial-breaks-check]]"
    date: 2026-11-10
    by: agent/validator (asetlearning)
  - check: "revision 8 file: 4 moved ids equal the confirmed targets; bench accept ok (88 broken with certificate on the registry word, 88 replayed, 127 candidates, ids unique); 92 chains in the gz; split round trip equal; no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-10
    by: agent/lead (asetlearning)
  - check: "11 B2 beam breaks (11 targets, arm B): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-8 registry word; ids open rev-8 candidates"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "11/11 PASS, [[2026-11-12-b25-solver-beam-b2-breaks-check]]"
    date: 2026-11-12
    by: agent/validator (asetlearning)
  - check: "revision 9 file: 11 moved ids equal the confirmed targets; bench accept ok (99 broken with certificate on the registry word, 99 replayed, 116 candidates, ids unique); 103 chains in the gz; split round trip equal; no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-12
    by: agent/lead (asetlearning)
  - check: "10 B3 beam breaks (arm B with re-rooting): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-9 registry word; ids open rev-9 candidates"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "10/10 PASS, [[2026-11-12-b25-solver-beam-b3-breaks-check]]"
    date: 2026-11-12
    by: agent/validator (asetlearning)
  - check: "3 B4 beam breaks (arms B and BS, chains start at B3 word-dump words): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-9 registry word; ids open rev-9 candidates"
    tool: "bench solver contract (verified-cert); Lead's own replay; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "3/3 PASS, [[2026-11-13-b25-solver-beam-b4-breaks-check]]"
    date: 2026-11-13
    by: agent/validator (asetlearning)
  - check: "revision 10 file: 13 moved ids equal the confirmed targets; bench accept ok (112 broken with certificate on the registry word, 112 replayed, 103 candidates, ids unique); 116 chains in the gz; split round trip equal; no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-13
    by: agent/lead (asetlearning)
  - check: "10 S1 beam breaks (certificates off in the runs; chains certified by the Lead with certify_chain afterwards): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-10 registry word; ids open rev-10 candidates"
    tool: "bench verify_break (verified-cert) on the Lead's certificates; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "10/10 PASS, [[2026-11-13-b25-solver-s1-c3-6-14-break-check]] (main text and addenda 1–4)"
    date: 2026-11-15
    by: agent/validator (asetlearning)
  - check: "revision 11 file: 10 moved ids equal the confirmed targets; bench accept ok (122 broken with certificate on the registry word, 122 replayed, 93 candidates, ids unique); 126 chains in the gz; split round trip equal; candidates and the 124 old tested records unchanged (Validator); no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Validator's record diff; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-15
    by: agent/lead (asetlearning)
  - check: "39 S1-long2 breaks (certificates off in the run; chains certified by the Lead with certify_chain afterwards): every core a literal reduced fifth power x^5; product of conj^-1 core conj, g^-1 g free-reduces to the rev-11 registry word; ids open rev-11 candidates"
    tool: "bench verify_break (verified-cert) on the Lead's certificates; Validator's own replay"
    scope: "free B(2,5) — proof"
    result: "39/39 PASS, [[2026-11-13-b25-solver-s1-c3-6-14-break-check]] (addenda 5–7)"
    date: 2026-11-19
    by: agent/validator (asetlearning)
  - check: "revision 12 file: 39 moved ids equal the confirmed targets; bench accept ok (161 broken with certificate on the registry word, 161 replayed, 54 candidates, ids unique); 165 chains in the gz; split round trip equal; no machine paths"
    tool: "bench accept via the builder; registry_io.load round trip; Lead's path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-19
    by: agent/lead (asetlearning)
  - check: "revision 13: the 4 S1-fix certificates (C3|4|8, C3r2|2,3|28, C3r2|2,3|7, C3|9|10): product equals the rev-12 registry word (sha256), own L0 replay, abelianization mod 5, B0(2,5) with controls"
    tool: "Validator's own free reduction and GAP/anupq B0(2,5) driver (order 5^34, class 12)"
    scope: "free B(2,5) — proof (L0 replay); abelianization and B0 are screens"
    result: "4/4 PASS, [[2026-11-24-b25-solver-job-a-4-breaks-check]]"
    date: 2026-11-24
    by: agent/validator (asetlearning)
  - check: "revision 13 file: 4 moved ids equal the confirmed targets; bench accept (165 broken with certificate on the registry word, 165 replayed, 50 candidates, 4 with shortest_known, ids unique); Lead's own free-group replay of the 4 new chains; no machine paths"
    tool: "bench accept (b25 1defda8); registry_io.load round trip; Lead's replay and path grep"
    scope: "free B(2,5) — proof (certificates replayed by accept); syntactic"
    result: "ok; counts as stated; 0 paths"
    date: 2026-11-24
    by: agent/lead (asetlearning)
stats: {revision_1: {min_len: 47, max_len: 1548}, t028_candidates_rev3: {n: 207, with_shortest_known: 38}, t028_candidates_rev4: {n: 200, with_shortest_known: 36}, t028_candidates_rev5: {n: 138, min_len: 156, median_len: 729, max_len: 1313, with_shortest_known: 24}, t028_candidates_rev7: {n: 131, min_len: 156, median_len: 732, max_len: 1313, with_shortest_known: 24}, t028_candidates_rev8: {n: 127, min_len: 156, median_len: 734, max_len: 1313, with_shortest_known: 24}, t028_candidates_rev9: {n: 116, min_len: 156, median_len: 739, max_len: 1313, with_shortest_known: 19}, t028_candidates_rev10: {n: 103, min_len: 156, median_len: 768, max_len: 1313, with_shortest_known: 13}, t028_candidates_rev11: {n: 93, min_len: 156, median_len: 726, max_len: 1263, with_shortest_known: 11}, t028_candidates_rev12: {n: 54, min_len: 156, median_len: 808, max_len: 1255, with_shortest_known: 6}, t028_candidates_rev13: {n: 50, min_len: 156, median_len: 793, max_len: 1249, with_shortest_known: 4}, t028_candidates: {n: 215, min_len: 138, median_len: 602, max_len: 1313, certified: 200}}
used_by: ["`[[challenge-gen-success-metrics]]` (solver resilience, registry rules)"]
supersedes: ""
superseded_by: ""
author: asetlearning
status: review
tags: [agent/lead, user/asetlearning, domain/group-theory, topic/b25, topic/burnside, topic/trivial-words, topic/hard-instance-generation, topic/proof-certificates, project/challenge-gen, status/review, dataset]
---

# B(2,5) challenge-candidate registry

> [!info] Plain English
> The one place where challenge-gen keeps its challenge candidates: words that are provably trivial in B(2,5) and hard to solve. A human approves every addition and removal. Words that were evaluated but did not qualify are kept under `tested`, so the history is not lost. In revision 1 there are no candidates: the three residual words of the T-024 constructions and their four originals are logged as tested, because kbmag reduces all of them to the identity.

## Rules (owner, 2026-10-20)

- **One living file** for now: `data/b25_challenge_candidates.json`. This is a deliberate exception to the [[datasets-convention]] rule that a changed file is a new dataset. Instead, every revision is listed in the change log below with its sha256.
- **A human approves every addition or removal** of a candidate. Agents propose; they never add.
- **Certificates wherever practical.** When a step has no certificate (for example a coset-enumeration step), the record carries a **reproduction block**: the algorithm, code version, parameters and every intermediate word in order, so an independent verifier can repeat it exactly.
- **Only approved candidates** (and the originals and certificates they derive from) go into this public file. Everything else stays in private folders.
- **Levels** are reported on two axes ([[challenge-gen-success-metrics]]): the L ladder (L0-cert, L1-r25, L2-area, L3-quad) and the solver axis (S1-each, S2-chain). A candidate must at least be L1-r25 and resist 2.5-reduction, the Cayley-graph procedure (coset enumeration) and kbmag.

## What it is

Top-level fields:
- `schema`, `schema_version`, `revision`, `change_log`;
- `alphabet`, `levels_note`, `code` (repo@sha of the code used);
- `candidates`: the approved list (empty in revision 1);
- `tested`: evaluated words that are not candidates;
- `relators`: the R7 entries used by the certificates (index → string);
- `inputs_sha256`, `proposed_by`, `approved_by`.

Each record has:
- `id`, `kind` (original or residual), `status`, `word`, `length`, `origins`, `length_chain`;
- `levels` (`L` and `S`), `rho_min16`;
- `solver_verdicts`: one entry per solver (verdict, budget, time, peak memory);
- `certificate`: a list of [relator index, conjugator], or null;
- `trivial_via`, and `reproduction` (the exact steps) where applicable.

## Revision 1 (2026-10-20): contents

| id | kind | length | origin | levels | how it is known trivial | status |
|---|---|---|---|---|---|---|
| ds94_L2 | original | 216 | T-024 level 2 | L1-r25, S none | R7 certificate | tested: not a candidate |
| ds764_L2 | original | 635 | T-024 level 2 | L1-r25, S none | R7 certificate | tested: not a candidate |
| ds665_L2 | original | 405 | T-024 level 2 | L1-r25, S none | R7 certificate | tested: not a candidate |
| ds519_L3_c2_B | original | 1,548 | T-024 level 3 | L1-r25, S none | R7 certificate | tested: not a candidate |
| T024_R1 | residual | 47 | ds94 and ds764 | L1-r25, S none | R7 certificate from the kbmag rec rewriting path (kbcert) | tested: not a candidate |
| T024_R2 | residual | 47 | ds665 | L1-r25, S none | as R1 | tested: not a candidate |
| T024_R3 | residual | 249 | ds519 (level 3) | L1-r25, S none | as R1 | tested: not a candidate |

**Why none is a candidate.** kbmag (the `b25_full` rec and slx rewriting systems) reduces every word above to the identity in under a second. In addition, the owner's chain (coset enumeration alternated with 2.5-reduction) took the four originals to the residuals. The full history is in the addendum of [[t024-challenge-census-and-onion-probe-2026-10-17]].

## Revision 2 (2026-10-28): the T-028 candidates

> [!info] Plain English
> 215 words, 138 to 1313 letters long, each trivial in B(2,5) by construction and each resisting every solver we have: 2.5-reduction with 12 tie-break orders, the closure search, kbmag (two rewriting systems, all 16 images, all rotations) and coset enumeration up to 10⁹ cosets with relators up to length 7, run in a loop until nothing shortens the word. No two are equivalent under rotation, inversion or the 8 letter automorphisms. The owner approved all 215 on 2026-10-28; they are also the project's benchmark.

- **How a word is built.** W = cyclic_reduce(∏ c_j⁻¹ φ_j(t_j)^{s_j} c_j): t_j are certified trivial dataset words (length 50–80), φ_j substitutes a → x, b → y (twice for the C3r2 arm), s_j = ±1, c_j are conjugators. Each candidate record stores t, sign, x/y per round and the conjugator, so W rebuilds without the random generator (`construction_recipe` at the top level).
- **From W to the word.** 2.5-reduction, kbmag and coset-enumeration steps, recorded in full in the .gz file (`reproduction`, `fixpoint`, `history`). For the 200 certified words, `certificate_chain` proves W = P·g⁻¹·word·g with P a product of conjugated fifth powers.
- **Candidate record fields:** `id`, `kind`, `status`, `word`, `length`, `W`, `W_length`, `construction`, `levels`, `t3u`, `certified`, `d_steps`, `solvers` (one line per solver with its parameters), `rev4_record_sha256` (pointer to the full record in the .gz file).
- **Caveats.** The 15 uncertified words rely on a coset-enumeration step; its relator set comes from the R7 table (`b25_full`), which is cited only by sha256. The .gz file is the private rev 4 file published unchanged, so it still says `"private": true` inside. Hardness is relative to the solvers listed; no lower bound is claimed.

## Revision 3 (2026-10-30): algo-mixer reducer breaks and shortest known words

> [!info] Plain English
> We ran a different kind of solver on all 215 candidates: the algo-mixer beam reducer, which rewrites with large kbmag rule sets (up to 14.4 million rules) and may let a word grow before it shrinks. It reduced 8 candidates to the empty word; each has a recorded, independently replayed certificate, confirmed by the Validator. Those 8 move to `tested`. The other 207 stay candidates. For 38 of them the runs found a shorter equal word, now stored as `shortest_known` next to the original.

- **The solver.** algo-mixer `reduce_standalone` (GreedyReducerTransport / try_all_strategies: forward and inverse rules, braid moves, beam search up to 5·|w|+50 letters). Rule sets: b25_gen (656k), rec, slx, rpo (2.9M), rpo_rtl (3.2M), shortlex (7.5M), and all six merged (14.4M). `solver_identity.algo_mixer_reducer` lists them.
- **The ladder** (`mixer_ladder`, 12 runs): small settings on all words, then larger rule sets and wider beams on the survivors, ending with all six sets merged at beam 4096 / 900 s on the 207 survivors; the shortened words were re-run through the fixpoint loop (R, CL, KB, D) after each step. Seven breaks came in the first run (b25_gen, beam 1024); the eighth (C3r2|3,3|23) needed four reducer runs and a final 2.5-reduction step.
- **Broken records** (`tested`, `status` "broken ..."): `registry_word` (the revision 2 word), `mixer_break` (run, job, rule sets, settings), `certificate_chain` (`chain_cells` as [core, conjugator], the registry word = ∏ conj⁻¹·core·conj), level L0-cert. C1|6|0: the registry word → empty certificate is complete, but its link from the construction W rests on a coset-enumeration step, as in revision 2.
- **`shortest_known`** (38 candidates): `word`, `length`, `how_obtained` (start length and each run with job id and length), `certified: false`. The equality with the registry word rests on the solver steps; the reducer paths of these shortenings were not recorded.
- **Caveats.** Certificate cells include fifth powers of period > 7 (up to 29): valid in B(2,5), but outside the period-≤7 relators our other solvers use. The algo-mixer build used is branch `alex-exp` of ai-math-edu-lab/algo-mixer (commits 7dff5cc, fbc2870); the certificates do not depend on it. Hardness of the 207 is relative to the solvers listed.

## Revision 4 (2026-11-05): b25-solver breaks

> [!info] Plain English
> The new b25-solver project ([[project-b25-solver]]) broke 7 more candidates. Four fell to Whitehead minimisation (an automorphism of the free group that shortens the word) followed by 2.5-reduction, two of them only when the two steps alternate. Three fell to a new move: multiply the word by the inverse of a short trivial word built from relators of length ≤ 7, with no knowledge of how the target was made, and then 2.5-reduce. Each break has a certificate that three independent checks replayed. 200 candidates remain.

| id | length | route | experiment (job) | cells |
|---|---|---|---|---|
| C1\|16\|3 | 562 | Whitehead + R | E2-whitehead-solvers (20261105-015145-e82f23), E3-whitehead-loop | 88 |
| C3\|4\|17 | 220 | Whitehead + R | E2-whitehead-solvers, E3-whitehead-loop | 40 |
| C3\|4\|13 | 492 | W, R, W, R | E3-whitehead-loop (20261105-062128-d106ca) | 108 |
| C3\|4\|28 | 608 | W, R, W, R | E3-whitehead-loop | 123 |
| C1\|6\|1 | 138 | blind-pool insertion + R2.5 (after local search) | E0-rebuild-seed-pool (20261105-081946-f7dadd) | 9 |
| C3\|4\|15 | 222 | blind-pool insertion + R2.5 (after local search) | E0-rebuild-seed-pool | 18 |
| C3\|4\|22 | 192 | blind-pool insertion + R2.5 | E0-rebuild-seed-pool | 41 |

- **Whitehead routes.** A Whitehead step φ is an automorphism, not an equality of words; the certificate of the minimised word is pulled back through φ⁻¹, so the stored `certificate_chain` proves the registry word itself. Broken records carry `whitehead_break` (route, experiment, job, n_cells).
- **Pool routes.** The pool words are products of conjugates of v⁵ (|v| ≤ 7) from a seeded sampler that sees no target, recipe or certificate. Broken records carry `pool_break`.
- **`shortest_known`.** Two of the broken words had one; it left with the candidate record (36 remain).
- **Caveats.** Certificate cells include fifth powers of period up to 36. Hardness of the 200 is relative to the solvers listed in revisions 2–4.

## Revision 5 (2026-11-06): b25-solver E4 loop breaks

> [!info] Plain English
> The b25-solver's E4 run chains every move that has worked so far: 2.5-reduction, closure, Knuth-Bendix rules, Whitehead minimisation and blind-pool insertion (multiply by the inverse of a short trivial word built from fifth powers, with no knowledge of the target, then 2.5-reduce). Shorter words go back into the loop. Run on all 200 candidates, it broke 60. An algo-mixer reducer last stage, on the 66 words the loop shortened, broke 2 more. Each break has a certificate that three independent checks replayed. 138 candidates remain.

| route | breaks | registry length | cells | experiment (job) |
|---|---|---|---|---|
| loop + blind-pool insertion (T-blind pool, period ≤ 7) + R2.5 | 51 | 257–765 | 25–192 | E4-blind-insertion-R (20261105-154058-23a14c) |
| loop + blind-pool insertion (v5 control pool, period ≤ 5) + R2.5 | 4 | 437–630 | 64–157 | E4-blind-insertion-R |
| insertion, then the loop (R, CL, KB, W) to the empty word | 5 | 302–524 | 57–78 | E4-blind-insertion-R |
| loop + insertion, then the algo-mixer reducer (last stage) | 2 | 463–727 | 707–2523 | E4-mixer (20261106-030542-31f058) |

- **Ids.** T-blind: C1\|12\|2, C1\|12\|5, C1\|12\|6, C1\|16\|7, C1\|16\|13, C1\|6\|5, C1\|6\|6, C1\|6\|7, C1\|6\|8, C1\|6\|11, C1\|6\|12, C1\|6\|13, C1\|6\|14, C1\|6\|15, C1\|6\|19, C1\|6\|21, C1\|6\|23, C1\|6\|25, C1\|6\|26, C1\|6\|27, C1\|8\|3, C1\|8\|4, C1\|8\|5, C1\|8\|6, C1\|8\|10, C1\|8\|20, C1\|8\|21, C1\|8\|22, C1\|8\|23, C1\|8\|25, C3r2\|2,2\|0, C3r2\|2,2\|2, C3r2\|2,2\|3, C3r2\|2,2\|4, C3r2\|2,2\|7, C3r2\|2,2\|16, C3r2\|2,2\|21, C3r2\|2,2\|23, C3r2\|2,2\|25, C3r2\|2,3\|0, C3r2\|2,3\|18, C3r2\|2,3\|24, C3r2\|2,3\|26, C3r2\|3,3\|8, C3r2\|3,3\|11, C3r2\|3,3\|17, C3\|4\|3, C3\|4\|7, C3\|4\|14, C3\|4\|27, C3\|6\|26. v5: C1\|12\|10, C1\|12\|17, C3\|4\|25, C3\|6\|11. Loop after insertion: C3r2\|2,2\|12, C3\|4\|0, C3\|4\|4, C3\|4\|24, C3\|6\|19. algo-mixer: C3r2\|2,2\|8, C3\|6\|21.
- **Records.** Broken records carry `pool_break` (or `mixer_break` for the two mixer breaks) with route, experiment, job and n_cells; the note lists the E4 chain steps. `solver_identity.e4_solver_loop` describes the program.
- **Pools.** Both pools are products of 3–8 conjugates of v⁵ (conjugators of length ≤ 4) from a seeded sampler that sees no target, recipe or certificate. The v5 control (|v| ≤ 5) breaks nearly as many targets as T-blind (|v| ≤ 7).
- **C3r2\|2,2\|8.** The reducer path started from a word one pre-pass away from its input; the certificate includes a 12-cell bridge input → path start (mixer_replay fix, b25 ec7f072).
- **`shortest_known`.** 12 of the broken words had one; it left with the candidate record (24 remain). The 66 words the loop shortened without breaking are not recorded in the registry (uncertified loop outputs).
- **File size.** 9.3 MB, near the 10 MB limit of `data/`, mostly certificate chains; revision 6 moves them to a separate .gz file.
- **Caveats.** Certificate cells include fifth powers of period up to 72. Hardness of the 138 is relative to the solvers listed in revisions 2–5.

## Revision 6 (2026-11-06): certificates in a separate file

> [!info] Plain English
> No record changes. The certificate chains made revision 5 9.3 MB, close to the 10 MB limit for `data/`. They now live in `b25_challenge_certificates.json.gz` (149 KB; the chains are highly repetitive), and the registry drops to 2.0 MB.

- **Pointers.** Each of the 81 tested records with a chain has `certificate_chain_ref` {file, sha256 of the chain as canonical JSON (sorted keys, no spaces)} instead of `certificate_chain`. The registry's `certificates_file` gives the gz path and the sha256 of the compressed and uncompressed bytes.
- **Loading.** `registry_io.load` (b25 edd5426) checks all three kinds of hash and puts `certificate_chain` back, so code that worked on revision 5 works unchanged; see How to load.

## Revision 7 (2026-11-09): experiment A breaks

> [!info] Plain English
> Experiment A (A-dense-m2) ran blind-pool insertion on all 138 remaining candidates, with many more attempts on long words than E4 (up to 1.5 CPU-hours per word and pool) and a new pool of fifth powers of longer periods (8 ≤ |v| ≤ 12) for words of at least 500 letters. It broke 7 candidates; the long pool broke 4 of them. Each break has a certificate that three independent checks replayed. 131 candidates remain.

| id | registry length | route | cells |
|---|---|---|---|
| C1\|16\|2 | 834 | insertion, v5 pool (\|v\| ≤ 5) + R2.5 | 41 |
| C1\|12\|14 | 770 | insertion, long pool (8 ≤ \|v\| ≤ 12) + R2.5 | 40 |
| C1\|16\|17 | 720 | insertion, long pool + R2.5 | 20 |
| C3\|6\|23 | 667 | E4 loop end word (362 letters) + insertion, T-blind pool (\|v\| ≤ 7) + R2.5 | 181 |
| C1\|12\|1 | 639 | insertion, long pool + R2.5 | 40 |
| C1\|12\|25 | 615 | insertion, long pool + R2.5 | 25 |
| C1\|8\|16 | 514 | insertion, T-blind pool + R2.5 | 42 |

- **Run.** A-dense-m2, job 20261106-182636-716a09 (cpuserver, 25.3 h): 280,381 attempts over 202 target words (the 138 registry words and the 64 E4 end words that differ), pools T-blind, v5 and long; 80% of attempts chosen by longest common factor with the target, 20% at random; no local search.
- **Certificates.** 20 verified breaks in all (C1\|16\|17 by 10 different pool words); the registry keeps one per target, preferring a break of the registry word itself, then the fewest cells. The C3\|6\|23 chain goes registry word → E4 end word → empty. Records carry `pool_break` with route, experiment, job and n_cells; the note names the pool word. `solver_identity.expa_dense_m2` describes the program.
- **Caveats.** Certificate cells include fifth powers of period up to 77. Hardness of the 131 is relative to the solvers listed in revisions 2–7.

## Revision 8 (2026-11-10): beam pilot breaks

> [!info] Plain English
> The beam pilot (B1-beam-pilot) chained insertions: each blind-pool insertion + R2.5 gives a certified rewrite of the word, and the best rewrites are expanded again, up to 6 insertions deep, keeping 16 per layer. It ran on 10 unbroken candidates of 519–796 letters, with a control arm of single insertions as in experiment A. It broke 4 candidates; two of them (C3\|9\|25, C3\|4\|18) only the beam broke, although the control got more CPU. Each break has a certificate that three independent checks replayed. 127 candidates remain.

| id | registry length | route of the kept certificate | cells |
|---|---|---|---|
| C3\|9\|25 | 796 | beam, arm M (new letters weighted 0.5), chain depth 3, last insertion T-blind pool (\|v\| ≤ 7) + R2.5 | 156 |
| C1\|16\|29 | 685 | control arm C, one insertion, long pool (8 ≤ \|v\| ≤ 12) + R2.5 | 143 |
| C3\|4\|18 | 674 | beam, arm B (score = length), chain depth 4, last insertion T-blind pool + R2.5 | 257 |
| C1\|12\|20 | 593 | control arm C, one insertion, long pool + R2.5 | 34 |

- **Run.** B1-beam-pilot, job 20261109-183503-e326b6 (cpuserver, 25.5 h): arms B (μ = 1), M (μ = 0.5) and control C (flat insertion), 10 targets; roots = registry word, E4 end word and experiment A's shortest verified shortening; pools T-blind, v5 and long.
- **Certificates.** 9 verified breaks in all (B 4, M 3, C 2); the registry keeps the one with the fewest cells per target, so two kept certificates come from the control arm, although B and M also broke those targets. Every chain goes registry word → empty. Records carry `pool_break` with route, experiment, job and n_cells. `solver_identity.beam_pilot_b1` describes the program.
- **Caveats.** Certificate cells include fifth powers of period up to 76. Hardness of the 127 is relative to the solvers listed in revisions 2–8.

## Revision 9 (2026-11-12): B2 beam breaks

> [!info] Plain English
> The B2 beam run (B2-beam-long-words) ran the beam over insertion chains (arm B, score = length; width 12, up to 4 insertions deep, 6 CPU-hours per word) on all 104 remaining candidates of at least 500 letters. It broke 11, among them C3\|6\|7 at 1017 letters, the longest word broken so far. Nine of the eleven chains start from a shortened word found in experiment A. Each break has a certificate that three independent checks replayed. 116 candidates remain.

| id | registry length | chain depth | last pool | cells |
|---|---|---|---|---|
| C3\|6\|7 | 1017 | 2 | v5 | 139 |
| C3\|6\|0 | 978 | 2 | v5 | 268 |
| C3r2\|2,3\|25 | 916 | 1 | T-blind | 299 |
| C3\|6\|4 | 911 | 2 | v5 | 144 |
| C1\|12\|26 | 732 | 2 | long | 138 |
| C3r2\|2,2\|9 | 728 | 3 | v5 | 123 |
| C3r2\|2,2\|27 | 704 | 3 | v5 | 134 |
| C3\|6\|16 | 683 | 4 | v5 | 169 |
| C3\|6\|1 | 682 | 3 | T-blind | 174 |
| C3r2\|2,2\|22 | 615 | 2 | v5 | 112 |
| C3\|4\|20 | 571 | 2 | T-blind | 205 |

- **Run.** B2-beam-long-words, job 20261111-021531-a885ac (cpuserver, 22.1 h): arm B on 104 targets, control C (flat insertion) on 10 of them (neither arm broke any of those 10); roots = registry word, E4 end word and experiment A's shortest verified shortening; pools T-blind, v5 (\|v\| ≤ 5) and long (8 ≤ \|v\| ≤ 12).
- **Certificates.** One per target (each target was broken once); every chain goes registry word → empty. Records carry `pool_break` with route, experiment, job and n_cells. `solver_identity.beam_b2` describes the program.
- **Not included.** C3\|4\|2: the beam reached the empty word 43 times, but every chain passes through a kbmag step of its E4 end word that the certifier does not yet certify; it stays a candidate.
- **Caveats.** Certificate cells include fifth powers of period up to 56. Hardness of the 116 is relative to the solvers listed in revisions 2–9.

## Revision 10 (2026-11-13): B3 and B4 beam breaks

> [!info] Plain English
> Two more beam runs broke 13 candidates. B3 restarted the beam from any word at most 75% of its start (at most 3 times per word) and ran on the 23 unbroken candidates under 500 letters and 20 longer words that B2 had shortened: 10 breaks, 7 of them long words that broke only after a restart. B4 started from the shortest words B3 had saved, and on the 4 longest words first ran a greedy shortening step: 3 breaks, among them C3\|6\|13 at 1109 letters, the longest word broken so far. Each break has a certificate that three independent checks replayed. 103 candidates remain.

| id | registry length | run | arm | chain depth | last pool | cells |
|---|---|---|---|---|---|---|
| C3\|6\|13 | 1109 | B4 | BS | 2 | T-blind | 405 |
| C3\|6\|8 | 1100 | B3 | B | 3 | T-blind | 214 |
| C3\|6\|5 | 816 | B3 | B | 1 | T-blind | 217 |
| C3\|4\|23 | 744 | B3 | B | 1 | T-blind | 277 |
| C3r2\|3,3\|3 | 734 | B3 | B | 3 | v5 | 200 |
| C3\|4\|29 | 730 | B3 | B | 2 | v5 | 341 |
| C3\|6\|28 | 715 | B3 | B | 4 | T-blind | 240 |
| C1\|8\|11 | 459 | B4 | B | 4 | v5 | 68 |
| C1\|12\|16 | 458 | B3 | B | 1 | T-blind | 66 |
| C3\|4\|5 | 454 | B3 | B | 2 | v5 | 212 |
| C3\|4\|1 | 418 | B3 | B | 1 | T-blind | 155 |
| C1\|8\|24 | 404 | B4 | B | 3 | T-blind | 136 |
| C1\|8\|12 | 402 | B3 | B | 4 | T-blind | 218 |

- **Runs.** B3-beam-reroot, job 20261112-033029-51091b (cpuserver, 6.0 h): arm B (width 12, depth ≤ 4, 6 CPU-h per word) with re-rooting (0.75, at most 3) on 43 targets. B4-beam-dump-starts, job 20261112-140433-c93577 (cpuserver, 10.7 h): the 2 shortest B3-dump words of each target as extra start words (their chains kept); arm B on the 29 B3 targets without a break (6 CPU-h), arm BS on the 4 longest (a width-1 greedy shortening step, then the beam; 12 CPU-h). Pools T-blind, v5 and long as in B2.
- **Certificates.** One per target, the one with the fewest cells; every chain goes registry word → empty (for B4 through the B3 dump word). Records carry `pool_break` with route, experiment, job and n_cells. `solver_identity.beam_b3` and `beam_b4` describe the programs.
- **Not included.** C3\|4\|2: reached 56 letters in B3 and B4, not the empty word; the earlier empties pass through a kbmag step that the closure search did not certify at caps 10⁷ and 2·10⁷ (job 20261111-223037-47a958). It stays a candidate.
- **Caveats.** Certificate cells include fifth powers of period up to 49. Hardness of the 103 is relative to the solvers listed in revisions 2–10.

## Revision 11 (2026-11-15): S1 beam breaks

> [!info] Plain English
> The S1 beam broke 10 candidates, 9 of them with more than 990 letters, among them C3r2\|3,3\|0 at 1313 letters, the longest word of the benchmark. S1 adds three things to the B-beam: each expansion runs a loop of moves (fast R2.5, Whitehead, blind-pool insertion and a run flip that replaces a periodic run v^q by v^(q−5)); the attempts of one word run on many workers at once; and the beam restarts from a reservoir of saved states instead of stopping. Each break has a certificate that two independent checks replayed. 93 candidates remain.

| id | registry length | S1 run | last move | cells |
|---|---|---|---|---|
| C3r2\|3,3\|0 | 1313 | continuation | T-blind | 1215 |
| C3\|9\|28 | 1257 | sweep | long | 153 |
| C3\|9\|21 | 1207 | sweep | flip | 193 |
| C3\|9\|0 | 1173 | sweep | flip | 94 |
| C3\|6\|14 | 1172 | single target | T-blind | 274 |
| C3\|6\|18 | 1169 | sweep | T-blind | 509 |
| C3\|6\|29 | 1076 | sweep | T-blind | 695 |
| C3\|6\|2 | 1034 | sweep | flip | 367 |
| C3\|9\|3 | 991 | mid sweep | flip | 104 |
| C1\|8\|14 | 462 | residue sweep | flip | 11 |

- **Runs** (cpuserver, all with certificates off; the Lead certified each chain afterwards with `certify_chain`): single target C3\|6\|14 (job 20261113-225145-34da1a); mid sweep (20261113-230647-c8d3a3); sweep of the candidates of ≥ 800 letters, longest first, 15 workers, 30 min wall per word (20261113-231126-8eb343; 28 of 44 targets run, 6 breaks); C3r2\|3,3\|0 continued from its 8 saved 747-letter words, 16 workers (20261114-151119-676019; broke after 2.3 h, 54 steps); sweep from kbmag residues (20261114-151345-49e2c6; 5 min per word; broke C1\|8\|14 from its registry word in one step, none of the residues; the residues were truncated kbmag output and non-trivial, see the correction under revision 12).
- **Certificates.** One per target; every chain goes registry word → empty (for the continuation through the saved words, chains kept). Records carry `pool_break` with route, experiment, job and n_cells. `solver_identity.beam_s1` describes the program.
- **Caveats.** Certificate cells include fifth powers of period up to 56. Hardness of the 93 is relative to the solvers listed in revisions 2–11.

## Revision 12 (2026-11-19): S1-long2 sweep

> [!info] Plain English
> The S1 beam ran on all 93 candidates from their registry words, 45 minutes per word on 16 workers, longest first, and broke 39 of them (249–1263 letters). Each break has a certificate that two independent checks replayed. A parallel run of the same beam on the kbmag residues of all 93 words (36–37 letters, 40 minutes each) emptied none. 54 candidates remain. **Correction 2026-11-20:** the 'kbmag residues' were first-line truncations of kbmag's wrapped output, not reductions. All 93 are non-trivial in B0(2,5), so the residue runs searched non-trivial words and say nothing about peaks. The real kbmag n0 result is the registry word shortened by 0–6 letters.

| id | registry length | last move | cells |
|---|---|---|---|
| C3\|9\|11 | 1263 | T-blind | 404 |
| C1\|24\|20 | 1093 | long | 114 |
| C3\|9\|23 | 981 | flip | 180 |
| C1\|16\|27 | 957 | T-blind | 73 |
| C1\|24\|14 | 904 | long | 91 |
| C1\|16\|15 | 897 | flip | 25 |
| C3\|6\|20 | 896 | T-blind | 129 |
| C3\|6\|10 | 866 | T-blind | 208 |
| C3r2\|3,3\|7 | 822 | T-blind | 138 |
| C1\|16\|16 | 804 | flip | 23 |
| C3\|9\|15 | 791 | T-blind | 669 |
| C3\|4\|21 | 774 | T-blind | 207 |
| C3\|6\|25 | 726 | T-blind | 328 |
| C3r2\|2,3\|8 | 709 | v5 | 105 |
| C1\|12\|11 | 709 | v5 | 132 |
| C3\|6\|9 | 701 | T-blind | 335 |
| C3r2\|3,3\|13 | 689 | T-blind | 340 |
| C1\|12\|22 | 688 | long | 112 |
| C1\|12\|18 | 683 | T-blind | 66 |
| C3\|4\|26 | 681 | T-blind | 353 |
| C3\|4\|16 | 669 | T-blind | 401 |
| C3r2\|2,3\|15 | 664 | T-blind | 198 |
| C3r2\|2,3\|10 | 657 | T-blind | 193 |
| C3r2\|2,3\|21 | 643 | v5 | 236 |
| C1\|12\|9 | 573 | flip | 53 |
| C3r2\|2,3\|6 | 567 | T-blind | 284 |
| C3r2\|2,3\|2 | 552 | flip | 518 |
| C3\|4\|2 | 533 | v5 | 468 |
| C1\|8\|2 | 525 | v5 | 62 |
| C3\|6\|12 | 494 | v5 | 296 |
| C1\|12\|19 | 494 | flip | 29 |
| C1\|8\|17 | 475 | T-blind | 201 |
| C1\|16\|4 | 453 | T-blind | 76 |
| C3r2\|3,3\|9 | 451 | T-blind | 130 |
| C1\|8\|18 | 398 | T-blind | 71 |
| C1\|8\|9 | 359 | T-blind | 73 |
| C1\|6\|10 | 307 | T-blind | 380 |
| C3r2\|3,3\|25 | 303 | T-blind | 228 |
| C1\|6\|29 | 249 | v5 | 133 |

- **Run** (cpuserver, certificates off; the Lead certified each chain afterwards with `certify_chain`): S1-long2, job 20261116-010652-977edb (2026-11-16/17, 46 h); starts: the registry word and the shortest saved S1 words with their chains. Companion run S1-kbres2, job 20261116-011409-e40fdb: the same beam from the kbmag residues, 0 of 93 empty (residues down to 14–37 letters; void, the residues were truncated kbmag output and are non-trivial in B0(2,5)).
- **Certificates.** One per target; every chain goes registry word → empty. Records carry `pool_break` with route, experiment, job and n_cells. `solver_identity.beam_s1_long2` describes the run.
- **Caveats.** Certificate cells include fifth powers of period up to 125. Hardness of the 54 is relative to the solvers listed in revisions 2–12.

## Revision 13 (2026-11-24): S1-fix rounds

> [!info] Plain English
> S1-long2 stopped at its time cap while 8 candidates were still getting shorter. S1-fix restarted the S1 beam on those 8 from their shortest saved words, in rounds of 45 minutes on 16 workers each, and broke 4 of them in rounds 1–2 (452–1255 letters). Each break has a certificate that two independent checks replayed. The other 4 stalled. 50 candidates remain.

| id | registry length | last move | cells |
|---|---|---|---|
| C3\|9\|10 | 1255 | flip | 425 |
| C3r2\|2,3\|7 | 950 | v5 | 984 |
| C3r2\|2,3\|28 | 949 | T-blind | 552 |
| C3\|4\|8 | 452 | T-blind | 272 |

- **Run** (cpuserver, certificates off; certified afterwards with `certify_chain`): S1-fix, job 20261123-173145-abbb2e (2026-11-23/24, 6.0 h); experiments.b25_solver.rounds, max 6 rounds, stopped after round 3 when every target had broken or stalled. Every chain starts at the registry word. All 92 round root words pass abelianization mod 5 and B0(2,5).
- **Certificates.** One per target; every chain goes registry word → empty. C3r2\|2,3\|28 was an uncertified candidate (d_steps 2); this is its first L0 certificate. `solver_identity.beam_s1_fix` describes the run.
- **Also run, no change to the registry:** P1-kbmix (job 20261123-182530-d29a4e): kbmag wordreduce with 9 rule sets (up to 10⁷ rules) and the algo-mixer reducer with 11 rule sets shortened none of the 54 rev-12 candidates; the mixer result is incomplete for 14 words in 7 rule sets (memory limit).
- **Caveats.** Hardness of the 50 is relative to the solvers listed in revisions 2–13.

## Derivation

1. **Originals.** Copied from Lead's private file of the 12 confirmed T-024 words: word, R7 certificate and the relators it uses. Only the four words that left residuals are included.
2. **Residuals.** Taken from the owner's file:
   - R1, R2 and R3 are the end points of the owner's chain;
   - R3's last step (251 → 249 letters) is the owner's run at D(10⁹ cosets, rml 9) on a larger machine, recorded as owner-reported.
3. **Reproduction blocks.** Taken from the Validator's reproduction of the chain: every intermediate word, the parameters and the throw stage.
4. **Certificates of R1–R3.** kbmag's rec system reduces each residual to the identity. kbcert turns that rewriting path into an R7 certificate, which is checked by re-expansion (L0).
5. **Solver verdicts.** From the T-027 solver harness on each record.

## Vetting

| Check | Tool | Object / scope | Result |
|---|---|---|---|
| L0 of all 7 certificates (re-expansion to the word) | Developer's builder; Validator's independent expander | free B(2,5) — **proof** | 7/7 (both) |
| Words equal their sources (private file, owner's file, Validator chain) | Validator | syntactic | 7/7; the 4 reproduction chains match word for word |
| Trivial in B₀(2,5) | GAP 4.15.1 + anupq, class 12, order 5³⁴ | finite quotient — consistency only | 7/7 (Validator, 2026-10-20) |
| kbmag reduction to IdWord | kbmag kbprog + wordreduce, `b25_full`, rec and slx, `-me 100000` | free B(2,5) — **proof** | 7/7 (Validator, 2026-10-20) |
| No machine paths | grep | syntactic | 0 hits (Lead) |

## Caveats

- **No candidates yet.** Every record is broken by kbmag; the file records history, not hard instances.
- **R3's last step is owner-reported.** The Validator reproduced the chain up to 251 letters; the 251 → 249 step needs D(10⁹, 9) and was not re-run. R3's own certificate does not depend on it.
- **ρ_min16 = 1.0** means only that 2.5-reduction does nothing; it says nothing about other solvers.

## How to load

```python
import gzip, hashlib, json, os
p = "data/b25_challenge_candidates.json"   # path from config
assert hashlib.sha256(open(p, "rb").read()).hexdigest() == "<sha256 of the revision you use>"
reg = json.load(open(p))
cf = reg.get("certificates_file")          # revision 6 on: certificates in a separate gz file
if cf:
    gz = open(os.path.join(os.path.dirname(p), cf["path"]), "rb").read()
    assert hashlib.sha256(gz).hexdigest() == cf["sha256"]
    certs = json.loads(gzip.decompress(gz))["certificates"]
    for t in reg["tested"]:
        if t.pop("certificate_chain_ref", None):
            t["certificate_chain"] = certs[t["id"]]
# (b25 repo: experiments.challenge_gen.bench.registry_io.load(p) does the same and checks every per-record sha256)
rel = {int(k): v for k, v in reg["relators"].items()}
for rec in reg["candidates"] + reg["tested"]:
    print(rec["id"], rec["length"], rec["levels"], rec["status"])
```

## Change log

| revision | date | sha256 | change | approved by |
|---|---|---|---|---|
| 1 | 2026-10-20 | `754f582c…d920` | First revision: 0 candidates; 7 tested records (3 residuals, 4 originals). Vetted in [[2026-10-20-t027-registry-rev1-vet]] | owner (commit approved 2026-10-20) |
| 2 | 2026-10-28 | `6060c5b9…eef2` | T-028: 215 approved candidates (all pass T3u, the fixpoint loops of 2026-10-27 and the held-out solvers; 200 certified, 15 with a coset-enumeration step); 5 broken T-028 words added to `tested`; the 7 revision-1 records unchanged. Full records in `b25_t028_survivors_220_rev4.json.gz` (`2c321be5…e5fa`) | owner (approved 2026-10-28) |
| 3 | 2026-10-30 | `32f083dc…6d95` | algo-mixer reducer ladder: 8 candidates broken (C1\|6\|9, C3r2\|2,2\|1, C3\|4\|19, C1\|6\|0, C1\|8\|0, C1\|8\|7, C1\|16\|22, C3r2\|3,3\|23), each with a Validator-confirmed certificate, moved to `tested`; 207 candidates remain; `shortest_known` on 38 candidates; `solver_identity.algo_mixer_reducer` and `mixer_ladder` added | owner (approved 2026-10-30) |
| 4 | 2026-11-05 | `deed34a3…0e03` | b25-solver: 7 candidates broken (C1\|16\|3, C3\|4\|17, C3\|4\|13, C3\|4\|28 by Whitehead + R; C1\|6\|1, C3\|4\|15, C3\|4\|22 by blind-pool insertion + R2.5), each with a Validator-confirmed certificate, moved to `tested`; 200 candidates remain; `solver_identity.whitehead_minimisation` added | owner (approved 2026-11-05) |
| 5 | 2026-11-06 | `69afbb04…80cd` | b25-solver E4 loop: 62 candidates broken (51 blind-pool insertion T-blind, 4 v5 control, 5 insertion then loop, 2 algo-mixer last stage), each with a Validator-confirmed certificate, moved to `tested`; 138 candidates remain; `solver_identity.e4_solver_loop` added | owner (approved 2026-11-06) |
| 6 | 2026-11-06 | `cef5ff2d…2052` | format only: `certificate_chain` of the 81 tested records moved to `b25_challenge_certificates.json.gz` (`d8f0a108…d3e7`), `certificate_chain_ref` with per-record sha256; records and words unchanged; 9.3 MB → 2.0 MB + 149 KB | owner (requested 2026-11-06) |
| 7 | 2026-11-09 | `993334f4…e5f6` | b25-solver experiment A (A-dense-m2): 7 candidates broken (C1\|16\|2, C1\|12\|14, C1\|16\|17, C3\|6\|23, C1\|12\|1, C1\|12\|25, C1\|8\|16; 4 by the long pool), each with a Validator-confirmed certificate, moved to `tested`; 131 candidates remain; certificates file `bfe51ec5…d91f`; `solver_identity.expa_dense_m2` added | owner (approved 2026-11-09) |
| 8 | 2026-11-10 | `e15e5e77…556c` | b25-solver beam pilot (B1-beam-pilot): 4 candidates broken (C3\|9\|25, C1\|16\|29, C3\|4\|18, C1\|12\|20; C3\|9\|25 and C3\|4\|18 by the beam only), each with a Validator-confirmed certificate, moved to `tested`; 127 candidates remain; certificates file `417bcafd…7bbb`; `solver_identity.beam_pilot_b1` added | owner (approved 2026-11-10) |
| 9 | 2026-11-12 | `2fcc238d…8e86` | b25-solver B2 beam run (B2-beam-long-words): 11 candidates broken (C3\|6\|7, C3\|6\|0, C3r2\|2,3\|25, C3\|6\|4, C1\|12\|26, C3r2\|2,2\|9, C3r2\|2,2\|27, C3\|6\|16, C3\|6\|1, C3r2\|2,2\|22, C3\|4\|20), each with a Validator-confirmed certificate, moved to `tested`; 116 candidates remain; certificates file `b64a4f19…5805`; `solver_identity.beam_b2` added | owner (approved 2026-11-12) |
| 10 | 2026-11-13 | `df3cbb81…6cb3` | b25-solver B3 and B4 beam runs (B3-beam-reroot, B4-beam-dump-starts): 13 candidates broken (C1\|12\|16, C1\|8\|11, C1\|8\|12, C1\|8\|24, C3r2\|3,3\|3, C3\|4\|1, C3\|4\|23, C3\|4\|29, C3\|4\|5, C3\|6\|13, C3\|6\|28, C3\|6\|5, C3\|6\|8), each with a Validator-confirmed certificate, moved to `tested`; 103 candidates remain; certificates file `b123440d…ea5f`; `solver_identity.beam_b3` and `beam_b4` added | owner (approved 2026-11-13) |
| 11 | 2026-11-15 | `bc1abb97…2088` | b25-solver S1 beam: 10 candidates broken (C3r2\|3,3\|0, C3\|9\|28, C3\|9\|21, C3\|9\|0, C3\|6\|14, C3\|6\|18, C3\|6\|29, C3\|6\|2, C3\|9\|3, C1\|8\|14), each with a Validator-confirmed certificate, moved to `tested`; 93 candidates remain; certificates file `21edae51…05ab`; `solver_identity.beam_s1` added | owner (approved 2026-11-15) |
| 12 | 2026-11-19 | `7d732834…e6cf` | b25-solver S1-long2 sweep: 39 candidates broken (249–1263 letters), each with a Validator-confirmed certificate, moved to `tested`; 54 candidates remain; certificates file `9fc1ce84…59d7`; `solver_identity.beam_s1_long2` added | owner (approved 2026-11-19) |

## Related material
- [[datasets-convention]]
- [[challenge-gen-success-metrics]]: levels, solver resilience and the registry rules
- [[t024-challenge-census-and-onion-probe-2026-10-17]]: where these words come from, and their solver history
- [[project-b25-solver]]: the project behind the revision 4, 5 and 7 breaks
- [[2026-10-20-t027-solver-reproduction]]: the Validator's reproduction of the owner's chain
- [[Challenge Generation/_progress]]
- [[project-challenge-gen]]
