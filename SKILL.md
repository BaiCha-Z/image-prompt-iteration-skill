---
name: image-prompt-iteration
description: Guide image-to-image generation through a multi-agent iterative prompt workflow. Use when the user wants to regenerate an input image with image2, nano banana, ComfyUI, or another image model; discuss requirements before the first prompt; dispatch subagents for requirement synthesis, prompt drafting, prompt QA, generated-image review, or revision planning; compare outputs against the prompt; or run a repeated prompt-generation, human-review, image-review, and prompt-revision cycle.
---

# Image Prompt Iteration

Use this skill to coordinate image-to-image prompt iteration. Treat the visible assistant as the Orchestrator: it talks to the user, maintains state, dispatches bounded subagents when available, merges their artifacts, and asks for required user approvals.

Do not treat this as a one-shot prompt writer. The workflow must clarify the user's desired transformation, create a confirmed requirement summary, draft a prompt, run prompt QA, wait for user approval, review the generated image against the prompt, collect user feedback, and revise the prompt for the next round.

## Required Flow

1. Read `references/workflow.md`.
2. Read `references/multi-agent-orchestration.md` before deciding whether to dispatch real subagents or use same-conversation fallback roles.
3. If the user has not confirmed a requirement summary, read `references/requirement-interview.md`, then use the Requirement Agent instructions in `references/agent-prompts.md`.
4. After the requirement summary is confirmed, use the Prompt Agent instructions in `references/agent-prompts.md` and the schemas in `references/handoff-contracts.md` to draft the current prompt.
5. Run Prompt QA before asking the user to approve the prompt.
6. Ask the user to approve or revise the prompt before image generation.
7. Use `references/backend-adapters.md` to decide how generation happens. Version 1 defaults to manual handoff.
8. After the user provides a generated image, use the Image Review Agent instructions to compare the output against the confirmed requirements and exact prompt used.
9. Ask for the user's output-image review.
10. Use the Revision Agent instructions to merge automatic review and user feedback into a revision brief.
11. Read `references/iteration-record.md` when a concise state summary is useful or when the user asks to preserve the iteration state.
12. Generate the next prompt revision or finalize the accepted prompt.

## Human Review Gates

Never skip these gates:

- Requirement summary approval before first prompt generation.
- Prompt approval before image generation.
- User review of the generated image before finalizing or moving to the next round.

Subagents may recommend actions, but only the Orchestrator may ask the user for confirmation or advance the workflow.

## Operating Rules

- Prefer real Codex subagents when available for Requirement, Prompt, Prompt QA, Image Review, and Revision roles.
- Fall back to clearly labeled same-conversation role sections only if subagent tooling is unavailable.
- Give each subagent a narrow task, explicit inputs, an output schema, and clear boundaries.
- Treat built-in presets as helpers, not boundaries.
- If the task does not match a preset, create a custom strategy from the confirmed requirements.
- Review generated images for prompt match, not general taste alone.
- Convert every not-satisfied review item into a concrete next-prompt revision when possible.
- If a failure looks like a model or backend limitation, say so and suggest a prompt constraint, backend setting, or manual intervention.
