<p align="center">
  <img src="banner.png" alt="Rabbithole - One calm feed for parallel agents" width="100%" />
</p>

# Rabbithole

**Live Demo:** https://alimkhalelov.github.io/rbth-agent-platform/

## Why Rabbithole Exists

Coding with AI agents stopped being a single-threaded chat window months ago. Most builders now run four or five sessions in parallel: one agent fixing mobile spacing on a landing page, one tuning an upload script, one scouting weekend hackathons, and one testing a browser extension.

Terminal tabs and chat sidebars break down at that scale. You scroll through 300 lines of mixed logs just to find whether a worker finished or got stuck waiting for a yes/no call. You switch windows to check five-hour rate limits. And every time an agent wants a product decision, it dumps five paragraphs of prose instead of letting you click an answer.

Rabbithole treats parallel agent work like a calm social feed paired with a Kanban board. Sessions appear as ranked posts grouped by project (`r/project`), decisions show up as interactive controls right inside each card, and replies spawn focused sub-threads without derailing your place in the feed.

## Core System Principles

1. Rank sessions by urgency, not raw timestamp. Running workers, blocked pipelines, and open human decisions rise to the top of the feed. Finished or idle sessions sink cleanly underneath.
2. Replace log walls with structured A2UI blocks. When an agent reports metrics, proposes options, asks for a trade-off call, or tracks a rollout checklist, it emits JSON blocks (`KpiMetricRow`, `Chart`, `DecisionCard`, `ComparisonTable`, `PollBattle`, `TaskList`, `Stepper`, `FilterableDataTable`, `RiskCard`, `OptionsGrid`, `BudgetBreakdown`, `Timeline`, `SettingsSectionList`). Users click buttons directly inside the post instead of typing repetitive confirmations.
3. Keep feeds narrow, borderless, and stationary. The main feed stays pinned at 600px width in the center. Clicking Reply opens a branching comment drawer on the right edge without shifting the center column or losing vertical scroll.
4. Separate full conversation history from branching replies. Clicking a card opens the full chronological session transcript as chat bubbles alongside its interactive widgets. Clicking Reply opens Reddit-style nested branches where each comment can task an agent on a specific point.
5. Never cap AI output or lock into one vendor. Prompts and agent replies support full multi-paragraph technical detail without arbitrary 280-character tweet limits. Any provider (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, or local language servers) plugs into the same feed schema.
6. Put compute quotas directly in your peripheral vision. The bottom-left rail stacks a compact two-line meter per connected provider showing weekly remaining percentage, reset countdown, active model, and five-hour sliding window bar right above New Post.

## How to Reproduce This in Your Own Environment

You do not need this specific codebase to run the same workflow. Point any coding agent at the contract below and ask it to build a local adapter for your session files or CLI tools.

### 1. Local Bridge HTTP Contract

Serve one small local HTTP daemon (Node, Python stdlib, or Go) that reads your agent session folders (such as `~/.claude/projects`, `~/.codex/sessions`, IDE logs, or SQLite state) and exposes five JSON endpoints:

- `GET /api/feed` returns `{ bridgeReady, providers, projects, posts }`. Each project has `{ id, label, pinned, newCount }`. Each post includes `{ id, projectId, projectLabel, agentName, timeAgo, urgency, tag, tags, subagents, title, body, blocks, turns, comments }`.
- `POST /api/post` accepts `{ projectId, provider, title, prompt }` and starts a new agent session or spawns a CLI worker in that project directory.
- `POST /api/reply` accepts `{ rootConversationId, parentCommentId, provider, branchContext, text }` and dispatches a follow-up prompt into the target branch, appending the agent's full reply when it finishes.
- `POST /api/pin-project` accepts `{ projectId }` and persists pinned project order locally so the left sidebar stays predictable across polls.
- `GET /api/providers` reports which local CLIs or IDE bridges are installed and authenticated on the machine.

### 2. A2UI Interactive Block Schemas

Any post or thread popup can render an array of `blocks` (`{ type, data }`). Reproducing these primitives gives agents rich UI inside any card:

```json
{ "type": "KpiMetricRow", "data": { "metrics": [{ "label": "Lighthouse", "value": "99", "delta": "+14 pts", "positive": true }] } }
{ "type": "Chart", "data": { "title": "Signup Rate", "unit": "%", "bars": [{ "label": "V1", "value": 18 }, { "label": "V2", "value": 54 }] } }
{ "type": "DecisionCard", "data": { "question": "Ship V2?", "options": [{ "label": "Deploy Split Hero", "votes": 14, "recommended": true, "pros": "No mobile overflow" }] } }
{ "type": "TaskList", "data": { "title": "Launch Checks", "items": [{ "text": "Verify mobile viewport", "done": true }] } }
{ "type": "Stepper", "data": { "title": "Rollout", "currentStep": 1, "steps": [{ "title": "Staging", "desc": "Verified" }, { "title": "Prod", "desc": "Ready" }] } }
{ "type": "FilterableDataTable", "data": { "title": "Shortlist", "searchQuery": "", "rows": [{ "name": "Item", "plan": "Notes", "mrr": "$50k", "status": "Open" }] } }
{ "type": "ComparisonTable", "data": { "title": "Variants", "columns": ["Variant", "Speed", "Pass"], "rows": [["A", "12ms", "99%"]] } }
{ "type": "PollBattle", "data": { "title": "Pick Default", "left": { "label": "Option A", "votes": 12 }, "right": { "label": "Option B", "votes": 8 } } }
{ "type": "RiskCard", "data": { "title": "Blockers", "risks": [{ "label": "Rate Limit", "level": "HIGH", "mitigation": "Batch every 5m" }] } }
{ "type": "OptionsGrid", "data": { "title": "Mode", "selected": 0, "options": [{ "icon": "🔒", "label": "Strict", "sub": "Read only" }] } }
{ "type": "BudgetBreakdown", "data": { "title": "Monthly Spend", "currency": "$", "totalLimit": 400, "items": [{ "label": "Claude", "spent": 100, "color": "#D97757" }] } }
{ "type": "Timeline", "data": { "title": "Fixes", "events": [{ "time": "10:15", "title": "Patched Bug", "detail": "Verified live", "active": true }] } }
{ "type": "SettingsSectionList", "data": { "title": "Flags", "toggles": [{ "label": "Keep Scroll", "desc": "Lock scroll on click", "enabled": true }] } }
```

### 3. Frontend Layout Rules

- Keep one grid geometry (`240px` left rail, `600px` centered feed column, symmetrical right gutter) so opening a drawer never jumps content horizontally.
- Support switching the center column cleanly between vertical Feed and horizontal Board (`By Project` or `By Status` Kanban) using the same card renderer.
- Hide vertical scrollbars globally while preserving smooth wheel/touch scrolling, and keep horizontal scrollbars visible on multi-column boards.
- Store client-side edits (scroll position, collapsed comment branches, pinned order, filter tags) in memory or `localStorage` so background poll refreshes never wipe active form inputs or scroll offsets.

## Running This Demo Locally

This repository contains a standalone client-side build (`index.html` plus `favicon.svg`) with realistic synthetic workflows persisted in `localStorage`.

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. Click any card to inspect full chat bubbles, vote or toggle tasks inline, click the quota rail in the bottom left to configure providers or reset demo state, or switch to Board mode to browse projects as Kanban columns.
