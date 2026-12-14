# Tempo teardown

This is what REA found in Tempo 0.0.161 for macOS arm64 (`Tempo-0.0.161-arm64.dmg`). It is the parity checklist for the plan in [plans/tempo-rebuild.md](plans/tempo-rebuild.md). When a phase lands, mark each item as pass, fail or not checked.

## How this was gathered

- **The installer.** REA opened the DMG (sha256 `0fe165fbcdb67dad7c5c567ea99abdaca5be84fb1c88de12bbe3d610199d9285`) and inventoried 26,858 files. It recorded 42 ASAR integrity contradictions on unpacked native binaries, which is normal after code signing. Evidence: `ev_5cf5fd62566916034d297bc8e707c9f1433af88fa3b729663d1bb99dcf717b0d` (inventory), `ev_e995b210541b7162defac2e0c1c8826da547ea0b8d1dc8cd335808186b25a589` (summary).
- **Electron fuses.** RunAsNode is on, Node CLI inspect is on, and ASAR integrity is not enforced. Evidence: `ev_f10ddd5e3b968423871d8a682a304cb1b61c0701aa868fca3e4319eed4d7997b`.
- **The app code is V8 bytecode.** `out/ui-build.json` says `"mode":"isolated-bytecode"`, so there is no readable source. The lists below come from strings in the bytecode, the plain CSS in `out/renderer/assets`, the plain minified `tempo-sdk-runtime`, and the skills Tempo installs.
- **One screenshot.** Tempo was launched once. macOS blocked synthetic keystrokes, so the capture stopped at the "Create or open a project" dialog. The inspector, code, git, issues and docs layouts are inferred, not observed. Phase 1.0 fixes that with a guided capture.

These are static facts. Nothing here proves how a feature behaves at runtime.

## Stack

| Area | Packages in `package.json` |
| --- | --- |
| Shell | Electron 45.1.0, React, Tailwind, `electron-updater`, Sentry, PostHog |
| Agents | `@anthropic-ai/claude-agent-sdk` 0.3.332, `@openai/codex-sdk`, `@opencode-ai/sdk`, `@xai-official/grok`, `@agentclientprotocol/sdk`, `@modelcontextprotocol/sdk` |
| Code | Monaco, `typescript-language-server`, `@tailwindcss/language-server`, `oxc-parser`, `lightningcss`, `css-tree`, `diff` |
| System | `node-pty`, `simple-git`, `@parcel/watcher`, `sharp`, `@napi-rs/canvas`, `express`, `ws` |
| Files | `mammoth` (DOCX), pdf.js, `yauzl`/`yazl`, `mediabunny` |

Fonts: SF Pro Text, with JetBrains Mono for code. Dark theme by default, and `localStorage["tempo-theme"] = "light"` switches it.

## Window layout (seen in the screenshot)

- A 52 px left rail (`--app-sidebar-rail-width`). Icons from the top: workspace avatar, Search, Design, Visual review, Agents, Issues, Docs. Org avatars sit at the bottom.
- The left panel has Layers and Assets tabs. The top half lists pages (canvases); the bottom half is the layer tree of the open canvas.
- The canvas has a bottom toolbar: Move, Frame, Rectangle, Pen, Text, Insert component, Comment. Zoom percentage sits at the bottom right. There is an "Import your codebase" button above the toolbar.
- The right panel has Design and Chat tabs, a collapse button and a purple Share button. The chat has a workspace picker, an "Ask Tempo anything, use @ to add context like files and designs" box, a model picker ("Opus 5.5 1M"), an effort control and a CLI toggle.
- The title bar has back and forward buttons and a "Full screen" toggle.
- New project dialog: Create new project (Tempo scaffolds it), Open existing project, Clone repository (GitHub or Bitbucket).

## Canvas engine

