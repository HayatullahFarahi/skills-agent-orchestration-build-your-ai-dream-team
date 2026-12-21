# Project Pulse agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate four custom agents
defined under `.github/agents/`:

| Agent | Model | Definition | Responsibility |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 | `.github/agents/orchestrator.agent.md` | Coordinates the team, turns the plan into phases, assigns non-overlapping file scopes, sequences dependent work, and verifies the integrated Project Pulse dashboard. |
| **Planner** | Claude Opus 5.5 | `.github/agents/planner.agent.md` | Researches the repository and requirements, identifies risks and edge cases, and produces an ordered implementation plan with dependencies, parallel work, validation expectations, and file ownership. |
| **Coder** | GPT-5.5 | `.github/agents/coder.agent.md` | Implements the dashboard's static application files and assigned support configuration with clear, deterministic, testable behavior, then validates the result. |
| **Designer** | Gemini 3.7 Flash | `.github/agents/designer.agent.md` | Defines the UI/UX, accessibility, information hierarchy, responsive behavior, and polished visual treatment for Project Pulse, including cards, status badges, priority cues, and consistent styling. |

The workflow begins with the Orchestrator asking the Planner for a
repository-aware plan. The Orchestrator then divides that plan into safe phases
and delegates design and implementation work to the Designer and Coder. Tasks
with independent file scopes can run in parallel, while tasks with shared files,
dependencies, or required approvals run sequentially. Finally, the
Orchestrator validates that the pieces work together and reports the completed
Project Pulse dashboard and handoff details.
