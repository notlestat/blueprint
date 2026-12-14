# Blueprint × Tempo: rebuild Tempo's IDE inside Blueprint, then go further

Approved 14 December 2026. The evidence behind it is in [../tempo-teardown.md](../tempo-teardown.md).

## Context

The owner installed Tempo 0.0.161 (`~/Downloads/Tempo-0.0.161-arm64.dmg`, also `/Applications/Tempo.app`) and wants Blueprint to do everything Tempo does, as close to exactly as possible, and then do it better. Decisions made in this session:
- **Direction: both.** Keep Blueprint's agent-drawn HTML artboards, and add code-backed frames that render real components and live routes and write visual edits back to source.
- **Scope: all of Tempo, including the team and cloud features.**
- Tempo was launched once to take screenshots.

### What REA established (evidence)

- **What I could see.** Tempo ships its own JS as V8 bytecode (`out/ui-build.json`: `"mode":"isolated-bytecode"`), so there was no readable source. The evidence below comes from strings in the bytecode (about 600 IPC channels in `preload/index.cjsc`, plus MCP tool names and descriptions), the plain CSS, the plain-JS `tempo-sdk-runtime`, the skills Tempo installed, and one screenshot.
- **Limit.** macOS blocked keystrokes, so I could not get past the "Create or open a project" dialog. The exact inspector layout and interactions are inferred and still need a guided capture session (step 1.0).

**Stack**
- Electron 45, React and Tailwind, Monaco, TipTap/Yjs, xterm with node-pty, simple-git, oxc-parser, lightningcss, and the Tailwind and TS language servers.
- Agents: `@anthropic-ai/claude-agent-sdk`, `@openai/codex-sdk`, OpenCode, Cursor CLI and Grok.
- Sentry and PostHog telemetry.

**Shell (from the screenshot)**
- Left rail: Search, Design, Visual review, Agents, Issues, Docs, plus org avatars.
- Left panel: Pages (canvases) over a Layers tree, with an Assets tab.
- Centre: the canvas, with a bottom toolbar: Move, Frame, Rectangle, Pen, Text, Insert component, Comment. Zoom % at the bottom right.
- Right panel: Design (inspector) and Chat tabs, Share. The chat box reads "Ask Tempo anything, use @ to add context", with a model picker (Opus 5.5 1M) and an effort control.
- Tabs and split view (`open_in_split_view`). Dark by default, light optional (`tempo-theme`). SF Pro, with JetBrains Mono for code.

**Canvas engine (core idea)**
- Canvases are code: `tempo/designs/canvases/<slug>/index.canvas.tsx` holds a `<Canvas>` whose children are:
  - `<Storyboard>` for a component
  - `<RouteStoryboard route layout={{x,y,width,height}}>` for a live page from the app's dev server
  - `<HtmlStoryboard filepath|src>`
  - Vue, Astro and Flutter variants
- Optional storyboard props: `responsive` and `vrt`.
- `tempo/tempo.config.json` sets `apps[0].start`, `stop` and `url`.
- A Vite "canvas host" sidecar renders component storyboards.
- `tempoVitePlugin()` stamps every JSX element with `data-tempo-filepath` and `data-tempo-position`, plus `-expr`, `-supports-classname`, `-supports-style` and `-supports-children`.
- Clicking an element maps it to file:line. Edits go back to source through AST edits (`set_class`, `set_style`, `set_text`, `set_prop`, wrap, unwrap, explode) using a queued file editor and rebase.

**Feature groups (from IPC channels and labels)**
- `workspaces:*`: about 120 git and worktree operations, including clone, branches, stash, PRs and hunks.
- `terminal:*`, `lsp:*`, `tailwind:*`, `css-variables:*`, `asset-preview:*`, `figma:*`, `import-references:*`, `tempobook:*` (canvas host) and `appServer:*` (play button).
- `ai-chat:*`: queue, steer, interrupt, fork, rewind files, plan decision, MCP status and toggle, personal skills, cost log.
- `remote-control:*`, `shareProjectCopy:*`, `visual-review:*` and `updater:*`.

**MCP tools the agent gets**
- Canvas: `canvas_*` (create, list, validate, screenshot, debug, compute_layout, connect_storyboards, label, rename, delete, set_home, snapshot_route, extract_jsx, set_vrt, verify_vrt, share, type_errors, project_init, migrate).
- Work status: `start_/finish_working_on_canvas` and `start_/finish_working_on_storyboard`.
- App and context: `start_/stop_/check_app_dev_server`, `set_app_dev_command`, `get_guide`, `get_tempo_context`, `open_in_split_view`, `asset_list`, `link_items`.
- Cloud: `issues_*` (about 35), `docs_*` (about 20), `comments_*` (about 18), `agents_*` (Custom Agents with triggers), `slack_*` and `skills_*`.