- Canvases are TSX files at `tempo/designs/canvases/<slug>/index.canvas.tsx`. The first one is `canvases/home/index.canvas.tsx`, with one `route: "/"` storyboard.
- A canvas file holds one `<Canvas>`. Its children must be static declarations:
  - `<Storyboard>` renders a component. It accepts `responsive` and `vrt` (`true`, or `{ threshold 0-0.5, skip, ignore: [{x,y,w,h}] }`).
  - `<RouteStoryboard route="/" layout={{ x, y, width, height }} />` renders a live page from the app's dev server.
  - `<HtmlStoryboard filepath|src>` renders an HTML file.
  - `<VueStoryboard>`, `<AstroStoryboard>`, `<FlutterStoryboard preview="../../lib/x.dart#fn">` and `<LegacyStoryboardV1>` cover the other frameworks.
- `tempo/tempo.config.json` sets `apps[0].start`, plus optional `stop`, `url`, `appDir` and `uiFramework`. `${APP_PORT}` is an allocated port.
- The "canvas host" (`tempobook:*`) is a Vite sidecar that renders component storyboards. Route storyboards come from the app's own dev server (`appServer:*`, the Play button).
- `tempoVitePlugin()` (and the Babel, Next.js loader, Nuxt, Vue, Svelte and Astro variants) stamps each element with these attributes: `data-tempo-filepath`, `data-tempo-position`, `data-tempo-expr`, `data-tempo-expr-children`, `data-tempo-supports-classname`, `data-tempo-supports-style`, `data-tempo-supports-children`, `data-tempo-source-version`, `data-tempo-modifiedts`, `data-tempo-storyboard-id`, `data-tempo-component-reference`.
- The app answers `/__tempo/identity` with an `x-tempo-host-identity` header and reports errors to `/__tempo/report-error`. The canvas host also serves `/__tempo/storyboard-dependencies` and `/__tempo/canvas-host-registration`.
- Source edits go through AST operations whose names appear in the bundle: `set_class`, `set_style`, `set_text`, `set_prop`, `set_attribute`, `update_expression`, plus wrap, unwrap and explode actions (`workspaces:planWrapStoryboards`, `workspaces:planExplodeStoryboardDiv`). The main-process chunks `queued-file-editor` and `rebase-content` queue them and rebase them onto files that changed underneath.
- `canvas_compute_layout` places new storyboards left to right in rows up to 3000 px wide, with 50 px gaps.

## MCP tools the agent gets

Tool names and descriptions are strings in `out/main/index.cjsc`. Error codes that share a prefix are left out.

