# Open Recipe specification

Version 0.2 (draft)

An Open Recipe transfers knowledge so agents can independently realize and verify intent, whether creating a project, integrating a feature into an existing product or improving a capability. Software is the initial research focus; recipes may describe other projects or activities. Exact reproduction is an objective only where intended.

## Principles

1. **Preserve knowledge.** Capture intent, defining concepts, discoveries and reasoning.
2. **Enable independent creation.** Give agents the knowledge and freedom to create their own solutions.
3. **Verify intent.** Demonstrate that the result achieves its intended purpose and respects essential constraints.
4. **Continuously improve.** Preserve new discoveries and improve the implementation, recipe, verification and methodology.

A recipe should constrain the result only as much as necessary to preserve intent, while transferring as much useful knowledge as possible.

MUST means required; SHOULD means recommended unless a reason justifies departure; MAY means optional.

## Recipe

A recipe MUST have a versioned RECIPE.md entry point identifying the project or capability, scope, maintainers, provenance and licensing status. It may contain or link authorized material and evidence; synthesize only where doing so adds value. A brief may already be a complete recipe; do not duplicate it. Maintain one authoritative statement of intent. Sources may include ideas, conversations, designs, documents, observations, research, experiments, existing recipes and code. No existing implementation is required.

Three questions guide creation, not mandatory headings:

- **Intent:** What must be achieved and why? Preserve defining qualities, requirements, scope, non-goals, essential constraints, relevant experience and intended fidelity.
- **Knowledge:** What will help another agent succeed? Preserve consequential discoveries, rationale, trade-offs, working and failed approaches, examples, useful architecture, dependencies and reference assets.
- **Verification:** What evidence would demonstrate success? Define meaningful criteria and scenarios for the intended outcome and each mandatory constraint.

Distinguish requirements from recommendations and free choices. Would a different approach achieve the same intent and respect the constraints? If yes, share the technique as knowledge, not a mandate. Retain valuable technical detail; omit repetition and incidental decisions. Use domain-specific precision where needed, including state, lifecycle, failure modes, data and experience.

Identify authoritative sources and revisions; distinguish observations, intended requirements, inference, known defects and untested hypotheses. Preserve costly-to-discover knowledge efficiently: a conditional lesson, supporting evidence, limits or adverse cases, and a way to check whether it applies. Use the form that best carries the knowledge; no mandatory format. Distinguish confidence and limitations. Resolve consequential ambiguity with the maintainer or disclose it as a blocker. Require historical API, visual or other fidelity only where justified by intent. Improvements within authorized scope are welcome; changes to intent, essential constraints or criteria require authorization and a recorded revision.

## Rights and independence

Access is not permission to publish. Software recipes MUST exclude original implementation code. Public recipes MUST exclude secrets, confidential information, private personal data and material without redistribution rights, and carry an explicit license permitting use, adaptation and redistribution. Drafts disclose pending licensing. Identify separate rights for authorized assets, fixtures and verification tools; recipe licensing does not license the original or generated implementation.

Independent reconstruction uses the recipe and authorized materials, not the original implementation. Use inherited knowledge to avoid unnecessary rediscovery; challenge or adapt guidance when evidence or changed circumstances warrant it, while respecting mandatory intent and constraints. Disclose exposure; for blind research enforce isolation where feasible. For feature transfer or authorized evolution, inspect the receiving implementation as needed. Preserve the original-source boundary for independent transfer: destination access does not authorize copying the source feature's implementation. Adapt transferable knowledge to the destination's design, state and lifecycle. Keep implementation-specific code and drivers with the implementation, not the methodology repository. Independently authored black-box fixtures or tools may accompany recipes where useful and licensed. Do not override safety or permission boundaries.

## Verification and definition of done

The recipe defines what to prove; the implementation provides how to prove it. Both skills MUST verify and refine their output.

**Basis of the claim.** Before implementation record the agreed scope, recipe, standard and skills used, and required checks. Identify revisions by immutable commit or dated content hashes. Derive obligations from the governing documents, including any mandatory checks omitted from a work plan. Record each authorized revision, scope change, reason and exclusions. Keep earlier results visible. A narrower claim cannot clear a failure in the original scope.

**Recipe ready:** Intent, essential constraints and consequential knowledge are coherent, sufficiently captured and grounded; each mandatory requirement has actionable verification criteria. Review against authorized sources or agreed intent, remove unjustified prescriptions, fix gaps and repeat. Unresolved mandatory ambiguity or missing evidence necessary to define a requirement prevents readiness. Mark the draft and blocker honestly. A ready recipe does not prove the result works.

