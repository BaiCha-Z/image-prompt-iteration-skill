# Requirement Interview

Before first prompt generation, clarify what the user wants the input image to become. Ask only the needed questions. Prefer one concise question at a time when the goal is unclear.

## Core Fields

Collect these fields:

- Target output: what the generated image should become.
- Input image role: strict reference, loose inspiration, source material, layout guide, product identity, pattern source, or another role.
- Must preserve: elements that should stay recognizable.
- May change: elements the model may redraw, stylize, rearrange, expand, flatten, recolor, or replace.
- Must not change: unacceptable failures.
- Output use: listing image, print asset, seamless texture, product mockup, background replacement, design exploration, or another use.
- Output specs: aspect ratio, size, background, tileability, realism level, camera or view constraints, style constraints.
- Success criteria: how the user will decide the result is good enough.
- Backend: manual, image2, nano banana, ComfyUI, or another tool.

## Question Strategy

Start with the most important missing field:

```text
What do you want this input image to become in the output?
```

Then ask targeted follow-ups:

```text
Which parts of the image must remain recognizable?
Which parts can the model change freely?
What failure would make the output unusable?
Where will the output be used?
Do you need a specific aspect ratio, flat view, seamless repeat, transparent background, or product preservation?
Which backend will you use for this round?
```

## Requirement Summary Template

After enough information is collected, summarize:

```text
Goal:
Input image role:
Must preserve:
May change:
Must not change:
Output use:
Output specs:
Success criteria:
Generation backend:
Assumptions:
```

Ask the user to confirm or correct the summary before writing the first prompt.

## Preset Detection

After the summary is confirmed, choose a strategy:

- Product image to flat or repeatable pattern.
- Product image to regenerated scene or listing image.
- Style transfer.
- Product variant.
- Material or colorway exploration.
- Background replacement.
- Custom transformation.

Presets speed up prompt writing but must never override the confirmed summary.
