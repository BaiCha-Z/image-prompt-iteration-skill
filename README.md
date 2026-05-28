# Image Prompt Iteration Skill

A Codex skill for running image-to-image prompt iteration as a structured, multi-agent workflow.

This skill is designed for workflows where an input image is regenerated through an image model, then repeatedly improved by comparing the generated output against the prompt and the user's intent.

## What It Does

`image-prompt-iteration` turns a messy image generation loop into a gated process:

1. Discuss the user's visual goal.
2. Produce a confirmed requirement summary.
3. Draft a generation prompt.
4. Run prompt QA before generation.
5. Hand the prompt to a generation backend.
6. Review the generated image against the prompt.
7. Collect human feedback.
8. Convert feedback into a revision brief.
9. Generate the next prompt.

The visible assistant acts as the Orchestrator. It can dispatch separate agents for:

- Requirement synthesis
- Prompt drafting
- Prompt QA
- Generated image review
- Revision planning

If subagent tooling is unavailable, the skill falls back to clearly labeled same-conversation roles.

## Example Use

```text
Use $image-prompt-iteration.
I have a photo of a rolled ribbon with red hearts and love text.
I want to turn it into a horizontal single-row flat print pattern.
```

The skill should not immediately write a final prompt. It first creates a requirement summary and asks for confirmation.

## Human Review Gates

The workflow keeps three mandatory user approvals:

- Requirement summary approval before first prompt generation.
- Prompt approval before image generation.
- User review of the generated image before finalizing or revising.

Automatic review helps organize feedback, but it does not replace human judgment.

## File Structure

```text
image-prompt-iteration/
  SKILL.md
  agents/
    openai.yaml
  references/
    agent-prompts.md
    backend-adapters.md
    handoff-contracts.md
    iteration-record.md
    multi-agent-orchestration.md
    prompt-generator.md
    prompt-match-reviewer.md
    requirement-interview.md
    workflow.md
```

## Installation

Copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse -Force "image-prompt-iteration-skill" "$env:USERPROFILE\.codex\skills\image-prompt-iteration"
```

If you already have an installed version, copy the files into:

```text
C:\Users\<you>\.codex\skills\image-prompt-iteration
```

Then restart Codex or open a new conversation so the skill metadata is reloaded.

## Validation

If you have Codex's `skill-creator` validation script available, run:

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "$env:USERPROFILE\.codex\skills\image-prompt-iteration"
```

Expected output:

```text
Skill is valid!
```

## Backend Model

Version 1 defaults to manual image generation:

```text
Prompt Agent drafts prompt
User runs image2 / nano banana / ComfyUI / another tool
User returns generated image
Image Review Agent checks prompt match
```

The backend layer is intentionally adapter-friendly. Future adapters can automate generation through:

- OpenAI image APIs
- ComfyUI workflows
- Nano banana or other image-to-image services
- Local model runners

Each adapter should return the generated image path plus useful metadata such as model, seed, strength, size, and settings.

## Design Principles

- Keep the user-facing thread compact.
- Keep roles separate.
- Do not let prompt writing modify confirmed requirements.
- Review generated images against the prompt, not general taste alone.
- Convert each failed output into a concrete next-prompt revision.
- Preserve human approval before generation and before finalization.

## Status

This repository contains the skill files only. It does not include a generation API adapter yet.

