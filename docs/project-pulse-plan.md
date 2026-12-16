# Project Pulse Implementation Plan

## Summary

Create a lightweight, static **Project Pulse** dashboard that helps contributors quickly scan active projects, ownership, status, recent activity, priority or risk, and short summaries. The app will consist of `app/index.html`, `app/styles.css`, and `app/project-data.json`, with `.vscode/launch.json` providing a one-command preview named **Run Project Pulse Dashboard**.

The Orchestrator will coordinate the work and keep specialist file ownership explicit. The Designer will define the dashboard experience and visual direction; the Coder will implement the HTML, data, styling, and launch configuration. This is a static app, so the implementation should avoid framework or build-system dependencies unless a real requirement emerges.

## Ordered implementation steps

1. **Confirm the dashboard contract and data shape**
   - Read the brief and existing agent definitions.
   - Agree on a top-level `projects` array and the required project fields.
   - Assign the initial data model to `app/project-data.json`.

2. **Create a sample project dataset**
   - Coder creates `app/project-data.json` with representative projects.
   - Include `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
   - Use consistent status and priority values so badges can be styled deterministically.

3. **Define the page structure and rendering approach**
   - Coder owns `app/index.html`.
   - Include the exact title "Project Pulse", a concise dashboard heading, and a project-card container.
   - Reference `styles.css` and `project-data.json`.
   - Use accessible semantic elements and JavaScript to load the JSON and render project cards with the `project-card` class.
   - Show name, owner, status, recentActivity, and priority for each project.

4. **Apply the visual system and responsive layout**
   - Designer provides layout, hierarchy, accessibility, spacing, breakpoint, badge, and interaction guidance.
   - Coder implements that direction in `app/styles.css`.
   - Include `.dashboard`, `.project-card`, and clear status/priority styles.
   - Use polished border radii, box shadows, readable typography, sufficient contrast, and a responsive layout.

5. **Create the runnable VS Code configuration**
   - Coder creates strict JSON in `.vscode/launch.json`.
   - Add a launch configuration named **Run Project Pulse Dashboard** that runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`.
   - Configure `serverReadyAction` to open `http://localhost:%s/index.html`.
   - Do not use a directory-root URL or server-only listing.

6. **Integrate and validate**
   - The Orchestrator checks file references and rendering end to end.
   - Validate JSON syntax and browser behavior at desktop and narrow widths.
   - Launch with **Run Project Pulse Dashboard** and confirm the dashboard, not the server listing, appears.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/project-data.json` | Coder | Define the top-level `projects` array and deterministic sample fields required by the brief. |
| `app/index.html` | Coder; Designer supplies markup and accessibility direction | Build the static page shell, exact "Project Pulse" title, CSS/data references, semantic structure, and client-side card rendering. |
| `app/styles.css` | Coder; Designer supplies visual decisions | Implement `.dashboard`, `.project-card`, status and priority treatments, cards, shadows, border radii, typography, and responsive behavior. |
| `.vscode/launch.json` | Coder | Add **Run Project Pulse Dashboard** and route it to `http://localhost:%s/index.html` while serving from `app/`. |

The four files should remain separate and have no overlapping modifications across specialists.

## Designer responsibilities

- Establish visual hierarchy, card density, spacing, typography, and project status/priority affordances.
- Define an accessible information order and readable labels for owner, status, recent activity, and priority.
- Use visible `project-card` components and a `.dashboard` layout with a clear first-view summary.
- Specify responsive behavior for desktop and mobile widths.
- Recommend polished but restrained visual treatments: rounded corners, subtle shadows, contrast, and consistent badges.
- Report design decisions and validation risks, without changing Coder-owned implementation files.

## Coder responsibilities

- Implement the three app files and `.vscode/launch.json` within the assigned scopes.
- Use clear, deterministic JavaScript and explicit JSON keys.
- Render project cards from `app/project-data.json`; do not hard-code card content in place of data rendering.
- Use semantic HTML and defensively handle empty or malformed data.
- Keep the launch configuration strict JSON without comments.
- Validate the app locally and report changed files and remaining risks.

## Dependencies

- `app/index.html` depends on `app/styles.css` and `app/project-data.json`.
- Card markup and field labels depend on the agreed keys in `app/project-data.json`.
- CSS selectors depend on the markup emitted by `app/index.html`.
- `.vscode/launch.json` depends on `app/index.html` existing and is most reliable after the app files have been created.
- Designer decisions should precede final CSS implementation, while Coder needs enough of the HTML contract to begin rendering.

## Parallel work decisions

- The Designer and Coder can work in parallel on HTML structure and initial CSS direction only if Designer edits only design guidance and Coder owns the final file writes.
- Coder can prepare `app/project-data.json` and draft `app/index.html` in the same implementation phase because they share no file ownership conflict.
- `.vscode/launch.json` can be created in parallel with HTML/CSS work once the launch URL and working directory are confirmed.
- The Orchestrator should avoid overlapping Designer and Coder edits to `app/styles.css`; the Designer supplies direction first, and the Coder performs the final implementation.

## Sequential work decisions

- Define the JSON shape before card rendering and field-specific styling.
- Create or confirm `app/project-data.json` and HTML structure before final CSS/visual integration.
- Complete app files before end-to-end launch validation.
- Create `.vscode/launch.json` before launch validation, but keep HTML and launch URL details in sync.
- The Orchestrator performs final integration review only after specialist changes are complete.

## Edge cases to handle

- JSON may fail to load under `file://`; the launch server should be used and the UI should show an informative load failure if fetch fails.
- The `projects` array may be empty; show a clear empty state instead of a blank dashboard.
- A project may have missing optional display text or an unknown status/priority; provide safe fallbacks and neutral styling.
- Very long project names or recent-activity text must not break card layout.
- The page must remain readable on narrow screens and with keyboard-only navigation.
- Status and priority colors must not be the only means of communicating meaning; include text labels.
- No project should render without all required fields; invalid entries should be excluded or clearly reported.
- The launch server must serve the app directory and open `/index.html`, avoiding a directory listing.

## Validation expectations

- `app/index.html` exists and contains the exact title "Project Pulse".
- `app/index.html` links to `styles.css`, references `project-data.json`, and renders elements with the `project-card` class.
- Project cards visibly show status, recentActivity, and priority, along with name and owner.
- `app/styles.css` contains `.dashboard` and `.project-card`, plus `border-radius`, `box-shadow`, and responsive rules.
- `app/project-data.json` is strict JSON with a top-level `projects` array; every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` is strict JSON, names the configuration **Run Project Pulse Dashboard**, uses `cwd` `${workspaceFolder}/app`, runs `python3 -m http.server 5500`, and opens `http://localhost:%s/index.html`.
- Browser validation confirms the dashboard loads, cards render, styles apply, and the preview opens the frontend rather than a directory listing.
- The Orchestrator should report both successful checks and any unresolved limitations.

## Open questions

- Are there preferred sample project names, owner names, or statuses, or should the Coder use neutral representative data?
- Should recent activity include a date or simply remain a short free-text summary?
- Is priority or risk terminology expected in the UI, and may it use both words or one consistent label?
- Is filtering or sorting required for the first version, or should the dashboard remain a static read-only card view?
- Should the card summary include extra computed text beyond the brief fields?
