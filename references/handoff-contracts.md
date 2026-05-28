# Handoff Contracts

Use these contracts to keep subagent work bounded and easy to merge.

## Common Envelope

Every subagent dispatch should include:

```text
Role:
Task:
Inputs:
Expected output:
Boundaries:
```

Every subagent result should be treated as a draft artifact. The Orchestrator decides what to show the user and what stage comes next.

## Requirement Handoff

Inputs:

```text
User goal:
Input image or image description:
Known backend:
Known output constraints:
```

Output:

```text
Requirement Summary:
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

Next step: Orchestrator asks user to confirm or correct the summary.

## Prompt Handoff

Inputs:

```text
Confirmed requirement summary:
Backend:
Round number:
Revision brief:
Prompt growth decision:
```

Output:

```text
Prompt Draft:
Backend:
Prompt:
Notes:
```

Next step: Orchestrator sends prompt draft to Prompt QA Agent.

## Prompt QA Handoff

Inputs:

```text
Confirmed requirement summary:
Prompt draft:
Backend:
```

Output:

```text
Prompt QA:
Coverage:
Gaps:
Conflicts:
Risky wording:
Recommended edits:
Decision:
```

Next step: If Decision is `revise`, Orchestrator asks Prompt Agent for a revised draft or applies a small edit. If Decision is `pass`, Orchestrator presents the prompt and QA notes to the user.

## Image Review Handoff

Inputs:

```text
Confirmed requirement summary:
Exact prompt used:
Input image or image description:
Generated image or image description:
Backend/settings:
```

Output:

```text
Image Review:
Satisfied:
Not satisfied:
Uncertain:
Overall:
```

Next step: Orchestrator asks user for image feedback before revision planning.

## Revision Handoff

Inputs:

```text
Confirmed requirement summary:
Current prompt:
Prompt QA:
Image review:
User feedback:
```

Output:

```text
Revision Brief:
Keep:
Current focus:
Change:
Strengthen:
Remove or avoid:
Drop or de-emphasize:
Prompt growth decision:
Reason:
Open decisions:
Instruction to Prompt Agent:
```

Next step: Orchestrator either asks the user to resolve open decisions or dispatches Prompt Agent with the revision brief.
