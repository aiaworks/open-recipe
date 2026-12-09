# Field Study 005: CarryCache

Standard: v0.7; original frozen revision recorded in the private study archive. Source: supplied Field Study 005 report and tester summary, dated December 7, 2026 (Pacific). This is a summary of reported evidence, not an independently rerun experiment. Keep the original report, traces, executable replay kit and frozen artifacts in the authorized research workspace; their separate rights remain applicable.

## Design

CarryCache tested independent online cache-policy implementations, not a complete reconstruction of the source library. The shared intent required correct service and fixed resident capacity, online decisions and fewer origin reads under varied workloads. All builders used the same v0.7 workflow, common tools, conceptual sources and development data with a 15-minute ceiling. A used independent discovery, B additionally received raw precursor evidence, and C received the same evidence plus a 934-word recipe. The precursor produced 504 measurements (28 configurations × 18 development cells). Three completed builds per condition form the main comparison. Three interrupted attempts and alternative analyses remain in the original record. The primary evaluation tier was amended before trial construction after preflight revealed little opportunity for improvement in the original workload tier; that original tier was retained.

## Reported results

| Metric (main completed cohort) | A: discovery | B: raw evidence | C: evidence + recipe |
| --- | ---: | ---: | ---: |
| First-runnable mean miss rate | 83.306% | 81.675% | 81.803% |
| Final matched mean miss rate | 81.593% | 81.373% | 81.352% |
| Mean replay process CPU / 100,000 requests | 0.6242 s | 0.5471 s | 0.3722 s |
| Mean elapsed construction | 11.38 min | 12.17 min | 11.68 min |

All completed B and C builders started with roughly 20–25% recency opportunity; A started at 1–5% and discovered the larger window independently. The final C−A advantage was 0.2406 percentage points, approximately 192 fewer origin reads per 80,000 scored requests. B recovered most of this observed improvement; C−B was 0.0203 points (approximately 16 reads), varied across blocks and reversed in the original nine-attempt analysis. C used about 40% less replay CPU than A and 32% less than B, but this is a narrow diagnostic including runtime overhead, not a controlled production-cost result. All nine completed products retained repeatable verification. All tested policies passed the runtime and source gates, yet one C policy incurred 25,676 more reads than its paired A on a capacity-one shift case. All three C policies lagged their paired A on the four-hot-set-shifts case. Quality and validity differ.

The precursor occupied 9m 20s elapsed; common setup plus preparation spanned 28m 47s. Separate active synthesis/review effort, token consumption and monetary costs were not measured. C was slightly slower than A in mean elapsed build time. No economic break-even or causal incremental synthesis benefit is established. Three builders per condition, self-timed initial snapshots, procedural isolation, local workload dependence and the exploratory endpoint amendment limit inference. The study holds workflow constant; it does not establish v0.7 superiority or the value of verification compared with ordinary engineering practice.

## Lessons for the methodology

- Preserve evidence-backed conditional discoveries and adverse cases, not a prescribed implementation. Raw evidence may already transfer the knowledge; synthesize only where it improves usability or decisions.
- Allow recipients to challenge guidance. Check that a verifier exercises consequential behavior and actual boundaries; a valid implementation may still perform poorly.
- Capture earned knowledge in ordinary work and measure its incremental preservation, reading, maintenance and reuse costs. Distinguish commissioned discovery from already-earned experience.
- Measure cost per verified realization alongside intent and quality. Elapsed time is not token or monetary cost. Compare fixed-quality and fixed-budget studies; no forced amendment or universal numeric score.

These findings motivate v0.8; they do not establish its effectiveness. See the [research protocol](README.md).
