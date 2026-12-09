# Field Study 002: fixed-contract compatibility comparison

Date: 2026-12-07. Source: the supplied private self-contained report `open-recipe-field-study-002(1).html` and its reported evidence. This is a summary and interpretation, not a new execution, independent audit of the archive or rescore. Preserve the original report and frozen evidence unchanged in the authorized research workspace. Do not publish the report, candidates or corpus without permission.

## What was tested

Nine fresh-context builds, three each under draft 0.2, draft 0.4 and brief-only, targeted the pinned Papa Parse 5.5.3 CSV engine (reference commit a4f8b0f1e30bf08e44da96ff5575ffdae7aa9b12). Both recipe conditions received the same frozen 1.1 contract, nine amendments and 43 examples; all three conditions received a common verification and repair procedure. Each builder had a 20-minute ceiling. The historical 0.2 workflow already included repair and validation. The comparison does not isolate the effect of verification or test the create-recipe workflow.

Pinned standard versions: pre-baseline private drafts 0.2 and 0.4. Exact methodology revision identifiers are retained in the authorized research archive, not linked to discarded repository history.

## Reported outcomes

| Profile (final median) | 0.2 | 0.4 | Brief |
| --- | ---: | ---: | ---: |
| Fresh core, exact | 150/150 | 150/150 | 30/150 |
| Fresh core, data and diagnostic semantics | 150/150 | 150/150 | 125/150 |
| Fresh lifecycle, raw | 7/8 | 7/8 | 4/8 |
| Node integration | 10/13 | 12/13 | 8/13 |
| Real Chromium | 52/52 | 51/52 | 45/52 |
| Own verifiers reproduced | 3/3 | 3/3 | 3/3 |

All six recipe candidates already reached 150/150 at the first recorded smoke checkpoint. One missed quoted-tab interaction affected 141 development and 74 regression cases despite that perfect fresh score. One 0.4 candidate dropped from 52/52 to 48/52 browser checks while passing its own 19 browser groups. All nine final candidates correctly decoded split Unicode where the reference did not; the historical comparison retained those raw mismatches. All nine retained verifiers were runnable; eight reproduced all their selected groups passing and one reproduced its disclosed failure. No aggregate across overlapping profiles is meaningful.

The report supports transfer of detailed compatibility knowledge in this setup, not a consistent additional advantage for 0.4. The brief's lower exact score is not the fraction of its intended behavior that failed. Some historical conventions were not communicated to the brief builders, and some differing behavior preserved more data. Other failures, such as data loss or crashes, remain consequential. The fixed product contract, amendments and examples (52,870 bytes) were slightly larger than the reference engine (52,398 bytes); no knowledge-compression or efficiency advantage was demonstrated.

## Limitations and lessons

One project, three runs per condition, shared filesystem with procedural read restrictions, one disclosed late cross-run completion-summary exposure, deterministic balanced launch order, unknown exact model deployment and token/cost usage. The shared verification instructions reduced treatment contrast. The report preserves all 18 initial/final snapshots and 15 classified learning records; its sensitivity excluding the exposed pair did not overturn the mixed conclusion. All disclosed cases, including the new 150+8, are now regression/development evidence.

Retain repeatable verification and honest repair outcomes. Use discriminating witnesses for consequential interactions, ensure checks detect actual faults without rejecting valid alternatives, and separate a useful result from exact reference equality. Group repeated failures by cause; keep meaningful regressions and untested corrections visible. Do not amend a recipe for routine implementation defects or promote incidental historical behavior to mandatory status without a reason grounded in intent.

The study did not measure broad concept preservation, creative realization or intent fidelity directly. The [next research protocol](README.md#next-experiment-intent-first-knowledge-transfer) addresses these questions without altering the frozen compatibility experiment. The v0.6 methodology has not yet been tested.
