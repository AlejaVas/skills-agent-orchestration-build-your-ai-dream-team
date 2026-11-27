# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that builds Mona's Project Pulse dashboard.

## Orchestrator

- **Name:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer. It breaks the project into phases, assigns non-overlapping file scopes, manages parallel and sequential work, and verifies the integrated dashboard.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Name:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Name:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Leads the UI/UX work, including accessibility, responsive layout, visual hierarchy, project cards, status badges, priority treatment, and polished dashboard styling.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Name:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and support configuration within the files assigned by the Orchestrator, with explicit, testable behavior and validation.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)
