# Open Recipe website

Recipe version: 0.1.2-draft (standard 0.2)
Maintainers: AIA (aiaworks)
Provenance: [canonical README](../README.md), [specification](../SPECIFICATION.md), prior design decisions (website heading pending maintainer confirmation) and [historical pilot](../PILOT.md).
License: [Apache 2.0](../LICENSE) for first-party recipe prose; respect asset rights.

## Intent

A restrained, useful documentation website for Open Recipe. The [README](../README.md) is the authoritative public narrative, including the prompt, principles, three guiding questions, skills, knowledge reuse, feature transfer into existing products, verification, optional RSI, research, draft status and licensing. Preserve its substantive wording, links and order at one recorded revision. The website heading remains unresolved. Should the site use the banner’s product name “Open Recipe” (proposed) or the earlier brief’s “Follow the recipe.”? Record the maintainer’s decision in provenance before implementing the heading. Omit the banner artwork and tagline. No secondary tagline, separate quick-start or marketing copy. Below the heading retain the README introduction “Paste into your coding agent:” and one pasteable prompt.

Use plain typography, compact branding, simple separators and readable layouts. The design should be functional and sober, not pixel-identical to earlier previews. Framework, language and exact rendering are open choices. No original or generated website implementation belongs in this repository.

## Knowledge

- Earlier decorative paper cards, tilt, stickers and a secondary tagline were rejected by the owner; avoid those, gradient decoration, badge walls, large banners and excessive shadows. Inspect the [README banner](../assets/banner.webp) to distinguish the product name from its tagline. Use the [compact canonical brand mark](../assets/mark.png). These are design decisions, not measured usability findings.
- Separate website and README prose drifted. Render the canonical README or a revision-pinned snapshot. Link or package matching [index](../llms.txt), [specification](../SPECIFICATION.md), [starter](STARTER.md), [license](../LICENSE), [create-recipe](../skills/create-recipe/SKILL.md), [follow-recipe](../skills/follow-recipe/SKILL.md) and [research](../research/README.md). A deployed site SHOULD expose byte-identical /llms.txt; if provided, verify its bytes. Keep the current GitHub prompt until an authorized public domain exists.
- The pilot showed that a visible control is not proof of its effect. Verify downloaded bytes, clipboard outcomes and actual delivery; injected HTML is not evidence of deployed behavior. Offer a selectable fallback if clipboard access fails.

## Verification

The following scenarios define required outcomes and their evidence together. Retain a repeatable verification method with the implementation; fix failures and rerun relevant regressions. The current website has not been rebuilt.

| ID | Intent and observable proof |
| --- | --- |
| V00 | **MUST** verify reference use separately from website outcomes. Reconstruct each revision’s inventory including both images. Check each observation and decision against the source and verify the record predates work under that revision. Starting with a known omission, partial inspection or late record fails. Missing proof leaves V00 unverified. Both block completion even if V01–V06 pass. |
| V01 | MUST: Render README content from the declared revision. The heading check is blocked pending the maintainer’s answer. Compare the main heading with the exact approved words once recorded. Compare wording from “Paste into your coding agent:” onward, section order, links and exact prompt, with no secondary tagline or competing primary action. Verify the two skills, four principles, three questions, knowledge-reuse and feature-transfer positioning and research limitations match the source. No project example collection or confidential material. |
| V02 | MUST: Exercise the prompt copy action and compare actual clipboard contents, or demonstrate the selectable-text fallback. Verify the single index routes creation from an idea, project or feature, following (including feature integration), read-only verification and information requests before claiming end-to-end routing. Optional installation stays in the index. |
| V03 | MUST: Open linked starter, spec, license, research and skill documents. Verify actual destinations or downloadable bytes match the same revision; if deployed and provided, compare /llms.txt bytes. |
| V04 | MUST: Exercise navigation and copy controls at 390 and 1440 CSS pixels. No horizontal page overflow; readable text and usable actions. SHOULD: keyboard access, semantic headings, visible focus, adequate contrast and accessible controls. |
| V05 | MUST: Inspect desktop and mobile renders for restrained documentation styling and no prohibited decorations. SHOULD: compact brand mark and early prompt on both. |
| V06 | MUST: Inspect distributed recipe for documentation and authorized assets only, not website implementation code. SHOULD: preview works without required external runtime requests, tracking or page errors. Verify real browser delivery and distinguish local, injected and hosted evidence. |

Report V00 separately from V01–V06 and give an overall verdict. Report actual revision, environment, evidence and gaps. Mandatory failed or unverified outcomes block completion. Change canonical content at its source; do not publish, deploy or introduce telemetry or automated improvement without authorization.
