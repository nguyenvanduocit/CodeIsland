# Kanban Board
<!-- Updated: 2026-12-14 -->

## Backlog

### T-141: Configurable auto-hide policy — idle sessions can keep island up
> New `IslandAutoHidePolicy` Core type lets users choose whether the island hides when no agent is working (`.whenNoAgentWorking`, default) or only when no session remains (`.whenNoSessionLeft`). Prevents the island from disappearing between agent runs when users want persistent session visibility.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `ee09c13` (Dec 12, 2026)
#### Criteria
- [ ] Add `Sources/CodeIslandCore/IslandAutoHidePolicy.swift` — `IslandAutoHidePolicy` struct with `IslandAutoHideRule` enum (`.whenNoAgentWorking` / `.whenNoSessionLeft`); `Codable` + `Sendable`
- [ ] `Sources/CodeIslandCore/SessionSnapshot.swift`: add `idleSince: Date?` field — set when session transitions to `.idle`; cleared on first `PreToolUse`; persisted via `PersistedSession`
- [ ] `Sources/CodeIsland/PanelWindowController.swift`: add idle deadline timer — when policy is `.whenNoAgentWorking`, the timer fires after all sessions reach `.idle` and triggers panel hide; when policy is `.whenNoSessionLeft`, only collapse when session list is empty
- [ ] `Sources/CodeIsland/Settings.swift`: add `islandAutoHideRule` key (String, default `"whenNoAgentWorking"`)
- [ ] `Sources/CodeIsland/SettingsView/BehaviorSettingsView.swift`: picker for auto-hide rule with descriptive labels; show sub-option (delay slider?) only when relevant
- [ ] Verify: (a) with `.whenNoAgentWorking` — island hides automatically when all sessions go idle; (b) with `.whenNoSessionLeft` — island stays up showing idle sessions until they are manually removed
- [ ] `swift build && swift test` passes

### T-140: Optional "Pixel Critter" mascot style for Clawd
> Add a sprite-less pixel-art alternative mascot style so the app works without the PNG sprite sheet.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `a2efb03` (v1.0.42, Dec 2026)
#### Criteria
- [ ] Port `PixelCritterView.swift` (~238 lines): pixel-art procedural character (no PNG required) for Clawd and Dex
- [ ] `Settings.swift`: add `mascotStyle` enum with `.sprite` (default) and `.pixelCritter` options
- [ ] Session card / mascot view: switch between `SpriteMascotView` (existing) and `PixelCritterView` based on setting
- [ ] `AppearanceSettingsView.swift`: mascot style picker
- [ ] `swift build && swift test` passes

### T-139: Theme picker with 7 dark palettes
> Add a theme picker (Obsidian/Nord/Catppuccin Mocha/Everforest/One Dark/Dracula/Solarized Dark) for the notch panel UI.
- **priority**: medium
- **effort**: L
- **source**: wxtsky/CodeIsland commit `77970d7` (v1.0.42, Dec 2026)
#### Criteria
- [ ] Port `Palette.swift` (~176 lines): `Palette` struct with 7 built-in themes; `PaletteKey` environment key
- [ ] `NotchPanelView.swift` and all child views: read colors from palette env key instead of hardcoded values
- [ ] `AppearanceSettingsView.swift`: theme picker showing palette name + swatch preview
- [ ] `Settings.swift`: add `selectedTheme` String key (default `"obsidian"`)
- [ ] One `PaletteTests.swift` file verifying all 7 themes load without nil colors
- [ ] `swift build && swift test` passes

### T-138: Session dots in the collapsed bar
> Show one colored dot per session in the collapsed island bar (filled for active/needs-you, grey ring for idle); configurable toggle, default off.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland commits `87df73a` + `2dce777` + 2 follow-ups (v1.0.42, Dec 2026)
#### Criteria
- [ ] `Settings.swift`: add `showSessionDots` Bool key (default `false`)
- [ ] Collapsed right wing: render one dot per session in list order using status color; filled = working/needs-you; grey ring = idle; stopped = grey ring (not coral)
- [ ] Dot count must include overflow sessions the list clips (`2dce777`)
- [ ] Tooltip on each dot shows session name + status
- [ ] `AppearanceSettingsView.swift` or compact bar settings: "Session Dots" toggle
- [ ] `swift build && swift test` passes

### T-137: Panel content retained across hover cycles (perf + scroll fix)
> Keep session list view graph alive across hover open/close cycles; also clamp panel height so session lists taller than the screen can scroll.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commits `63de442` + 10 follow-ups + `a4d8b55` + `bdfc271` + `3f28f73` + `8a0b382` (v1.0.42, Dec 2026)
#### Criteria
- [ ] Port `CollapsiblePanelContent.swift` (~154 lines): `PanelContentVisibility` observable; session list view stays alive in memory between hover open/close; only height animates on open
- [ ] `panelSize(for:)` in `PanelWindowController.swift`: clamp desired height to `min(desiredH, screen.visibleFrame.height - notchBar - divider - banner - footer)` so the list scrolls rather than exceeding the screen
- [ ] Session list scroll area likewise capped by the clamped height
- [ ] Session card header text must not overflow panel width (`bdfc271`)
- [ ] Compact density rows with no content yet span the full list width (`3f28f73`)
- [ ] Add `.equatable()` / equatability improvements on session cards to prevent unnecessary diff computations (`8a0b382`)
- [ ] **Port `a249d80` (Dec 3, 2026) — per-card isolated redraws**: new `SessionRows.swift` with per-session-keyed row views; header layout measured only when session content changes (not on every panel frame); 10fps clock during list scroll; prevents one session's update triggering a full session-list redraw
- [ ] **Port `7cc847f` (Dec 3, 2026) — parking offset fix**: retained `CollapsiblePanelContent` was flying in from a stale parking offset on reopen; fix: clear parking offset on close so the view opens at top-of-window rather than animating from a stale position
- [ ] New test pins the reopen size (panel opens at the same size it was last shown)
- [ ] `swift build && swift test` passes

### T-136: Permission-only mode (island opens only for decisions)
> Add a "Permission-only mode" setting so the island stays hidden except when approval or question input is needed.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commit `c4ff514` + 4 follow-ups (v1.0.42, Dec 2026)
#### Criteria
- [ ] `Settings.swift`: add `permissionOnlyMode` Bool key (default `false`)
- [ ] `AppDelegate.swift`: when enabled, skip launch-time panel expand
- [ ] `AppState.swift`: when enabled, skip completion card auto-expand and glance dot
- [ ] Smart Suppress: never hides an approval/question card when permission-only mode is on
- [ ] `BehaviorSettingsView.swift`: "Permission-Only Mode" toggle; when on, `autoExpandOnCompletion` shows "Do nothing" label
- [ ] Diagnostics export records the setting
- [ ] `swift build && swift test` passes

### T-135: Island no longer steals keyboard focus on click
> Fix: clicking Allow/Deny/options in the island should not steal keyboard focus from the user's terminal.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `835afd5` + 4 follow-ups (v1.0.42, Dec 2026)
#### Criteria
- [ ] Port `PanelKeyboard.take()` / `NotchCardFocusPolicy` types: island becomes key window only when clicking into an editable text field (question answer input)
- [ ] Island window must never become `mainWindow`
- [ ] Clicking Allow/Deny/option buttons returns keyboard focus to the previously frontmost app after the action completes
- [ ] "Other" option (free-text) focuses the text field, then hands keyboard back on submit
- [ ] Esc cancels remove-idle banner without routing focus through the island
- [ ] Regression test: clicking Allow on an approval card does not change `NSApp.keyWindow` to the island
- [ ] `swift build && swift test` passes

### T-134: Subagent's failed turn no longer marks its session finished
> Fix: `StopFailure` from a subagent incorrectly puts the parent session into idle; scope terminal-state transitions to the session's own agent.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `303775d` (v1.0.42, Dec 2026)
#### Criteria
- [ ] `SessionSnapshot.swift` or reducer: `endedOwnTurn = normalizedEventName == "Stop" && event.agentId == nil`; only the session's own Stop (no agent_id) ends its own turn
- [ ] Parent session card stays in `.working` / in-progress state while sub-agents are still running
- [ ] 97-line test: parent session remains active after `StopFailure` with subagent's `agent_id`
- [ ] `swift build && swift test` passes

### T-133: Fix crash on macOS 27 — replace NSFont.monospacedSystemFont at card-draw time
> Critical: `NSFont.monospacedSystemFont(ofSize:weight:)` returns nil on macOS 27; app crashes during session card or reply render. Replace with SwiftUI geometry-based metrics.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commit `36b4674` (v1.0.42, Dec 2026)
#### Criteria
- [ ] Port `LabelLayouts.swift` (new): `HuggingTextLayout` and `ColumnLayout` using SwiftUI `GeometryReader` / `alignmentGuide` instead of AppKit font metrics
- [ ] Port `MonospacedTextMetrics.swift` (new): SF Mono fixed metrics (advance-width ratio 1266/2048 em); no AppKit calls at card-draw time
- [ ] Remove all calls to `NSFont.monospacedSystemFont(ofSize:weight:)` from session cards, compact bar, and `MarkdownReplyView`
- [ ] `MarkdownReplyView`: fix nil-font → 1pt layout area bug (also in `36b4674`)
- [ ] Add test/lint rule that bans `monospacedSystemFont`, `size(withAttributes:)`, and `boundingRect(with:)` from app sources
- [ ] App does not crash on macOS 27 when rendering session cards or completion replies
- [ ] `swift build && swift test` passes

### T-108: Separate "auto-expand on question" toggle
> Add dedicated `autoExpandOnQuestion` setting separate from `autoExpandOnPermission`, with a bell badge click target in collapsed bar when off.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `dce7a1f` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Settings.swift`: add `autoExpandOnQuestion` Bool key (default `true`)
- [ ] `AppState.swift`: gate question auto-expand on `autoExpandOnQuestion` (separate from the `autoExpandOnPermission` guard added in T-080)
- [ ] When `autoExpandOnQuestion` is off, render a bouncing bell badge chip in the compact bar instead of auto-expanding; clicking it opens the question card
- [ ] `SettingsView/BehaviorSettingsView.swift`: add "Auto-Expand on Question" toggle
- [ ] `swift build && swift test` passes

### T-107: Settings — adjustable hover delay, larger text sizes, quieter volume floor
> Add hover-delay slider (0.1–1.5 s), text size picker (Small/Medium/Large), and volume floor slider (0–50%) to settings pages.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland commit `4b60e99` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Settings.swift`: add `hoverDelaySeconds` Double (default 0.5, range 0.1–1.5), `interfaceTextSize` enum Small/Medium/Large (default Medium), `volumeFloor` Double (default 0, range 0–0.5)
- [ ] Apply `hoverDelaySeconds` to the prehover timer in `NotchPanelView` (T-061 three-stage hover)
- [ ] Apply `interfaceTextSize` to session card and compact bar font scaling
- [ ] Apply `volumeFloor` in `SoundManager` as minimum playback volume
- [ ] `SettingsView/AppearanceSettingsView.swift`: hover delay slider + text size picker; `SoundSettingsView`: volume floor slider
- [ ] `swift build && swift test` passes

### T-106: "Show project name" toggle on session cards
> Add a Behavior/Appearance toggle that prefixes session card titles with the project folder name.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `4f33e2c` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Settings.swift`: add `showProjectNameOnCards` Bool key (default `false`)
- [ ] `SessionListView` (or session card component): when enabled, prepend `session.projectName` (basename of cwd) to the card's primary label
- [ ] `SettingsView/AppearanceSettingsView.swift` or `BehaviorSettingsView.swift`: add "Show Project Name" toggle
- [ ] `swift build && swift test` passes

### T-105: Extra Claude Code config directory roots
> Support multiple `$CLAUDE_CONFIG_DIR` roots so sessions from work/personal accounts both get hooks installed and usage tracked.
- **priority**: low
- **effort**: M
- **source**: wxtsky/CodeIsland commit `af8b420` + 6 fixes (post-v1.0.35, Oct 2026); extends T-079
#### Criteria
- [ ] `Sources/CodeIslandCore/`: add `ExtraConfigDirs.swift` — stores additional Claude Code root paths as JSON under `extra_config_dirs_v1` key; compare by `realpath` identity to avoid duplicates with primary
- [ ] `ConfigInstaller.swift`: on Reinstall/toggle, install hooks into all enabled extra roots; on Uninstall/toggle, remove hooks from those roots (preserve user-only entries)
- [ ] `SessionDiscoveryService.swift`: scan extra roots for `sessions.json` alongside the primary root
- [ ] `Settings/SettingsView`: UI to add/remove extra roots (file picker or text field)
- [ ] Skip Codex/Grok-specific multi-root parts; scope to Claude Code only
- [ ] Fixes `e64818f` (realpath compare), `eb56e6e` (write through symlinks), `a35f9b1` (never install through primary-owned file), `a9bc8fb` (refuse home dir) must be ported alongside the feature
- [ ] `swift build && swift test` passes

### T-104: Auto-mute event sounds when nobody is at the screen
> Mute all event sounds when screen is locked, screensaver running, or displays asleep; add "Mute when away" toggle (default on); skip boot jingle at login.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `b9905bd` + `5fbd2dc` + `ac4e0f2` + `b4d953f` + `d1fdaaa` + `SceneMuteState.swift` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/SceneMuteState.swift` (new, 55 lines): pure struct tracking three independent gates — `screenLocked`, `screenSaverActive`, `displaysSleeping`; `isMuted` = any gate true; an unlock clears all so a missed "end" notification cannot mute indefinitely
- [ ] `Sources/CodeIsland/SceneMuteMonitor.swift` (new, 67 lines): observes `com.apple.screenIsLocked/Unlocked`, `com.apple.screensaver.didstart/didstop`, `NSWorkspace.screensDidSleep/Wake`; updates `SceneMuteState` in `AppState`
- [ ] `SoundManager.swift`: gate all event sounds on `!appState.sceneMuteState.isMuted && settings.muteWhenAway`; preview sounds bypass the gate (stay audible)
- [ ] `Settings.swift`: add `muteWhenAway` Bool key (default `true`)
- [ ] `SoundSettingsView.swift`: add "Mute when away" toggle
- [ ] `AppDelegate.swift`: skip boot jingle when `ProcessInfo.processInfo.environment["XPC_SERVICE_NAME"]` indicates login-item launch (`5fbd2dc`)
- [ ] Error jingle: fire only when a whole session turn fails (not on every tool error) — `ac4e0f2`
- [ ] Port `d1fdaaa`: capture screen-lock state from the login session's DistributedNotificationCenter so the gate fires even while displays are asleep
- [ ] 93-line `AwayMuteSoundTests` + `SceneMuteStateTests` (61 lines)
- [ ] `swift build && swift test` passes

### T-103: Follow-up reminders for unanswered approvals, questions, and unseen completions
> Re-announce waiting items after a configurable interval (1/2/3/5 min) via sound + visual badge; stop when item resolves or user is in front.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commits `ee9c531` + `9e3c9c9` + `31d4509` + `97f5c66` + `9597cf5` + `e8d4bac` + `4807f18` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/FollowUpReminderScheduler.swift` (new, ~248 lines): pure timer model; takes `ReminderPolicy` (Off/1/2/3/5 min); emits `SideEffect.scheduleReminder` / `.cancelReminder`; approvals + questions up to 3× at interval, completions once; keyed by request identity (not session)
- [ ] `Sources/CodeIsland/FollowUpReminderController.swift` (new, ~393 lines): drives the scheduler; on each tick: plays same sound as original event; if island is collapsed and item is an approval with `autoExpandOnPermission` on → expand; otherwise display a bouncing bell badge in compact bar; pointer on the open card counts as "read" and stops reminder; Smart Suppress active terminal tab also stops it
- [ ] `AppState.swift` + `AppDelegate.swift`: register `FollowUpReminderController`, wire `windowDidBecomeKey` + terminal visibility to cancel reminders
- [ ] `Settings.swift`: add `followUpReminderInterval` enum (off/1/2/3/5 min, default off)
- [ ] `SettingsView/BehaviorSettingsView.swift`: add "Follow-up reminders" picker
- [ ] Fixes to port: `9e3c9c9` (key by request not session), `31d4509` (postpone when pointer in front), `97f5c66` (phone push when away — coordinate with T-102), `9597cf5` (pointer on open card stops reminder), `e8d4bac` (failed-turn reminder uses error sound), `4807f18` (promoted approval keeps reminder clock)
- [ ] Note: T-102 (push notifications) interacts with this — `97f5c66` adds push fallback for remote reminders; implement independently but leave hook
- [ ] `swift build && swift test` passes

### T-102: Push notifications to phone/chat (Bark, ntfy, Slack, Telegram, etc.)
> Send approvals, questions, finished turns, and session errors to phone or team chat channels when the user is away from their Mac.
- **priority**: medium
- **effort**: L
- **source**: wxtsky/CodeIsland commits `0d8580d` + `171b0dc` + `4a6e4b6` + many fixes (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/PushChannel.swift` (new, ~668 lines): channel types — Bark (v2 API, level timeSensitive for blocking items), ntfy (Bearer token, priority), DingTalk (HMAC-SHA256 签名), Feishu/Lark (HMAC timestamp), WeCom robot (text), Slack incoming webhook (mrkdwn off), Telegram sendMessage (HTML); `user:password@` in URL → explicit Basic header
- [ ] `Sources/CodeIslandCore/PushNotification.swift` (new, ~443 lines): `PushContent` / `PushMessageFormatter` — structured title/headline/body; credential redaction applied to every line; Markdown stripped from prose (not commands); approval content includes tool + command or project-relative path; question includes numbered options; finished turn includes reply summary
- [ ] `Sources/CodeIslandCore/PushPolicy.swift` (new, ~240 lines): gating logic (Smart Suppress, volume, deduplication per-request not per-session); retry once after hiccup; approvals never dropped for volume; throttle per team chat
- [ ] `Sources/CodeIslandCore/PushTransport.swift` (new, ~141 lines): fire-and-forget async send; redirect guard (same host, no https→http downgrade); 5 s timeout; failure logged without credentials
- [ ] `Sources/CodeIsland/AppState.swift` / `PushService.swift`: send push on PermissionRequest, AskUserQuestion, Stop (success or error); send on follow-up reminder tick (T-103 hook point)
- [ ] Settings section: per-channel enable/disable, token/URL/secret fields, test-send button, delivery status; mask keys in UI
- [ ] Skip: Codex `isSecret` prompt guard (not applicable to Claude Code-only fork), DingTalk robot if complexity is high (can be deferred)
- [ ] Security fixes to port: `4ce06c8` (refuse cross-host redirects), `61c17b7` (never POST ntfy JSON to topic URL), `bbca889` (vendor-specific text sizing), `f78b7a0` (strip IPs from failure log), `d7ef9e7` (mask in settings display), `b2bb850` (redact credential shapes)
- [ ] 321-line `PushChannelPayloadTests` + 346-line `PushPolicyTests` + 213-line `PushSigningAndResponseTests`
- [ ] `swift build && swift test` passes

