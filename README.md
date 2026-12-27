# agent-memory

English | [简体中文](./README.zh-CN.md)

Governed, Git-native project memory for coding agents: deterministic Markdown dependency graph, protected two-axis approval ledger, pre-edit hooks, and a recurring-incident tracker.

This is the public showcase repository for `agent-memory`. Source code and desktop installers stay private; it runs locally alongside [Prism](https://github.com/haxx-123/prism-showcase) and [agent-relay](https://github.com/haxx-123/agent-relay-showcase) to keep long-lived architecture rules, user decisions, and recurring engineering mistakes enforceable across Claude Code, Antigravity, Codex, and Cursor.

![agent-memory dependency DAG, layer budgets, and node governance inspector](assets/graph-view.png)

## What problem it solves

Plain Markdown memory files fail in predictable ways as a codebase grows: agents forget to read the rule that governs a critical file before editing it; context compaction silently drops architectural invariants; agents quietly promote their own preferences to "user-mandated" rules; and the same class of mistake repeats across sessions with no feedback loop to fix the root cause.

`agent-memory` keeps memory readable in Git while moving authority, enforcement, and health tracking into a local engine and Windows desktop app.

## Architecture

![agent-memory system architecture](assets/architecture.svg)

### Why it is built this way

**Authority lives in the SQLite ledger, not in Markdown text.**
Memory nodes are plain Markdown files linked into a deterministic DAG (`requires` edges, governed `paths`, and optional `code-map` fault tiers). Markers like `[H#id]` in Markdown are anchors only: a rule counts as approved high-tier only when the ledger status is active, the tier matches, and the SHA-256 hash of the item text matches. Hooks block agents from hand-writing high markers or editing the ledger directly.

**Two independent tiers: `importance` vs `care`.**
Mixing "forgetting this breaks production" with "the user cares strongly about this" causes constant friction. `agent-memory` splits them into two separate dimensions (`high` / `medium` / `low` each):
- `importance` controls context survival—only `importance: high` items from read nodes are re-pinned automatically after context compaction, preventing prompt bloat.
- `care` controls human authority—`care: high` can only be granted by human approval in the desktop app, or under `full_auto` when the proposed verbatim `user_quote` matches an actual user message captured independently by session hooks.

Agents cannot self-approve, revoke, downgrade, or change project policies; none of those write operations exist in the MCP surface. Once a user refuses or downgrades an item, re-proposing it is rejected (`REFUSED_BY_USER`) unless the user provides new verbatim instructions.

**Three-part proposals so drift is visible side by side.**
Every high-tier proposal separates `context` (the agent's summary of what triggered it—explicitly treated as unverified claim), `proposed_text` (the general rule that actually lands in Markdown), and `user_quote` (verbatim user evidence, never executed literally). The desktop app renders all three side by side so a human spots over-generalizations or misreadings in seconds, and locked context cannot be rewritten retroactively after approval.

**Tri-state pre-edit hooks with per-session read tracking.**
When an agent opens a conversation, it gets only the index, not every rule in full. Before editing a file, pre-edit hooks check whether this session has read the memory node governing that file (via node `paths` or `code-map` categories, surviving compaction):
- Already read: `allow`.
- Unread on `T0` / `T1` critical code: `deny` until the agent calls `memory_read`.
- Unread on `T2` / `T3` or uncategorized code: `warn` and let the edit proceed.

**Recurring-incident ledger and fix observation windows.**
Mistakes from user corrections, blind-review reports, and post-commit self-checks are logged with severity weights (`10 / 3 / 1`) and time decay against actual session activity counts (so high activity does not look like a spike in error rate). When a category crosses rate/frequency thresholds or hits consecutive severe failures, the daemon hands a root-cause task pack to `agent-relay` over isolated stdin/stdout JSON. After a fix lands, a recorded milestone watches subsequent runs; if the post-fix error rate is not lower than before, the category re-alerts instead of letting patches pile up.

**Token isolation in the desktop shell.**
The Electron console runs inside an in-memory Chromium session partition (`ui`, non-persistent) and talks to a `127.0.0.1` daemon protected by a per-run random token plus `Host`/`Origin` validation. Because the token is never written to browser profile files or logs, another local agent cannot read it off disk and approve its own proposals.

## Console screens

| Three-column two-axis approval | Recurring-incident ledger & fix observation |
| :---: | :---: |
| ![Three-column approval dialog](assets/approvals.png) | ![Recurring incident ledger](assets/incidents.png) |

| Code-map coverage & fault tiers |
| :---: |
| ![Code-map fault tiers](assets/codemap.png) |

*The desktop console UI is in Chinese. All screens use the built-in static demo dataset (`?mock=1&static=1`).*

## How it is built

`agent-memory` is a solo, closed-source companion tool built alongside [Prism](https://github.com/haxx-123/prism-showcase) and [agent-relay](https://github.com/haxx-123/agent-relay-showcase). Governance model, security invariants, schema boundaries, and acceptance checks are decided by the author; code implementation is done with AI coding tools (Claude, Gemini, and Codex), guarded by architectural boundary tests and an external black-box suite.
