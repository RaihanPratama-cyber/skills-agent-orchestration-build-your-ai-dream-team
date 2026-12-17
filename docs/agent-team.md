# Project Pulse agent team

The Project Pulse team combines coordination, planning, implementation, and design so each part of the dashboard work has a clear owner.

## Orchestrator

- **Model:** Claude Opus 5.5
- **Responsibility:** Coordinates the team, decomposes goals, delegates tasks, sequences work, verifies outputs, and manages handoffs.
- **Agent file:** `.github/agents/orchestrator.agent.md`

## Planner

- **Model:** Claude Opus 5.5
- **Responsibility:** Defines the plan, requirements, scope, milestones, risks, and acceptance criteria in `docs/project-plan.md`.
- **Agent file:** `.github/agents/planner.agent.md`

## Coder

- **Model:** GPT-5.5
- **Responsibility:** Implements `app/index.html` as a standalone semantic HTML page with embedded CSS and JavaScript.
- **Agent file:** `.github/agents/coder.agent.md`

## Designer

- **Model:** Gemini 3.7 Flash
- **Responsibility:** Refines visual design, layout, typography, spacing, accessibility, and responsive behavior.
- **Agent file:** `.github/agents/designer.agent.md`

## How the team works together

The Orchestrator starts by delegating goal breakdown and requirements to the Planner. It turns the plan into sequenced tasks with clear file ownership, then hands design guidance to the Designer and implementation work to the Coder. The Orchestrator manages handoffs by sharing the relevant plan, constraints, and completed outputs between agents, keeping dependent work in sequence and running independent work in parallel only when scopes do not overlap. After the work is integrated, the Orchestrator verifies that the result meets the plan and acceptance criteria, resolves gaps through further delegation, and reports the outcome.
