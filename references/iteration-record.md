# Iteration Record

Keep iteration records concise by default. Store the record in the conversation unless the user asks to save it as a file.

## Session State

Use this format:

```text
Session:
Input images:
Backend:
Confirmed requirements:
Current status:
```

## Round State

Use this format for each round:

```text
Round:
Prompt draft:
Prompt QA:
Approved prompt:
Generated image:
Image review:
User feedback:
Revision brief:
Prompt growth decision:
Status:
```

## Compact User-Facing Record

When summarizing for the user, prefer:

```text
Task goal:
Confirmed requirement summary:
Current round:
Approved prompt:
Main output issues:
User feedback:
Revision brief:
Prompt growth decision:
Next action:
```

## Update Rules

- Add a round only after a generated image has been reviewed or the user explicitly asks to record a prompt-only round.
- Keep subagent outputs summarized; do not paste full subagent transcripts by default.
- Keep user feedback in the user's own terms when possible.
- Mark the final prompt only when the user accepts it or asks to stop iterating.
- If the user changes the core goal, start a new requirement summary instead of blending unrelated goals into the same record.

## Persistent Records

If the user asks to save the record, save it as Markdown in the workspace. Use a descriptive filename such as:

```text
image-prompt-iteration-YYYY-MM-DD-topic.md
```
