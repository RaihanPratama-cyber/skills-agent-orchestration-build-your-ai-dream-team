# Project Pulse Dashboard Implementation Plan

## Goal

Build a lightweight, static Project Pulse dashboard that lets contributors quickly see active projects, owners, current status, recent activity, priority or risk, and a short contributor-friendly summary. The finished page should feel polished, responsive, accessible, and open as a dashboard rather than a directory listing.

## Team responsibilities

- **Orchestrator:** Coordinate the specialists, confirm the file boundaries and shared contracts below, sequence dependent work, integrate the results, and verify the finished dashboard and launch experience.
- **Planner:** Research the Project Pulse brief and repository conventions; define the implementation phases, file ownership, dependencies, parallel work, edge cases, and acceptance checks in this plan. The Planner plans but does not implement.
- **Designer:** Own `app/styles.css`. Define the visual hierarchy, responsive project-card layout, status and priority treatments, spacing, typography, and accessible color and focus states. Share the selectors and design decisions the markup must use.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Implement semantic, data-driven markup, the agreed JSON contract, and the runnable preview configuration; report validation results and any errors or remaining risks.

## Implementation phases and file assignments

1. **Confirm the contract — Orchestrator and Planner.** Review `.github/project-pulse-brief.md` and agree on the data shape, HTML/CSS hooks, error and empty states, and launch behavior before implementation. This phase produces this plan and no app files.
2. **Build independent foundations in parallel.**
   - **Designer — `app/styles.css`:** Create the responsive visual system and reusable `.dashboard` and `.project-card` styles, including readable status badges, visible priority, contrast, and keyboard focus.
   - **Coder — `app/project-data.json`:** Create valid JSON with a top-level `projects` array. Give each representative project `name`, `owner`, `status`, `recentActivity`, and `priority`; include a concise `summary` to meet the contributor-friendly brief.
3. **Implement and connect the page — Coder, after phase 2 contracts are clear.** Create `app/index.html` with the exact title “Project Pulse,” semantic landmarks, a clear heading, and an accessible project-list container. Link `styles.css`, load `project-data.json`, and render one `.project-card` per project, displaying its name, owner, status, recent activity, priority, and summary. Handle loading, empty, and fetch/parse error states accessibly.
4. **Add the preview configuration — Coder.** Create strict JSON in `.vscode/launch.json` with the **Run Project Pulse Dashboard** configuration. Serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`, and use `serverReadyAction` to open `http://localhost:%s/index.html`. This opens the page itself, not the app directory.
5. **Integrate and verify — Orchestrator with Coder and Designer.** Check that markup hooks, data fields, styles, and launch behavior agree. Resolve defects with the file owner, then report the outcome and any limitations.

## File dependencies

- `app/project-data.json` has no runtime dependency on the other files. Its agreed schema is an input contract for the renderer in `app/index.html`.
- `app/styles.css` is independent of the data; its `.dashboard` and `.project-card` hooks must match the elements in `app/index.html`.
- `app/index.html` depends on both `styles.css` for presentation and `project-data.json` for project content. Keep a useful page heading and accessible loading/error feedback if data cannot be rendered.
- `.vscode/launch.json` depends on the repository workspace and the `app/` directory. Its server must use that directory as its working directory and open `index.html`; final runtime verification depends on the page and its assets being present.

## Parallel work decisions

- After the Orchestrator and Planner lock the data fields and CSS hooks, the Designer can build `app/styles.css` while the Coder builds `app/project-data.json`. These tasks have separate file ownership and no data dependency.
- The Coder may prepare the HTML structure and launch configuration during that foundation work only against the agreed contracts. Connecting the final renderer and checking the visual result must follow the agreed schema and styles so the integration is not guessed.
- Final integration and end-to-end checks are sequential: first confirm the three app files work together, then start the configured preview and verify its browser target. Do not have agents edit the same file concurrently; the Orchestrator sequences any fixes through that file's owner.

## Validation and acceptance expectations

- **Dashboard:** Open **Run Project Pulse Dashboard** and confirm the browser displays the Project Pulse page at `index.html`, with multiple visible project cards and all required project details—not a directory listing. Check narrow and wide viewport layouts.
- **Data:** Parse `app/project-data.json` with `python3 -m json.tool`. Confirm it has a top-level `projects` array and each entry has non-empty `name`, `owner`, `status`, `recentActivity`, and `priority` values, plus a short `summary`.
- **Styles:** Confirm `app/index.html` links to `styles.css`, and the CSS includes working `.dashboard` and `.project-card` rules, clear status and priority treatments, responsive layout, readable spacing, and visible focus styling.
- **Accessibility:** Inspect the page structure and rendered states for semantic landmarks and headings, accessible project labels, sufficient text/background contrast, keyboard-visible focus, and understandable loading, empty, and error messages. Verify content remains legible without relying on color alone.
- **Launch configuration:** Parse `.vscode/launch.json` with `python3 -m json.tool`. Confirm the configuration is named **Run Project Pulse Dashboard**, runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`, and opens `http://localhost:%s/index.html` through `serverReadyAction`. Start it and verify the browser renders the dashboard.
