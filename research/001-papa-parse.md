# Field Study 001: Papa Parse

Historical external-agent experiment supplied 2026-12-07; conducted 2026-12-06 Pacific time using Open Recipe draft 0.2. The following is a summary and evidence index of the supplied report, not a new reconstruction or evaluation. Preserve the original report and archive unchanged outside the recipe repository. The supplied study was private and did not authorize public release or a new license for its code. Review publication and rights before release.

## Scope and method

Reference: [Papa Parse 5.5.3](https://github.com/mholt/PapaParse/tree/a4f8b0f1e30bf08e44da96ff5575ffdae7aa9b12), MIT, commit a4f8b0f1e30bf08e44da96ff5575ffdae7aa9b12. The public CSV import/export and callback contract was distilled into 24 requirement groups (18 MUST core, 6 SHOULD adapter/runtime). Excluded jQuery integration, developer-only constructors, AMD packaging, legacy browser workarounds, upstream build tooling and website.

Two fresh-context builders received frozen handoffs under a neutral alias, not original source, tests, hidden evaluation or the earlier implementation. Build A received recipe 1.0.0 and 28 synthetic examples; Build B received 1.1.0 with nine amendments and 43 examples. Both built their own code and tests. The independent evaluator compared the frozen outputs with the pinned reference. Core fixtures and holdout were frozen before the first builder; lifecycle and browser probes were frozen later, before candidate inspection/scoring. Neither build was repaired after final evaluation. Both candidates were frozen before the holdout was first scored.

Separation was procedural on a shared filesystem, with builder-reported access logs, not enforced clean-room isolation. Pretraining familiarity cannot be excluded. Environment: Node 24.22.3, Chromium 158.0.8127.0, Linux x64. Runtime probes used real browser Worker, File and loopback HTTP facilities. Cost, tokens and human-review time were not measured.

## Recorded results

| Evaluation | A: 1.0 | B: 1.1 |
| --- | ---: | ---: |
| Upstream parser | 95/95 | 95/95 |
| Upstream export | 47/51 | 50/51 |
| Independent fixed cases, data + diagnostics | 84/89 | 86/89 |
| Independent fixed cases, exact | 82/89 | 86/89 |
| Generated development, data + diagnostics | 1118/1120 | 1120/1120 |
| Generated development, exact | 1026/1120 | 1120/1120 |
| Node callback checks | 19/19 | 19/19 |
| Node integration | 11/13 | 13/13 |
| Lifecycle probes | 6/8 | 8/8 |
| Real Chromium | 50/52 | 51/52 |
| Then-sealed holdout, data + diagnostics | 569/570 | 570/570 |
| Then-sealed holdout, exact | 524/570 | 570/570 |
| Explicit lossless-header recipe policies | 2/2 | 2/2 |

These test families overlap and compare different properties. Exact comparison includes metadata and error details; export comparisons use exact text. Counts must not be combined into one percentage. The holdout included 10 authored feature interactions and 560 generated cases in a limited grammar. It is now disclosed and must not be reused as an unseen holdout.

Build B's remaining raw-reference differences include a new custom-quote export regression (R14; A passed) and an extra terminal row in browser download pause/resume (A08; B emits 2002 rather than 2001). Two further mismatches are intentional recipe-conformant data-retention policies (R08): preserve prototype-named data and prevent transformed-header collisions. Keep raw comparison failures visible and separately check intended behaviour. Neither build establishes complete conformance, general reconstruction reliability, production memory bounds, exhaustive security, cross-browser support, production network behaviour or economics. The score gain reflects both recipe changes and builder variation; the study lacked a brief-only baseline.

## Learning cases

The source-visible evaluator classified first-build gaps as reasoned judgments, not experimentally isolated causes. This table is an initial learning-corpus index; the exact minimal inputs, expected/actual outputs, amendments and test records remain in the original archive.

| Finding | Classification | Knowledge or verification change | Recorded outcome |
| --- | --- | --- | --- |
| Preview cursor/truncation and filtering order (R11/R12) | Recipe ambiguity | Specify lexical modes, boundaries and operation order; A01 examples | B resolves measured failures; A had 78 generated cursor and 2 truncation mismatches |
| Comments-only cursor (R06/R12) | Recipe ambiguity | Distinguish inspected bytes from last parsed record; A02 | B passes recorded fixed case |
| Unterminated quoted-field residual (R05) | Recipe ambiguity | Specify raw remainder and diagnostic; A03 | B passes the two generated cases |
| Malformed newline inference (R03) | Recipe ambiguity | Specify compatibility heuristic including unmatched quotes; A04 | B resolves 12 generated linebreak mismatches |
| Empty exports / absent versus empty data (R13/R15) | Omission/ambiguity | Boundary examples for separators and explicit empty records; A05 | B resolves A's recorded failures in these families |
| Header collision and prototype-named field (R08) | Intentional difference | Explicit lossless policy; A06, separate normative checks | Both 2/2 on policy, retain raw mismatch |
| Delivery before EOF / Node terminal record (R19/R20) | Disclosed partial support and missing boundary detail | Observe records before producer ends; A07 | B passes Node integration and pre-EOF probes; memory not proven |
| Terminal pause/resume (R17–R22) | Omission, then residual implementation shortfall | Repeat pause/resume, including downloaded input; A08 | B fixes measured Node path but browser extra row remains |
| Worker step cursor (R23) | Recipe ambiguity | Specify transport-batch metadata; A09 | B passes the recorded worker cursor check |
| Custom quote export (R14) | New implementation regression | Retain and rerun prior passing exact-output case | A passes, B fails; no repair performed |

Do not expand the recipe to compensate for an implementation defect when the contract is already clear. Fix verification if it fails to exercise the real behaviour. The revised standard incorporates these generalizable findings: precise examples, lifecycle and ordering, scope/fidelity, explicit conformance evidence, persistent verification capabilities and repair/regression loops. Their effect remains to be measured.

## Evidence index

Supplied report: `open-recipe-reconstruction-study(1).html` (self-contained HTML with executable generated engines and evidence archive; not included in this repository).

| Artifact | SHA-256 |
| --- | --- |
| Supplied HTML | b7e55a6686f5d137353e1e2b097487f6ecf06409274e39a49f74c035d7bb904e |
| Embedded evidence ZIP | fa72d4ac1df13f3adabb9036fe794b06be4e5cdbe5af1dbd62e5f7a20ad7d4dc |
| Recipe 1.0 entry | b26fd21eb5011204ce27b131d86628d92fc13a64a431e32005cb94c49e6e3b0e |
| Recipe 1.1 entry | 9d851023f7b77118baf767539036d2cc9f725414199ca74bdf134c7668aab342 |
| Amendments | 4beb98cb8e24318d9d3ba2ee0ede89af705c0894e98a1ebfc59031d53addb53e |
| Build A | 86006879aeb110cebab5e2648600ce18904fe93b0e229f59321a4dcc28effd0f |
| Build B | d2f9f5eed2d463e839fcfc967605ec45b02a325bcc8e6c505883870509e221e3 |
| Historical holdout | a832fe541afc9fef0cb12a5ee38e01f01b34c38b9099e45bdc2f2c98aaf432c3 |

On 2026-12-07 the embedded ZIP was extracted byte-for-byte without executing embedded scripts. It contains 80 entries, passed ZIP CRC checks, and all 18 checked handoff, evaluator and frozen-build hashes matched the reported values. This integrity check is not a rerun of the tests or verification of all research claims.

Within the archive, `handoff/` and `handoff-v2/` contain the frozen contracts, public examples and manifests. `reconstruction/` and `reconstruction-v2/` contain generated software, tests and builder records. `evaluation/final-score-comparison.json`, `evaluation/coverage-and-classification.md`, `evaluation/final-residuals.md`, the frozen corpora and result files preserve the evidence. `reference-manifest.json` records upstream source hashes; the original implementation is omitted. The archive retains the upstream MIT notice. The first-party summary here does not relicense those files or imply endorsement.

Next: [repeat the experiment under controlled conditions](README.md#next-experiment-verification-driven-reconstruction).
