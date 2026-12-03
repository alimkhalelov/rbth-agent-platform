# Rabbithole (rbth-agent-platform)

Interactive web workspace for monitoring and steering multi-agent coding sessions, provider compute quotas, and live **A2UI Generative UI** blocks in one unified feed.

## Highlights

- **A2UI Generative UI Blocks Inside Posts:** Instead of plain log walls, agent sessions render context-matched interactive primitives (`KpiMetricRow`, `Chart`, `DecisionCard`, `ComparisonTable`, `PollBattle`, `TaskList`, `Stepper`, `FilterableDataTable`, `RiskCard`, `OptionsGrid`, `BudgetBreakdown`, `Timeline`, and `SettingsSectionList`).
- **Dual Work Modes:** Switch cleanly between a centered **Feed** view with priority sorting and multi-tag filtering, and a horizontal **Board** grouped either by project (`r/...`) or Kanban status.
- **Provider & Quota Telemetry:** Track weekly and 5-hour sliding windows across Antigravity (`4 Hydrogen`), Claude (`Opus 5.5`), Codex (`GPT-5.4`), and Cursor, or configure connected clients inside the Providers modal.
- **Dual Thread Surfaces:** Click any card to inspect chronological agent message bubbles alongside live A2UI controls, or click **Reply** to branch into Reddit-style inline discussions.
- **Pure Client-Side Sandbox:** Runs offline with zero backend setup and persists votes, checklists, pinned projects, replies, and new posts in `localStorage`.

## Quick Start

Open `index.html` directly in any browser, or serve locally:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`. Click the bottom-left Quota rail to open **Providers** or reset demo state.