### T-101: Render assistant replies as block Markdown on completion card
> Parse full assistant replies into headings, code blocks, lists, and blockquotes; display rich Markdown on the completion card with a configurable line cap.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commits `f9a58ba` + `addfd2c` + `f70957e` + `2e11fc6` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/MarkdownBlockParser.swift` (new, ~680 lines): full block-level parser — fenced code blocks, ATX headings, bullet/ordered lists, blockquotes, horizontal rules, blank-line paragraph separation; inline emphasis/code within blocks; exposed as `MarkdownBlock` value type array
- [ ] `Sources/CodeIslandCore/MarkdownPreviewText.swift` (new, ~131 lines): converts `[MarkdownBlock]` to `AttributedString` for display; respects `lineLimit` cap; `truncationMode(.tail)` on last block; tables condensed to plain text with `|` separators
- [ ] `CompletionQueueView.swift` (or `NotchPanelView.swift` completion card section): render the full parsed reply using `MarkdownPreviewText`; add "Reply Lines" cap slider in Settings → Appearance (default 6 lines)
- [ ] Note: markdown rendering fixes from T-095 (`d2a15bb`, `9da78f5`, `dd0fc48`, `07a92b4`) apply to the new parser too — port them together
- [ ] Port `cea3877` ("fix(island): stop completion replies sizing against each other", v1.0.36): `MarkdownReplyView.swift` completion card was sizing each visible session as a completion card regardless of state, causing SwiftUI main-thread hang; fix adds `isCompleted` guard and computes reply cap from first completion only — must be ported as part of this task's `CompletionQueueView` implementation
- [ ] 479-line `MarkdownBlockParserTests` + 107-line `MarkdownPreviewTextTests`
- [ ] `swift build && swift test` passes

### T-100: Session recaps + model/reasoning effort tags on session cards
> Show Claude Code's idle session recap (away_summary) on session cards; tag each card with the model name and reasoning effort level read from transcripts.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commits `7dd0b46` + `4af9433` + `37709d3` + `980650c` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/SessionRecap.swift` (new, ~156 lines): parse `system`/`away_summary` rows from JSONL transcripts; `SessionRecap(text:timestamp:)` Sendable+Codable; `SessionSnapshot.recap: SessionRecap?` (exclude from reducer-hashing)
- [ ] `Sources/CodeIslandCore/ModelLabel.swift` (new, ~200 lines): map raw model IDs to display labels (e.g. `claude-sonnet-4-5-20251022` → "sonnet 4.5"); format reasoning effort string; `ModelLabel.format(model:effort:)` pure function
- [ ] `Sources/CodeIsland/AppState+SessionMetadata.swift` (new, ~109 lines): off-main-thread backfill for recap + model/effort on session attach; updates `SessionSnapshot` without going through the main reducer
- [ ] `JSONLTailer.swift`: surface `away_summary` + `message.model` + `effort`/`perTurnEffort` rows; `980650c` fix (walk nested sub-transcripts for subagent models) must be included
- [ ] `NotchPanelView.swift`: idle session card shows recap text as a subtitle (truncated to 2 lines); model chip "sonnet 4.5 · high" displayed below session title
- [ ] Settings toggle: "Show session recap" and "Show model" in Appearance (default on)
- [ ] Port tailer fixes `3d6e195` + `9dd566d` alongside this task (pre-requisites for correct tailer behavior)
- [ ] 392-line `SessionRecapTests` + 132-line `ModelLabelTests` + 141-line `AppStateModelLabelTests`
- [ ] `swift build && swift test` passes

