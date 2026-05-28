# Backend Adapters

Treat generation backends as interchangeable adapters. Version 1 uses manual handoff by default.

## Adapter Selection

Ask which backend the user will use when it matters:

- manual
- image2
- nano banana
- ComfyUI
- another tool

If the user has no preference, use `manual`.

## Manual Adapter

Use this flow:

1. Provide the approved prompt.
2. Include any input-image notes the user must apply in the generation tool.
3. Ask the user to run the selected image model.
4. Ask the user to return the generated image and any relevant settings.

Manual handoff output:

```text
Approved prompt:
Input image notes:
Suggested settings, if known:
Please run this in your chosen image-to-image tool and return the generated image for review.
```

## Future API Adapter Contract

Future adapters should define:

- Required credentials or local endpoint.
- Required input images.
- Prompt field.
- Optional negative prompt or constraint field.
- Model parameters.
- Output artifact path or image object.
- Metadata useful for revision, such as seed, model name, strength, denoise, CFG, sampler, or resolution.

## ComfyUI Adapter Notes

For ComfyUI, record:

- Workflow path.
- Input image node.
- Prompt node.
- Negative prompt node if present.
- Output image path.
- Parameters that affect prompt compliance.

Do not assume ComfyUI automation exists unless the user has provided the workflow and execution method.
