# Agent team

I will build Mona's Project Pulse dashboard with the following custom agent team, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered phases, delegates work with explicit file scopes, and verifies the integrated result. It does not implement the dashboard directly. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-specific implementation plan. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app support using clear, deterministic, testable behavior, while following assigned file scopes. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard UI/UX, accessibility, information hierarchy, responsive layout, visual styling, and Project Pulse design affordances. | `.github/agents/designer.agent.md` |
