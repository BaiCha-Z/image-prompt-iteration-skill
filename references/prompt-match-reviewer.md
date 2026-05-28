# Prompt Match Reviewer

Review generated images for whether they satisfy the confirmed requirement summary and the exact prompt used. This is not a general beauty critique.

## Inputs To Compare

Use all available inputs:

- Confirmed requirement summary.
- Exact prompt used for the round.
- Input image, when preservation or transformation depends on it.
- Generated output image.
- Backend or settings, if the user provided them.

## Review Priorities

Check in this order:

1. Hard constraints from the confirmed summary.
2. Hard constraints from the exact prompt.
3. Must-preserve visual elements.
4. Must-not-change or forbidden elements.
5. Output specs such as aspect ratio, flatness, tileability, background, clarity, or subject protection.
6. Soft style and quality preferences.

## Output Format

Return:

```text
Satisfied:
- ...

Not satisfied:
- Prompt requirement: ...
  Output behavior: ...
  Severity: high | medium | low
  Next prompt revision: ...

Uncertain:
- Item needing user judgment: ...

Next revision focus:
1. ...
2. ...
3. ...
```

## Severity Guide

- High: violates the main goal, protected content, output usability, or a hard forbidden item.
- Medium: partially satisfies the prompt but needs correction for production usefulness.
- Low: minor quality, style, or polish issue that does not block the main goal.

## Revision Guidance Rules

- Convert each not-satisfied item into a concrete prompt change when possible.
- Keep revision guidance specific and observable.
- If the generated image fails because the backend likely cannot follow the instruction reliably, say so.
- Suggest a stronger prompt constraint, backend setting, mask/workflow change, or manual intervention when prompt text alone may not solve the issue.
- Ask the user to review uncertain items before using them as hard constraints.