**Workflows**
- 22 skills: design, design-this, generate-design, generate-design-system, generate-product-flows, import-designs, html-to-jsx, hydrate-components, design-review, prd-writer, onboarding (Issue → PRD → Design → Code → PR) and others.

**Side effect found:** on first launch Tempo wrote about 22 skills and commands into `~/.claude/skills`, `~/.claude/commands` and `~/.agents/skills`, without asking. Blueprint must never do this.

## Architecture decision

Blueprint is vanilla JS with no build step (`public/app.js` is 882 lines). Tempo-scale UI (layers tree, inspector, Monaco, terminal, git panel, docs editor, issues board) would sprawl in vanilla JS. **Recommended: move the renderer to Vite + React + TypeScript** in `renderer/`. Keep these as the backbone and extend them:
- `server.mjs`: per-project HTTP and SSE, the only writer of board data
- `mcp.mjs`: the agent's tools
- `lib/agent.mjs` and `lib/acp.mjs`: the chat agents

Native features (pty, fs watch, git) go through a new Electron preload with a typed IPC bridge. The browser build keeps working by falling back to HTTP routes.

```
Electron main ─ preload (typed IPC: pty, fs, git, dialogs)
   │
   ├─ renderer/ (Vite+React+TS): shell, canvas, inspector, code, chat, issues, docs
   │     └─ SSE/HTTP ⇄ server.mjs (board, canvases, codemods, canvas host, app server)
   │                     ├─ lib/canvas-host/  (Vite sidecar for component frames)
   │                     ├─ lib/codemod/      (AST edits → source, with undo journal)
   │                     └─ mcp.mjs ⇄ agents (built-in SDK, ACP Claude/Codex)
   └─ packages/blueprint-sdk/ (vite plugin: source stamps, frame runtime)
```

## Phases

Each phase ships on its own branch, with a PR per phase. The owner approves every merge.

### Phase 0: Foundations
- Write `docs/tempo-teardown.md`: the evidence inventory above, with REA evidence IDs and the full IPC, tool and skill lists. It is the parity checklist for every later phase.
- Scaffold `renderer/` (Vite, React, TS, CSS variables carried over from `public/styles.css`). Electron loads it. `server.mjs` serves its build.
- Add `desktop/preload.mjs` with a typed `window.blueprint` bridge, and `lib/ipc-contract.ts` for shared types.
- Port today's features to React with no behaviour change: canvas pan and zoom (`public/canvas.js`), artboards (iframes), notes, arrows, comments, references, Boards list, chat, accounts. The existing `test/*.test.mjs` suite must stay green.

### Phase 1: IDE shell at Tempo parity
- **1.0** Guided capture session: the owner clicks through Tempo while I screenshot each view (inspector, layers, code, git, issues, docs, settings). This takes the inferred layouts to measured ones, saved in `taste/tempo/`. Run `extract-taste`.
- Left rail (Search, Design, Review, Agents, Issues, Docs). Left panel: Pages, Layers, Assets. Bottom toolbar: Move, Frame, Rectangle, Pen, Text, Insert, Comment, plus zoom. Right panel: Design and Chat tabs. Tabs and split view, a Cmd-K command palette, a light/dark toggle, and a Settings screen.
- Real undo and redo for everything, including moves, resizes and text. Today Blueprint only undoes the last deletion.

