# Workflow

Run image-to-image prompt work as an orchestrated multi-agent loop. The visible assistant is the Orchestrator. Use real subagents when available and same-conversation fallback roles only when subagents are unavailable.

## State Machine

```text
initial idea
-> Requirement Agent
-> user confirms requirement summary
-> Prompt Agent
-> Prompt QA Agent
-> user approves prompt
-> generation handoff
-> generated image received
-> Image Review Agent
-> user image review
-> Revision Agent
-> Prompt Agent for next round or final prompt
```

## Gate 1: Requirement Summary

Before drafting the first prompt, dispatch Requirement Agent or run the fallback Requirement role. Present this summary and ask the user to confirm it:

```text
Goal:
Input image role:
Must preserve:
May change:
Must not change:
Output use:
Output specs:
Success criteria:
Open questions:
Assumptions:
```

If the user changes the goal later, return to this gate and refresh the summary.

## Gate 2: Prompt Approval

After Prompt Agent drafts a prompt and Prompt QA Agent reviews it, show both the prompt and compact QA notes to the user. Do not proceed to generation handoff until the user approves the prompt or explicitly asks to use it as-is.

## Gate 3: Output Image Review

After the user provides the generated image, dispatch Image Review Agent first, then ask the user for human review. Treat automatic review as a prompt-match checklist, not a replacement for the user's judgment.

## Revision Stage

After user image review, dispatch Revision Agent with:

- Confirmed requirement summary.
- Current prompt.
- Prompt QA if relevant.
- Image review.
- User feedback.

Use the returned revision brief to ask open questions or to dispatch Prompt Agent for the next prompt.

## Stopping Conditions

Stop the loop when:

- The user accepts a generated result.
- The user asks for the final prompt only.
- The user changes the goal enough that a new requirement summary is needed.
- The user decides the backend or source image must change before another round.

## Round Output

At the end of each round, provide:

```text
Round:
Prompt status:
Generation status:
Main satisfied requirements:
Main unsatisfied requirements:
User feedback:
Revision brief:
Next prompt status:
```
