# Currency Converter - Agentic SDLC

[![Agentic SDLC](https://img.shields.io/badge/workflow-agentic%20SDLC-blue)](#workflow-at-a-glance)
[![Tests](https://img.shields.io/badge/tests-Node.js%20built--in%20runner-brightgreen)](#testing)
[![License](https://img.shields.io/badge/license-not%20specified-lightgrey)](#license)

An example currency-converter application paired with a configurable, gated software-development workflow powered by GitHub Copilot agents.

## Contents

- [Project overview](#project-overview)
- [Key features](#key-features)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Workflow at a glance](#workflow-at-a-glance)
- [Repository structure](#repository-structure)
- [Agents](#agents)
- [Skills](#skills)
- [Generated artifacts](#generated-artifacts)
- [Configuration](#configuration)
- [Run a change request](#running-an-sdlc-change-request)
- [Example change request](#example-change-request)
- [Testing](#testing)
- [Pull request process](#pull-request-process)
- [Future enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## Project overview

**Agentic SDLC** is a way to coordinate software work through specialized AI agents, with explicit handoffs, review checkpoints, and completion gates. Instead of asking one agent to independently gather requirements, design, code, review, test, and publish a change, the workflow gives each stage a defined responsibility and requires evidence before work proceeds.

This repository demonstrates that approach with GitHub Copilot custom agents and skills. The workflow is described in [`SDLCWorkflowConfig.json`](SDLCWorkflowConfig.json), implemented through the agent definitions in [`.github/agents/`](.github/agents/) and guidance in [`skills/`](skills/), and governed by [`instructions/sdlc-workflow.instructions.md`](instructions/sdlc-workflow.instructions.md).

The repository also contains a small browser-based currency converter ([`index.html`](index.html), [`script.js`](script.js), and [`styles.css`](styles.css)). It is the example application that the workflow can change; it is separate from the workflow orchestration, which relies on Copilot Agent Mode rather than a standalone workflow server or command-line runner.

The converter uses fixed rates built into the application for USD, EUR, GBP, INR, and JPY. These are demonstration rates, not live market data.

## Key features

- **Multi-agent orchestration:** specialist agents handle requirements, architecture, design review, planning, implementation, code review, verification, and PR preparation.
- **Stage gating:** each stage has a completion gate. The workflow proceeds in order and stops when a gate fails or blocking ambiguity needs a human decision.
- **Artifact generation:** agents produce Markdown records for requirements, decisions, plans, reviews, verification, and PR preparation.
- **Traceability:** decisions and acceptance criteria flow from request through design, implementation, review, and verification.
- **Independent review checkpoints:** design review occurs before planning; code review occurs after implementation; verification checks acceptance criteria against evidence.
- **Governed GitHub PR preparation:** PR packaging is a distinct final stage. Branch creation, pushing, and PR creation each require separate, current authorization and a suitable runtime capability.

## Quick start

### Open the example application

No package installation or build step is required for the static converter:

1. Clone or open this repository in VS Code.
2. Open `index.html` in a browser (or use a local static-file server).
3. Enter an amount, choose the source and target currencies, then select **Convert**.

### Start an SDLC change

1. Open the repository in a VS Code version and Copilot setup that supports custom agents and Agent Mode.
2. Open Copilot Chat, switch to **Agent** mode, and select **SDLCOrchestrator**.
3. Describe the requested change and any constraints or product decisions.
4. Allow the orchestrator to follow the configured stages and record artifacts under `docs/sdlc/<run-id>/`.
5. Review and approve any questions or material scope/design decisions raised by the agents.

See [Running an SDLC change request](#running-an-sdlc-change-request) for the full procedure. Actual availability of Copilot features and repository tools depends on the VS Code environment and permissions.

## Architecture

The workflow configuration connects specialized agents and their stage-specific skills. Each agent reads the relevant request, repository context, and artifacts from earlier stages, then produces evidence for its own gate. The example application is the target of an implementation; it is not the workflow engine.

| Component | Role |
|---|---|
| **Workflow configuration** | Defines stage order, dependencies, assigned agent and skill, inputs, outputs, completion gates, artifact conventions, and execution policy. |
| **Agents** | Perform a bounded stage of work, produce its outputs, and report a gate decision or blocker. The orchestrator coordinates handoffs. |
| **Skills** | Provide detailed reusable instructions for how a stage should be performed and what its outputs should contain. |
| **Artifacts** | Preserve requirements, decisions, findings, plans, implementation evidence, checks, and final status for a particular run. |
| **Application code** | The browser-based currency converter that serves as an example project for change requests and tests. |

The orchestrator uses the configuration and workflow instructions as the source of process order. Specialized agents use the corresponding skill and relevant prior artifacts. Application changes are restricted to the Implementation stage; the review and verification stages assess the resulting diff rather than implementing it.

## Workflow at a glance

```mermaid
flowchart LR
    A[Requirements] --> B[Architecture]
    B --> C[Design Review]
    C --> D[Implementation Planning]
    D --> E[Implementation]
    E --> F[Code Review]
    F --> G[Verification]
    G --> H[GitHub Pull Request]
```

Every transition depends on satisfying the current stage's configured completion gate. Human approval is required for unresolved product scope or material architecture changes. The final stage prepares a PR package; repository mutations are not implied by completing earlier stages.

## Repository structure

```text
.
├── .github/
│   └── agents/                     # Copilot custom-agent definitions
├── .vscode/
│   └── settings.json               # Workspace VS Code settings
├── docs/
│   └── sdlc/                       # Generated run artifacts and workflow records
│       ├── currency-conversion-2026-11-25/
│       ├── github-pr-automation-2026-11-26/
│       └── workflow-dry-run-2026-11-26/
├── instructions/
│   └── sdlc-workflow.instructions.md # Shared workflow rules and stage policy
├── skills/
│   ├── architecture-design/
│   ├── code-review/
│   ├── design-review/
│   ├── github-pr/
│   ├── implementation/
│   ├── implementation-planning/
│   ├── pull-request/                # Legacy skill; not the configured final stage
│   ├── requirements-analysis/
│   └── verification/
├── tests/
│   ├── script.test.cjs              # Converter behavior and accessible UI checks
│   └── sdlc-workflow-config.test.cjs # Workflow, gate, and PR-policy contract tests
├── SDLCWorkflowConfig.json          # Reusable workflow definition and policy
├── index.html                       # Converter page structure
├── script.js                        # Converter validation and calculations
├── styles.css                       # Responsive converter styling
└── README.md
```

The `docs/sdlc/` folders contain representative prior run records. Names and the level of detail can vary between runs; see [Generated artifacts](#generated-artifacts).

## Agents

| Agent | Responsibility |
|---|---|
| **SDLCOrchestrator** | Coordinates the configured stage sequence, routes relevant context and artifacts, checks gates, tracks blockers, and reports final status. |
| **RequirementAnalyst** | Turns the request into agreed scope, constraints, assumptions, open questions, and testable acceptance criteria. |
| **ArchitectureAgent** | Proposes a repository-aware technical design, documents trade-offs and risks, and traces the design to requirements. |
| **DesignReviewAgent** | Independently checks requirements and architecture for coverage, feasibility, consistency, and risk before planning. |
| **ImplementationPlanner** | Creates an ordered, testable implementation plan with impacted areas, dependencies, and validation strategy. |
| **ImplementationAgent** | Implements the approved plan, adds or updates relevant tests, and records changes and validation evidence. |
| **CodeReviewAgent** | Reviews the actual diff against requirements and design, prioritizes actionable correctness risks, and records a review decision. |
| **VerificationAgent** | Assesses acceptance criteria against the reviewed change and reports exact checks, evidence, and limitations. |
| **PRAgent** | Prepares an evidence-based PR package and performs a repository action only when its specific authorization and capability are available. |

Agent definitions are in [`.github/agents/`](.github/agents/). The configured `github-pull-request` stage is handled by `PRAgent`.

## Skills

| Skill | Purpose |
|---|---|
| [`requirements-analysis`](skills/requirements-analysis/SKILL.md) | Establishes scope and creates clear, testable requirements. |
| [`architecture-design`](skills/architecture-design/SKILL.md) | Develops a repository-aware design that traces to approved requirements. |
| [`design-review`](skills/design-review/SKILL.md) | Independently assesses the proposed requirements and design before planning. |
| [`implementation-planning`](skills/implementation-planning/SKILL.md) | Converts accepted design into ordered tasks and a verification plan. |
| [`implementation`](skills/implementation/SKILL.md) | Guides focused implementation and relevant regression tests. |
| [`code-review`](skills/code-review/SKILL.md) | Reviews the implementation diff for correctness and regression risks. |
| [`verification`](skills/verification/SKILL.md) | Checks acceptance criteria and reports reproducible verification evidence. |
| [`github-pr`](skills/github-pr/SKILL.md) | Governs PR discovery, evidence, authorization, draft preparation, and any permitted PR effects. |

[`skills/pull-request/`](skills/pull-request/SKILL.md) is retained as a legacy skill. It is not the active final-stage registration; the workflow config uses `github-pull-request`.

## Generated artifacts

Each run stores its records under the configured artifact root and a unique run identifier:

```text
docs/sdlc/<run-id>/
```

Artifacts are Markdown by default and should identify the project and run, preserve evidence and decision history, and link findings to their dispositions. Depending on the change, a run may include:

| Example artifact | Contents |
|---|---|
| `requirements.md` | Scope, constraints, assumptions, open questions, and acceptance criteria. |
| `architecture.md` | Proposed components and interactions, key decisions, risks, and requirement traceability. |
| `design-review.md` | Review findings, severity, dispositions, residual risks, and acceptance/revision decision. |
| `implementation-plan.md` | Ordered tasks, affected files or components, completion conditions, and test plan. |
| `code-review.md` | Findings against the actual diff, dispositions, limitations, and review decision. |
| `verification-report.md` | Acceptance-criteria results, exact commands/checks and evidence, plus limitations. |
| `pull-request.md` | Draft PR title/body, checks, reviewer checklist, and artifact references when prepared. |
| `sdlc-status.md` | Run-level stage status, gate outcomes, artifact index, blockers, and final PR status. |

These are representative names, not a rigid filename schema in the configuration. Existing runs use variants such as `impl-plan.md`, `implementation-notes.md`, `pr-summary.md`, and `verification-report.md`. The active PR agent may prepare `pull-request.md` or an equivalent package; it reports a URL only after successful creation. Never treat a draft as a created PR.

## Configuration

[`SDLCWorkflowConfig.json`](SDLCWorkflowConfig.json) is the workflow source of truth. It currently has schema version `1.0` and contains:

- **Workflow metadata and project context:** name, description, reusability, project name, repository context, and other project-specific constraints. The project context is configurable and should not be mistaken for product requirements.
- **Stages:** ordered stage identifiers and names, assigned agent and skill paths, expected inputs and outputs, and each `completionGate`.
- **Dependencies:** each stage's `dependsOn` list; the configured stages form a mandatory sequential chain from requirements through `github-pull-request`.
- **Gates:** the explicit completion criteria for each stage. The orchestrator stops on gate failure; unresolved blocking ambiguity is raised rather than guessed.
- **`artifactRoot`:** currently `docs/sdlc`, under `workflow.projectContext`. The run convention appends `<run-id>/`.
- **`executionPolicy`:** rules including mandatory sequence, stopping on gate failure, human approval for scope/architecture changes, implementation only at its designated stage, preserving project conventions, and requiring repository capability for PR creation.
- **`artifactConventions`:** Markdown by default, project/run metadata, and preservation of evidence and decision history.

To adapt the workflow, update project context and stage definitions deliberately, keep agent/skill paths valid, and maintain the contract tests in [`tests/sdlc-workflow-config.test.cjs`](tests/sdlc-workflow-config.test.cjs). A PR stage must remain the single active PR-purpose final stage.

## Running an SDLC change request

1. **Open the repository** in VS Code with Copilot custom agents and Agent Mode available.
2. **Select the orchestrator:** in Copilot Chat, switch to Agent mode and choose **SDLCOrchestrator**.
3. **Describe the change:** include the outcome you want, constraints, and relevant context. Separate known facts from desired behavior.
4. **Review requirements:** answer any blocking questions and confirm scope and acceptance criteria before design proceeds.
5. **Follow the gates:** let agents proceed in order through architecture, design review, implementation planning, implementation, code review, and verification. Review proposed decisions and resolve blockers; do not ask the workflow to skip a failed gate.
6. **Inspect artifacts and changes:** review the run folder, final status, implementation diff, and exact verification results.
7. **Handle the PR stage explicitly:** request draft preparation or separately authorize specific repository actions if appropriate. Branch creation, push, and PR creation are independent actions; authorization for one does not authorize the others.

The workflow expects the orchestrator to stop on a failed gate, preserve prior evidence when artifacts are revised, and report unavailable tools or checks honestly. If repository access, complete evidence, a permitted capability, or matching authorization is missing, the safe outcome is a draft or blocked report—not an implied PR.

## Example change request

> Add a Reset button to the Currency Converter.

This is a request example, not a claim that the current converter has a reset feature. The agents should first clarify what “reset” means (for example, which amount, currencies, validation state, and result should be restored) rather than inventing product behavior. A run could generate:

| Stage | Example artifact or evidence |
|---|---|
| Requirements | `requirements.md` describing reset behavior and observable acceptance criteria; `open-questions.md` if a decision is still needed. |
| Architecture | `architecture.md` describing the affected form state and reset interaction. |
| Design Review | `design-review.md` with findings, dispositions, and an accepted/revise/blocked decision. |
| Implementation Planning | `implementation-plan.md` with code/test tasks mapped to acceptance criteria. |
| Implementation | Updated converter source and tests, plus `implementation-summary.md` or equivalent. |
| Code Review | `code-review.md` with findings and an explicit review decision. |
| Verification | `verification-report.md` mapping each reset criterion to test or inspection evidence. |
| GitHub Pull Request | `pull-request.md` or equivalent title/body and checklist; a created PR URL only if creation is separately authorized and succeeds. |

The orchestrator should also maintain `sdlc-status.md` (or an equivalent run index) showing stage status, gate decisions, artifact paths, checks, and blockers.

## Testing

Tests use Node.js's built-in test runner; there is no package manifest or dependency installation step in this repository. From the repository root, run:

```sh
node --test tests/script.test.cjs tests/sdlc-workflow-config.test.cjs
```

The current tests cover converter input validation, conversions and formatting, result context, accessible/responsive markup, and workflow configuration/PR policy contracts. To run either test file independently:

```sh
node --test tests/script.test.cjs
node --test tests/sdlc-workflow-config.test.cjs
```

The workflow tests validate configuration and documented safety contracts; they do not execute the Copilot agents or create a GitHub pull request.

## Pull request process

The final configured stage is **GitHub Pull Request** (`github-pull-request`), handled by `PRAgent`. It validates the verified diff and upstream gate evidence, records repository/worktree context, and prepares a concise package with motivation, implementation, test results, limitations, and reviewer notes.

The stage is fail-closed for repository mutations:

- **Branch creation**, **push**, and **PR creation** are separate effects.
- Each requires its own current, attributable, scope-matched authorization: `branch_create_authorized`, `push_authorized`, and `pr_create_authorized`.
- A verified change, framework approval, or PR draft does not grant any of those permissions.
- The agent must have a suitable runtime capability, and must re-check repository, diff, and gate evidence immediately before an authorized effect.
- Dirty or ambiguous worktree state, stale/mismatched evidence, missing capability, or missing authorization blocks the relevant mutation. Existing work is not silently discarded or rewritten.
- Outcomes are reported as `draft`, `blocked`, `failed`, `partial`, or `created`. A PR URL is included only for a successfully created PR.

If publication is not explicitly authorized or supported, the workflow can still provide a draft when the available evidence permits it. The PR stage does not claim that a branch was pushed or a PR created when that did not happen.

## Screenshots

Add screenshots when available. These placeholders intentionally do not point to checked-in image files yet.

> **Application screenshot placeholder:** capture the converter interface and add it as `docs/screenshots/currency-converter.png`.

> **Workflow/artifact screenshot placeholder:** capture a Copilot Agent Mode run or its generated artifact index and add it as `docs/screenshots/sdlc-workflow.png`.

## Future enhancements

- Add a real-browser end-to-end test and documented accessibility checks for the converter.
- Add workflow schema validation and a lightweight local validator for agent/skill paths and artifact conventions.
- Provide example run templates or a reusable artifact index for new SDLC requests.
- Add CI to run the Node test suite on proposed changes.
- Add screenshots and a clearly selected license once project owners decide to publish them.
- Extend project context safely for additional applications and repositories.

## Contributing

Contributions are welcome. Before changing the workflow, review [`SDLCWorkflowConfig.json`](SDLCWorkflowConfig.json), [`instructions/sdlc-workflow.instructions.md`](instructions/sdlc-workflow.instructions.md), the affected agents and skills, and the relevant tests.

For changes:

1. Keep the scope focused and preserve existing conventions.
2. Update workflow documentation or configuration alongside related behavior changes.
3. Add or adjust focused tests for new behavior or workflow contracts.
4. Run `node --test tests/script.test.cjs tests/sdlc-workflow-config.test.cjs` and report the result.
5. For an Agentic SDLC change, follow the configured stage gates; do not claim unrun checks or PR actions.

## License

No `LICENSE` file or license grant is currently present in this repository. All rights are reserved by default; do not assume permission to reuse or redistribute the project. A license should be added by the project owner before granting reuse rights.