### Phase 2: Code-backed frames
- Project config `blueprint.config.json`, set with `apps[0].start/stop/url`, mirroring Tempo's model.
- Frame kinds in `lib/board.mjs`: `html` (existing), `component` (import path, export name, props) and `route` (path on the app's dev server). Every frame keeps `x, y, width, height`.
- **Canvas file format.** Each canvas becomes a readable `.blueprint/canvases/<slug>.canvas.tsx` (Tempo-compatible shape), and `board.json` keeps notes, arrows, comments and positions. Any agent can read and edit it without Blueprint's MCP.
- `packages/blueprint-sdk`, a Vite plugin:
  - stamps JSX with `data-bp-src="file:line:col"` and support flags (Babel/oxc transform)
  - reports runtime errors
  - exposes `/__blueprint/identity`
- `lib/canvas-host/`: a Vite sidecar per project that renders component frames in isolated iframes, with HMR.
- `lib/app-server.mjs`: the play button, which supervises the app's dev server for route frames, with logs in a panel.
- React with Vite first. Next.js, Vue, Astro and Flutter come later, following Tempo's per-framework guides.

### Phase 3: Visual editing that writes source
- Select an element through its stamp. The Layers tree comes from the stamped DOM plus the source.
- Inspector: layout and auto-layout, spacing, size, typography, fill, stroke, radius, shadow, effects, transforms. A Tailwind-aware class editor (Tailwind language server and class index). Linking CSS variables and tokens.
- `lib/codemod/`, AST edits that write source: set class, set style, set text, set prop, wrap, unwrap, group, duplicate, delete, reorder, insert element.
  - Uses oxc-parser and magic-string so formatting is kept.
  - Every edit is journalled for undo.
  - Edits are queued and rebased when the file changed underneath.
- Drawing tools (Rectangle, Pen, Text) create JSX in the selected frame. Snap guides and Tidy up.
- **Better than Tempo:** the same inspector edits HTML artboards too, writing to the artboard HTML.

### Phase 4: Code, git, terminal, browser
- A Monaco editor tab with the TS and Tailwind language servers. File tree and search.
- Changes panel built on `simple-git`: diff, stage and unstage hunks, commit (AI message), push and pull, branches, stash, PR create and status through `gh`.
- Terminal (node-pty and xterm). Run scripts. A browser tab (webview) with "capture element to canvas".
- Worktree-per-workspace (`workspaces:createLocalWorktree` parity).

### Phase 5: Agent upgrades
- Chat parity:
  - message queue, steer while streaming, interrupt
  - plan mode with approve and reject cards
  - fork a session, rewind files (checkpoint journal)
  - session list and resume for ACP agents (missing today)
  - model and effort picker, cost and usage, notifications
- Chat context:
  - @-mentions of files, frames and selected elements
  - PDF, DOCX and image attachments
  - MCP server status and toggle, a skills manager (install only with consent). It shows where each skill came from (Atlas route or `skills.config.json`), and Phase 6 builds the Atlas source on it
- Extend `mcp.mjs` to Tempo tool parity:
  - frames: `create_frame` (all kinds), `validate`, `screenshot`, `debug`, `compute_layout`
  - work status: `start_/finish_working_on_canvas|frame`, `open_in_split_view`, `get_guide`, `get_context`
  - app server: `start_/stop_/check_app_server`, `set_app_command`
  - assets and links: `asset_list`, `link_items`
- Add providers: OpenCode and Cursor CLI, next to built-in, Claude and Codex.

### Phase 6: Assets, design system, design workflows
- **Skill routing through the Orpheus Skills Atlas.** Both chat agents choose skills from the Atlas (`~/orca/projects/orpheus skills room`), not from a fixed list.
  - **Built-in agent:** `npm run skills -- --from-atlas` reads `data/workflows.json` and `data/generated/index.json`, takes the skills on the design routes (`landing-page` Direction/Build/Motion/Check, `brand-identity`, `visual-refinement`, `interaction-craft`, `code-change`), and copies their text from the local `path` in the index to `~/.blueprint/agent-skills/`. It doesn't download from GitHub. Skills marked `manualOnly` are skipped, as now. The manifest keeps each route's stages in order, and `lib/agent.mjs` turns them into instructions: "for a landing page: Direction → extract-taste, design-engineering; Build → better-layout, better-typography …; Check → nudge, better-accessibility". This replaces the single lead list. `skills.config.json` stays as the fallback when the Atlas folder is missing.
  - **Claude Code / Codex (ACP):** these already get the Atlas rule from your global instructions. Blueprint adds a one-line hint to the first message ("Pick skills through the Orpheus Skills Atlas design workflows") and an allow-list entry so reads inside the Atlas folder don't stop for a permission prompt. Reads of every other folder still ask.
  - **In the chat:** each "Loaded the X skill" line also names its Atlas route and stage (for example "landing-page › Check").
  - The Atlas is only read. Blueprint never writes to it or to `~/.claude`.
  - **Tests:** `test/export-skills.test.mjs` gets a fixture Atlas (a small `workflows.json` and `index.json` with two skills), covering route order, `manualOnly` skipped, the fallback when the folder is missing, and a symlink pointing outside the Atlas being refused.
- Component library scan, props controls (a `defineControls` equivalent), insert components, design-system canvases, and a tokens panel built from the CSS-variable index.
- Blueprint's own skills, written fresh rather than copied from Tempo:
  - design-this, design (journey), generate-design (multi-variant)
  - import-designs (screenshot, URL or Figma)
  - html-to-jsx (promote an HTML artboard to a real component), hydrate-components
  - design-review, which uses `nudge` and `design-language.md`
  - generate-design-system

### Phase 7: Local work management
- Issues: a board with stages, labels, views and assignees, stored as markdown and front-matter files in `.blueprint/issues/`, so they are git-friendly.
- Docs: a TipTap editor over markdown files in `.blueprint/docs/`, with a tree.
- `link_items`: issues ↔ docs ↔ canvases ↔ PRs.
- The Issue → PRD → Design → Code → PR onboarding flow.
- Visual regression: baseline PNGs and pixelmatch, with a `vrt` flag per frame and a Review rail view.

### Phase 8: Team and cloud
- A self-hostable sync server (`server/cloud/`: Node, Hocuspocus/Yjs, Postgres or SQLite), with accounts and orgs.
- Live multiplayer on canvases, docs and issues. Comments with mentions, reactions, unread state and notifications.
- Share links through a read-only web viewer. Remote control from phone or web.
- Slack integration. Custom Agents with triggers (cron, webhook, issue assigned). PR visual review through a GitHub Action. Figma OAuth import.
- Billing (Stripe) last, and only if Blueprint is sold. Each external service needs separate authority before it is connected.

## Better than Tempo (design principles throughout)
1. Local-first. No account, telemetry or cloud needed for phases 0–7.
2. Never writes into `~/.claude` or `~/.agents` without consent.
3. HTML artboards and code frames sit side by side. You can promote either way: HTML → component, or route → HTML snapshot.
4. The board is a brief: references, notes and arrows as art direction, with the extract-taste and design-language review built in. Tempo has no equivalent.
4b. Skills come from the owner's Skills Atlas, routed by workflow stage. Tempo uses a fixed set of 22 skills that it installed without asking.
5. Open format. The canvas files and MCP work with any agent, not only the built-in chat.
6. A live agent cursor and HTML streaming as it is written (listed as out of scope in today's SPEC).
7. Version history for every frame, with a visual diff and multi-variant comparison.

## Critical files
- To change: `public/*` (ported to `renderer/`), `server.mjs`, `lib/board.mjs`, `mcp.mjs`, `lib/agent.mjs`, `lib/acp.mjs`, `desktop/main.mjs`, `package.json`, `SPEC.md`, `README.md` (with the technical-writing skill).
- To add: `renderer/`, `desktop/preload.mjs`, `packages/blueprint-sdk/`, `lib/canvas-host/`, `lib/codemod/`, `lib/app-server.mjs`, `lib/git.mjs`, `lib/pty.mjs`, `lib/issues.mjs`, `lib/docs.mjs`, `docs/tempo-teardown.md`.
- Atlas routing: `scripts/export-skills.mjs` (new `--from-atlas` source), `lib/agent.mjs` (instructions built from the routes, labels on skill lines), `lib/acp.mjs` (first-message hint, Atlas read allow-list), `test/export-skills.test.mjs`. The Atlas's `data/workflows.json` and `data/generated/index.json` are read, never written.
- To reuse: `lib/screenshot.mjs` and `desktop/capture.mjs` (frame screenshots), `lib/preview.mjs` (link cards), `lib/find-cli.mjs` and `lib/accounts.mjs` (agent CLIs), `placeFor()` in `lib/board.mjs` (layout), `SSE /api/events` (live updates).

## Verification
- Every phase: `npm test` stays green, and new unit tests cover each new lib module. Codemods get fixture before/after tests for every edit kind.
- A new Playwright (Electron) end-to-end suite for the canvas page, which has no browser tests today: pan and zoom, select, inspector edit → file changes on disk → frame hot-reloads.
- Phase 2+: an example Vite React app in `test/fixtures/app/` runs end to end through component and route frames.
- The parity checklist in `docs/tempo-teardown.md` is ticked per phase: pass, fail or not checked.
- Visual check: open the app beside the chat with `terminal-browser`, take screenshots, and review with `nudge` and `design-language.md`.
- Atlas routing (Phase 6), checked live once per agent: on a real board, ask the built-in agent and then Claude Code for a landing-page design. Check that the chat shows the Atlas route and stage for each skill it loads, and that Claude Code read `catalogue.md` and `workflows.md` without a permission prompt. Record pass, fail or not checked.

## Start
Phase 0 first: the smallest useful slice is the React renderer with today's features at full parity. Then pause for review before Phase 1.
