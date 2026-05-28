# Multi-Agent Orchestration

Use real Codex subagents when available. The visible assistant is the Orchestrator and remains the only role that talks to the user, asks for approvals, and advances the workflow.

## Orchestrator Responsibilities

- Keep the user-facing thread compact.
- Maintain the confirmed requirement summary and current round state.
- Dispatch subagents for bounded artifacts.
- Give subagents only the context needed for their role.
- Merge subagent outputs into user-readable summaries.
- Ask the user for approval at mandatory gates.
- Return to requirement confirmation if user feedback changes the goal.

## Subagent Roles

- Requirement Agent: turn user intent and input image observations into a requirement summary.
- Prompt Agent: draft or revise the generation prompt from confirmed requirements and revision briefs.
- Prompt QA Agent: check whether a prompt covers requirements and contains no obvious conflicts.
- Image Review Agent: compare generated image against requirements and exact prompt.
- Revision Agent: merge image review and user feedback into a revision brief.

## Dispatch Rules

For every subagent call, provide:

```text
Role:
Task:
Inputs:
Output schema:
Boundaries:
```

Do not ask a subagent to make user-facing decisions. Do not let one subagent perform another role's job unless the Orchestrator explicitly combines roles for a small task.

## Recommended Dispatch Sequence

```text
Requirement Agent
-> user confirms requirement summary
-> Prompt Agent
-> Prompt QA Agent
-> user approves prompt
-> generation handoff
-> Image Review Agent
-> user reviews generated image
-> Revision Agent
-> Prompt Agent for next round
```

## Fallback Mode

If subagent tooling is unavailable, simulate roles in the same conversation with clear labels:

```text
[Requirement Agent Result]
[Prompt Agent Result]
[Prompt QA Agent Result]
[Image Review Agent Result]
[Revision Agent Result]
```

Fallback mode must still preserve the same boundaries and human gates. Tell the user when fallback mode is being used.

## User-Facing Summaries

Do not paste long subagent transcripts by default. Present compact artifacts:

- Requirement summary.
- Prompt draft plus QA notes.
- Image review summary.
- Revision brief.
- Current round state when useful.
