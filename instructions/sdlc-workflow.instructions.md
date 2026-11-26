---
description: Rules for running the reusable, gated Agentic SDLC workflow.
---

# Agentic SDLC workflow instructions

## Workflow order

Use the workflow defined in `SDLCWorkflowConfig.json` and execute every stage in this order:

1. Requirements
2. Architecture
3. Design Review
4. Implementation Planning
5. Implementation
6. Code Review
7. Verification
8. Pull Request

Do not skip, combine, or reorder stages. The orchestrator owns handoffs and must confirm the current stage's completion gate before moving forward.

## Project and run setup

- Treat `projectContext` in the workflow config as replaceable project metadata, not as requirements or implementation instructions. Do not infer behavior or technology from a project name.
- Before a run, identify the requested change, repository root, applicable project instructions, existing conventions, and any explicit constraints.
- Use a unique run identifier and store workflow artifacts under `<artifactRoot>/<run-id>/` (default: `docs/sdlc/<run-id>/`). Keep artifacts in the repository only when appropriate for that project; otherwise report their location.
- Maintain a run index with stage status, artifact references, gate decisions, and blockers. Preserve decision and finding history when revising artifacts.
- When a request is too small to warrant lengthy documentation, keep each artifact concise while still recording the gate evidence.

## Stage gates and handoffs

- Each stage uses its matching agent and skill. Inputs must include the relevant prior artifacts and project context.
- A stage is complete only when its configured gate is satisfied and its expected outputs are available. Mark incomplete or blocked work accurately.
- On a failed gate, stop forward progression. Route the issue back to its owning stage, record the reason and disposition, then re-evaluate the gate.
- Surface unresolved ambiguity, missing access, failed checks, and unavailable tools explicitly. Do not fabricate decisions, test results, or successful outcomes.
- Keep requirements, design decisions, plan tasks, implementation changes, review findings, and verification evidence traceable to one another.

## Scope and change control

- Do not write application code before the Implementation stage.
- Implement only the approved scope and plan. Obtain user approval before material scope changes or consequential product/architecture decisions.
- Preserve existing project behavior and local conventions; avoid unrelated edits and dependencies.
- Keep security, privacy, accessibility, compatibility, and operational concerns proportionate to the project and change.

## Review, verification, and PR

- Design Review and Code Review are distinct gates; passing one does not satisfy the other.
- Verification must evaluate acceptance criteria against evidence and list the exact checks run, not run, or blocked.
- Pull Request preparation is the final stage. Creating/publishing a PR, pushing changes, or other repository side effects requires explicit authorization and a suitable integration. If unavailable, deliver a ready-to-use PR title and description and state that no PR was created.

## Completion report

At the end of the run, report the final status, artifact locations, stage gate outcomes, tests/checks and results, unresolved risks or blockers, and PR status. Use direct links where the host supports them.
