# Agent team

I will build Mona's Project Pulse dashboard with the following custom agent team, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Copilot Fusion | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered phases, delegates work with explicit file scopes, and verifies the integrated result. It does not implement the dashboard directly. | `.github/agents/orchestrator.agent.md` |
| Planner | Copilot Fusion | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-specific implementation plan. | `.github/agents/planner.agent.md` |
| Coder | Copilot Fusion | Implements the dashboard code and required runnable-app support using clear, deterministic, testable behavior, while following assigned file scopes. | `.github/agents/coder.agent.md` |
| Designer | Copilot Fusion | Defines the dashboard UI/UX, accessibility, information hierarchy, responsive layout, visual styling, and Project Pulse design affordances. | `.github/agents/designer.agent.md` |
