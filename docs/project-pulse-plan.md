# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse dashboard as a polished, responsive static
application. The dashboard will present projects with owners, statuses, recent
activity, priorities, and concise summaries. It will run through a VS Code
launch configuration named **Run Project Pulse Dashboard** and open
`app/index.html` directly rather than a server directory listing.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | **Coder** | Build the accessible page structure, load `project-data.json`, render project cards, display summary and status messages, and handle errors explicitly. |
| `app/styles.css` | **Designer** | Create the visual system, dashboard grid, responsive layout, project cards, status and priority badges, focus states, and reduced-motion behavior. |
| `app/project-data.json` | **Coder** | Provide valid, deterministic sample project data with `name`, `owner`, `status`, `recentActivity`, `priority`, and optional `summary` fields. |
| `.vscode/launch.json` | **Coder** | Add strict JSON configuration named **Run Project Pulse Dashboard**, serve from `${workspaceFolder}/app`, and open `index.html`. |

The Orchestrator retains coordination and integration responsibility. The
Planner supplies this repository-aware plan but does not implement files.

## Shared implementation contract

Before parallel work begins, the Orchestrator must confirm these shared
contracts:

- `app/index.html` links to `styles.css` and fetches `project-data.json`.
- The page uses `.dashboard` and `.project-card` as stable CSS hooks.
- Project data uses the exact fields `name`, `owner`, `status`,
  `recentActivity`, and `priority`; `summary` is optional.
- Status and priority values are rendered as readable text as well as styled
  badges, so color is never the only signal.
- Unknown or missing data receives a neutral visual treatment and an explicit
  fallback label instead of breaking the dashboard.

## Ordered implementation phases

### Phase 1: Confirm the contract

The Orchestrator confirms the data shape, page structure, CSS class names, and
expected launch command. This phase is sequential because the Designer and
Coder must agree on the same integration points before editing.

### Phase 2: Implement in parallel

The following work can run in **parallel** because it uses non-overlapping file
scopes:

1. **Designer** creates `app/styles.css`.
   - Style the dashboard header, summary area, project grid, and project cards.
   - Add status and priority badges with visible text and sufficient contrast.
   - Use rounded corners, shadows, spacing, and clear typography.
   - Support narrow screens without horizontal overflow.
   - Include visible keyboard focus and reduced-motion support.

2. **Coder** creates the remaining application files.
   - Create `app/project-data.json` first so its schema is established.
   - Create `app/index.html` using that schema and the agreed CSS hooks.
   - Create `.vscode/launch.json` independently of the visual implementation.
   - Use `textContent` when rendering project data rather than injecting raw
     HTML.

The Coder writes the data before the renderer because `app/index.html` depends
on the JSON schema. The launch file may be created at any point during this
phase because it depends only on the `app/` directory and `index.html` path.

### Phase 3: Integrate sequentially

After both parallel work streams finish, the Orchestrator integrates and
reviews the result:

1. Confirm the HTML class names match the Designer's stylesheet.
2. Confirm each project renders from the JSON fields.
3. Confirm loading, empty, and error states remain visible and accessible.
4. Return visual-only corrections to the Designer in `app/styles.css`.
5. Return behavior, data, or launch corrections to the Coder in their assigned
   files.

Changes during this phase occur sequentially to avoid overlapping ownership and
race conditions.

### Phase 4: Validate and hand off

The Coder performs the automated runtime and static checks. The Designer
reviews responsive presentation and visual accessibility. The Orchestrator
verifies the completed result and reports any remaining risk.

## Dependencies

- The parallel implementation phase depends on the shared data and CSS
  contracts from Phase 1.
- The HTML renderer depends on the schema in `app/project-data.json`.
- Styling depends on the agreed classes emitted by `app/index.html`.
- Integration depends on both the Designer and Coder work streams being
  complete.
- The launch validation depends on `app/index.html`, the `app/` working
  directory, and a port-serving command in `.vscode/launch.json`.
- Final validation depends on integration and must run after all required files
  exist.

If the shared contract changes, pause dependent implementation and update both
specialists before continuing.

## Edge cases

- Handle a failed fetch, HTTP error, or invalid JSON with a clear visible
  message and no uncaught exception.
- Display an intentional empty state when the `projects` array is empty.
- Supply fallback text for missing project fields.
- Normalize or replace unsupported status and priority values with an
  `unknown` style.
- Wrap long names and activity descriptions without overflowing cards.
- Render data as text so HTML-like values cannot execute.
- Keep badge meaning visible without relying on color alone.
- Ensure the dashboard still provides useful headings and a `noscript` message
  for constrained environments.

## Validation expectations

### File and content checks

- `app/index.html` contains `Project Pulse`, references `styles.css` and
  `project-data.json`, and includes the `project-card`, `status`,
  `recentActivity`, and `priority` concepts.
- `app/styles.css` includes `.dashboard`, `.project-card`, `border-radius`, and
  `box-shadow`.
- `app/project-data.json` parses as strict JSON and contains a top-level
  `projects` array.
- Every project has non-empty `name`, `owner`, `status`, `recentActivity`, and
  `priority` strings.
- `.vscode/launch.json` parses as strict JSON, contains no comments, names the
  configuration **Run Project Pulse Dashboard**, uses `${workspaceFolder}/app`
  as its working directory, and opens `index.html`.

### Runtime checks

- Starting the configured local server opens the Project Pulse dashboard, not
  a directory listing.
- `/index.html` and `/project-data.json` return successfully.
- The rendered `.project-card` count equals the number of items in
  `app/project-data.json`.
- Summary counts and badges match the rendered project data.
- Loading succeeds without browser console errors, while invalid or missing
  data produces the intended visible error state.

### Design and accessibility checks

- The dashboard is readable and usable at desktop and narrow mobile widths.
- The 320-pixel layout has no horizontal overflow.
- Status and priority treatments have sufficient text contrast.
- Keyboard focus is visible, heading order is logical, and loading or error
  messages are exposed to assistive technology.
- Reduced-motion preferences disable nonessential motion.

All validation must pass before the Orchestrator marks Project Pulse complete
and prepares the final handoff.
