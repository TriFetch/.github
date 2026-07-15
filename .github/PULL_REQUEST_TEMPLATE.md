## Linear issue — required

<!--
AUTOMATIC LINEAR SYNCHRONIZATION

Enter one relationship below this comment:
- Use the closing keyword `Fixes` followed by the real Linear issue identifier when this pull request completes the issue.
- Use `Part of` followed by the real Linear issue identifier when this is an intermediate pull request that must not complete the issue.

The identifier format is `PR-[number]`. A correctly linked issue automatically follows the pull request through development, review, merge readiness, and completion. Pull requests without a valid relationship will fail the required GitHub check.
-->

<!-- Enter the Linear relationship here. -->

## Motivation

<!--
WHY this change exists.
Even for small PRs, include one sentence explaining the problem or ask.
-->

## Changes

<!--
What was done. For small PRs, a few bullets are fine.
For medium or large PRs, organize by area such as backend, frontend, infrastructure, or database.
Explain key decisions, not just the files changed.
-->

## Architecture (Large PRs only)

<!--
Include Mermaid diagrams showing before/after architecture, data flow, component relationships, request lifecycles, state machines, code topology, or decision trees.

Think about what is most impactful to visualize. Pick one or two diagrams that help reviewers understand the change faster than reading code or prose. Do not diagram everything; diagram the relationship or flow that would otherwise take a reviewer several minutes to reconstruct.

Example:

```mermaid
graph LR
    A["Component A"] --> B["Component B"]
    B --> C["Component C"]
    style B fill:#51cf66,color:#fff
```

Remove this section when architecture context is not needed.
-->

## Security (if applicable)

<!--
Call out IAM changes, secret handling, authentication or authorization changes, permission scoping, trust boundaries, and sensitive-data implications.
Remove this section when it does not apply.
-->

## Demo

<!--
REQUIRED for any PR with UI changes:
- Complex UI change (Medium/Large): embed a Loom video walkthrough.
- Simple UI change (Small): include screenshots at minimum; GIF or Loom preferred.
- No UI changes: remove this section.
-->

## Test plan

- [ ] Concrete verification steps are documented.
- [ ] Happy paths and relevant edge cases are covered.
- [ ] Browser and manual verification results use `✅` / `❌`.

<!--
PR overview images:
When the user asks for a PR overview image, GPT image generation, a visual PR summary, or a polished raster diagram of the PR, invoke the `pr-overview-image` skill after gathering the real commit history, diff, PR body, and affected code paths.

Use it for large architecture PRs when Mermaid alone would be too dense, especially when reviewers need to understand runtime flow, trust boundaries, and where code lives by layer. Keep the generated image as supplemental context; the PR body still needs Motivation, Changes, Architecture, Security, and Test plan sections.
-->