- **Canvas:** `canvas_project_init`, `canvas_create`, `canvas_list`, `canvas_validate`, `canvas_type_errors`, `canvas_screenshot`, `canvas_debug`, `canvas_compute_layout`, `canvas_connect_storyboards`, `canvas_label_storyboards`, `canvas_rename`, `canvas_delete`, `canvas_set_home`, `canvas_snapshot_route`, `canvas_extract_jsx`, `canvas_share`, `canvas_set_vrt`, `canvas_verify_vrt`, `canvas_migrate_to_latest`, `storyboard_responsiveness_check`
- **Working state:** `start_working_on_canvas`, `finish_working_on_canvas`, `start_working_on_storyboard`, `finish_working_on_storyboard`
- **Servers:** `start_canvas_devserver`, `stop_canvas_devserver`, `check_canvas_devserver`, `start_app_dev_server`, `stop_app_dev_server`, `check_app_dev_server`, `set_app_dev_command`, `configure_run_script`, `list_project_scripts`
- **Context:** `get_guide` (topics such as `tempo-canvas-instructions`, `tempo-assets-instructions`, `tempo-canvas-framework-vue-nuxt`), `get_tempo_context`, `get_chat_name`, `rename_chat`, `open_in_split_view`, `link_items`, `get_linked_items`
- **Assets:** `asset_list`, `asset_list_libraries`
- **Issues:** `issues_create_issue`, `issues_get_issue`, `issues_update_issue`, `issues_delete_issue`, `issues_duplicate_issue`, `issues_move_issue`, `issues_reorder_issue`, `issues_assign_issue`, `issues_search_issues`, `issues_list_issues`, `issues_find_my_work`, `issues_bulk_create`, `issues_bulk_update_issues`, `issues_bulk_delete_issues`, `issues_add_comment`, `issues_get_issue_activity`, `issues_get_markdown_body`, `issues_set_markdown_body`, `issues_edit_markdown_body`, `issues_upload_image`, `issues_list_labels`, `issues_create_label`, `issues_add_label_to_issue`, `issues_remove_label_from_issue`, `issues_list_views`, `issues_create_view`, `issues_update_view`, `issues_delete_view`, `issues_list_stages`, `issues_suggest_stage`, `issues_list_members`, `issues_list_projects`, `issues_get_board`, `issues_summarize_board`, `issues_get_share_link`, `issues_read_states`, `issues_get_pr_review_report_data`, `issues_get_issue_lifecycle_report_data`
- **Docs:** `docs_create`, `docs_get`, `docs_find`, `docs_search`, `docs_grep`, `docs_update`, `docs_move`, `docs_delete`, `docs_get_path`, `docs_list_tree`, `docs_summarize_tree`, `docs_get_body`, `docs_set_body`, `docs_get_markdown_body`, `docs_set_markdown_body`, `docs_edit_markdown_body`, `docs_get_share_link`
- **Comments:** `comments_create_thread`, `comments_add_comment`, `comments_edit_comment`, `comments_delete_comment`, `comments_get_thread`, `comments_resolve_thread`, `comments_reopen_thread`, `comments_add_reaction`, `comments_remove_reaction`, `comments_mark_thread_read`, `comments_list_for_canvas`, `comments_list_activity_for_canvas`, `comments_list_threads_in_org`, `comments_list_unread_notifications`, `comments_mark_notification_read`, `comments_search`, `comments_get_pr_visual_review`
- **Custom Agents:** `agents_create`, `agents_create_from_template`, `agents_search_templates`, `agents_get_template`, `agents_get`, `agents_list`, `agents_update`, `agents_delete`, `agents_run`, `agents_list_runs`, `agents_get_trigger_setup`, `agents_list_assignable`, `agents_assign_to_issue`, `agents_unassign_from_issue`
- **Slack:** `slack_send_message`, `slack_send_dm`, `slack_update_message`, `slack_delete_message`, `slack_read_channel`, `slack_read_thread`, `slack_list_channels`, `slack_list_users`, `slack_join_channel`, `slack_add_reaction`, `slack_remove_reaction`, `slack_get_permalink`, `slack_upload_file`, `slack_read_file`, `slack_read_pdf_page`, `slack_read_google_doc`, `slack_subscribe_thread`, `slack_unsubscribe_thread`
- **Personal skills:** `skills_list`, `skills_get`, `skills_create`, `skills_update`, `skills_duplicate`, `skills_delete`, `skills_validate`, `skills_status`
- **Repository:** pull request tools (list, get, find by branch, edit, delete source branch), plus `repo_pr_create` for hosts the GitHub CLI can't reach

## Skills Tempo installs

On first launch Tempo wrote these into `~/.claude/skills`, `~/.claude/commands` and `~/.agents/skills` without asking: audit-design-system-violations, audit-tdd, canvas-code-quality, capture-hydrated-screen, design, design-review, design-this, designer-pr-polish, document-design-preferences, generate-design, generate-design-system, generate-product-flows, generate-prototype, harden, html-to-jsx, hydrate-components, import-designs, launch-software-factory, onboarding, prd-writer, set-up-starter-canvas, spec-design-feature.

The onboarding skill describes Tempo's core loop: Issue → PRD (Docs) → canvas design → dev server → implement → commit and PR, with every artifact linked back to the issue.

## IPC channels

These are the 487 channels the renderer can call through `preload/index.cjsc`, grouped by prefix. Some names may carry one stray trailing letter from the bytecode string table.

