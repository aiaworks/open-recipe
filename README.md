# ![Open Recipe: Share the insight, not the code](assets/banner.webp)

Paste into your coding agent:

```text
Read https://github.com/aiaworks/open-recipe/blob/main/llms.txt and help me use Open Recipe.
```

Open Recipe shares the knowledge behind a project or feature so agents can build new products, transfer capabilities into existing ones and improve what is already there. Preserve intent, reuse hard-earned discoveries and verify the result.

Software is the initial focus: share knowledge without distributing the original implementation code. The receiving agent chooses a solution suited to its destination, whether starting from scratch or integrating with an existing codebase. Recipes can also describe designs, processes and other activities.

[Agent guide](llms.txt) · [Specification](SPECIFICATION.md) · [Starter recipe](recipe/STARTER.md) · [Research](research/README.md) · [Apache 2.0](LICENSE)

## Two skills

| Skill | Purpose |
| --- | --- |
| [create-recipe](skills/create-recipe/SKILL.md) | Capture the intent and knowledge behind a project or feature, with meaningful verification. |
| [follow-recipe](skills/follow-recipe/SKILL.md) | Create or integrate a capability, verify, fix and learn. |

Both skills include verification. No installation or particular model is required.

## Principles

1. **Preserve knowledge.** Capture intent, defining concepts, discoveries and reasoning.
2. **Enable independent creation.** Give agents the knowledge and freedom to create their own solutions.
3. **Verify intent.** Demonstrate that the result achieves its intended purpose and respects essential constraints.
4. **Continuously improve.** Preserve new discoveries and improve the implementation, recipe, verification and methodology.

A recipe should constrain the result only as much as necessary to preserve intent, while transferring as much useful knowledge as possible.

## What a recipe contains

| Question | Purpose |
| --- | --- |
| Intent | What must be achieved, and why? |
| Knowledge | What have we learned that will help? |
| Verification | How do we know we've achieved it? |

These are guiding questions, not mandatory headings. A good brief may already be a recipe. A recipe is a versioned entry point to useful knowledge, including existing evidence and reference materials. Maintain one authoritative statement of intent, distinguish essential requirements from optional approaches and synthesize only where it adds value. See the [starter](recipe/STARTER.md).

## Reuse knowledge, not just code.

Research, experimentation and debugging earn knowledge. A recipe preserves that intellectual work so another agent can make informed decisions without unnecessarily rediscovering it. Capture what worked, what failed, why it mattered and when the lesson applies. Link supporting evidence rather than duplicating it.

**Knowledge compression** means preserving consequential learning in a form that is economical to reuse. It is about useful decisions, not merely shorter text. A good recipe can help reduce repeated searches, experiments, tool calls and context consumption, or let agents invest the same resources in better results. The economic advantage depends on the quality, relevance and reuse of the knowledge; savings are not guaranteed.

## Verification is part of done.

The recipe defines what to prove; the implementation provides repeatable means to prove it. Reject meaningful departures from intent and accept equally valid alternatives. Use actual outcomes and appropriate technical or experiential evidence, not implementation similarity. For a feature transfer, verify its benefit within the destination's ordinary workflows and preserve existing behavior outside the intended change.

Before building, record the scope and revisions and inspect every supplied reference in full. Log what each one taught you and which decision it informs. Report process and outcomes separately. Both must pass to claim completion.

Build, verify, fix and repeat. Verify intended quality as well as technical correctness. Unresolved mandatory failures or unverified outcomes prevent completion. Report blockers and evidence honestly. Exact historical compatibility matters only when intended.

## Continuous improvement

Discover. Improve. Verify. Learn.

Capture discoveries during ordinary work, while their context and evidence are available. Add missing knowledge, clarify ambiguity, remove obsolete or redundant guidance, or leave a sufficient recipe unchanged. Challenge inherited guidance when new evidence warrants it. Fix ordinary coding defects locally; preserve transferable discoveries, not a catalog of mistakes.

Consider optional feedback and recursive self-improvement (RSI) when valuable. These capabilities respect explicit authorization, review, verification and recovery boundaries.

## Create a recipe.

Start with a whole project or a single feature, drawing on an idea, conversation, existing software, documentation, designs, experiments or other authorized sources. A code repository is not required. Use the [creation skill](skills/create-recipe/SKILL.md) or [starter](recipe/STARTER.md).

Review intent, knowledge, verification and rights before publication. Keep original software implementation code and unauthorized or sensitive material out of the recipe. Choose an explicit open license for public recipes; that license does not open-source the original implementation.

## Research

We evaluate knowledge transfer, intent fidelity and the cost of successfully verified outcomes. Early studies show bounded benefits of transferring prior evidence; the incremental value of written synthesis and the economics of reuse remain open questions. See the [research protocol](research/README.md).

## Contribute

Share transferable discoveries, ambiguities, evidence and improvements. See [contribution guidelines](CONTRIBUTING.md).

## Status and license

Version 0.2 (draft). Earlier studies remain historical evidence only within their measured scope. Feature transfer and economic benefits need further evaluation. Software is the tested domain so far; optional skill installation remains untested. See the [changelog](CHANGELOG.md).

First-party documentation, recipes, templates and skills in this repository are licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution and scope. Branding assets and third-party material retain their separate rights. This license does not cover original application implementations (including Airspace) or separately published recipe packages. Copies already shared under [CC BY 4.0](https://github.com/aiaworks/open-recipe/blob/1af9c4ad5278c96c19252805065c2bcee7b61387/LICENSE) remain available under those terms.

An AIA initiative.