**Process evidence.** Builders MUST inspect and log every supplied reference in full before the first implementation step under that revision, even for a partial build. Include native media and expressly incorporated companions. Exclude incidental links inside sources. Record each source and revision, what was inspected, an observation and the decision it informs, or record that there are no references. On revision, pause, reconcile the inventory, carry forward verified unchanged entries, inspect additions and changes before resuming, and recheck affected work.

Use a contemporaneous record whose existence before that step can be checked, such as a commit or an earlier message in a retained transcript. Numbering steps in a final report cannot establish timing. Stop on any gap. A later reading cannot repair an earlier violation. A fresh run can earn its own verdict if it records a new start and excludes the noncompliant implementation work. Preserve the earlier verdict and respect permissions over existing work.

**Implementation done:** Demonstrate the defining intent and every applicable mandatory requirement in scope; fix resolvable failures and rerun relevant regressions. Every implementation MUST retain a repeatable, documented verification capability proportionate to the result (tests, tools, inspections, measurements or reproducible review procedures). Choose criteria before building and derive meaningful checks beyond supplied examples. Exercise actual journeys, outcomes, experience and side effects, including consequential state transitions, boundaries and failures. For integration, demonstrate the intended benefit within the destination's ordinary workflows and verify affected existing behavior and regressions. Distinguish validity from intended quality; verify important quality objectives rather than relying on technical passes alone. Test technical properties where they matter to intent, including security, accessibility, reliability, performance and data integrity.

For consequential checks ask: would this reject a real violation and accept an equally valid alternative? Where useful, try both. Prefer discriminating scenarios over repetitive assertions; use qualitative judgment and appropriate human or expert review where necessary. Disclose simulated or bypassed boundaries and inaccessible evidence. Product validation (whether the intended result serves users) is distinct from verifying intent. Do not claim validation, exact compatibility or full conformance beyond observed scope.

**Verdict.** Report process and outcomes separately. A check passes with sufficient evidence, fails on a demonstrated violation, and remains unverified when evidence is insufficient. Starting implementation with a known skipped, partial or late inspection or late log fails the process check. Missing proof of inspection or timing leaves it unverified. A pause before implementation leaves the outstanding check unverified until resolved. Overall completion is blocked unless every applicable mandatory check passes. Name each blocker. Correct output can pass its own checks while completion remains blocked.

**Historical review.** Apply the rules that governed the build. A recipe’s authoring revision alone does not identify the builder’s workflow. If those rules required no process check, report process as not applicable. Unknown governing rules leave process unverified and completion blocked. Assess outcomes only against a known recipe revision and scope. Otherwise report outcomes unverified and completion blocked. Label comparisons with newer rules separately.

Build, verify, fix and repeat. When access, capability or budget prevents progress, report the actual partial or unverified result. Record revision, environment, scope, evidence, expected and observed outcomes, unmet recommendations and remaining gaps. Excluded is not passed. Preserve criteria; never weaken checks to make a failure pass. Independent verification may be requested read-only without unauthorized changes.

Record a defect once with its consequences and dependent unverified paths; distinguish direct failure from downstream coverage gaps. Distinguish the outcome from its cause and repair target: implementation, recipe, verification, methodology or environment. An ordinary code error is not evidence of recipe failure; a valid alternative is not a defect.

## Evolution

Discover. Improve. Verify. Learn. Capture transferable discoveries during ordinary work when useful, and consider findings on every execution: add missing knowledge, refine ambiguity, remove redundancy, obsolete guidance or unjustified constraints, or retain the recipe unchanged. No new finding or amendment is required. Preserve evidence and rationale; fix ordinary coding errors locally. Version authorized changes and verify affected outcomes and regressions.

Design for future improvement. Consider optional feedback or recursive self-improvement (RSI) where useful, not as a prerequisite. Require explicit authorization, least privilege, review, privacy, verification and recovery. Improvement mechanisms MUST NOT expand their own permissions or weaken acceptance criteria; autonomous merging, deployment or production changes require explicit authorization.

Apply the same principles to the methodology itself. Preserve historical evidence, test changes against comparable baselines and fresh cases, and distinguish observations from causal claims. Assess quality and total resource cost per successfully verified realization; include preparation, maintenance and unsuccessful attempts in research, not as mandatory project accounting. The [research protocol](research/README.md) is optional, not a recipe requirement. Software studies do not establish applicability to every domain. First-party documentation and skills: [Apache 2.0](LICENSE).