- `activeOrg` (2): `get`, `set`
- `activeProject` (2): `get`, `set`
- `agent-detection` (1): `probe-auth`
- `agent-run-heartbeat` (2): `register`, `unregister`
- `ai-chat` (43): `async-event`, `clearInterruptedMessageRecovery`, `forceRefreshMcpStatus`, `forkSession`, `generateTitle`, `getActiveRequest`, `getBackgroundTasks`, `getCodexSpeedCapabilities`, `getCostLog`, `getHistory`, `getMcpStatus`, `getOpencodeAuthStatus`, `getQueueh`, `getSupportedCommands`, `interrupt`, `interruptRequest`, `listSessions`, `model-switch-failed`, `openOpencodeSignInUrl`, `preflightPersonalSkills`, `prepareForkHistory`, `queue-changed`, `queueBusy`, `queueDrain`, `queueMove`, `queueRemove`, `queueTake`, `reconnectMcpServer`, `recordBridgeDiagnostic`, `recordStoppedTurnSnapshot`, `resolvePersonalSkills`, `rewindFiles`, `scanSessionsAwaitingInput`, `scanSessionsForCompletedTurns`, `sendMessage`, `session-metadata-updated`, `setOpencodeAuthKey`, `steerActiveStream`, `stream-complete`, `stream-event`, `submitPlanDecision`, `toggleMcpServer`, `usage-recorded`
- `analytics` (2): `setIdentity`, `setOrgContext`
- `app` (3): `confirm-quit`, `quit-prompt-ack`, `quit-response`
- `appServer` (10): `acquire`, `ensureHomeCanvas`, `getDiagnostics`, `getStatus`, `output`, `release`, `resolveRunScript`, `setCommand`, `statusChanged`, `stop`
- `asset-index` (2): `changed`, `get`
- `asset-preview` (11): `changed`, `load-propsh`, `lookup-props`, `prepare-controls`, `prepare-edit`, `prepare-live`, `props-invalidated`, `props-usage`, `read-controls-metadata`, `release-edit`, `save-definition`
- `auth` (10): `callback-received`, `getCallbackPorth`, `getRefreshDiagnostics`, `getToken`, `getUserInfoh`, `openSignIn`, `openSignUp`, `refreshToken`, `signed-out`, `signOuth`
- `browser` (5): `capture-element`, `capture-visible-pageh`, `get-navigation-history`, `restore-navigation-history`, `set-web-lifecycle-state`
- `bug-report` (9): `auto-submit`, `capture-app-screenshot`, `clear-captureh`, `flush-queue`, `open-screen-recording-settings`, `pick-attachments`, `screen-permission-status`, `submit`, `upload-issue`
- `canvas` (15): `asset-cache`, `captureInteractFrame`, `captureInteractWebview`, `interact-capture-resource`, `interact-webview-port`, `openUrl`, `rasterizeDomSnapshot`, `sample-pixel`, `saved-captures`, `saved-captures:published`, `saved-content-flush`, `saved-content-flush-ready`, `saved-content-flushed`, `styleInteractFrame`, `unstyleInteractFrame`
- `canvas-debug` (12): `append`, `complete`, `config`, `discardh`, `freeze`, `media`, `record`, `save`, `source`, `start`, `status`, `stop`
- `canvas-edit-log` (1): `record`
- `canvas-frames` (1): `transfer-webview-port`
- `canvas-host` (3): `ensure`, `prepare-first-canvash`, `setup-edits`
- `canvas-html` (1): `interact-key`
- `canvas-route-snapshot` (2): `reply`, `request`
- `canvas-runtime` (3): `changed`, `system-resumed`, `unsubscribe`
- `canvas-screen-extract` (2): `reply`, `request`
- `canvas-session` (1): `append`
- `canvas-source` (2): `stage-draft-context`, `write-literals`
- `canvasMcpTest` (4): `expireHosth`, `extractJsxh`, `responsivenessCheck`, `validate`
- `chat-defaults` (2): `probe-cli`, `resolveStartingCodexModel`
- `chat-turn-journal` (2): `forgete`, `read`
- `claude-settings` (2): `effort-changed`, `model-changed`
- `cli` (1): `resolveLaunch`
- `codex-settings` (1): `model-changed`
- `css-variables` (3): `changed`, `getIndex`, `unwatch`
- `diagnostics` (3): `exportAndSaveBundle`, `get-process-memory-snapshot`, `getLastFatalError`
- `dialog` (1): `openFolder`
- `figma` (3): `fetch-images`, `get-state`, `save-pat`
- `file-watcher` (1): `get-diagnosticsh`
- `frame-pool` (30): `cdp:get-computed-style`, `cdp:get-matched-styles`, `cdp:get-resolved-styles`, `cdp:get-target-info`, `cdp:inspect-caller-element`, `check-screenshot-freshness`, `create`, `document-command`, `frame-event`, `lifecycle`, `list-debug-statesh`, `port`, `read-screenshot-metadata`, `remove`, `resolve-screenshot-url`, `transfer-port`, `wc:admit-canvas-read`, `wc:admit-encoded-capture`, `wc:cancel-encoded-capture`, `wc:capture-page`, `wc:capture-selector`, `wc:get-debug-state`, `wc:load-url`, `wc:release-encoded-capture-claim`, `wc:replace-state`, `wc:reset-capture-source`, `wc:set-bounds`, `wc:set-streaming-frame-rate`, `wc:wait-for-settled`, `wc:withdraw-canvas-read`
- `fs` (13): `changed`, `copyFile`, `exists`, `extractPdfText`, `invalidated`, `readBinaryFile`, `readDir`, `readDocxContent`, `readFile`, `resolveAbsolutePath`, `stat`, `unwatch`, `writeBinaryFile`
- `git` (4): `cancelClone`, `checkAccess`, `clone`, `cloneProgress`
- `git-status` (6): `changed`, `get-all`, `refresh`, `set-selected`, `trackh`, `update`
- `html-projection` (1): `update`
- `html-storyboard` (8): `authorize`, `changed`, `error`, `read`, `read-revision`, `release-revision`, `unwatch`, `watch`
- `import-references` (5): `convert-fig`, `convert-figma-clipboard`, `read-svg`, `save`, `save-svg`
- `install-detection` (1): `check`
- `lsp` (17): `changeDocument`, `closeDocument`, `diagnostics`, `getCodeActions`, `getCompletions`, `getComponentPropTypes`, `getDefinition`, `getElementTypeSupport`, `getFormatting`, `getHover`, `getReferences`, `getRenameEdits`, `getSignatureHelp`, `openDocument`, `start`, `stoph`, `unexpected-exit`
- `menu` (3): `open-keyboard-shortcuts`, `open-preferences`, `reload`
- `net` (1): `probeInternet`
- `notifications` (4): `chatClicked`, `chatComplete`, `getBadgeCount`, `updateBadge`
- `opencode` (1): `reconnectCliForBindingChange`
- `persist` (3): `getItem`, `removeItem`, `setItem`
- `posthog` (3): `acquireFirstLaunch`, `getAppMetadata`, `getInstallReferralToken`
- `pr-insights` (2): `fetch`, `progress`
- `provider-api-keys` (3): `clear`, `get-all`, `set`
- `remote-control` (9): `attachWorkspace`, `connection-changed`, `declareChatSessions`, `detachWorkspace`, `getConnectionStates`, `getMachineIdentity`, `peer-reset`, `remote-session-started`, `setEnabled`
- `route-snapshot` (2): `capture`, `fetch-stylesheetsh`
- `shareProjectCopy` (3): `commitAll`, `download`, `upload`
- `shell` (1): `openExternal`
- `stubAi` (3): `emitBackgroundEvents`, `enqueueResponse`, `releaseHold`
- `tailwind` (4): `changed`, `close`, `open`, `queryClasses`
- `tempo` (1): `open-url`
- `tempo-browser` (3): `automation-activity`, `close-tab`, `open-url-in-new-tab`
- `tempo-interact-preview` (1): ``
- `tempo-ui-command` (6): `cancel`, `challenge`, `hello`, `register`, `reply`, `request`
- `tempobook` (16): `acquire`, `autoMirrorCanvasDeps`, `checkWorkspaceFolderState`, `debug`, `diagnose`, `getPoolSnapshot`, `getStatus`, `hasConfig`, `initializeh`, `output`, `release`, `reportCanvasBlocked`, `setup`, `statusChanged`, `stop`, `validatePages`
- `terminal` (9): `create`, `data`, `dispose`, `exit`, `getScrollback`, `keepalive`, `list`, `resize`, `write`
- `updater` (15): `activity-request`, `activityh`, `cancel-schedule`, `collect-diagnostics`, `download-progress`, `force-upgrade-cleared`, `force-upgrade-required`, `get-changelog`, `get-changelog-index-url`, `get-state`, `idle-state`, `install`, `install-failed`, `scheduleh`, `update-downloaded`
- `visual-review` (1): `list-runs`
- `window` (10): `closeh`, `focusMainh`, `fullscreen-changed`, `isFullScreen`, `isMaximized`, `maximize`, `minimize`, `tabPopoutClosed`, `toggleFullScreen`, `toggleZoom`
- `workspace` (6): `getCurrentBranch`, `getDefaultBranch`, `mergeTempoConfig`, `readTempoConfig`, `scanRepositories`, `stripLegacyScriptsh`
- `workspaceOrg` (1): `setMap`
- `workspaces` (123): `abortRebase`, `ackDeletion`, `addRemote`, `amendCommit`, `applyHunk`, `archive`, `cancelPreparedLifecycle`, `checkBranchOnRemote`, `checkoutBranch`, `cloneToRepos`, `commitChanges`, `copyImageToClipboard`, `copyPath`, `create`, `createBranch`, `createDirectory`, `createFile`, `createGithubRepo`, `createLocalWorktree`, `createNewProject`, `createProviderRepo`, `createTag`, `delete`, `deleteBranch`, `deleteFile`, `deleteStoryboards`, `deleteTag`, `discardAll`, `discardFileChanges`, `enqueueDeletions`, `fetchh`, `finishArchiveCleanup`, `getAheadBehind`, `getBaseDir`, `getBranchCanvasSet`, `getBranchHeadSha`, `getCanvasGitStatus`, `getCanvasWorkingTreeStatus`, `getChangedFiles`, `getDefaultEditor`, `getDevServerLaunchPlan`, `getFileContent`, `getFileDiff`, `getFileHeads`, `getFileStat`, `getGitHubStatusDiagnostics`, `getGitUsername`, `getHeadCommitSha`, `getHomeDir`, `getInstalledEditors`, `getLastCommitMessage`, `getOriginalFileContent`, `getProjectsBaseDir`, `getProviderHealthh`, `getPRStatus`, `getPRStatusBatch`, `getRebaseStatus`, `getRemoteUrl`, `getReposBaseDir`, `getShareStatus`, `getStatush`, `getSubmodulesh`, `getUncommittedChangesh`, `getWorkingFileDiff`, `getWorktreeBranchh`, `gitInit`, `gitPull`, `invalidateBitbucketCredentials`, `isGitRepoh`, `listAllFiles`, `listBranches`, `listBranchInfos`, `listCanvasesInDirectory`, `listCanvasesOnBranch`, `listDeletionsh`, `listGithubOrgs`, `listIgnoredDirectoryChildren`, `listRemoteHeads`, `listRemotes`, `listRepoDestinations`, `listTags`, `listWorkspaceRootFiles`, `openFolder`, `planExplodeStoryboardDiv`, `planWrapStoryboards`, `prepareArchive`, `publishBranchh`, `pullChanges`, `pushChanges`, `readPageConfig`, `refreshBranchFromOrigin`, `removeRemote`, `renameBranch`, `renameFile`, `renameFolderDoc`, `renameRemote`, `resetWorktreeBranch`, `resolveGithubCliPath`, `resolveSharePushConflict`, `restoreArchived`, `retryProviderRepoPushh`, `saveFileContent`, `setNamedRemoteUrl`, `setRemoteUrl`, `signOutGithubCli`, `stageAll`, `stageFile`, `stashApply`, `stashDrop`, `stashPush`, `sweepScreenshotCache`, `switchBranch`, `testClearDeletionFaults`, `testReleaseDeletionBarrier`, `testSetDeletionBarrier`, `testSetDeletionFault`, `testWaitForDeletionBarrier`, `undoLastCommit`, `unlinkFile`, `unstageAll`, `unstageFile`, `waitDeletion`, `writePageConfig`
