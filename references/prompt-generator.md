# Prompt Generator

Generate prompts only from a confirmed requirement summary. For later rounds, use the confirmed summary plus the exact prompt, automatic review, and user feedback from the previous round.

## First Prompt Structure

Use this structure unless the backend requires a different shape:

```text
Task:
Use the input image as:
Preserve:
Change or generate:
Avoid:
Output requirements:
Backend-specific instructions:
```

For natural-language models, merge the sections into a fluent prompt if that improves compliance. Preserve the meaning of each section.

## Revision Prompt Structure

For revisions, keep the prompt anchored to the same confirmed summary and add only targeted corrections:

```text
Continue using the same input image and goal.
Keep:
Fix these issues from the previous output:
- ...
Strengthen these constraints:
- ...
Do not introduce:
- ...
Output requirements:
```

## Prompt Growth Control

Treat the confirmed requirement summary as the stable anchor. Treat previous-round failures as temporary diagnosis. Do not let prompts grow just because another round happened.

Prompt length may grow only when added detail directly addresses observed failures and improves alignment with the confirmed requirements. If the prompt grows while output quality stagnates or drifts, rebalance the prompt instead of adding more constraints.

Use the Revision Agent's prompt growth decision:

- `add detail`: Add the minimum useful detail needed to fix the current failure.
- `keep similar length`: Preserve the effective structure and adjust wording around the current focus.
- `rebalance / reduce`: Rebuild a cleaner prompt from the confirmed requirements, effective prior wording, and the top current issues. Remove repeated, stale, low-value, or conflicting historical constraints.

Each revised prompt should preserve the user's core requirements, but it should not mechanically append every historical failure to the previous prompt.

## General Rules

- State the transformation goal plainly.
- Identify the input image role.
- Name must-preserve elements explicitly.
- Name allowed changes explicitly.
- Name forbidden changes explicitly.
- Include output format and visual constraints.
- Include model-specific notes only when the backend requires them.
- Keep revision prompts focused on observed failures.
- Avoid adding new creative directions unless the user asks.
- If requirements conflict, ask the user before drafting the prompt.
- Avoid accumulating constraints across rounds unless the added detail has a clear benefit.

## Preset: Product Image To Flat Or Repeatable Pattern

Use when the user wants a photographed, rolled, angled, folded, or physical product image transformed into a clean pattern, print asset, or repeatable design.

Emphasize:

- Flatten perspective when requested.
- Preserve motif identity, colors, text, borders, and spacing.
- Remove product curvature, shadows, and physical folds when requested.
- Create clean edges or seamless repeat when requested.
- Avoid inventing unrelated motifs.
- Avoid distorting readable text.

## Preset: Product Image To Regenerated Scene

Use when the user wants to keep a product or main subject while regenerating background, environment, props, or commercial scene.

Emphasize:

- Keep the subject's position, proportions, material, visible details, and identity.
- Generate only allowed regions when masks or protected zones are involved.
- Avoid moving, redrawing, repairing, or extending protected product content.
- Make the background compatible with the product style and use case.
- Avoid placing props over the protected subject.

## Other Common Strategies

For style transfer, separate content preservation from style changes.

For product variants, specify which attributes may change and which define product identity.

For material or colorway exploration, lock geometry and pattern unless the user permits changes.

For background replacement, define subject protection and background scope.

For custom transformations, derive a concise strategy from the confirmed requirement summary.