### T-099: Agent task checklist tracking on session cards
> Track `TaskCreate`/`TaskUpdate` and `TodoWrite` events from hooks and transcripts; render a collapsible task checklist on session cards showing what the agent is currently doing.
- **priority**: high
- **effort**: L
- **source**: wxtsky/CodeIsland commits `f70e170` + `eb97257` + `ee81191` + 6 fixes: `4a855ce`, `dd1c646`, `e72dc59`, `725d4a7`, `f124c7b` (post-v1.0.35, Oct 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/AgentTaskList.swift` (new, ~515 lines): `AgentTask` (id, title, status: pending/in_progress/done/cancelled); `AgentTaskList` with keyed-by-tool-call-id updates; handles async PostToolUse arriving before corresponding TaskCreate result; `SessionSnapshot.agentTaskList: AgentTaskList`
- [ ] `Sources/CodeIslandCore/AgentTaskParsing.swift` (new, ~448 lines): parse `TaskCreate` tool input, `TaskUpdate` `statusChange`; support `TodoWrite` for older Claude code; skip Codex `update_plan`; extract from both hook `PreToolUse`/`PostToolUse` and JSONL tailer rows
- [ ] `Sources/CodeIsland/AgentTaskProgressView.swift` (new, ~222 lines): collapsible checklist UI on session card; ✓/→/○ icons for done/in_progress/pending; truncate to N visible rows with "Show N more" expander; toggle in Settings → Behavior: "Show task checklist" (default on)
- [ ] `JSONLTailer.swift`: route `TaskCreate`/`TaskUpdate`/`TodoWrite` rows through to the `SessionSnapshot` reducer; apply fix `3d6e195` (treat replaced history as history) and `9dd566d` (start live tail where backfill stopped) as prerequisites
- [ ] Fixes to port: `4a855ce` (don't add task row for text that merely looks like TaskCreate), `dd1c646` (attach-time scan must not wipe existing list with an empty one), `e72dc59` (start with empty list after /clear), `725d4a7` (apply subagent's TaskUpdate to parent's shared list), `f124c7b` (retire plan when agent stopped updating; hide "doing X" label while idle)
- [ ] 522-line `AgentTaskListTests`
- [ ] `swift build && swift test` passes

### T-098: Fix model tracking — keep reported model, follow /model switches including 1M context
> `SessionSnapshot.model` is overwritten by each `PreToolUse` event's `metadata.model`, causing the displayed model to flicker between tool calls. Separately, `/model` slash-command switches (including new `claude-opus-4-5-20251101:1m` 1M-context variants) are not tracked because the compact bar does not update on model-change events.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `50aa3fd` (v1.0.35, Sep 24, 2026)
#### Criteria
- [ ] In `reduceEvent()` / `PreToolUse` branch: only update `session.model` when the incoming value differs and is not nil; do not overwrite a model set by a `UserPromptSubmit` or `Stop` event with an empty string from a tool-use metadata field
- [ ] Track model from `/model` command events in the `UserPromptSubmit` handler when the prompt text matches `^/model\s+(.+)$`
- [ ] Recognise `1m` context suffix in model identifiers (e.g. `claude-opus-4-5-20251101:1m`) — do not strip it from display name
- [ ] `swift build && swift test` passes

### T-097: Fix island display issues — compact bar title cap, tooltip cleanup, completion card sizing
> Three small display bugs in `NotchPanelView.swift` identified in v1.0.35: (1) the compact bar's project-name title can overflow on short project names; (2) session card tooltips accumulate stale tool-name suffix after the tool completes; (3) completion cards with very long "reply" text overflow the fixed card height.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commits `aa82246` + `e48b444` + `c0c6e34` (v1.0.35, Sep 24, 2026)
#### Criteria
- [ ] `aa82246`: compact bar title — cap project name to `ToolNameDisplay.compactMaxCharacters` (T-069 introduces this helper; port T-069 first)
- [ ] `e48b444`: tooltip cleanup — clear `toolDescription` from `SessionSnapshot` when `PostToolUse` fires (not just on `Stop`); prevents stale "tool: X" suffix in session card tooltip after tool completes
- [ ] `c0c6e34`: completion card reply — wrap reply text with `lineLimit(3)` and `.truncationMode(.tail)` in `CompletionQueueView` to prevent card height explosion on long AI replies
- [ ] `swift build && swift test` passes

### T-096: Fix question answer state keying — @State answer not tied to request ID
> `QuestionBarView` holds answer text and multi-select state in `@State` properties with no binding to the request's identity. Rapidly switching between sessions A and B before submitting causes SwiftUI to reuse the view without resetting `@State`, so the answer text typed for A is submitted to B's question.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `19188e2` (v1.0.34, Sep 23, 2026) — fixes multi-session answer contamination
#### Criteria
- [ ] In `QuestionBarView`: add a `.id(request.id)` modifier (using `QuestionRequest.id` or the underlying `AskUserQuestion` event's `toolUseId`) so SwiftUI destroys and recreates the view (resetting `@State`) whenever the displayed request changes
- [ ] Verify: in a 2-session setup with simultaneous questions, typing answer for session A then quickly clicking session B's question card does NOT pre-fill B's answer text field with A's answer
- [ ] `swift build && swift test` passes

### T-095: Fix four markdown rendering bugs in ChatMessageTextFormatter
> v1.0.35 lands four targeted fixes: (1) bold/italic inside backtick spans rendered as raw syntax, (2) double blank lines collapsed to single, (3) numbered list items re-numbered from 1 even when source starts at 3, (4) nested blockquotes emit extra leading `>`. All four confirm bugs in our `ChatMessageTextFormatter.swift`.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `d2a15bb` + `9da78f5` + `dd0fc48` + `07a92b4` (v1.0.35, Sep 24, 2026)
#### Criteria
- [ ] `d2a15bb`: inline code spans — when rendering a backtick-delimited span, strip the `*` / `_` characters from the interior and render as literal code (bold/italic has no meaning inside code)
- [ ] `9da78f5`: double blank lines — preserve two consecutive `\n\n` pairs as a visual paragraph break (currently collapsed to one `\n` in the attributed string pipeline)
- [ ] `dd0fc48`: list item numbering — detect when the first item in an ordered list has a number > 1 and start the counter from that number rather than always from 1
- [ ] `07a92b4`: nested blockquotes — a `>>` nested quote should produce exactly one extra indent level (two `AttributedString` segments), not insert a literal `>` prefix before the inner content
- [ ] Add a test per fix in `ChatMessageTextFormatterTests.swift`
- [ ] `swift build && swift test` passes

### T-094: Add configurable panel animation speed (0.5× – 2.0×)
> The notch panel open/close animation speed is hardcoded. Upstream adds a 0.5× – 2.0× slider in Settings → Appearance, defaulting to 1.0× (0.42 s open / 0.38 s close). Useful for users who find the default animation too slow (accessibility) or too fast.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland commit `13aa201` (v1.0.34, Sep 23, 2026) — extracted from PR #337 (merged alongside T-089 / PR #338)
#### Criteria
- [ ] `Settings.swift`: add `animationSpeedMultiplier` Double key (default 1.0, range 0.5–2.0)
- [ ] `NotchAnimation.swift` (or wherever open/close animation durations are defined): multiply base durations (0.42 s / 0.38 s) by `animationSpeedMultiplier` from settings
- [ ] Settings → Appearance page: add "Animation Speed" slider (0.5× – 2.0× range, 0.1 step)
- [ ] Setting persisted via UserDefaults and applied at runtime without restart; preview animation plays on slider interaction
- [ ] `swift build && swift test` passes

### T-093: Fix permission/question drain scoped to session_id only — misses agent_id
> Background subagents (Task tool) share the parent's `session_id` but each has a unique `agent_id`. `drainPermissions(forTrackingKey:)` / `drainQuestions(forTrackingKey:)` drain ALL agents sharing a session_id. Sibling background agents' pending cards disappear silently when any event arrives for the session.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `1cecfc5` (v1.0.34, Sep 23, 2026)
#### Criteria
- [ ] Confirm `agentId` field is present in `EventMetadata` / `HookEvent` (check `Sources/CodeIslandCore/Models.swift`); add it if absent and update bridge `main.swift` to forward `CLAUDE_AGENT_ID` env var
- [ ] `RequestQueueService.swift`: add `agentId: String?` parameter to `drainPermissions(forTrackingKey:agentId:)` and `drainQuestions(forTrackingKey:agentId:)`; when non-nil, only drain items whose stored `agentId` matches
- [ ] Update `AppState.swift` call sites (lines 274–275, 459–460) to pass `agentId` from the triggering event
- [ ] Verify: two concurrent background subagents each with a pending PermissionRequest; `PostToolUse` for agent A drains only A's request; agent B's card remains visible
- [ ] `swift build && swift test` passes

### T-092: Fix slash commands (/model, /clear, /compact) wrongly treated as new user prompts
> Claude Code slash commands like `/model`, `/clear`, `/compact`, `/effort` write `<command-name>` rows to the transcript with `isMeta: false`. Our `UserPromptSubmit` handler treats them as real user prompts, clearing recap state unnecessarily and flipping session status incorrectly.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `1cadc9e` (v1.0.35, Sep 24, 2026)
#### Criteria
- [ ] In `reduceEvent()` / `UserPromptSubmit` branch (`Sources/CodeIslandCore/SessionSnapshot.swift`): detect `<command-name>` message type OR a prompt string starting with `/` followed by a known command name (`model`, `clear`, `compact`, `effort`); when detected, skip recap-clearing and session status resets (treat as a no-op for state purposes)
- [ ] `AppState.swift` prompt-display path: also skip these from the "last user prompt" display in the compact bar
- [ ] Add tests: `UserPromptSubmit` with `/model claude-opus-4-5` does NOT reset `lastRecapAt`; `/clear` does NOT flip session to working; a genuine `"hello world"` prompt still resets state normally
- [ ] `swift build && swift test` passes

### T-091: Fix QuestionBarView stealing keyboard focus unconditionally on .onAppear
> `QuestionBarView.onAppear { isFocused = true }` steals keyboard focus from the user's active editor or terminal every time a question card auto-expands. The island should only take focus when the user explicitly clicks into it.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `95fb6f0` (v1.0.34, Sep 23, 2026)
#### Criteria
- [ ] `Sources/CodeIsland/QuestionBarView.swift` (line 126): replace unconditional `isFocused = true` in `.onAppear` with a conditional: only set focus when `AppState.panelHasKeyboardFocus == true` (i.e., the user already clicked into the island)
- [ ] `Sources/CodeIsland/AppState.swift`: add `@Published var panelHasKeyboardFocus: Bool = false`; set to `true` in the panel window's `windowDidBecomeKey` delegate; set to `false` in `windowDidResignKey`
- [ ] Verify: auto-expanding question card (e.g. from Claude Code firing `AskUserQuestion` while user is in VS Code) does NOT steal focus from VS Code; typing continues in VS Code; user must click the island to interact with the question
- [ ] `swift build && swift test` passes

### T-090: Replace NSAppleScript with osascript subprocess (thread-safety fix)
> `TerminalActivator.swift:229` uses `NSAppleScript` which is documented as main-thread-only. Running it off the main thread (as all terminal activation calls do) causes hangs, test failures, and occasional crashes under high concurrency.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commits `167eaff` + `380fb20` (v1.0.35, Sep 24, 2026)
#### Criteria
- [ ] Add `Sources/CodeIsland/AppleScriptRunner.swift` — `struct AppleScriptRunner` wrapping `/usr/bin/osascript` via `Process` with configurable timeout (default 5 s); runs on any thread safely; `TimeoutError` thrown on deadline exceeded
- [ ] Replace all `NSAppleScript(source:)` call sites in `TerminalActivator.swift` with `AppleScriptRunner.run(_:timeout:)`
- [ ] Add `ProcessRunner.runWithTimeout(_:timeout:)` helper if not already present (used by `AppleScriptRunner` internally)
- [ ] All terminal activation calls (Ghostty, iTerm2, Terminal.app, Warp, etc.) remain functionally equivalent — same AppleScript payloads, same fallback behaviour on error
- [ ] Port `AppleScriptRunnerTests.swift` — success path, timeout path, error path
- [ ] `swift build && swift test` passes

### T-089: Show Claude rate-limit quota windows in the island (5h / weekly / weekly-per-model)
> Claude Code has three hard rate-limit windows (5h, weekly all-models, weekly per-model) that stop long sessions without warning. Upstream adds a live quota display: footer with progress bars + reset countdowns in expanded view; optional chip (ring + %) next to the mascot in collapsed state; auto-mode selects the "pressing" window automatically.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland PR #338 MERGED as `b4bc98a` (v1.0.34, Sep 23, 2026); **also** `10c98b1` (collapsed bar quota chip, v1.0.36) + `25686bf` (footer plan-limits-first redesign, v1.0.36) — must port alongside main commit
#### Criteria
- [ ] ~~Gate: wait for PR #338 to merge~~ **Gate cleared — PR #338 merged as `b4bc98a` in v1.0.34**
- [ ] Port `ClaudeQuotaMonitor.swift` (new): reads Claude Code OAuth token from Keychain via `security find-generic-password` subprocess, fallback to `~/.claude/.credentials.json`; fetches `/api/oauth/usage` with `oauth-2025-04-20` beta header; parses 5h, weekly, weekly-per-model windows; token is read-only (never refreshed)
- [ ] Refresh logic: event-driven off `Stop` hook with 15s coalescing; 60s throttle with trailing fetch; 10-min idle tick when chip is enabled; exponential backoff 60s→15min on errors; stop on 401/403
- [ ] `NotchPanelView.swift` expanded: add quota footer line with per-window progress bar, percentage, and reset countdown; color by severity
- [ ] `NotchPanelView.swift` collapsed: optional chip next to mascot showing pressing window label, ring visualization, and percentage; auto-mode cycles: off / auto / 5h / weekly / weekly-per-model
- [ ] Auto-mode selection: window is "pressing" when used share > elapsed share OR ≥80%; 5h takes priority while pressing, otherwise tighter weekly window
- [ ] `Settings.swift`: add `quotaChipMode` (off/auto/5h/weekly/weeklyModel, default auto) key
- [ ] Port test suites: `ClaudeQuotaTests` (parsing, legacy fallback, pace calc, auto-mode rules), `ClaudeQuotaSchedulerTests` (debounce/throttle/backoff), `ClaudeQuotaMonitorTests` (use private UserDefaults suite to prevent Keychain access during tests)
- [ ] `swift build && swift test` passes

### T-085: Add SoundManager injectable test seam
> `SoundManager` has no test coverage (99 lines, zero assertions). Upstream adds `var playSink: ((String) -> Void)?` + private `emit(_:)` wrapper so tests can record what sounds fire without playing audio. New `SoundBehaviourTests.swift` pins two regressions: burst of 3 approvals plays exactly one chime; dismissed request doesn't swallow the next session's chime (T-031 regression).
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `5209423` (v1.0.32, Aug 15, 2026) — missed from Aug 16 scout; SSH remote portions of the same commit are skipped
#### Criteria
- [ ] Add `var playSink: ((String) -> Void)?` to `SoundManager`
- [ ] Add `private func emit(_ soundName: String)` — delegates to `playSink` when set, otherwise calls existing `play(_:)`; replace all internal `play(...)` call sites with `emit(...)`; leave `preview`/`previewCustom` calling `play(...)` directly (those are UI button sounds, not event-triggered sounds)
- [ ] Port `SoundBehaviourTests.swift` — skip any assertions referencing `TaskRoundComplete` (Cline-specific event not in our model)
- [ ] `swift build && swift test` passes

### T-084: Trackpad gesture support for notch panel
> Add configurable trackpad swipe gestures: swipe up to open, down to close, left/right to cycle filter modes. Includes hover-open toggle + delay slider, haptic feedback on hover, and invert-swipe setting. Pure `NotchGestureInterpreter` accumulates physical trackpad deltas and emits actions at threshold; `NotchGesturePolicy` guards valid actions per surface state.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland PR #314 (open, Aug 14, 2026) — not yet merged; watch for merge
#### Criteria
- [ ] Gate: wait for PR #314 to merge into upstream/main before implementing
- [ ] Port `NotchGesture.swift` (new, ~424 lines): `NotchGestureInterpreter`, `NotchGesturePolicy`, `NotchScrollSample`, `NotchGestureAction`, `NotchHoverPhase` state machine, `NotchGestureHitbox`, `NotchGestureRegionMetrics`
- [ ] Wire scroll event handling into `PanelWindowController.swift` — override `scrollWheel(_:)` on the panel window to feed `NotchScrollSample` values to the interpreter and dispatch resulting `NotchGestureAction` to `appState`
- [ ] `Settings.swift`: add `openOnHover` Bool (default true), `hoverOpenDelay` Double (default 0.5, clamped 0.1–1.5), `invertHorizontalSwipeDirection` Bool (default false), `hapticOnHover` Bool (default false), `hapticIntensity` Int (1=light/2=medium/3=strong)
- [ ] Adapt `navigatePrevious`/`navigateNext` actions to our session list (cycle selected session rather than upstream's filter-mode cycling, or implement filter-mode cycling if we have an equivalent)
- [ ] Settings → Behavior/Gestures page: open-on-hover toggle, delay slider, invert-swipe toggle, haptic toggle + intensity picker
- [ ] Port gesture unit tests: `NotchGestureInterpreterTests`, `NotchGesturePolicyTests`, `NotchGestureSettingsTests`
- [ ] `swift build && swift test` passes

### T-083: Fix answer routing — approval/question answers target queue head, not card's session
> In multi-session concurrent use, clicking Approve/Deny/Answer always resolves `permissionQueue.removeFirst()` or `questionQueue.removeFirst()` — the queue head — not the specific session shown on the card. If the queue is reordered or a session's entry is drained between render and click, the answer silently goes to the wrong tool call.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland issue #308 (Aug 12, 2026) + PR #310 MERGED as `5b4d9f7` (v1.0.32, Aug 15, 2026) — confirmed same bug in our `RequestQueueService.swift:38-85,106-149`
#### Criteria
- [ ] Add `pendingPermission(forSession:) -> PermissionRequest?` and `pendingQuestion(forSession:) -> QuestionRequest?` accessors to `RequestQueueService` that look up by session ID rather than position
- [ ] Update `approve(always:)`, `deny()`, `answer(_:)`, `skip()` to accept an `expectedSessionId: String?` parameter; resolve the specific session's queued request rather than calling `removeFirst()` unconditionally; if the session ID is no longer queued, drop the action (stale-card guard)
- [ ] Update `ApprovalBarView` and `QuestionBarView` callers to pass their `sessionId` to the answer methods
- [ ] Update `showNextPending()` (or the `applyShowNextPending()` caller in AppState) to collapse card surfaces whose sessions have no remaining actionable requests — prevents empty expanded cards from persisting after a drain
- [ ] Skip the `Smart Suppress` / dismissed-session portions of upstream PR #310 (we don't have those features yet)
- [ ] Add test cases: cross-session routing (session A drained, B at queue head, user answers A's visible card → B must not be answered), stale-card drop, session-scoped lookup returns correct request
- [ ] `swift build && swift test` passes

### T-082: Zed terminal click-to-jump support
> Claude Code sessions running in Zed's integrated terminal do nothing when clicked. Zed replaces the PTY environment, so `__CFBundleIdentifier` is never set; `isIDETerminal` returns false; the generic `bringToFront("zed")` fallback looks for an app literally named "zed" and silently does nothing. Upstream fix: map `TERM_PROGRAM=zed` → `dev.zed.Zed` via `termProgramToIDEBundleId` dict, then route to existing `activateIDEWindow(bundleId:cwd:)`.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #307 (Aug 10, 2026) + commit `30441c1` (v1.0.32, Aug 15, 2026) — **gate cleared, upstream fix available**
#### Criteria
- [ ] In `TerminalActivator.swift`: add `static let termProgramToIDEBundleId: [String: String] = ["zed": "dev.zed.Zed"]`
- [ ] Add routing branch before generic IDE-detection: `if let ideBundleId = termProgramToIDEBundleId[lower] { activateIDEWindow(bundleId: ideBundleId, cwd: session.cwd); return }` where `lower` is `session.termProgram?.lowercased()`
- [ ] Ensure `TERM_PROGRAM` env var is captured in bridge `main.swift` (check if already forwarded via existing `termProgram` field)
- [ ] **Skip**: all Orca-related additions from the same commit (`activateOrca`, `orcaTerminalHandle`, `orcaWorktreeId`, bridge captures for `ORCA_TERMINAL_HANDLE`/`ORCA_WORKTREE_ID`) — Orca is non-Claude CLI
- [ ] **Skip**: Hermes daemon-source timeout additions from the same commit (`daemonBackedSources`, `daemonTurnSettleTimeout`) — Hermes non-Claude CLI
- [ ] Port the Zed-specific test assertions from `OrcaAndZedActivationTests.swift`
- [ ] `swift build && swift test` passes

### T-078: Panel window intercepts mouse events during Claude Code computer_use
> When Claude Code's `computer_use` tool issues pixel-coordinate clicks, any coordinate landing on the collapsed island panel is rejected with "not in the allowed applications." The panel window captures mouse events in its frame, making those screen coordinates a dead zone for AI agents.
- **priority**: low
- **effort**: XS
- **source**: vibeislandapp/vibe-island issue #171 (Jul 18, 2026) — no upstream fix yet
#### Criteria
- [ ] Reproduce: run a Claude Code session with `computer_use` tool; confirm that click coordinates under the collapsed notch panel are blocked
- [ ] In `PanelWindowController.swift`: set `window.ignoresMouseEvents = true` when panel is in collapsed/compact state; restore to `false` when expanded (user is intentionally interacting); the toggle must track the `IslandSurface` expanded vs collapsed state
- [ ] Verify: with panel collapsed, clicks at notch-bar coordinates pass through to the window below; with panel expanded, the panel remains interactive
- [ ] `swift build && swift test` passes

### T-077: Claude Code daemon (`bg-pty-host`) breaks process-ancestry terminal detection — click-to-jump silently fails
> When Claude Code runs the session engine under its per-user daemon (`bg-pty-host`), the process tree is `launchd → daemon → engine` (no controlling TTY). Our ancestry walk stops at `ppid > 1`, so `findTerminalBundleId` returns nil and `termBundleId` is nil — click-to-jump silently does nothing.
- **priority**: high
- **effort**: M
- **source**: vibeislandapp/vibe-island issue #166 (Jul 16, 2026) — no upstream fix yet in wxtsky/CodeIsland
#### Criteria
- [ ] Confirm that a Claude Code version using `bg-pty-host` exists and is reachable (check `bg-pty-host` process ancestry on a real machine); update this task with the Claude Code version that introduced it
- [ ] When `findTerminalBundleId(for:)` returns nil (ppid chain hits 1 before reaching a `.app`), fall back to scanning running processes for a `claude` attach-client that: (a) has the same CWD as the hook event, and (b) has a non-nil `ttyPath(for:)` — walk that process's ancestry to find the terminal bundle ID
- [ ] Update `ProcessScanner.findCLIAncestorPid` / bridge `main.swift` if the attach-client correlation requires a different PID to be stamped in `_ppid`
- [ ] Verify: with daemon-hosted Claude Code session, clicking the session card jumps to the correct terminal window/tab
- [ ] Minimum viable fallback if attach-client approach is not feasible: show a "no terminal linked" hint on the session card instead of silently doing nothing
- [ ] `swift build && swift test` passes

## Todo

### T-088: Click question card to jump to asking terminal
> Extend the click-to-jump affordance from approval cards (T-036) to question cards. Session-identity row in `QuestionBar` becomes a tappable jump target with hover highlight and ↗ glyph; panel folds on jump (Auto-Collapse on) but question stays queued and answerable (distinct from Skip/deny).
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #325 MERGED as `24f5671` (v1.0.33, Sep 1, 2026)
#### Criteria
- [ ] Implement T-036 first (shared jump helper is extracted there; T-088 reuses it)
- [ ] Wire `QuestionBar.swift` with `session`, `sessionId`, and `appState` parameters (matching the `ApprovalBar` update in T-036)
- [ ] Make session-identity row (CLI icon + project folder name) in `QuestionBar` tappable: hover highlight + ↗ glyph
- [ ] On tap: call shared `startNotchCardJump(kind:session:sessionId:appState:autoCollapseAfterJump:shakeOffset:)` helper with `.question` kind
- [ ] Remote sessions: hide jump affordance (remote jump not supported)
- [ ] Auto-Collapse After Jump on: fold panel after jump but leave question in queue (do NOT drain/skip the question)
- [ ] Add `NotchCardKind.question` case (alongside `.permission`) to the shared enum
- [ ] Port tests: `testCollapsingAQuestionCardAfterAJumpKeepsItAnswerable` (confirm question survives collapse after jump)
- [ ] `swift build && swift test` passes

### T-087: Show multiplexer badge chip on session cards
> Display a small "tmux", "zellij", or "herdr" chip after the terminal name on session cards when a Claude Code session runs inside a terminal multiplexer. Computed from env vars already captured by the bridge; helps users distinguish multiplexed sessions at a glance.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland PR #326 MERGED as `c349241` (v1.0.33, Sep 1, 2026); follow-up fix `c7d72fb` (v1.0.33, Sep 1, 2026) adds Herdr chip correctness
#### Criteria
- [ ] Implement T-055 first (env vars `ZELLIJ_PANE_ID`, `ZELLIJ_SESSION_NAME`, `WEZTERM_PANE`, `TMUX`/`TMUX_PANE` stored in `SessionSnapshot`)
- [ ] Add `multiplexerLabel: String?` computed property to `SessionSnapshot` — reads stored env vars; returns `"tmux"` or `"zellij"` (innermost when nested), `nil` for plain terminals
- [ ] cmux excluded from label (cmux is already shown as the terminal name — avoids double-render)
- [ ] Screen multiplexer excluded (`STY` env var not captured by bridge; document this gap)
- [ ] Render `TerminalBadge` chip in `SessionListView.swift` or `NotchPanelView.swift` after terminal name, using the same chip style as existing session badges
- [ ] Port test: `SessionMultiplexerLabelTests` — nil for plain terminal, "tmux" when `TMUX` set, "zellij" when `ZELLIJ_PANE_ID` set, "zellij" (innermost) when both set
- [ ] `swift build && swift test` passes

### T-086: Herdr terminal multiplexer pane-jump support
> Pane-precise click-to-jump for Claude Code sessions running inside the Herdr terminal multiplexer (similar to Zellij/WezTerm support in T-055). Preserves pane identity across restarts; falls back gracefully when Herdr routing unavailable. Herdr is treated as a multiplexer chip (T-087) augmenting the terminal name, not replacing it.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland PR #323 MERGED as `00582ff` (v1.0.33, Sep 1, 2026); follow-up `c7d72fb` (v1.0.33) fixes Herdr chip vs terminal-name conflict
#### Criteria
- [ ] Capture `HERDR_PANE_ID`, `HERDR_SOCKET_PATH`, `HERDR_BIN_PATH`, **and `HC_TERMINAL_ID`** env vars in `CodeIslandBridge/main.swift` (alongside existing `ZELLIJ_PANE_ID`/`WEZTERM_PANE`); `HC_TERMINAL_ID` is set when Claude Code runs inside the Herdr desktop app (`f67c62d`, Dec 12, 2026)
- [ ] Add `herdrPaneId`, `herdrSocketPath`, `herdrBinaryPath`, **and `herdrTerminalId`** fields to `SessionSnapshot` + `SessionPersistence.PersistedSession`; `herdrTerminalId` from `HC_TERMINAL_ID` identifies the Herdr desktop app window
- [ ] Add `hasHerdrRoute: Bool` computed property — requires both non-empty `herdrPaneId` and `herdrSocketPath` starting with `/`; incomplete pair counts as no route; also detect Herdr desktop app via `herdrTerminalId` non-empty OR running app bundle ID `herdr-core` (`f67c62d`)
- [ ] Add new `Sources/CodeIsland/HerdrController.swift` — `shouldRoute(_:)`, `identity(from:)`, `focus(_:)` backed by `herdr agent focus <paneId>` via `HERDR_SOCKET_PATH`; `agent get` for jump validation; fallback calls `activate(allowHerdr: false)` on focus failure
- [ ] In `TerminalActivator.activate()`: call `activateHerdrIfAvailable()` first (returns true → return); add `herdrHostBundleId(for:)` to raise the host terminal after Herdr focus succeeds
- [ ] `TerminalVisibilityDetector`: route through `HerdrController.shouldRoute` rather than `identity(from:)` to prevent zellij-inside-herdr disagreement
- [ ] Follow `c7d72fb`: ensure `multiplexerLabel` (T-087) returns `"herdr"` for Herdr sessions, not replacing `terminalName` — Herdr nests inside a terminal exactly as tmux/zellij do
- [ ] Port `HerdrControllerTests.swift` (~92 lines)
- [ ] `swift build && swift test` passes

### T-081: Fix panel invisible on HiDPI displays — clamp window height to screen
> `panelSize(for:)` computes height as `maxSessions * 90 + 60` with no upper bound. On Retina displays the oversized backing store can trigger macOS WindowServer GPU-memory optimisation that blanks the panel until a mouse event forces recomposition. Fix: clamp to `screen.visibleFrame.height`.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland PR #305 MERGED as `00caa11` (v1.0.32, Aug 15, 2026) + issue #304 — confirmed same bug in our `PanelWindowController.swift:119–124`
#### Criteria
- [ ] In `PanelWindowController.swift` `panelSize(for screen:)`: rename `maxH` to `desiredH`, then add `let maxH = min(desiredH, screen.visibleFrame.height)` — the session list already scrolls internally so clamping the window never hides content
- [ ] Verify: on a HiDPI Retina display, the panel remains continuously visible with no blank/invisible episodes; `isVisible` and `alphaValue` stay consistent on macOS 26
- [ ] `swift build && swift test` passes

### T-076: Fix panel detaching from notch after display reconfigure / wake (macOS 27 beta)
> Panel intermittently shifts from the physical notch center to the upper-left corner beneath the menu bar on macOS 27.0 beta; root cause: AppKit's `constrainFrameRect` clamps borderless windows below the menu bar on display reconfigure and wake — a stricter enforcement in macOS 27. Upstream fix available in v1.0.31.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #263 (Jul 14, 2026) + commit `ee36a64` (v1.0.31, Jul 23, 2026) — upstream fix available
#### Criteria
- [ ] In `PanelWindowController.swift` `KeyablePanel` subclass, override `constrainFrameRect(_:to:)` to return the proposed rect unchanged — prevents AppKit from clamping the borderless panel below the menu bar on display reconfigures and wakes
- [ ] In `windowDidMove` delegate: compare `window.frame.origin.y` to the expected top-of-screen position; if panel has drifted downward (more than 4pt below the notch), call `repositionWindow()` to snap it back — handles any post-sleep re-placement that bypasses `constrainFrameRect`
- [ ] Port from upstream `ee36a64` (19 additions, 1 deletion in `PanelWindowController.swift`)
- [ ] Verify on macOS 27.0 beta: panel stays at notch after display sleep/wake and display reconfiguration; no regression on macOS 14/15 (existing `repositionWindow` path must still work)
- [ ] `swift build && swift test` passes

### T-075: Quiet hours — mute event sounds during a configured time window
> Add a configurable quiet-hours gate to `SoundManager`: a half-open `[start, end)` minute-of-day window during which event sounds and the boot chime are silenced. Settings previews stay audible. `start > end` spans midnight correctly; `start == end` never mutes (use master sound toggle for that).
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `da5f80b` (v1.0.30, Jul 10, 2026)
#### Criteria
- [ ] `Settings.swift`: add `quietHoursEnabled` Bool (default false), `quietHoursStart` Int (minutes since midnight, default 1320 = 22:00), `quietHoursEnd` Int (default 420 = 07:00)
- [ ] `SoundManager.swift`: add `nonisolated static func isInQuietHours(minutesSinceMidnight:start:end:) -> Bool` covering normal + midnight-spanning windows; add `private var quietHoursActive: Bool` that reads settings + current time; gate `handleEvent()` and `playBoot()` on `!quietHoursActive`; `storedMinutes()` helper falls back to `SettingsDefaults` when key is absent (to avoid `integer(forKey:)` returning 0 for unset)
- [ ] Settings → Sound page: toggle + two time pickers (start / end)
- [ ] Port `QuietHoursTests.swift`: normal window, midnight-spanning, same-start-end edge case
- [ ] `swift build && swift test` passes

### T-074: Git branch / worktree indicator on session cards
> Show the checked-out git branch name on each session card; flag linked worktrees with ⧉. Reads `.git/HEAD` (and `gitdir:` pointer for worktrees) directly — no `git` subprocess. Refreshes on cwd changes and at Stop. Toggle in Settings → Appearance. Upstream: `GitBranchReader.swift` (new Core file, ~85 lines + 137-line test suite).
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `6bffcfd` + `c62ace8` + relevant parts of `a30462a` (v1.0.30, Jul 10, 2026)
#### Criteria
- [ ] Add `Sources/CodeIslandCore/GitBranchReader.swift` — pure enum, walks up max 12 dirs from `cwd`, reads `.git/HEAD`; distinguishes linked worktrees (`/.git/worktrees/` path) from submodules (`.git/modules/…`); returns `GitBranchInfo(branch:isWorktree:)?`
- [ ] `Sources/CodeIslandCore/SessionSnapshot.swift`: add `public var gitBranch: GitBranchInfo?`; exclude from `CodingKeys` (not persisted — branch may change between runs)
- [ ] `Sources/CodeIsland/AppState.swift`: fire branch resolution **off the reducer** via `Task.detached` after `reduceEvent()` completes, not inside the reducer; guard `remoteHostId == nil` before reading local filesystem; re-read branch for persisted sessions on restore (`c62ace8`)
- [ ] `Sources/CodeIsland/NotchPanelView.swift`: add small branch label (+ ⧉ badge for worktrees) on session card below display name
- [ ] `Sources/CodeIsland/Settings.swift`: `showGitBranch` Bool key (default true)
- [ ] `Sources/CodeIsland/SettingsView.swift`: Appearance page toggle
- [ ] Port `GitBranchReaderTests.swift` — HEAD parsing, detached HEAD short SHA, gitdir pointer, worktree detection
- [ ] `swift build && swift test` passes

### T-073: Claude token-usage footer from local transcripts
> Add a session-list footer that aggregates token usage across all Claude Code transcripts (`~/.claude/projects/**/*.jsonl`) in real time. Shows last-5h and today totals, with a 12h hourly sparkline. Incremental reads (per-file byte offsets) — never re-reads the full file. Local-only, no API calls. Toggle in Settings → Appearance. New Core file: `ClaudeUsageScanner.swift`.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commits `73e7463` + `9814945` + relevant scanner parts of `a30462a` (v1.0.30, Jul 10, 2026); `ProjectsWatcherBox` pattern from PR #262; **critical bugfix `1f45e93` (v1.0.31, Jul 23, 2026) — must include when implementing**
#### Criteria
- [ ] Add `Sources/CodeIslandCore/ClaudeUsageScanner.swift` — `ClaudeUsageTotals` struct, `ClaudeUsageScanner.Snapshot`, `ClaudeUsageScanner.FileCache` (incremental per-file state), `scan(claudeHome:now:cache:)` static method; deduplicates on `message.id` within each file; handles truncation reset; `a30462a` incremental optimization is already folded into upstream's final state
- [ ] `Sources/CodeIsland/AppState.swift`: add `ProjectsWatcherBox` (thread-safe weak-ref box with NSLock + cancelled flag) for the FSEvents stream callback — prevents `assumeIsolated` trap when AppState is released off the main actor in async tests; own a `ClaudeUsageScanner.FileCache` instance; trigger lazy `scan()` on panel expansion, throttled to 2-minute minimum; store result as `@Published var usageSnapshot: ClaudeUsageScanner.Snapshot?`
- [ ] `Sources/CodeIsland/NotchPanelView.swift`: add footer row below session list showing "5h: Xk out / Xk in" and today totals; sparkline (12 hourly bars); tooltip with cache detail; hidden when `usageSnapshot == nil` or toggle off
- [ ] `Sources/CodeIsland/Settings.swift`: `showUsageFooter` Bool key (default true)
- [ ] `Sources/CodeIsland/SettingsView.swift`: Appearance toggle
- [ ] **Port `1f45e93` fix in `JSONLTailer.swift`**: advance read offset by `appended.count` (bytes read from disk) NOT `combined.count - trailingFragment.count`; the original formula drifts offset past EOF after each partial-line episode, causing every subsequent small append to be misdetected as truncation and triggering a full-file rescan — pins CPU to ~100% on overnight-grown transcripts; also port the three regression tests from `JSONLTailerTests.swift`
- [ ] Port `ClaudeUsageScannerTests.swift` (~87 assertions) — window dedup, incremental reads, truncation, sparkline bucketing
- [ ] **Account scope**: display and cache must be scoped to the currently active Claude account; switching accounts (log-out + log-in) must clear stale usage numbers — do not persist across account changes (vibe-island issue #210, Aug 7, 2026)
- [ ] **Watcher teardown**: on `AppState.deinit` (or app termination), cancel FSEvents stream and ensure all file descriptors are closed; watcher must not outlive AppState and must not leave zombie children or leaked pipe descriptors (vibe-island issue #208, Aug 6, 2026)
- [ ] `swift build && swift test` passes

### T-072: Add Terax terminal click-to-jump support
> Terax (`app.crynta.terax`) is not in `knownTerminals`; clicking a session card for an agent in Terax misroutes or falls back to Terminal.app. Fix: register bundle ID + route to `activateByBundleId` (same pattern as Superset, since Terax's webview tabs have no AppleScript API). Gate cleared — PR #253 merged as `def6162` in v1.0.30 (Jul 10, 2026).
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `def6162` (v1.0.30, Jul 10, 2026) — PR #253 merged
#### Criteria
- [ ] Add `("Terax", "app.crynta.terax")` to `knownTerminals` array in `TerminalActivator.swift`
- [ ] Add activation branch: when `session.termBundleId == "app.crynta.terax"` call `activateByBundleId("app.crynta.terax")` (mirrors Superset pattern)
- [ ] Port `TeraxSupportTests` from upstream PR: verify Terax recognized in `knownTerminals` and routed correctly
- [ ] `swift build && swift test` passes

### T-070: Support Claude Code Desktop sessions (com.anthropic.claudefordesktop)
> Anthropic's native macOS Claude Code Desktop app shares `~/.claude/settings.json` with the CLI and fires the same hooks (PreToolUse, PostToolUse, AskUserQuestion, PermissionRequest). Users running Claude Code from the desktop app get no visibility in CodeIsland today — sessions are unrecognized. Upstream fix: `4fbd0f9` (Jul 5, 2026).
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `4fbd0f9` (Jul 5, 2026) — closes upstream issue #211; **also** `03844f9` (v1.0.36, exact session jump via `CLAUDE_CODE_HOST_SESSION_ID`) + `2196be7` (Dec 11, 2026, URL scheme fix) — port alongside main commit
#### Criteria
- [ ] `Sources/CodeIslandCore/SessionSnapshot.swift`: add `"com.anthropic.claudefordesktop": "Claude"` to bundle ID → source name mapping; desktop sessions receive the "Claude" host tag and exemption from terminal-orphan cleanup (no terminal parent PID to check)
- [ ] `Sources/CodeIsland/AppState.swift`: recognize Claude Code Desktop in native-app mode detection — check if session cwd paths contain `/claude.app/contents/` or similar app-container prefix; apply native-app lifecycle rules (no terminal process monitoring, no PID-based orphan cleanup)
- [ ] `Sources/CodeIsland/TerminalActivator.swift`: register bundle ID `com.anthropic.claudefordesktop` with display name `"Claude"` for session card labeling; **exclude** from click-to-jump fallback mapping — desktop sessions have no terminal window to jump to; attempting activation would steal focus from terminal CLI sessions
- [ ] `ClaudeDesktopCodeSession.swift`: use URL scheme `claude://claude.ai/epitaxy/<id>` (**not** `claude://code/continue?session=<id>` — the old scheme broke in Claude Desktop 18.19841; fix is `2196be7`, Dec 11, 2026)
- [ ] Verify: running Claude Code from the Desktop app produces a session card with the Claude icon; approval/question prompts appear and respond correctly; clicking the session card does nothing (or shows a "no terminal to jump to" hint) rather than stealing focus
- [ ] Port `ClaudeDesktopSupportTests.swift` coverage: native app mode detection, activation conflict prevention (bundle ID in exclusion list)
- [ ] `swift build && swift test` passes

### T-069: Fix compact bar overflow when tool_use name is too long
> Long tool names (e.g. `mcp__someServer__doComplexOperation`) overflow the compact notch bar's center `Text`, pushing `CompactLeftWing` (mascot) and `CompactRightWing` (session count) off-screen. Upstream fix: new `enum ToolNameDisplay { compact() }` truncates to 24 chars; `CompactRightWing` also gains a project name display (CWD basename).
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commits `a06ad44` + `b426e93` (Jun 24, 2026) — fixes upstream issue #241
#### Criteria
- [ ] Add `enum ToolNameDisplay` to `NotchPanelView.swift` with `static let compactMaxCharacters = 24`, `static let compactMaxWidth: CGFloat = 120`, and `static func compact(_ tool: String, maxCharacters: Int = compactMaxCharacters) -> String` that trims and appends `"..."` for strings exceeding the limit
- [ ] Apply `ToolNameDisplay.compact()` to the center text in `NotchPanelView.body` (line 68) — wrap `msg` before display
- [ ] (Optional) Update `CompactRightWing` to show CWD basename (project name) alongside session count when screen width allows — add `private var projectName: String?` computed from `displaySession?.cwd`
- [ ] Verify: run a Claude Code session with a long MCP tool name (e.g. `mcp__filesystem__read_multiple_files`) and confirm mascot and session count remain visible in compact bar
- [ ] `swift build && swift test` passes

### T-068: Fix `claudeProjectDirEncoded()` missing dot-encoding — breaks title/usage for worktree sessions
> `claudeProjectDirEncoded()` only replaces `/`, spaces, and non-ASCII with `-`, but Claude Code also replaces `.`. Any session whose cwd contains a `.` component (e.g. `.claude/worktrees/<branch>`) builds a wrong transcript path, so `SessionTitleStore` and `SessionUsageReader` silently fail — session title and token usage/cost not displayed.
- **priority**: high
- **effort**: XS
- **source**: vibeislandapp/vibe-island issue #150 (Jun 21, 2026) — bug identified in open-vibe-island reference code; confirmed in our `AppState.swift:731`
#### Criteria
- [ ] In `claudeProjectDirEncoded()` (`AppState.swift:731`), add `c == "."` to the replacement condition so dots are encoded as `-`, matching Claude Code's own encoding
- [ ] Add unit test: encode `"/home/user/proj/.claude/worktrees/jovial-hamilton-f836c1"` and verify output is `-home-user-proj--claude-worktrees-jovial-hamilton-f836c1` (note double-dash from `/.`)
- [ ] Verify `SessionTitleStore.claudeTitle()` and `SessionUsageReader.transcriptPath()` find the correct file for a worktree session after the fix
- [ ] `swift build && swift test` passes

### T-062: Investigate cmux multi-session expand-all bug
> User report: when multiple cmux sessions are visible in the panel, clicking one card causes ALL session cards to expand simultaneously instead of just the clicked one. Upstream issue #212 closed "completed" in v1.0.28 (Jun 15, 2026) but no identifiable commit addresses it directly — may have been fixed as a side effect of another change.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland issue #212 (Jun 1, 2026) — closed "completed" in v1.0.28 without clear commit; cmux pane support in our codebase via T-022
#### Criteria
- [ ] Reproduce the bug: run 2+ Claude Code sessions under cmux; verify whether our panel expands all cards on a single click
- [ ] If reproduced: trace how cmux sessions are grouped/keyed in `SessionSnapshot` or `AppState`; determine whether sessions share a session ID or the expand gesture is broadcast to all visible cards
- [ ] Fix the expand-group logic so only the clicked card expands
- [ ] `swift build && swift test` passes

### T-061: Refine notch hover interaction — prehover state machine
> Upstream commit `e3ac11c` (Jul 5, 2026) adds a 3-state hover machine (collapsed → prehover → expanded). A quick mouse pass-through triggers only the first-stage prehover animation then reverses, preventing accidental full panel opens. Expand delay: 0.5 s; collapse delay: 0.5 s after leave. Gate cleared — PR #208 was declined but the feature was committed directly to upstream main.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `e3ac11c` (Jul 5, 2026) — direct commit to main; PR #208 closed
#### Criteria
- [ ] Add `NotchHoverPhase` enum (`collapsed`, `prehover`, `expanded`) to `NotchPanelView.swift`
- [ ] Implement `NotchHoverInteraction` struct with timing constants: prehover animation 0.21 s, expand delay 0.5 s, collapse delay 0.5 s after leave
- [ ] On cursor enter → `prehover`: slight width delta (+7 pt) + scale (1.004) as immediate feedback; start 0.5 s timer; if cursor leaves before timer fires, play reverse animation back to `collapsed`; if timer fires, transition to `expanded`
- [ ] Add `hoverPrehover` animation constant to animation constants file (0.21 s duration)
- [ ] Sync phase when surface changes externally (e.g. panel hidden by another event while prehovered)
- [ ] Width-scale slider: change from `step: 10` to `step: 1` in `SettingsView.swift` (1% increments) — implement alongside T-021 which also touches the width slider
- [ ] **Port `e0c045b` (Dec 11, 2026) — 5-line fix**: the prehover phase change inside `withAnimation` must use the same transaction as the outer hover animation so the panel doesn't step inward visually before reversing; without this the initial prehover expansion looks like a stutter
- [ ] Port upstream unit tests covering: quick pass-through (no expand), dwell > 0.5 s (expands), width-scale bounds
- [ ] `swift build && swift test` passes

### T-058: Investigate and fix dual permission prompt (CodeIsland panel + Claude Code native)
> Users see both the CodeIsland island panel AND Claude Code's own in-terminal PermissionRequest prompt simultaneously and must answer both. Root-cause: `HookResponse.permission()` format (`decision.behavior`) may not match what newer Claude Code versions expect (`permissionDecision` string), causing Claude Code to ignore the hook response and fall through to its native UI.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #200 (May 28, 2026) — no upstream fix yet; confirmed in our `Models.swift:317` and `main.swift:325`
#### Criteria
- [ ] Verify our `HookResponse.permission()` format: current output is `{"hookSpecificOutput": {"hookEventName": "PermissionRequest", "decision": {"behavior": "allow"}}}` — confirm whether Claude Code ≥ 2.x accepts this format or now requires `{"hookSpecificOutput": {"hookEventName": "PermissionRequest", "permissionDecision": "allow"}}`
- [ ] If format mismatch confirmed: update `HookResponse.permission()` in `Models.swift:317` to emit the `permissionDecision` key instead of nested `decision.behavior`; update `HookResponse.answer()` and `HookResponse.skipQuestion()` accordingly
- [ ] Verify the bridge's `recvAll()` path actually blocks Claude Code from showing its native prompt (timeout is 86400s for blocking events — should be fine)
- [ ] Check hook `timeout` value written by `ConfigInstaller.swift` in `~/.claude/settings.json`; confirm it is sufficient (86400) for PermissionRequest hooks
- [ ] `swift build && swift test` passes

### T-048: Fix main-thread block in detectClaudeVersion() — app freezes on activation
> `ConfigInstaller.detectClaudeVersion()` calls `proc.waitUntilExit()` synchronously. It is invoked from `checkAndRepairHooks()` on `@MainActor AppDelegate`, which runs on every app-activation event (user switching back to the app) and every 300 s via background timer. Slow Claude CLI startup or permission dialogs will freeze the entire app UI.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #139; upstream fix in v1.0.24 commits `61ab21e`/`7748e48`/`67d8039`/`78000a7`/`fecfed9` (Apr 29, 2026)
#### Criteria
- [ ] In `AppDelegate.checkAndRepairHooks()`: wrap `ConfigInstaller.verifyAndRepair()` call in `Task.detached(priority: .utility) { ... }` so the synchronous subprocess no longer blocks the main actor
- [ ] Add a 5-second timeout to `detectClaudeVersion()` (`proc.waitUntilExit()` → timer-based cancel + `waitUntilExit()` on background thread, or use `AsyncProcess` pattern)
- [ ] `app.activate` notification observer callback in `AppDelegate` already runs on `.main` queue — keep only UI-update code there; move `checkAndRepairHooks()` off main
- [ ] `swift build && swift test` passes

### T-026: Configurable notch height modes to fix panel misalignment
> Some Macs (e.g. MacBook Air 15") have a 1px gap between the panel and the physical notch. Add three height modes: align to notch (default), align to menubar, or custom slider.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #80 (MERGED Apr 13, 2026)
#### Criteria
- [ ] `Settings.swift` adds `notchHeightMode` key with enum: `notch` / `menubar` / `custom`; `notchHeightOffset` key (Int, default 0) for custom mode
- [ ] `PanelWindowController.swift` height calculation reads the mode; `menubar` uses `NSStatusBar.system.thickness`; `custom` applies user offset
- [ ] Settings → Appearance page has a segmented picker for mode + a slider (visible only when `custom` selected)
- [ ] Changing the setting instantly rebuilds the panel (no restart required)
- [ ] `swift build && swift test` passes

### T-027: Auto-collapse panel after successful session jump (opt-in)
> When clicking a session card, optionally collapse the panel if the terminal switch succeeded. On failure, show shake + error sound.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #86 MERGED (Apr 15, 2026), commit `1f9618b`
#### Criteria
- [ ] `Settings.swift` adds `autoCollapseAfterSessionJump` Bool key (default `false`)
- [ ] `TerminalActivator` returns a success/failure result from `activate()` (or a completion closure)
- [ ] On successful jump when setting is on: collapse panel (hide `sessionList` / `completionCard` surface)
- [ ] On failed jump: play error sound + trigger shake animation on the session card
- [ ] Remote sessions excluded from auto-collapse
- [ ] Settings → Behavior page has a toggle with preview animation
- [ ] `swift build && swift test` passes

### T-030: Bump stuck-session idle threshold from 60s to 300s for long-thinking agents
> Unmonitored sessions with no active tool are auto-reset to idle after 60s — too aggressive for agents doing extended reasoning without tool calls.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `48520de` (v1.0.20, Apr 13, 2026) — fixes issue #75
#### Criteria
- [ ] In `AppState.swift` stuck-detection loop, change `threshold = session.currentTool != nil ? 180 : 60` → `threshold = session.currentTool != nil ? 180 : 300`
- [ ] `swift build && swift test` passes

### T-031: Add dismiss action for permission requests
> Add a third "Dismiss" button to the approval bar that abandons the request without sending Allow/Deny to Claude Code. Dismissed sessions are skipped in the queue and re-surface on a new permission event.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #93 MERGED (Apr 16, 2026), commit `fb64020`
#### Criteria
- [ ] Port dismiss action to `ApprovalBarView` — third button alongside Allow/Deny
- [ ] `AppState` / `RequestQueueService` tracks dismissed sessions and skips them when selecting next queued request
- [ ] Dismissed session re-enters queue when a new permission event arrives for that session
- [ ] Multi-session: dismissing advances to next pending session
- [ ] ⚠️ **MUST fix the card-display gate at the same time** (T-083 root cause, upstream issue #309 / PR #311 MERGED as `f20e25a` v1.0.32): `enqueuePermission()` currently gates card display and sound on `permissionQueue.count == 1`; once dismiss keeps items in the queue while hiding them, `count` never returns to 1 and all subsequent requests arrive silently. Replace the `count == 1` gate with a visibility-based check (`nextVisiblePermissionIndex()`) before appending; decouple the sound gate from the card gate.
- [ ] Unit tests cover dismiss-skip, re-display, multi-session scenarios, and the gate regression (ref: upstream `AppStatePermissionFlowTests.swift`, `AppStatePermissionGateTests.swift` from `f20e25a` v1.0.32)
- [ ] `swift build && swift test` passes

### T-033: Reduce Energy Impact — comprehensive idle CPU fix (10% → 1%)
> `CGWindowListCopyWindowInfo` runs every 1 second (fix: 5s). Mascot `TimelineView` keeps SwiftUI's display link active even when nothing is happening — the panel's full layout pass runs every display-link cycle, costing ~7.6% CPU alone. v1.0.28 added `MascotAnimationGate` with sleep/wake gating; v1.0.29 added universal `MascotTimeline` wrapper; v1.0.32 (`14b75be`) adds `isIdleSettled` flag that gates animation entirely when island is collapsed + all sessions idle, plus coalesces `needsLayout`/`needsUpdateConstraints` dispatches in `PanelWindowController`, plus lazy `runningBundleIds()` in `cleanupIdleSessions()`. Confirmed fix: 10.2% → 1.2% CPU at idle (measured by upstream, Aug 2026).
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `136737a` (v1.0.21) — screen-poll fix; `25acb1a` (v1.0.28) — `MascotAnimationGate` sleep/wake; `0971ad3` + `d5fe917` (Jul 5, 2026) — universal `MascotTimeline` + 8fps idle cap; **`14b75be` (v1.0.32, Aug 15, 2026) — definitive fix: `isIdleSettled` + layout coalescing + lazy runningBundleIds**
#### Criteria
- [ ] Change `Task.sleep(for: .seconds(1))` → `.seconds(5)` at `PanelWindowController.swift:426` in `configureAutoScreenPolling()`
- [ ] Port `MascotAnimationGate.swift` `isIdleSettled` flag from `14b75be`: add `@Published private(set) var isIdleSettled: Bool = false`; update `shouldAnimate(isVisible:isAwake:isIdleSettled:)` to return false when settled; add `setIdleSettled(_ settled: Bool)` that bumps `epoch` on exit from settled state (so `TimelineView` re-anchors to now, not to the missed ticks)
- [ ] `AppState.swift`: call `gate.setIdleSettled(true)` when island is collapsed + all sessions idle; call `setIdleSettled(false)` on any session activity, hover, or expansion; port lazy `runningBundleIds()` closure in `cleanupIdleSessions()` (replaces unconditional XPC call every 3s)
- [ ] `PanelWindowController.swift`: coalesce `needsUpdateConstraints` and `needsLayout` dispatches into single deferred apply per run-loop turn using `pendingConstraintsValue`/`pendingLayoutValue` vars; replace 500ms `withObservationTracking` polling loop with event-driven re-arm from `onChange`
- [ ] Create `MascotTimeline` SwiftUI `View` wrapper for mascot views: observes sleep/wake + panel visibility; stops driving `TimelineView` when hidden/asleep/idle-settled; bumps `animationEpoch` on re-enable; enforces 20fps interval floor; handles speed scaling via `@Environment(\.mascotAnimationsActive)` + `@Environment(\.mascotAnimationEpoch)`
- [ ] Replace all individual `TimelineView(.periodic)` calls in mascot view files with `MascotTimeline`; cap idle scenes to 8fps
- [ ] Port `MascotAnimationGateTests.swift` from `14b75be` (38-line test suite covering settled/unsettled transitions)
- [ ] `swift build && swift test` passes

### T-032: Fix fenced code block rendering in chat view
> `AttributedString(markdown:inlineOnlyPreservingWhitespace)` misparses fenced code blocks — the language identifier merges into the first line and all newlines inside the fence collapse. Split on fence markers and render code bodies as literal `AttributedString`.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `cf9fb81` (v1.0.21, Apr 16, 2026) — fixes issue #101
#### Criteria
- [ ] `ChatMessageTextFormatter.inlineMarkdown(_:)` detects ` ``` ` fence markers and splits the input into fenced/non-fenced segments
- [ ] Non-fenced segments rendered via existing `AttributedString(markdown:)` path
- [ ] Fenced segments rendered as literal `AttributedString` (no markdown parsing) preserving all newlines and raw content
- [ ] Language identifier stripped from code body before rendering
- [ ] Segments concatenated in order and cached in `markdownCache` as before
- [ ] Tests added for: code block with language tag, code block without tag, multiple code blocks, code block with markdown-like content inside
- [ ] `swift build && swift test` passes

### T-034: Fix ConfigInstaller destructive reformat of ~/.claude/settings.json
> ConfigInstaller.swift uses JSONSerialization with .sortedKeys, which reorders all keys, escapes forward slashes, and strips trailing newlines on every install/repair cycle. Noisy for users who version-control their Claude settings.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland issue #106, commit `adf41b6` (v1.0.22, Apr 23, 2026) + `5836218` (v1.0.40, Oct 23, 2026) — upstream fix available
#### Criteria
- [ ] Port `JSONMinimalEditor.swift` from upstream `adf41b6` — minimal-diff editor that splices key/value changes without rewriting the whole file
- [ ] Update `ConfigInstaller.swift` to use `JSONMinimalEditor` instead of `JSONSerialization.data(..., [.prettyPrinted, .sortedKeys])`
- [ ] Port `JSONMinimalEditorTests.swift` (14 tests covering comment preservation, idempotency, malformed input)
- [ ] Add `isSameJSONDocument(existing:proposed:) -> Bool` static method from `5836218`; in `setTopLevelValue()`, call it before writing and skip the write when content is structurally equivalent (prevents spurious mtime updates)
- [ ] Test: call `setTopLevelValue()` on an already-correct `settings.json`; confirm file mtime is unchanged
- [ ] Manual check: install hooks on a real `~/.claude/settings.json` with comments and custom key order; confirm no reformat
- [ ] `swift build && swift test` passes

### T-035: Fix agent disappearing from island bar when switching macOS Spaces
> Upstream issue #104: session's agent indicator disappears when returning to the desktop where the terminal lives. Root cause: stale fullscreen-space latch in PanelWindowController keeps panel hidden for up to 1.5s after a Space switch. Also: upstream issue #154 (May 4 2026, filed AFTER v1.0.22) reports panel permanently invisible on non-first desktops on Mac mini M4 (no notch) — suggests `0850f35` latch fix alone may be insufficient for non-notch multi-desktop path; upstream has no additional fix yet.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland issue #104 + #154, commit `0850f35` (v1.0.22, Apr 23, 2026) — upstream fix available for latch; non-notch case unresolved upstream
#### Criteria
- [ ] In `PanelWindowController.swift` Space-switch handler, clear the fullscreen-space latch immediately when entering a non-fullscreen Space (don't wait for next poll interval)
- [ ] Port the 8-line fix from `0850f35` in `PanelWindowController.swift`
- [ ] Also port the menu bar gap fallback removal from `4fd5a64` (-6 lines): remove `menuBarGap = screen.frame.maxY - screen.visibleFrame.maxY; if menuBarGap < 1 { return true }` — this false-positive shortcut triggers when menu bar is hidden (fullscreen), causing the panel to show on wrong displays
- [ ] After porting, test on a non-notch external display: switch Spaces and verify panel appears on each desktop (not just first)
- [ ] If panel is permanently invisible on non-first desktop on non-notch display, investigate whether `.collectionBehavior` or screen-detection logic needs adjustment for that path
- [ ] `swift build && swift test` passes

### T-029: Fix Ghostty: clicking session triggers quick terminal instead of focusing tab
> When a Claude Code session is running in Ghostty, clicking the session card in the panel triggers Ghostty's quick-terminal (Quake dropdown) instead of focusing the correct window/tab.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #84; upstream fix in commit `48520de` (v1.0.20, Apr 13, 2026)
#### Criteria
- [ ] Remove `app.activate()` at `TerminalActivator.swift:98` inside `activateGhostty()` — calling it before the AppleScript is what triggers Ghostty Quick Terminal; the AppleScript's `focus t; activate` handles activation correctly after focusing the right window
- [ ] Verify: clicking session in Ghostty focuses the correct window; quick terminal is not triggered
- [ ] `swift build && swift test` passes

### T-024: Fix settings window close causes panel flicker (NSApp.hide nil)
> SettingsWindowController.swift:55 calls NSApp.hide(nil) in the close handler, hiding the entire app instead of just reverting the activation policy — causes the notch panel to briefly flicker off/on.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland PR #70 (open, Apr 12 2026)
#### Criteria
- [ ] Remove `NSApp.hide(nil)` from `SettingsWindowController.swift` close observer
- [ ] Defer `NSApp.setActivationPolicy(.accessory)` via `DispatchQueue.main.async`
- [ ] Extract `clearCloseObserver()` helper to avoid duplicate observer registration on repeated open/close
- [ ] `swift build` passes; verify no panel flicker when closing settings

### T-025: Defer completion card auto-collapse when mouse is inside panel
> When the 5-second auto-collapse timer fires while the cursor is already hovering over the panel, the completion card dismisses instantly — jarring UX. Should wait until mouse leaves.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #69 (open, Apr 12 2026)
#### Criteria
- [ ] Add `deferCollapseOnMouseLeave: Bool` flag to `CompletionQueueService`
- [ ] In `showNextOrCollapse()`: if mouse is inside panel (`completionHasBeenEntered == true`), set flag and return early instead of collapsing
- [ ] In `NotchPanelView` hover handler: on mouse-leave when `deferCollapseOnMouseLeave` is set, trigger collapse and clear flag
- [ ] Reset `deferCollapseOnMouseLeave` in `cancel()` / `doShowCompletion()`
- [ ] `swift build && swift test` passes

### T-020: Terminal activation improvements — Warp/Alacritty/Hyper/tmux/IDE
> Upstream b51fd5f added window-level matching for Warp, Alacritty, Hyper; IDE shortest-title heuristic; terminal-not-running launch fallback; tmux-detached handling. Our TerminalActivator.swift supports Ghostty only.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commit b51fd5f — 2026-04-11 (absorbs T-011 Warp fix)
#### Criteria
- [ ] `TerminalActivator.swift` `knownTerminals` expanded to include Warp, Alacritty, Hyper, iTerm2
- [ ] Warp/Alacritty/Hyper: window-level matching via System Events AppleScript (bundle-ID routing)
- [ ] `TerminalVisibilityDetector.swift` uses bundle-ID matching for Warp (fixes T-011: Warp triggering Terminal.app)
- [ ] IDE window matching: shortest-title heuristic when multiple windows share same project name
- [ ] Terminal not running: fallback to `NSWorkspace.open(application:)` launch instead of silent failure
- [ ] tmux detached: skip stale inner TTY, fall back to CWD/app activation
- [ ] `swift build && swift test` passes

### T-021: Configurable island width (non-notch + real notch)
> Upstream added a 50%-150% width slider in Settings for users on non-notch Macs. Our width is fixed (panelWidth in NotchPanelView). PR #171 (open May 12, 2026) extends this to real notch MacBooks — implement both together.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit b51fd5f (issue #56) — 2026-04-11; PR #171 MERGED commit `0929926` (v1.0.25, May 26, 2026) extends to real notch; `4df923e` (v1.0.31, Jul 23, 2026) fixes regression where notch Macs could narrow below physical notch width
#### Criteria
- [ ] `Settings.swift` adds `islandWidthScale` key (default 1.0, range 0.5–1.5)
- [ ] `NotchPanelView.panelWidth` reads `islandWidthScale` from settings
- [ ] Settings → Appearance/Display page has a width scale slider (50% – 150%)
- [ ] Setting persisted via UserDefaults and applied at runtime without restart
- [ ] Remove `guard !hasNotch else { return notchW }` early-return — apply `collapsedWidthScale` to real notch Macs too (per PR #171 pattern); compact/idle placeholder widths unified to scaled value
- [ ] **Port `4df923e` fix**: in `effectiveNotchWidth()`, clamp the scaled width to `max(physicalNotchWidth, scaledWidth)` on notched displays — must never narrow below the hardware cutout even when slider is below 1.0
- [ ] Use **1% slider steps** (not 10%) and centralise constants in a `NotchWidthScale` enum — per upstream PR #208 (Jun 2 scout); finer granularity is important for non-notch Macs dialling in exact width
- [ ] Update setting label to reflect it applies to both notch and non-notch displays (upstream issue #231 Jun 18: label "non-notch only" is misleading after PR #171 broadened scope)
- [ ] Port PR #171 unit tests for width scaling and boundary clamp; also port `4df923e` test cases (slider <1.0 on notched display never narrows below physical notch; slider >1.0 expands correctly)
- [ ] `swift build && swift test` passes

### T-022: cmux surface-level precise terminal jump
> PR #50 merged upstream as d599150 (2026-04-11). Adds precise cmux/tmux window-level focus when jumping to terminal. Was "watch, not merged yet" per April 11 scout.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland PR #50 → commit d599150 — 2026-04-11
#### Criteria
- [ ] `TerminalActivator.swift` detects cmux multiplexer (similar to existing tmux path)
- [ ] Resolves cmux session + window from hook metadata (CMUX env vars or similar)
- [ ] AppleScript / shell command focuses the correct cmux window (not just app-level)
- [ ] Falls back to CWD/app activation if cmux window can't be identified
- [ ] `swift build && swift test` passes

### T-023: Migrate hook config from ~/.claude/hooks/ to ~/.codeisland/
> Upstream b51fd5f migrated hook installation target from ~/.claude/hooks/ to ~/.codeisland/ with auto-cleanup of old paths. Our ConfigInstaller.swift still writes to ~/.claude/hooks/.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit b51fd5f (issue #32) — 2026-04-11
#### Criteria
- [ ] `ConfigInstaller.swift` writes bridge + hook script to `~/.codeisland/` instead of `~/.claude/hooks/`
- [ ] Auto-cleanup removes old `~/.claude/hooks/codeisland-*` files on first launch after migration
- [ ] `hookCommand` in Claude Code hooks config updated to use new path
- [ ] Bridge binary path updated in hook script template
- [ ] No regressions for fresh installs (directory created if missing)
- [ ] `swift build && swift test` passes

### T-018: Implement multi-question AskUserQuestion wizard UI
> PR #59 + #60 merged upstream (abfc3b7, 2026-04-11). Wizard-style one-at-a-time questions with Back nav, MultiSelect, and drainQuestions on disconnect.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland PR #59/#60 → commit abfc3b7 — 2026-04-11
#### Criteria
- [ ] `AskUserQuestionState` (or equivalent) accumulates multiple `AskUserQuestion` events into a queue in the reducer (`SessionSnapshot.swift`)
- [ ] `AppState.answerQuestionMulti` sends answers with positional matching; `drainQuestions` sends deny on disconnect
- [ ] `QuestionBarView` renders one question at a time with Back navigation
- [ ] MultiSelect checkbox support and "Other" free-text input handled
- [ ] Explicit confirm/send step before writing response back to socket
- [ ] Answer key dedup (header-based, collision-safe) prevents duplicate submissions
- [ ] Skip: remote SSH monitoring bundled in abfc3b7 — cherry-pick question flow only
- [ ] Unit tests cover multi-question, dedup, skip, disconnect (ref: upstream `AppStateQuestionFlowTests.swift`)
- [ ] `swift build && swift test` passes

### T-019: Fix permission requests auto-rejected when multiple arrive in quick succession
> When several PermissionRequest events arrive before the user can click, earlier ones are silently dropped/rejected. Upstream fix: tool_use_id deduplication cache (see T-040 for the port task).
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland issue #57, commit `0a6ab92` (v1.0.22, Apr 23, 2026) — upstream fix available via tool_use_id cache (T-040)
#### Criteria
- [ ] Implement T-040 first (tool_use_id cache) — it directly solves the deduplication problem
- [ ] Verify that burst `PermissionRequest` events with same `tool_use_id` are deduplicated (in-place replace + stale waiter denied)
- [ ] `ApprovalBarView` shows a counter badge when multiple distinct requests are queued (e.g. "1 of 3")
- [ ] Responding to one request advances to the next; orphaned requests drained on `PostToolUse`
- [ ] Auto-approve rules still apply per-tool before showing UI
- [ ] `swift build && swift test` passes

### T-016: v1.0.17 session lifecycle and PID reliability fixes
> PID reuse guard, reliable exit detection, model-retry backfill, and session cleanup bugfixes from upstream v1.0.17.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland v1.0.17 — commits dbc1cdf, 51526db (Apr 9, 2026)
#### Criteria
- [ ] `ProcessIdentity` struct tracks PID + process start time to guard against PID reuse on process restart
- [ ] In-flight Stop hook race condition fixed (session not removed if Stop event arrives mid-cleanup)
- [ ] Dead-monitor session cleanup uses grace period instead of waiting 10 minutes
- [ ] `modelReadAttempted` Set cleared on session removal (prevent memory leak)
- [ ] Model detection backfill retries with cooldown instead of permanently giving up on first miss
- [ ] `swift build && swift test` passes

### T-017: v1.0.17 compact bar UX — project name, instant switch, rotation interval
> Show project name while working; instantly switch to next session when active one stops; configurable rotation interval.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland v1.0.17 — commit dbc1cdf (Apr 9, 2026)
#### Criteria
- [ ] Compact bar shows project/CWD name during all non-idle states (working, waiting, compacting)
- [ ] When an active session stops, bar immediately switches to the next running session without delay
- [ ] Settings → Behavior page has rotation interval picker: 3s / 5s / 8s / 10s (default 5s)
- [ ] Rotation interval setting persisted via `Settings.swift` / UserDefaults
- [ ] `swift build && swift test` passes

### T-011: Fix Warp terminal triggering Terminal.app on session completion
> Terminal detection should use bundle ID matching, not string contains on TERM_PROGRAM; fixes Warp users seeing Terminal.app pop open.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland v1.0.16 — fix: Warp terminal no longer triggers Terminal.app on completion (#40)
#### Criteria
- [ ] `TerminalVisibilityDetector.swift` uses `NSRunningApplication.bundleIdentifier` matching instead of `TERM_PROGRAM` string contains
- [ ] Fallback paths return `false` when terminal identity is uncertain
- [ ] Ghostty requires dual-criteria validation; WezTerm/tmux/kitty simplified
- [ ] `swift build && swift test` passes

### T-012: Fix stuck session auto-reset and hook exec PID tracking
> Sessions stuck "thinking" for 2+ min auto-reset; hook bridge uses exec to inherit PID correctly.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland v1.0.16 — fix: hook exec PID tracking, stuck detection, smart suppress; fix: reset stuck sessions with monitor but no active tool after 2 min
#### Criteria
- [ ] Hook install script uses `exec` so bridge binary replaces bash and inherits PID
- [ ] `ProcessMonitorService` or equivalent triggers idle reset after 2 min of no tool activity
- [ ] Four stuck-detection scenarios handled: monitor+tool, monitor+no-tool, no-monitor+tool, no-monitor+no-tool
- [ ] `swift build && swift test` passes

### T-013: Fix Ghostty tab focus for tmux sessions
> Clicking "jump to terminal" in a Ghostty+tmux setup focuses the correct tab, not just the app.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland v1.0.16 — PR #43: fix: focus Ghostty tab for tmux sessions
#### Criteria
- [ ] `TerminalActivator.swift` derives tmux window key (session name, window index) when tmux is detected
- [ ] Raw `TMUX` env var preserved from hook payload and passed to tmux subprocesses
- [ ] Ghostty AppleScript runs via `/usr/bin/osascript` out-of-process
- [ ] Falls back to existing CWD/session-ID matching if tmux window match fails
- [ ] `swift build && swift test` passes

### T-014: Menu bar icon when panel is auto-hidden
> When auto-hide is on and panel is invisible, a menu bar icon provides access to Settings and Quit.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland v1.0.16 — PR #39: feat: add menu bar icon for auto-hide
#### Criteria
- [ ] `NSStatusItem` created when auto-hide setting is enabled
- [ ] Menu bar icon hidden when auto-hide is disabled
- [ ] Icon menu has "Settings..." and "Quit" options
- [ ] Icon shows/hides dynamically when setting is toggled at runtime
- [ ] `swift build && swift test` passes

### T-015: Make entire session card clickable to jump to terminal
> Clicking anywhere on a session card navigates to that terminal, not just the small icon.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland v1.0.16 — feat: click entire session card to jump to terminal (#37)
#### Criteria
- [ ] Session card wrapped in `Button { jumpToTerminal() }` in `SessionListView.swift`
- [ ] Terminal icon remains as non-interactive visual badge
- [ ] NSPanel compatibility verified (Button, not gesture, for panel context)
- [ ] `swift build && swift test` passes

### T-006: Port sidebar settings row text spacing fix
> Add `.padding(.leading, 2)` to settings sidebar label text to fix icon-text alignment.
- **priority**: low
- **effort**: XS
#### Criteria
- [ ] `.padding(.leading, 2)` added to `SidebarRow` label text in `Sources/CodeIsland/SettingsView.swift`
- [ ] `swift build` passes

### T-007: Global keyboard shortcuts settings page
> Add a Shortcuts settings page with user-configurable key bindings (incl. default ⌘⇧I panel toggle).
- **priority**: medium
- **effort**: M
#### Criteria
- [ ] `shortcuts` case added to `SettingsPage` enum
- [ ] `ShortcutsPage` view with recording UI, conflict detection, clear/reset
- [ ] Default `⌘⇧I` panel toggle wired in `PanelWindowController.swift`
- [ ] Bindings persisted via `Settings.swift` / UserDefaults
- [ ] `swift build && swift test` passes

### T-008: Silent Dynamic Island mode during active work
> Add behavior toggle to suppress mascot animation while working, keeping alerts for approvals/completions.
- **priority**: medium
- **effort**: M
#### Criteria
- [ ] `silentWorkMode` setting registered in `Settings.swift`
- [ ] `effectiveMascotStatus()` maps running/processing → idle when enabled
- [ ] Compact bar and session card views use `effectiveMascotStatus()`
- [ ] Approval/question/completion states NOT suppressed
- [ ] Toggle in BehaviorPage with preview animation
- [ ] Unit tests added; `swift build && swift test` passes

### T-036: Click-to-jump on permission approval card
> Extend ApprovalBar with click-to-jump navigation — clicking the card focuses the terminal for that session, mirroring session card behaviour. Includes shake + error sound on failure.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #108 MERGED, commit `4aac30f` (v1.0.22, Apr 23, 2026)
#### Criteria
- [ ] `ApprovalBar` supports click-to-jump via `handleCardClick()` reusing terminal activation logic
- [ ] On failed jump (session gone or remote): error sound + shake animation
- [ ] Extract `JumpAnimationHelper` namespace to share shake sequence `[8, -8, 6, -6, 3, -3, 0]` between `ApprovalBarView` and `SessionListView` (removes duplication)
- [ ] Auto-collapse after successful jump respects T-027 setting (3 retries: 120ms / 320ms / 640ms)
- [ ] Coordinate with T-031 (dismiss button) — both modify `ApprovalBar`
- [ ] `swift build && swift test` passes

### T-037: Fix stale PermissionDenied hook surviving Claude Code downgrade
> ConfigInstaller.swift version-gates PermissionDenied to Claude Code ≥ 2.1.89, but verifyAndRepair() short-circuits without cleaning stale versioned hooks. A user who installed with ≥ 2.1.89 then downgraded retains a PermissionDenied entry that Claude Code < 2.1.89 rejects at startup.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #107, commit `adf41b6` (v1.0.22, Apr 23, 2026) — upstream fix removes invalid PermissionDenied entry from Claude Code hook list
#### Criteria
- [ ] Port the `PermissionDenied` removal from `adf41b6` — remove invalid entry from Claude Code's registered hook event list in `ConfigInstaller.swift`
- [ ] Add `hasStaleVersionedHooks` check in the early-return guard so full strip-and-reinstall fires when stale versioned hooks are detected
- [ ] `swift build && swift test` passes
- [ ] Note: this is bundled in the same commit as T-034 (JSONMinimalEditor) — implement together

### T-038: Fix UpdateChecker.swift wrong upstream repo reference (or remove)
> UpdateChecker.swift hardcodes `wxtsky/CodeIsland` as the releases repo, making a silent outbound call to GitHub API on every app launch. Upstream PR #113 (remove checker) was abandoned; upstream instead added Sparkle (external dep) which we can't use (zero external deps policy).
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland PR #113 CLOSED/ABANDONED (Apr 23, 2026); upstream went with Sparkle (`27ac918`) instead — bug still confirmed in our `UpdateChecker.swift:8` + `AppDelegate.swift:88`
#### Criteria
- [ ] Decide: remove checker entirely (zero outbound calls, aligns with our zero-deps policy) OR fix repo URL to `nguyenvanduocit/CodeIsland` if we publish releases on our fork
- [ ] If removing: delete `Sources/CodeIsland/UpdateChecker.swift`; remove `UpdateChecker.shared.checkForUpdates(silent: true)` from `AppDelegate.swift:88`; remove any Settings UI that exposes manual "Check for Updates"
- [ ] If keeping: change `private let repo = "wxtsky/CodeIsland"` → `"nguyenvanduocit/CodeIsland"` at `UpdateChecker.swift:8`
- [ ] Do NOT add Sparkle — it is an external dependency violating our zero-deps constraint
- [ ] `swift build && swift test` passes

### T-039: Fix Terminal.app tab activation — priority-based matching (tty → auto-title → fallback)
> Clicking a session card does nothing for users on macOS built-in Terminal.app because TerminalActivator has no tab-level matching for it — non-Ghostty terminals fall through to app.activate() only. Upstream rewrote this as priority-based AppleScript (tty → auto tab name → custom title → deminiaturize), fixing the "shake but nothing happens" bug.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland issue #116, commit `0850f35` (v1.0.22, Apr 23, 2026) — upstream fix available (supersedes `5624480`)
#### Criteria
- [ ] Port `TerminalActivator.swift` changes from `0850f35` (+74, -32 lines): add `activateTerminalApp()` for `com.apple.Terminal` bundle ID
- [ ] Cascading AppleScript strategy: tty exact match → auto tab name (cwd + command) → custom title → deminiaturize first minimized window
- [ ] Explicitly activate + unhide Terminal.app in Swift before AppleScript runs so hidden windows come to front
- [ ] Coordinate with T-020 (broader terminal activation overhaul) — both touch `TerminalActivator.swift`; port T-039 first as it is narrower
- [ ] Verify with multiple Terminal.app windows open simultaneously: clicking a session card focuses the correct window, not an arbitrary one (regression scenario from upstream issue #179, May 15 2026)
- [ ] Wrap each window's `tabs of w` access in its own `try` in all three AppleScript matching strategies — Terminal.app can expose invisible utility windows with no tabs; accessing their `tabs` property raises error -10000 and aborts the entire `tell` block, preventing all subsequent windows from being searched (upstream PR #295 MERGED as `7694150` v1.0.32, Aug 15, 2026)
- [ ] `swift build && swift test` passes

### T-040: Port tool_use_id deduplication cache to fix burst PermissionRequest rejection
> Upstream `0a6ab92` introduces a `PreToolUseRecord` cache keyed on `tool_use_id`. Duplicate PermissionRequest events (same tool_use_id) are deduplicated in-place; stale waiters are denied; orphaned requests drained on PostToolUse. This is the upstream fix for T-019.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commit `0a6ab92` (v1.0.22, Apr 23, 2026) + `e1faa46` (v1.0.25, May 26, 2026) — cherry-pick `AppState+ToolUseCache.swift` only; port both commits together
#### Criteria
- [ ] Port `AppState+ToolUseCache.swift` (+112 lines) — `PreToolUseRecord` struct with TTL (15 min), insert on `PreToolUse` events, lookup on `PermissionRequest`
- [ ] On duplicate `PermissionRequest` (same `tool_use_id`): replace queued entry in-place, deny stale waiter
- [ ] **CRITICAL**: Before treating same-`tool_use_id` requests as duplicates, compare `toolInput` dictionaries — only deny stale waiter when both `tool_use_id` AND `toolInput` match; parallel tool calls (e.g. reading 4 files at once) share a `tool_use_id` but have distinct inputs and must queue independently (upstream fix `e1faa46`, May 26, 2026)
- [ ] On `PostToolUse` / failure: purge completed records + drain orphaned permission requests
- [ ] Backfill missing `PermissionRequest` metadata from cached `PreToolUse` record
- [ ] Skip: `AppState+TranscriptTailer.swift` (separate concern) and `AppState+CodexAppServer.swift` (Codex-specific)
- [ ] Verify `tool_use_id` field is present in our typed `HookEvent` / `EventMetadata`
- [ ] Also port `e18f884` (Apr 30, 2026): replace "blanket drain" with surgical `tool_use_id`-targeted drain in `AppState.swift`; prevents parallel tool completions from falsely denying unrelated pending permissions; port 2 regression tests (`testStopEventDoesNotDenyPendingPermission`, `testParallelPostToolUseDoesNotDenyUnrelatedPendingPermission`)
- [ ] Port `AppStateToolUseCacheTests.swift` parallel-reads regression test from `e1faa46` (2 parallel reads, same `tool_use_id`, different paths — both should queue independently)
- [ ] `swift build && swift test` passes

### T-041: Default mascot setting + fix IDE smart-suppress
> Users can choose which mascot sprite displays when no sessions are active. IDE smart-suppress is also fixed: panel now correctly suppresses when IDE app is frontmost (was broken — always returned false).
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `657a4db` (v1.0.22, Apr 23, 2026)
#### Criteria
- [ ] `Settings.swift` adds `defaultSource` key (default `"claude"`)
- [ ] `NotchPanelView.displaySource` checks `SettingsManager.defaultSource` when `totalSessionCount == 0`
- [ ] Settings → Mascots page has a `Picker` for idle mascot selection
- [ ] `TerminalVisibilityDetector.swift`: flip IDE terminal detection to return `true` (suppress) when IDE is frontmost; use app-frontmost signal instead of assuming terminals are always hidden
- [ ] Port `257778b` bugfix (Apr 30, 2026): change default-mascot trigger from `totalSessionCount == 0` → `summary.status == .idle` so idle-with-sessions also shows the user's preferred mascot (not just the empty state)
- [ ] `swift build && swift test` passes

### T-042: Configurable auto-approve tools in settings
> HookServer.swift currently hardcodes the auto-approve tool list. Make it configurable per-tool in Settings → Behavior, with defaults matching existing behaviour.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland PR #126 MERGED, commit `d3c1e25` (v1.0.23, Apr 25, 2026)
#### Criteria
- [ ] `Settings.swift` adds `autoApproveToolsRaw` String key (comma-separated); getter/setter parse/serialise manually — do NOT add `@retroactive Set<String> RawRepresentable` conformance (see `7008e9a`)
- [ ] `HookServer.swift` reads from `SettingsManager.autoApproveTools` (parsed Set<String>) instead of hardcoded set
- [ ] Settings → Behavior page adds per-tool toggles; use `autoApproveBinding(for:)` helper pattern from upstream `d3c1e25`
- [ ] Skip L10n additions (we don't ship L10n)
- [ ] Default value for `autoApproveToolsRaw` should be empty string (empty set), not the old hardcoded list — matches upstream `b0a6989` (Apr 29, 2026)
- [ ] `swift build && swift test` passes

### T-044: Warp pane-precision jumping via SQLite
> Clicking a session card should land Warp users in the exact pane matching their session's cwd. Currently all non-Ghostty terminals fall through to no-op activation.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commits `65da9fb` (v1.0.22, Apr 23, 2026) + `f878234` (post-v1.0.27, May 31, 2026, PR #205 merged)
#### Criteria
- [ ] Port `Sources/CodeIslandCore/WarpPaneResolver.swift` from `65da9fb` (219 lines) — `WarpPaneMatch` struct + `WarpPaneResolver` read-only SQLite reader with firmlink normalisation (`/tmp↔/private/tmp`, `/var↔/private/var`, `/etc↔/private/etc`)
- [ ] Open SQLite **without** `nolock=1` (per `f878234`) so WAL writes are honoured and the resolved tab state is fresh
- [ ] Case-insensitive CWD matching (per `f878234`) — `WarpPaneResolver` uses case-insensitive path comparison for case-insensitive volumes
- [ ] `TerminalActivator.swift`: add Warp bundle-name check → `activateWarp(cwd:)`; use `raiseAppWithoutQuickTerminal()` (per `f878234`) instead of `NSRunningApplication.activate()` to avoid triggering Ghostty Quick Terminal; send `Cmd+<n>` keystroke only once Warp is frontmost (retry loop, per `f878234`); Cmd+9 = last tab (not tab-9)
- [ ] `TerminalVisibilityDetector.swift`: port `isWarpSessionTabActive()` (per `f878234`) — smart-suppress uses tab-level active state, not just "is Warp frontmost"
- [ ] Fallback to plain app activation when SQLite file absent, query returns no match, or Accessibility permission denied
- [ ] Port `Tests/CodeIslandCoreTests/WarpPaneResolverTests.swift` from upstream (including case-insensitive + `isActiveTab` tests from `f878234`)
- [ ] Uses `import SQLite3` (macOS SDK system library — no external dependencies added)
- [ ] Coordinate with T-039 (Terminal.app fix also modifies `TerminalActivator.swift`) — port T-039 first
- [ ] Note: supersedes T-020's partial Warp window-level approach; no need to implement T-020 separately
- [ ] `swift build && swift test` passes

### T-045: Terminal jump robustness — Ghostty Accessibility fallback + Terminal.app variable shadowing
> TerminalActivator.swift has three additional robustness fixes beyond T-029/T-020: Ghostty System Events fallback when AppleScript is unreliable; Terminal.app minimised-window recovery on macOS 14; Terminal.app variable shadowing bug where `tty of t is tty` compared tab property to itself, silently jumping to wrong window in multi-session setups.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `ed7cb7e` (v1.0.23, Apr 25, 2026)
#### Criteria
- [ ] Port Ghostty System Events fallback block (lines 393–411 upstream): when AppleScript focus is unreliable, force app frontmost via `System Events` Accessibility API + deminiaturise all windows; wrap in error handling for missing Accessibility permission
- [ ] Port Terminal.app identical fallback for minimised window recovery (lines 615–631 upstream)
- [ ] Rename local variables `tty` → `targetTty` and `dir` → `targetDir` in Terminal.app AppleScript block; update all three matching strategy references
- [ ] Apply on top of any T-020 / T-039 changes (all touch `TerminalActivator.swift`)
- [ ] `swift build && swift test` passes

### T-046: Webhook forwarding for hook events
> Power users want to route hook events to external services (Slack, CI webhooks, custom logging). Add a fire-and-forget HTTP POST option with configurable URL and event allow-list filter. Failures are silently ignored so webhook issues never disrupt the main event pipeline.
- **priority**: medium
- **effort**: M
- **source**: wxtsky/CodeIsland commit `b6a7007` (v1.0.23, Apr 25, 2026)
#### Criteria
- [ ] `Settings.swift` adds three keys: `webhookEnabled` (Bool, default false), `webhookURL` (String, default ""), `webhookEventFilter` (String, comma-separated, default "")
- [ ] `HookServer.swift` adds `forwardEventToWebhook()` — URLSession fire-and-forget POST; JSON envelope with event name, session ID, source, cwd, tool name, timestamp; 5s timeout; runs before route handlers; failures logged but not propagated
- [ ] Event filter: when non-empty, only forward events whose name appears in the comma-separated list; when empty, forward all
- [ ] Settings → Behavior page adds Webhook Forwarding section: enable toggle + conditional URL field + event filter field (monospaced font); strip whitespace from URL before use
- [ ] Skip L10n additions (we don't ship L10n)
- [ ] `swift build && swift test` passes

### T-047: Configurable cwd-substring blocklist to filter noisy background hooks
> Background plugins (claude-mem, etc.) fire hook events from their own directories, creating unwanted sessions in the panel. Add a user-configurable comma-separated blocklist of cwd substrings; any hook event whose working directory contains a match is silently dropped before state mutation.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `63e3ac6` (v1.0.23, Apr 25, 2026) — fixes issue #125
#### Criteria
- [ ] `Settings.swift` adds `excludedHookCwdSubstrings` key (String, comma-separated, default "")
- [ ] `HookServer.swift` adds `eventMatchesExcludedCwd()` helper; call in `processRequest()` before any session state mutation; silently drop matching events
- [ ] Settings → Behavior page adds "Ignore Hooks From Paths" section with a monospaced text field and placeholder examples (e.g. `.claude/plugins/claude-mem`)
- [ ] Skip L10n additions (we don't ship L10n)
- [ ] **Also apply blocklist to `SessionDiscoveryService.discoverSessions()` and `SessionPersistence.loadSessions()`** so sessions discovered at startup and sessions restored from disk are also filtered — not just live hook events (`96245c1`, Dec 12, 2026)
- [ ] `swift build && swift test` passes

### T-056: Fix panel invisible / jumping on external monitors in dual-screen setup
> Multiple external-monitor failure modes reported: (1) issue #176 (May 12): panel jumps between screens unpredictably in dual-monitor setup, users cannot pin it to preferred display. (2) issues #185/#186 (May 21): on M5 Pro + external 4K, display selector in Settings shows only "Built-in Retina Display" — no external monitor option at all; clamshell mode works but active dual-display does not. Both point to `ScreenDetector.swift` failing to enumerate or prioritise external monitors. Distinct from T-035 (macOS Space-switching latch).
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland issues #176 (May 12, 2026), #185/#186 (May 21, 2026) — no upstream fix yet
#### Criteria
- [ ] Investigate `ScreenDetector.swift`: verify it enumerates all connected `NSScreen.screens` entries and surfaces external monitors in the display picker; fix any filter or sort that hides non-primary screens
- [ ] Investigate `PanelWindowController.swift`: determine what heuristic selects the current screen (active app, cursor, or notch detection) and whether it creates the observed jump in dual-monitor setups
- [ ] Confirm root cause for jump: if panel follows active app across screens by design, add a "Lock to display" setting to let users pin it to a specific monitor
- [ ] If jump is unintentional: fix screen-selection logic to be stable across display arrangement changes and app focus switches
- [ ] Verify fix covers both failure modes: (a) display picker shows all active screens including external; (b) panel stays on selected screen without jumping
- [ ] Implement after T-033 (reduce screen poll 1s → 5s) to lower jump frequency as a quick partial mitigation
- [ ] `swift build && swift test` passes

### T-043: Fix approval card rendering on macOS 26
> Upstream `05d174c` fixes transparency/rendering issues on macOS 26 (not yet released). Low priority — track for when macOS 26 ships.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `05d174c` (v1.0.22, Apr 23, 2026)
#### Criteria
- [ ] Port rendering fix for approval card from `05d174c` when macOS 26 is available for testing
- [ ] `swift build && swift test` passes

### T-049: Surface subagent count + tooltip on session card
> Show a "+N Sub" count badge in purple and per-agent tooltips (agent type + current tool) on session cards so multi-subagent sessions are easy to read at a glance.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commits `ee25116` + `2cf2960` (v1.0.24, Apr 29, 2026) — upstream fix available; supersedes earlier "investigate" framing
#### Criteria
- [ ] In `NotchPanelView.swift` (or `SessionListView.swift`), add `.help()` tooltip to each `MiniAgentIcon`: text = "{agentType} — {currentTool}" when tool active, or just "{agentType}" when idle
- [ ] Add a `SessionTag` displaying "+N Sub" in purple to the session header when `subagentCount > 0`
- [ ] Extract subagent tooltip builder to a dedicated `@ViewBuilder` helper outside the main `body` (avoids recomputing on every `ViewBuilder` pass — perf fix from `2cf2960`)
- [ ] Use an ordered list with 256-item cap + O(1) Set for `closedSubagentIds` tombstones (pattern from upstream PR #285) to prevent closed sub-agent IDs from accumulating unboundedly when sessions run many sub-agents across a long working session
- [ ] Verify that `reduceEvent()` `Stop` handling scopes session removal to the specific sub-agent session ID and does not affect the parent session (regression scenario from vibeislandapp/vibe-island issue #202, Aug 3, 2026)
- [ ] `swift build && swift test` passes

### T-050: Three-way completion notification style (expand / glance / off)
> Replace the planned boolean auto-expand toggle with a three-way picker: **expand** (current behaviour — panel opens to show completion card), **glance** (panel stays collapsed but lights a green dot on the right wing for ~10 min or until panel next opens), **off** (no notification). Upstream commit `8cd27ea` (v1.0.30) supersedes the `d71b11e` boolean approach. Migration: `autoExpandOnCompletion=false` → "off"; unset/true → "expand".
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `d71b11e` (v1.0.24) superseded by `8cd27ea` (v1.0.30, Jul 10, 2026)
#### Criteria
- [ ] Add `CompletionNotificationStyle` enum (`expand`, `glance`, `off`) with `RawRepresentable` String backing
- [ ] `Settings.swift`: add `completionNotificationStyle` String key (default `"expand"`); keep `autoExpandOnCompletion` Bool key for migration only
- [ ] `AppState.swift`: `completionStyle` computed property reads new key with migration from legacy bool; `enqueueCompletion()` guards on `.off`; `.glance` sets a new `completionDotVisible` Bool on `AppState` and starts a 10-min failsafe timer to clear it
- [ ] `NotchPanelView.swift` (compact right wing): show a small green dot when `completionDotVisible == true`; clear on `surface` `didSet` when panel expands
- [ ] Settings → Behavior page: three-way picker row (replaces the toggle planned in d71b11e)
- [ ] Port `CompletionStyleTests.swift` from upstream: migration logic, glance dot lifecycle, 10-min failsafe
- [ ] `swift build && swift test` passes

### T-051: Plugin sub-sessions mode — separate / merge / hide
> claude-mem and similar plugins running inside a Claude session fire hook events with their own session ID, creating spurious cards. A 3-way setting (Separate/Merge/Hide) lets users decide how these `_via_plugin`-stamped events are handled. "Hide" auto-approves permissions to avoid blocking the main session.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `af7bbb1` (v1.0.24, Apr 29, 2026) — upstream fix available
#### Criteria
- [ ] `CodeIslandBridge/main.swift`: stamp `_via_plugin = true` in the forwarded JSON when source was inferred via process ancestry (no explicit `--source` flag)
- [ ] `HookEvent` / `EventMetadata`: add `isViaPlugin: Bool` parsed field
- [ ] `Settings.swift` adds `pluginSessionMode` key (String, default `"separate"`; values: `"separate"` / `"merge"` / `"hide"`)
- [ ] `HookServer.swift`: pre-filter `isViaPlugin` events per mode before reducer — "Merge" rewrites session ID to match parent (look up by source + CLI PID); "Hide" drops event and auto-approves any `PermissionRequest` in it
- [ ] Settings → Sessions page has a segmented picker for the mode
- [ ] Skip L10n additions (we don't ship L10n)
- [ ] `swift build && swift test` passes

### T-052: Hook event ring buffer + diagnostics export
> Maintain a 100-event in-memory ring buffer of received hook events (timestamp, source, session ID, event name, tool, plugin flag) and export it to `state/hook-events.json` during diagnostics. Makes it possible to triage session-routing bugs without guessing. Also includes a harden pass on `UserPromptSubmit` prompt extraction.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland commits `94f7ca8` + `0972e8b` (v1.0.24, Apr 29, 2026) — upstream fix available
#### Criteria
- [ ] Add `DiagnosticHookEvent` struct (timestamp, source, sessionId prefix-12, eventName, toolName, isViaPlugin)
- [ ] `AppState.swift` adds `recentHookEvents: [DiagnosticHookEvent]` (capped at 100, FIFO); expose `recordHookEvent()` method
- [ ] `HookServer.swift` calls `recordHookEvent()` after event construction, before routing
- [ ] `DiagnosticsExporter.swift` (create if absent) writes ring buffer to `state/hook-events.json` with ISO 8601 fractional-second timestamps
- [ ] Port `UserPromptSubmit` prompt-extraction hardening from `0972e8b`
- [ ] `swift build && swift test` passes

### T-054: Fix Ghostty Quick Terminal causing false panel expansion
> When Claude Code runs inside Ghostty's Quick Terminal (floating overlay / "Quake mode"), `TerminalVisibilityDetector` doesn't suppress the panel because the OS still reports the previous app (e.g. Chrome) as frontmost — Ghostty Quick Terminal is not a standard macOS window and doesn't receive a normal focus event. CodeIsland incorrectly concludes the user is not in a terminal and expands approval/question prompts.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland issue #161 (May 8, 2026); upstream fix in commit `4fd5a64` (May 10, 2026) — `isGhosttySessionVisibleInAnyWindow()` added to `TerminalVisibilityDetector.swift`
#### Criteria
- [ ] Port `isGhosttySessionVisibleInAnyWindow(_ session:)` from `4fd5a64`: enumerate visible windows via `CGWindowListCopyWindowInfo`; match by Ghostty bundle ID (`com.mitchellh.ghostty`), session CWD (normalise `~` → home dir), and window title; return `true` when any visible Ghostty window matches
- [ ] In `TerminalVisibilityDetector.swift`: call inside the Ghostty branch of `isTerminalVisible()` — if it returns `true`, suppress panel even when Ghostty is not system-frontmost
- [ ] Coordinate with T-041 (IDE smart-suppress also modifies `TerminalVisibilityDetector.swift`)
- [ ] `swift build && swift test` passes

### T-055: Zellij/Kaku/WezTerm multiplexer pane-precise jump support
> Missed from May 2+8 scouts. Four Apr 30 + May 10 upstream commits add Zellij pane-level jump, Kaku (WezTerm fork) support, WezTerm ttyForPid fallback, tmux cross-session hardening, and persistence of multiplexer pane hints across restarts.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commits `4066315`, `7b47019`, `06df412` (Apr 30, 2026) + `d17709a` (May 10, 2026) + `b31282b` (v1.0.39, Oct 22, 2026 — see T-124)
#### Criteria
- [ ] **Bridge** (`CodeIslandBridge/main.swift`): capture `ZELLIJ_PANE_ID`, `ZELLIJ_SESSION_NAME`, `WEZTERM_PANE` from environment and forward in JSON payload
- [ ] **EventMetadata / HookEvent**: add `zellijPaneId`, `zellijSessionName`, `weztermPaneId` fields parsed at boundary
- [ ] **SessionSnapshot.swift**: store pane hint fields; `SessionPersistence.PersistedSession` gains `zellijPaneId`, `zellijSessionName`, `weztermPaneId`, `cmuxSurfaceId`, `cmuxWorkspaceId` optionals; restore on reload
- [ ] **ProcessRunner.swift**: add `ttyForPid(_ pid: Int32) -> String?` using `ps -o tty=` with 5s timeout; strip `/dev/` prefix handling and reject empty / generic `/dev/tty`
- [ ] **TerminalActivator.swift**:
  - `activateWeztermFamily(bundleIdentifier:cliName:cliPid:tty:)` — prefers `ttyForPid(cliPid)` → `WEZTERM_PANE` fast-path → env TTY fallback
  - `activateWezTerm(cliPid:tty:)` and `activateKaku(cliPid:tty:)` delegate to above
  - `activateZellij(paneId:sessionName:)` — `parseZellijPaneId()` normalises `terminal_N`/numeric, rejects plugin panes; queries `zellij action list-panes --json`; calls `zellij action go-to-tab`
  - `activateTmux()`: prefix pane selection with `switch-client -t <pane>` for cross-session support
  - `raiseAppWithoutQuickTerminal()` helper: raise via `NSWorkspace.openApplication` (not `NSRunningApplication.activate()`) to avoid triggering Ghostty quick-terminal as side-effect
- [ ] **TerminalVisibilityDetector.swift**: `isZellijTabActive()` checks active pane via `ZELLIJ_PANE_ID`; `isWeztermFamilyTabActive()` uses same tty priority (ttyForPid → env)
- [ ] Port tests: `ZellijPaneIdParseTests.swift`, `MultiplexerEnvCaptureTests.swift`, `SessionPersistenceTests.swift` round-trip for new fields
- [ ] Apply on top of T-020/T-039/T-044/T-045 (all touch `TerminalActivator.swift`) — port those first; add Zellij/Kaku on top
- [ ] `swift build && swift test` passes

### T-053: Fix AskUserQuestion answer broken in Claude Code ≥2.1.121 (missing questions + wrong answer key)
> Two bugs in `RequestQueueService.swift:answer()` break AskUserQuestion in newer Claude Code: (1) `updatedInput` omits `questions` array → crash `"undefined is not an object (evaluating 'H.map')"` (upstream issue #157); (2) answer key uses `header` field but Claude Code looks up answers via `questionText` → all answers return empty string (upstream PR #191, May 24 2026).
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #150 + PR #153 (MERGED May 10, `fa170b2`) + PR #158 (open May 7, simpler approach) + PR #191 MERGED May 26 commit `29157ed` (v1.0.25, adds answer-key fix) — implement both bugs together; use PR #158 inline pattern for questions; use PR #191 pattern for answer key; also confirms fix for plan-mode re-appearing questions (upstream issue #170, May 12)
#### Criteria
- [ ] In `RequestQueueService.swift` `answer()`, in the `isFromPermission` branch: change `let answerKey = pending.question.header ?? "answer"` → `let answerKey = pending.question.question` (use question text as lookup key, matching Claude Code's `answers[question.question]` lookup)
- [ ] Build `updatedInput` as `var updatedInput: [String: Any] = ["answers": [answerKey: answer], "answer": answer]`; then if `pending.event.toolInput?["questions"]` is non-nil, add it to `updatedInput["questions"]` (mirrors PR #158 inline approach); always include `questions` key to prevent `.map()` crash
- [ ] Do NOT extract a helper method — we have a single answer path (T-018 multi-question wizard not yet implemented)
- [ ] Add test asserting the PermissionRequest response payload contains `questions`, `answers`, and `answer` fields when `toolInput` carries a `questions` array
- [ ] Add test asserting answer key equals the question text (not the header) — e.g., payload's `answers` dict keyed by `"Proceed with plan?"` not `"Confirm"`
- [ ] `swift build && swift test` passes

### T-060: iTerm2 fullscreen/cross-Space window jump — add `select <window>` to all match paths
> Clicking a session card when iTerm2 is in fullscreen mode or on another macOS Space activates the app but doesn't raise the window, leaving the user on their current Space. Fix: add `select <window>` to all three iTerm2 match paths (session-id, tty, cwd) and guard each with its own `try`.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commits `f42e264` + `2fad1b1` (v1.0.26, May 30, 2026) — fixes upstream issues #198 and #179
#### Criteria
- [ ] In `TerminalActivator.swift`, iTerm2 activation block: add `select <window>` AppleScript call before `select tab` on all three match paths (session-id, tty, cwd); wrap each in its own `try` so a window-mid-transition failure can't silently skip the subsequent tab/session select
- [ ] Verify: with iTerm2 in fullscreen (its own Space), clicking a session card switches to that Space and focuses the correct tab/session; does not land on a different window
- [ ] Apply on top of T-020/T-039/T-045 (all touch `TerminalActivator.swift`)
- [ ] `swift build && swift test` passes

### T-071: Surface keyboard shortcut badges on approval card buttons
> When a user has configured global approve/deny keyboard shortcuts in Settings, the shortcuts are invisible during the approval workflow — the user has to navigate to Settings to discover them. Upstream `eb3ad03` (Jul 5, 2026) adds small faded shortcut badges directly on the Allow/Deny buttons. Badges only appear when the corresponding shortcut is enabled; no UI clutter for users without shortcuts configured. **Depends on T-007 (global shortcuts) being implemented first.**
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `eb3ad03` (Jul 5, 2026)
#### Criteria
- [ ] **Gate**: implement T-007 (global keyboard shortcuts) before this task — badges only make sense when shortcuts exist
- [ ] Add `static func shortcutHint(for action: ShortcutAction) -> String?` helper: returns formatted key string (e.g. `"⌘⇧A"`) when the shortcut is enabled in settings, `nil` otherwise
- [ ] Extend approval card Allow/Deny buttons to accept an optional `hint: String?` parameter; when non-nil, render the hint as a small faded monospaced badge in an `HStack` alongside the button label
- [ ] Apply to both Allow and Deny buttons in `Sources/CodeIsland/Views/ApprovalBarView.swift`
- [ ] `swift build && swift test` passes

### T-059: Respect user-deleted hook events in verifyAndRepair (shouldPreservePartialHooks)
> If a user intentionally removes a subset of our hook events from `~/.claude/settings.json`, `verifyAndRepair()` detects the partial config as corrupt and forcibly restores all events on next app launch. Upstream `be8bec4` adds `shouldPreservePartialHooks`: only repair when ALL our events are missing or stale `async` entries need cleanup; a partial-but-intact config is left alone.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `be8bec4` (v1.0.25, May 26, 2026) — labeled "codex" but logic is general; re-evaluated in May 29 scout
#### Criteria
- [ ] In `ConfigInstaller.swift`, add `shouldPreservePartialHooks()` check before the early-return guard in `verifyAndRepair()`: return `false` (don't repair) when at least one of our events is present and none are stale/async; return `true` only when zero of our events remain or stale entries need removal
- [ ] First-time install and explicit enable/disable paths are unaffected (always write full event list)
- [ ] `swift build && swift test` passes

### T-057: Fix panel showing stale prompt after user answers in terminal CLI
> When user answers a permission prompt directly in the terminal (not via island panel), panel stays stuck showing the pending item. Confirmed by issues #180 (May 18), #210 (Jun 1), #216 (Jun 4). Upstream fix available in v1.0.28.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `09aab35` (v1.0.28, Jun 15, 2026) — `resolveOrphanPermissionsOnActivity`
#### Criteria
- [ ] Add `resolveOrphanPermissionsOnActivity(sessionId:)` to `RequestQueueService` (or `AppState`): when a `PreToolUse` / `PostToolUse` activity event arrives for a session, resolve all queued permission items for that session whose `tool_use_id` is `nil` or empty string — mark them as approved-in-terminal and drain them from the queue
- [ ] **MUST NOT** drain items with a non-empty `tool_use_id` — those are managed by the T-040 deduplication cache and parallel-tool-call protection (e18f884)
- [ ] If the drained item is the currently displayed approval card, call `showNextOrCollapse()` immediately
- [ ] Verify: start a Claude Code session with a pending PermissionRequest (no `tool_use_id`), approve in terminal → confirm island panel card dismisses within one `PreToolUse` event cycle
- [ ] `swift build && swift test` passes

### T-063: Auto-dodge third-party menu bar icons on external screens (Bartender 5 / Ice)
> Upstream `4fdf5af` (Jul 5, 2026) adds automatic panel positioning to slide the island into the nearest clear gap when third-party menu bar managers (Bartender 5, Ice) occupy the space where the panel would center on external non-notch displays. New `MenuBarIconAvoidance.swift` helper does the placement math; `PanelWindowController.swift` integrates it; opt-out toggle added to Settings.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `4fdf5af` (Jul 5, 2026) — closes upstream issue #219
#### Criteria
- [ ] Create `Sources/CodeIsland/MenuBarIconAvoidance.swift` (~114 lines): helper enum with pure placement math — queries visible windows on layer 25 (status bar layer) via `CGWindowListCopyWindowInfo`, excluding own windows; identifies occupied menu bar ranges; generates candidate positions (left and right of icon clusters); selects nearest viable position to preferred center, capped at 25% of screen width to prevent extreme displacement
- [ ] Integrate into `PanelWindowController.swift` panel-positioning path: call `MenuBarIconAvoidance.adjustedOrigin(preferred:screen:)` (or equivalent) when computing panel X on non-notch external displays
- [ ] `Settings.swift`: add `avoidMenuBarIcons` Bool key (default `true`)
- [ ] Settings → Appearance/Display page: add toggle "Avoid menu bar icons" (enabled by default); guard avoidance logic on this setting
- [ ] Port `MenuBarIconAvoidanceTests.swift` unit tests for placement math (candidate generation, cap enforcement, empty-menu-bar passthrough)
- [ ] Skip L10n additions — use plain English labels
- [ ] Verify: on external display with Bartender 5 or Ice running, panel visibly shifts away from icon clusters; disabling the toggle returns to centered behavior
- [ ] `swift build && swift test` passes

### T-065: Fix orphaned approval/question prompt after session ends
> When a Claude Code session exits while a PermissionRequest or AskUserQuestion is queued in the panel, the approval/question bar remains visible indefinitely with no session behind it. Distinct from T-057 (session still running but user answered via terminal).
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #224 (Jun 10–11, 2026); upstream fix in `6b4163a` (v1.0.40, Oct 23, 2026) — implement as part of T-118 (approval queue reliability cluster)
#### Criteria
- [ ] In `AppState.executeEffect(.removeSession(sessionId:))`, drain all pending `RequestQueueService` items whose `sessionId` matches the removed session (this is the `6b4163a` fix; implement as part of T-118)
- [ ] If the drained item is the currently displayed approval/question bar item, call `showNextOrCollapse()` immediately so the bar advances or collapses
- [ ] Verify: start session with a pending PermissionRequest → kill claude process → confirm approval bar disappears
- [ ] `swift build && swift test` passes

### T-066: Fix "Always allow" for MCP tools never sticking — wrong permission rule format
> When the user clicks "Always allow" on an MCP tool permission prompt, the rule is written as `mcp__server__tool(*)` to `~/.claude/settings.json`. MCP tool calls carry no input specifier, so `mcp__server__tool(*)` never matches — the same approval prompt re-appears on every use of that tool.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `c07272d` (v1.0.28, Jun 15, 2026) — fixes upstream issue #224
#### Criteria
- [ ] Find where the "Always allow" `ruleContent` / permission rule entry is constructed — likely in `AppState.swift` or `HookServer.swift` where `autoApprovedTools` entries are serialised back to Claude Code's hook response or settings
- [ ] For any tool name starting with `mcp__`: emit a **bare tool name** rule (no `ruleContent` / no `*` wildcard specifier); for all other tools: keep existing `*` wildcard
- [ ] Verify: click "Always allow" on an MCP tool prompt; confirm the next invocation of that MCP tool is silently auto-approved without re-prompting; check `~/.claude/settings.json` shows `mcp__server__tool` (no parentheses)
- [ ] `swift build && swift test` passes

### T-064: Fix Claude Code showing Cursor icon when launched from Cursor integrated terminal
> When `claude` is run inside Cursor's integrated terminal, `inferSource()` picks up the `/cursor` path in the ancestor chain and mis-labels the session as Cursor source. Upstream fix available in v1.0.28.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland issue #220 (Jun 8, 2026); upstream fix in commit `77e8c58` (v1.0.28, Jun 15, 2026)
#### Criteria
- [ ] In `ProcessScanner.swift` `inferSource()`: add an exclusion set of desktop-IDE source names — `{"cursor", "trae", "qoder", "codebuddy", "stepfun", "antigravity"}` — that are never valid inference results for a Claude Code session
- [ ] When the ancestry walk resolves to one of these names, treat it as no-source-found and fall back to `claude` as the canonical source
- [ ] Verify: running `claude` inside Cursor's integrated terminal produces a session card with the Claude icon, not the Cursor icon
- [ ] `swift build && swift test` passes

### T-079: Honor $CLAUDE_CONFIG_DIR instead of hardcoding ~/.claude
> Users who set the `$CLAUDE_CONFIG_DIR` environment variable (supported by Claude Code 2.x) get zero session detection and broken hook installation because our app hardcodes `~/.claude` in 8 places. Since we launch as a Login Item without inheriting shell env, we also need a Settings preference field.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland PR #270 + issue #269 (Jul 19, 2026); **merged** as `b2db895` + `1d92797` (v1.0.31, Jul 23, 2026) — upstream implementation available; reference `ClaudeConfigPaths.swift`
#### Criteria
- [ ] Introduce `Sources/CodeIslandCore/ClaudeConfigPaths.swift` (port from upstream `b2db895`): priority resolver: (1) `claudeConfigDir` user pref, (2) `CLAUDE_CONFIG_DIR` env var, (3) `~/.config/claude` XDG probe (`1d92797`: must probe `~/.config/claude` BEFORE `~/.config/claude-code`), (4) `~/.config/claude-code`, (5) `~/.claude` fallback; memoized; NFC-normalised; absolute-path validated
- [ ] Replace all 8 hardcoded `~/.claude` references: `ConfigInstaller.swift:30-32,40,70`, `SessionTitleStore.swift:20`, `SessionUsageReader.swift:67`, `ProcessScanner.swift:37`; route through resolver
- [ ] Add `claudeConfigDir` String key to `Settings.swift`; add a "Claude config directory" text field to Settings (General or Behavior page) with placeholder `~/.claude`; clearing it resets to auto-detect
- [ ] Port `ClaudeConfigPathsTests.swift` (16+ test cases from upstream) including `~/.config/claude` priority ordering
- [ ] Verify: set preference to a temp dir with projects; confirm sessions appear; verify empty field defaults to `~/.claude`
- [ ] `swift build && swift test` passes

### T-080: Opt-in: keep panel collapsed when permission arrives while another app is focused
> `PermissionRequest` auto-expands the notch panel even when the user is working in a different app. Smart Suppress only applies when the agent's own terminal is frontmost — all other contexts still get the panel thrown in their face. Upstream fix: `autoExpandOnPermission` Bool setting (default `true`). When off, the island stays collapsed; the event sound plays and the session-list badge fires so the request is still discoverable, but focus is never stolen.
- **priority**: low
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `94fa443` (v1.0.32, Aug 15, 2026) — fixes upstream issue #292
#### Criteria
- [ ] `Sources/CodeIsland/Settings.swift`: add `autoExpandOnPermission` key (Bool, default `true`) and `SettingsDefaults.autoExpandOnPermission = true`
- [ ] `Sources/CodeIsland/AppState.swift`: in the PermissionRequest auto-expand path, add `Self.autoExpandOnPermission()` guard before `shouldAutoOpenPendingSurface(for:)` — ~3 lines
- [ ] `Sources/CodeIsland/SettingsView/BehaviorSettingsView.swift` (or equivalent Behavior settings page): add `BehaviorToggleRow` for the new toggle with label "Auto-Expand on Approval" and description "Expand the panel when an approval is requested. Turn off to keep the island collapsed — the sound still plays and the card is one click away."
- [ ] Verify: with toggle off, an incoming PermissionRequest does not expand the collapsed island; session badge increments; clicking the island manually reveals the card
- [ ] `swift build && swift test` passes

### T-109: Fix Homebrew Claude version detection — missing /opt/homebrew/bin/claude
> `detectClaudeVersion()` misses Apple Silicon Homebrew path; PostToolUseFailure/StopFailure hooks silently not installed for Homebrew users.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `d511732` (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] `Sources/CodeIsland/ConfigInstaller.swift:248–250`: expand candidates from 2 to 4 paths: `~/.local/bin/claude`, `/opt/homebrew/bin/claude`, `/usr/local/bin/claude`, `~/.claude/local/claude`
- [ ] Optionally extract as named `claudeBinaryCandidates(home:)` static helper for testability (upstream adds 4 test assertions)
- [ ] Verify: on Apple Silicon with Homebrew Claude, `detectClaudeVersion()` returns a version string (not nil) and version-gated hooks are installed
- [ ] `swift build && swift test` passes

### T-110: Status-led session cards, needs-you-first ordering, Compact density
> Session cards get word-badge status LEDs (NEEDS YOU / WORKING / DONE / ERROR), reordered to float approval-waiting sessions first, with optional Compact density mode.
- **priority**: medium
- **effort**: L
- **source**: wxtsky/CodeIsland commits `b98c75d`, `292ef90`, `cafb145` (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] Add `AgentStatus` cases or string-enum status badges: NEEDS YOU, WORKING, THINKING, DONE, IDLE, STOPPED, ERROR
- [ ] `SessionListView.swift`: add coloured rail / LED on leading edge of each session card
- [ ] Chat line glyphs: `›` for user prompt, `●` for assistant reply, `▸ Tool` chip for running tool
- [ ] Inline approval row follows approval card hierarchy: Allow once (filled), Deny (outlined), Always (link naming the tool)
- [ ] Sort sessions waiting on approval/question first; re-sort on pointer-leave to avoid mid-hover jumps
- [ ] Compact density mode setting (Settings → Appearance): one line per session, auto-expands only sessions needing action
- [ ] `swift build && swift test` passes

### T-111: Remember a failed turn until the next prompt (ERROR status)
> After StopFailure, the session card shows ERROR status until the next UserPromptSubmit clears it; depends on T-110 for visual display.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `29849d3` + AppState change in `b98c75d` batch (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] `Sources/CodeIslandCore/SessionSnapshot.swift`: add `var lastTurnFailed: Bool = false`
- [ ] `Sources/CodeIsland/AppState.swift` `enqueueCompletion(_:turnFailed:)`: stamp `sessions[sessionId]?.lastTurnFailed = turnFailed` before the completion queue fires
- [ ] Reducer `UserPromptSubmit` branch: clear `lastTurnFailed = false` on the snapshot for the session receiving the new prompt
- [ ] `swift build && swift test` passes (add test: StopFailure sets lastTurnFailed; next UserPromptSubmit clears it)

### T-112: Fix collapsed right wing overlapping the notch (status badges hidden)
> When tool-status text fills the collapsed bar, the right-wing badges (pending question, completion dot) slide under the notch and become invisible.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `3d404f1` (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] `Sources/CodeIsland/NotchPanelView.swift`: add `@State private var rightWingWidth: CGFloat = 0` and wire it from right-wing geometry
- [ ] Add `rightWingReserve` computed property that returns extra width needed to clear the notch (0 when it fits, positive delta otherwise)
- [ ] Include `rightWingReserve` in `panelWidth` alongside `quotaReserve.extraWidth`
- [ ] Only active on `hasNotch` screens; no change on non-notch displays
- [ ] `swift build && swift test` passes

### T-113: Card and panel UX improvements from v1.0.36
> Batch of question/approval card fixes and session-list fixes: scrollable question options, full question text, session context on approval card, session list scrollable.
- **priority**: low
- **effort**: M
- **source**: wxtsky/CodeIsland commits `82a8123`, `3fa7fcd`, `4532e4b`, `c84411d`, `87422b4`, `9ebc725`, `a89e0b8`, `294d04c` (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] `ApprovalBarView.swift`: show which session is asking ("Session: <project>") on the approval card header
- [ ] `ApprovalBarView.swift`: redesign button hierarchy — Allow once as filled button, Deny as outlined, Always as a text link naming the tool
- [ ] `QuestionBarView.swift`: give question card same hierarchy as approval card; show full question text (no 3-line truncation)
- [ ] `QuestionBarView.swift`: scroll long option lists so buttons stay reachable
- [ ] `SessionListView.swift`: scroll a short but tall session list instead of clipping it
- [ ] `NotchPanelView.swift`/`SessionListView.swift`: order inline approval buttons consistently with the approval card
- [ ] `NotchPanelView.swift`: keep at least ~12 chars of branch name visible next to a long project name (relates to T-074)
- [ ] `QuestionBarView.swift`: fix option label alignment — shared 18pt column so option numbers don't shift adjacent labels (`f80d555`)
- [ ] `swift build && swift test` passes

### T-114: Question card Dismiss (Hide) button
> Question cards get a Dismiss button that hides the card without answering: request stays queued (CLI remains blocked), card does not reopen, collapsed bar badge re-opens it.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `97349b5` (v1.0.36, Oct 9, 2026); depends on T-031's `f20e25a` display-gate decoupling (merged v1.0.32)
#### Criteria
- [ ] `AppState.swift`: add `closedQuestionIds: OrderedSet<String>` (256-item capped, same pattern as `closedSubagentIds`); `enqueueQuestion()` skips card when id is closed; `dismissQuestion(id:)` adds to set without dequeuing; `resolveQuestion()` removes id from set when real answer arrives
- [ ] `QuestionBarView.swift`: add "Hide" button alongside answer buttons; tapping calls `appState.dismissQuestion(id:...)`
- [ ] `NotchPanelView.swift` (collapsed bar): show bell badge chip for hidden-but-queued questions; tapping re-opens the card
- [ ] Dismissing a question must NOT swallow the next queued question's card or sound (port follow-up fix from `97349b5`)
- [ ] New `AppStateQuestionDismissTests.swift` (~200 lines): covering dismiss, reopen via badge, and later-question propagation
- [ ] `swift build && swift test` passes

### T-115: Header tabs spelled out + Quit confirmation button
> Expanded header tabs read ALL · STATUS · AGENT; Quit button requires a second click within 3 s to actually quit; follow-up fix slides mute/settings buttons to animate with the pill.
- **priority**: low
- **effort**: S
- **source**: wxtsky/CodeIsland commits `3ee7c7c` + `56f5bb1` (v1.0.36, Oct 9, 2026)
#### Criteria
- [ ] Header pixel tabs: change constants `"ALL"/"STA"/"CLI"` → `"ALL"/"STATUS"/"AGENT"`; fallback `"ALL"/"STA"/"AGT"` for panels narrower than notch width + 200pt; glyphs centred in their strip
- [ ] Quit confirmation: first click arms a 3 s countdown (`@State var quitArmed: Bool`), button label becomes `"QUIT?"` pill; second click within 3 s quits; timing out, pointer moving off, or panel close reverts to normal; `DispatchWorkItem` cancellation handles reset
- [ ] Follow-up (`56f5bb1`): the header row owns the confirmation state so mute/Settings buttons animate with the pill (no jump while it fades); idle bar's hovered power button shares the same logic
- [ ] Extract `QuitConfirmationButton` view with injectable `quitAction: () -> Void` and `clock: () -> Date` for testability
- [ ] VoiceOver accessibility label changes between normal and armed states
- [ ] `swift build && swift test` passes

### T-116: Fix ProcessScanner matching Claude Code multicall subprocesses as phantom sessions
> Claude Code bundles grep/rg/find/etc. as a multicall binary; argv[0] matches the Claude Code executable but argv[1] differs — ProcessScanner creates phantom sessions from every disk I/O operation.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `eb766a7` (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] In `ProcessScanner.swift`, after matching a process by executable path to Claude Code, read `argv[1]`: if the effective tool name is not `"claude"` (or invocation has no second argv), skip the process
- [ ] Test: a process with argv `["/path/to/.local/share/claude/versions/x/claude", "grep", "-r"]` is not counted as a Claude Code session
- [ ] `swift build && swift test` passes

### T-117: Fix sessions with same cwd mis-paired to wrong session card
> ProcessScanner pairs CLI processes to sessions by cwd only; parallel Claude Code instances in the same directory all map to one session card instead of distinct ones.
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commit `8fca042` (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] Read `~/.claude/sessions/<pid>.json` pid-file to pair each Claude Code process to its exact session ID; fall back to cwd-based matching only when no pid-file exists (older Claude Code versions)
- [ ] In `ProcessScanner.swift`, update `findClaudeSessions()` to read pid-files first, use cwd as secondary key
- [ ] Port tests: two processes with same cwd but different pid-files → two distinct sessions
- [ ] `swift build && swift test` passes

### T-118: Fix approval queue reliability cluster (burst dedup, stale rotation, stuck card, orphan drain)
> Four approval queue bugs: burst arrivals collapse to one chime, already-answered requests resurface at queue head, card stays open after all sessions drain, and orphaned items not cleared on session end (T-065 upstream fix).
- **priority**: high
- **effort**: S
- **source**: wxtsky/CodeIsland commits `6b4163a` (T-065 fix), `7d81031`, `2d760ad`, `8605df0` (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] Port `6b4163a`: drain all pending queue items for a session in the `.removeSession` side-effect handler — this is the T-065 upstream fix; implement T-065 and T-118 together
- [ ] Port `7d81031`: play at most one sound chime when multiple approval requests arrive within 200ms (debounce timer in `RequestQueueService`)
- [ ] Port `2d760ad`: skip already-answered items when rotating queue head (check `isAnswered` flag before calling `showCard()`)
- [ ] Port `8605df0`: when queue becomes empty and no active card session exists, collapse approval bar unconditionally
- [ ] `swift build && swift test` passes

### T-119: Restrict ~/.codeisland directory and sessions.json file permissions to owner-only
> ~/.codeisland directory is world-readable by default; sessions.json written with a plain file write. Private session data (cwd, CLI args, PIDs) should be owner-only.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `0468a40` (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] Create `~/.codeisland` directory with permissions 0700; if it already exists with looser permissions, tighten them on next write
- [ ] Write `sessions.json` atomically: write to a temp file, set 0600 permissions, then `rename()` into place
- [ ] `swift build && swift test` passes

### T-120: Fix reducer safety: SIGTERM crash on bad ppid, out-of-order tool events, brief idle flash
> Three reducer edge cases: (1) crash sending SIGTERM to PID 0/invalid when ppid lookup fails; (2) PostToolUse arriving before its PreToolUse in burst scenarios; (3) brief idle status flash when one tool completes but another is already active.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commits `bce932c`, `1e34b39`, `43eb0f3` (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] Port `bce932c`: in the SIGTERM orphan-cleanup path of `AppState.swift`, guard `ppid > 1` before calling `kill(ppid, SIGTERM)` — PID 0 sends to entire process group; PID 1 is launchd
- [ ] Port `1e34b39`: in reducer's `PostToolUse` branch, if no matching `PreToolUse` record exists for the `tool_use_id`, insert a synthetic PreToolUse before processing completion
- [ ] Port `43eb0f3`: in reducer's tool-completion path, only transition to `.idle` status if `activeToolCount` reaches 0 after decrement (not just when current tool finishes)
- [ ] `swift build && swift test` passes

### T-121: Extract AttentionPolicy — centralise sound/push/reminder decision logic
> Sound, push notification, and reminder decisions are scattered across AppState, RequestQueueService, and CompletionQueueService. Upstream v1.0.40 extracts them into a single AttentionPolicy struct; prerequisite for T-102 (push), T-103 (reminders), T-104 (away mute).
- **priority**: medium
- **effort**: L
- **source**: wxtsky/CodeIsland refactor commits `c756079` + related (v1.0.40, Oct 23, 2026)
#### Criteria
- [ ] Create `Sources/CodeIslandCore/AttentionPolicy.swift`: pure struct with `shouldPlaySound(for:)`, `shouldSendPush(for:)`, `shouldScheduleReminder(for:)` — all logic extracted from AppState/RequestQueueService/CompletionQueueService
- [ ] `AttentionPolicy` takes `SessionSnapshot?`, `Settings`, and optional mute/reminder state as inputs; returns typed decisions
- [ ] Replace scattered sound/push/reminder checks in services with single `AttentionPolicy` call per decision point
- [ ] All existing sound-path tests pass through the new policy
- [ ] `swift build && swift test` passes

### T-122: Hook server NWListener reliability hardening (error recovery, socket cleanup, sleep/wake)
> NWListener can enter error state without recovering; stale socket file prevents rebind after crash/restart; server doesn't reconnect after system sleep/wake — results in silent hook event loss.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland v1.0.40 batch (10+ HookServer.swift reliability commits, Oct 23, 2026)
#### Criteria
- [ ] Port NWListener error recovery: on `.failed` state, wait 1s then `cancel()` + recreate listener (currently only logged)
- [ ] Port socket cleanup: delete existing socket file before binding — handles stale socket from crash/restart without manual cleanup
- [ ] Port sleep/wake recovery: observe `NSWorkspace.willSleepNotification` + `didWakeNotification`; stop listener before sleep, restart after wake with 2s delay
- [ ] Verify: kill and restart CodeIsland; hook events received by new instance within 5s
- [ ] Verify: suspend and resume macOS; hook server re-attaches and events flow
- [ ] `swift build && swift test` passes

### T-123: Prevent ConfigInstaller from rewriting settings.json when content is unchanged
> ConfigInstaller rewrites ~/.claude/settings.json on every hook install/repair even when nothing changed. Upstream `5836218` adds compare-before-write. Implement as part of T-034 (same file/commit scope).
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `5836218` (v1.0.40, Oct 23, 2026); implement as part of T-034
#### Criteria
- [ ] Implement alongside T-034: after porting `JSONMinimalEditor.swift`, add `isSameJSONDocument(existing:proposed:) -> Bool` static method from `5836218`
- [ ] In `ConfigInstaller.swift` `setTopLevelValue()`, call `isSameJSONDocument()` before writing; skip write when content is structurally equivalent
- [ ] Test: call `setTopLevelValue()` on an already-correct `settings.json`; confirm file mtime is unchanged (write was skipped)
- [ ] `swift build && swift test` passes

### T-124: Resolve Claude Code terminal metadata from process environment for multiplexer sessions
> When CodeIsland attaches to a Claude Code session that started before the app launched, hook events don't carry TERM_PROGRAM/TMUX/TMUX_PANE. Upstream b31282b adds AppState+ClaudeTerminalMetadata.swift that reads those env vars from the running process, enabling jump-to-terminal for pre-existing sessions.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commit `b31282b` (v1.0.39, Oct 22, 2026); extends T-055
#### Criteria
- [ ] Port `AppState+ClaudeTerminalMetadata.swift` (63 lines): `resolveTerminalMetadata(pid:)` reads process environment via `proc_pidinfo(PROC_PIDENVINFO)` on macOS and returns `(termProgram: String?, tmux: String?, tmuxPane: String?)`
- [ ] In `SessionDiscoveryService`, after discovering a session via pid-file, call `resolveTerminalMetadata(pid:)` and merge non-nil fields into the session's `EventMetadata`
- [ ] Apply on top of T-055 (multiplexer env vars captured in bridge)
- [ ] Test: discover a running Claude Code process manually and verify `resolveTerminalMetadata` returns correct `TERM_PROGRAM` value
- [ ] `swift build && swift test` passes

### T-125: Fix "Always allow this session" not applying to sub-agents
> When "Always allow this session" is clicked, the rule should hold for all agents within that session, not just the main agent.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `a2d4850` (v1.0.41, 2026-10-28)
#### Criteria
- [ ] `AppState.swift` `autoApprovedTools` lookup: remove `agent_id` gate — session-scoped Always-Allow entries must be checked by `session_id` alone, regardless of which sub-agent fires the request
- [ ] `HookServer.swift` auto-approve path: same fix — when checking `autoApprovedTools[sessionId]`, do not also require an `agent_id` match
- [ ] `swift build && swift test` passes

### T-126: Fix multi-display panel issues — identity, fullscreen, auto mode, display rebuild
> Four display-handling bugs that cause the island to appear on the wrong screen, misbehave in fullscreen, or use the wrong Retina scale after moving between displays.
- **priority**: high
- **effort**: M
- **source**: wxtsky/CodeIsland commits `81c7e7a`, `cacf949`, `7e71015`, `9dac3a2` (v1.0.41, 2026-10-28); extends T-056
#### Criteria
- [ ] `PanelWindowController.swift`: Auto mode — enumerate all screens (not just primary) to find the frontmost window's display (`81c7e7a`)
- [ ] `PanelWindowController.swift`: Hide in Fullscreen — check only the island's own display's fullscreen state, not any display (`cacf949`)
- [ ] `ScreenDetector.swift` / Settings: store pinned display by `CGDirectDisplayID` instead of positional index; on app launch, match stored ID to current screen list and fall back gracefully (`7e71015`)
- [ ] `PanelWindowController.swift`: when the target display changes, rebuild the panel window for that display (tear down + recreate) instead of repositioning the existing window to avoid wrong backing scale / Retina artifacts (`9dac3a2`)
- [ ] `swift build && swift test` passes

### T-127: Fix half-typed question answer lost when island moves to another display
> If the user is typing a reply in a question card and the island moves displays, the typed text is discarded. Fix preserves the in-progress answer.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `d5949b4` (v1.0.41, 2026-10-28)
#### Criteria
- [ ] `QuestionBarView.swift` / `AppState.swift`: persist the in-progress answer text to a stable backing store (e.g. `@State` anchored on the question's `requestId`, not on the view instance) so it survives view teardown when the panel is rebuilt for another display
- [ ] Verify: type partial text in a question field → trigger display change → typed text reappears in the rebuilt panel
- [ ] `swift build && swift test` passes

### T-128: Perf: move island, badges, and sleeping mascot onto a shared 20fps clock
> The island currently re-layouts on every display frame for animations that only need 20fps. Three fixes gate the most expensive paths behind a shared timer.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `c360cfd`, `8146525`, `c22e907` (v1.0.41, 2026-10-28); extends T-033
#### Criteria
- [ ] `NotchPanelView.swift` / `PanelWindowController.swift`: drive all island position / width animations from a single 20fps `Timer.publish` instead of `withAnimation` blocks that fire on every `View.body` evaluation (`c360cfd`)
- [ ] `NotchPanelView.swift`: the "waiting" badge pulse animation — switch from per-frame `@State` toggle to the shared 20fps clock so it does not force a full layout pass on every display frame (`8146525`)
- [ ] `SpriteMascotView.swift` / sleeping mascot: the sleeping mascot's Zzz layout path no longer participates in the island's main layout cycle when not animating (`c22e907`)
- [ ] Verify Energy Impact remains ≤1% while idle (consistent with T-033 `14b75be` upstream target)
- [ ] `swift build && swift test` passes

### T-129: Feature: remove all idle cards from the session list in one click
> Add a dismissal banner that lets the user clear all idle/stopped session cards at once; highlight which cards would be removed before committing.
- **priority**: medium
- **effort**: S
- **source**: wxtsky/CodeIsland commits `2bbdd13` + `0d8995c` + `5367be1` (v1.0.41, 2026-10-28)
#### Criteria
- [ ] `SessionListView.swift` / `NotchPanelView.swift`: when ≥1 session is idle or stopped, show a "Remove N idle sessions" banner at the bottom of the list (`2bbdd13`)
- [ ] Banner hover/tap preview: highlight the cards that would be removed before the user confirms (`0d8995c`)
- [ ] `AppState.swift` reducer: `removeIdleSessions()` action removes all sessions whose status is `.idle` or `.stopped`; if any of those sessions had pending approval/question queue entries, drain them first
- [ ] `5367be1` fix: if a session card was already removed by this banner and a background compaction event subsequently arrives for it, do not re-add it (guard the reducer's session-creation path)
- [ ] Settings: no new toggle required (action is explicit, not automatic)
- [ ] `swift build && swift test` passes

### T-130: Fix: background compaction must not change a finished session card
> Claude Code's background compaction fires PreToolUse/PostToolUse events that cause a finished session to transition back to `.working`, making the completion card disappear.
- **priority**: high
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `6bfcb46` (v1.0.41, 2026-10-28), PR #388
#### Criteria
- [ ] `Sources/CodeIslandCore/SessionSnapshot.swift` `reduceEvent()`: when a `PreToolUse` or `PostToolUse` event carries the compaction tool name (e.g. `"compact"` — verify actual tool name from a real Claude Code transcript), skip the working-status transition if the session is already in `.done` or `.stopped`
- [ ] Verify: run a session to completion, wait for Claude Code to auto-compact in the background, confirm the completion card stays visible
- [ ] `swift build && swift test` passes

### T-131: Fix: PermissionRequest answered in Claude Desktop App clears island card
> When a user answers a PermissionRequest from within the Claude app UI (not the island), the island's pending approval card should automatically disappear when the tool call finishes.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `e130971` (v1.0.41, 2026-10-28), PR #389
#### Criteria
- [ ] `RequestQueueService.swift` / `AppState.swift`: on `PostToolUse` for a tool whose `tool_use_id` matches a queued PermissionRequest entry, drain that entry from the queue (the tool ran to completion, meaning the permission was granted somewhere)
- [ ] This is complementary to T-083's session-routing fix — the trigger here is PostToolUse completion, not a user click
- [ ] Depends on T-070 (Claude Desktop session support) being implemented first, or guard on `session.source == .claudeApp`
- [ ] `swift build && swift test` passes

### T-132: Fix: click-to-jump brings forward the correct running copy of the terminal
> When multiple instances of the same terminal app are running, clicking a session card should raise the specific instance running that session rather than any/new instance.
- **priority**: medium
- **effort**: XS
- **source**: wxtsky/CodeIsland commit `a5036e0` (v1.0.41, 2026-10-28)
#### Criteria
- [ ] `TerminalActivator.swift` `activate()` top-level entry: before falling back to `NSWorkspace.open(bundleID:)` (which may launch a new instance), check `NSRunningApplication.runningApplications(withBundleIdentifier:)` for running copies; if found, call `app.activate(options: [.activateIgnoringOtherApps])` on the specific instance matched by the existing PID/tty logic
- [ ] Verify: two iTerm2 windows open in different projects → click session card for each → correct window activates
- [ ] `swift build && swift test` passes

## Doing

### [T-011: Cherry-pick features tu reference projects](tasks/T-011-reference-sync-apr09.md)
> Replicate 7 features tu upstream, open-vibe-island, notchi — adapt theo kien truc minh.
- **priority**: high
- **effort**: L
#### Criteria
- [x] T-011a: Hook exec PID fix
- [x] T-011b: Structured tool status display
- [x] T-011c: PID liveness check
- [x] T-011d: Click session card → jump terminal
- [x] T-011e: Stale subagent cleanup
- [x] T-011f: Dynamic approval buttons
- [ ] ~~T-011g: Auto-scroll activity feed~~ (skipped — no expandable messages in our UI)
- [x] `swift build && swift test` passes on all changes

## Done

### T-028: Message input bar — watch abandoned
> Upstream PR #76 (MessageInputBar + TerminalWriter) was closed by contributor on Apr 17, 2026 after maintainer flagged unresolved IME issues, hardcoded delays, and clipboard pollution. Not merged; not worth porting.
- **priority**: low
- **effort**: L
- **completed**: 2026-04-18 (upstream abandoned)

### [T-006: Typed HookEvent thay rawJSON](tasks/T-006-typed-hook-events.md)
> EventMetadata struct + typed fields thay rawJSON: [String: Any]. All consumers updated.
- **priority**: high
- **effort**: M
- **completed**: 2026-04-08

### [T-007: SessionSnapshot conform Sendable + Codable](tasks/T-007-sendable-codable-snapshot.md)
> SessionSnapshot + all nested types Codable/Sendable. PersistedSession removed, direct encode/decode.
- **priority**: high
- **effort**: S
- **completed**: 2026-04-08

### [T-008: Test coverage cho reduceEvent()](tasks/T-008-reducer-tests.md)
> 41 Swift Testing tests covering all event types, edge cases, actionable state preservation.
- **priority**: high
- **effort**: M
- **completed**: 2026-04-08

### [T-009: Event-driven wiring thay callbacks](tasks/T-009-event-driven-wiring.md)
> Services use weak appState reference. 9 callbacks removed from CompletionQueue + RequestQueue.
- **priority**: medium
- **effort**: M
- **completed**: 2026-04-08

### [T-010: Sprite mascot system tu notchi](tasks/T-010-sprite-mascot-system.md)
> 17 sprite PNGs, MascotState/EmotionState models, SpriteSheetView + motion helpers, MascotView wired.
- **priority**: medium
- **effort**: L
- **completed**: 2026-04-08

### [T-001: Tach NotchPanelView thanh cac file rieng](tasks/T-001-split-notch-panel-view.md)
> 1786 dong → 368 dong + 6 file moi. Dead code xoa (PixelText, inlineMarkdown).

- **priority**: critical
- **effort**: L
- **completed**: 2026-04-07

### [T-002: Tach AppState thanh 4 services](tasks/T-002-split-appstate.md)
> 1186 dong → 745 dong. 4 services: ProcessMonitorService, SessionDiscoveryService, CompletionQueueService, RequestQueueService.

- **priority**: critical
- **effort**: L
- **completed**: 2026-04-07

### [T-003: Modernize L10n sang @Observable](tasks/T-003-modernize-l10n.md)
> @Observable + @Environment(\.l10n) thay ObservableObject + @ObservedObject. 13 views updated. @Bindable cho GeneralPage.

- **priority**: high
- **effort**: M
- **completed**: 2026-04-07

### [T-004: Tach SettingsView thanh 9 files](tasks/T-004-split-settings-view.md)
> 1009 dong → 119 dong + 9 file moi (AppLogoView + 7 pages + shared). Dead code xoa (PageHeader).

- **priority**: medium
- **effort**: S
- **completed**: 2026-04-07

### [T-005: Modernize concurrency patterns](tasks/T-005-modernize-concurrency.md)
> 9 Timer → Task loop, 6 DispatchQueue.global → Task.detached, 2 asyncAfter → Task.sleep, FSEventStream → AsyncStream wrapper.

- **priority**: medium
- **effort**: M
- **completed**: 2026-04-07

## Blocked
