# Open Recipe website pilot

Date: 2026-12-06  
Recipe: 0.2-draft (historical pre-baseline recipe; not the current 0.1 release)  
Method: same-agent distillation and reconstruction, with explicit acceptance criteria defined before the rebuild. The source website was available in the conversation, so this is **not** an independent or blind reconstruction. No separate agent was available. This is a functional pilot of the skills and recipe format, not evidence that other agents can reproduce the website.

## Test environment
Headless Chromium via Playwright, HTML loaded into a blank document after file and localhost navigation were blocked by browser policy. Desktop 1440×900 and mobile 390×844. Browser automation was performed against the generated HTML, not a deployed site. The recipe and skills are stored separately from the website implementation.

## Results

| Test | Status | Evidence |
|---|---|---|
| T01 | PASS | Exact headline and proposition; distribution and fork semantics present. |
| T02 | PASS | Both actual skill files match byte-for-byte; skills precede specification. |
| T03 | PASS | 11 components present; insight example has evidence, confidence and limitations. |
| T04 | PASS | Starter byte-for-byte and required fields present. Website recipe download also matched. |
| T05 | PASS | Copy action result: Text selected. Copy it manually.; content verified. |
| T06 | PASS | Validation, feedback, draft/license and independent trial limitation stated. |
| T07 | PASS | 390×844 and 1440×900: no horizontal overflow, navigation reaches sections, initial keyboard focus visible. Full accessibility audit not performed. |
| T08 | PASS | Reviewed desktop and mobile opening screenshots; inspected stylesheet for rotated elements, gradients and artificial shadows; no decorative recipe card, stickers or badge grid. |
| T09 | PASS | Recipe archive contains Markdown documentation and skills only; no HTML, CSS, JS or original implementation. |
| T10 | PARTIAL | HTML loaded into blank browser document; 0 external HTTP requests and 0 page errors. Local-file and localhost navigation blocked by browser policy; deployed/offline file navigation not independently demonstrated. |

Nine of ten scenarios passed, one was partial. Full accessibility, security and production hosting validation were not performed. Clipboard fallback passed; successful native clipboard writing was not demonstrated in this harness. The then-current reference recipe and two skills were draft artifacts. The pilot has not established blind conformance or generalizability to more complex applications.

## Findings and refinements

1. **Specify observable artifacts, not just features.** A download button may exist but return the wrong document. Byte-for-byte comparison against the canonical skill files and starter recipe proved useful. The creation skill (then named distill-recipe) now asks for exact comparisons and specified test environments when content matters. Confidence: observed in this pilot; no broad performance claim.
2. **Test fallbacks separately.** Clipboard permissions varied in the harness. The selectable-text fallback provided the exact requested prompt; direct clipboard writing remains unverified. Capture acceptable alternate outcomes in the recipe rather than silently treating every fallback as failure.
3. **Do not confuse a test harness with production.** Browser policy blocked local URL navigation. Testing injected HTML still demonstrated layout and interactions but not file or server delivery. The follow skill now explicitly distinguishes test-harness outcomes from production validation. Confidence: observed.
4. **Keep the recipe independent of implementation.** The archive contains only documentation and skills. The generated website is provided separately for private preview. Ordinary browser delivery exposes front-end HTML/CSS/JS; withholding original code from the recipe is not equivalent to making browser-delivered code secret.

## Independent trial protocol

- Freeze the recipe and skills; retain the original implementation and this report separately from the independent builder.
- Give a fresh coding agent the frozen recipe and its declared dependencies, including the canonical README, specification, starter and skill files for newer versions, with no access to the original implementation or prior conversation. Any historical report linked as public copy must not supply implementation details or be used as a substitute for independent validation.
- Have the agent run follow-recipe, write its output into an isolated directory, and return a conformance matrix and feedback. Record agent/model/version, time, environment and assumptions.
- Have a separate reviewer use the applicable verification procedure and run all acceptance scenarios in the frozen recipe. Require every mandatory requirement to pass before claiming conformance; report partial and untested requirements. Repeat with a second agent before making broader claims.
- Review proposed insights and amend the recipe only with maintainer approval. Repeat reconstruction with the new version.

## Release status
At the time of the pilot, public release, licensing and governance were pending. CC BY 4.0 was subsequently selected for the documentation, recipes and skills; the updated materials have not been retested. The pilot remains historical and does not establish deployment or independent reconstruction.
