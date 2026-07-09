# Kanban Board

Drag-and-drop project tracking board built for TeeOS. Syncs with GitHub Issues for real-time project visibility.

## Features

- **5-column board**: Backlog, To Do, In Progress, On Hold, Done
- **Drag & drop**: move tasks between columns
- **GitHub Issues sync**: one-way pull from any GitHub repo
- **Server persistence**: tasks survive restarts (JSON file on disk)
- **Export/Import**: backup and restore as JSON
- **Visual badges**: priority pills, project tags, GitHub issue links

## Quick Start

The Kanban board lives inside TeeOS at `/kanban`. Open it directly:

```
http://localhost:8877/kanban
```

Or via Cloudflare Tunnel (production):
```
https://teeos.joriv.cloud/kanban
```

## Standalone Version

Open [`kanban.html`](kanban.html) in any browser — no backend required. Uses localStorage for persistence. Export/Import for backup.

## Architecture

```
kanban/index.html       — Board UI (HTML + vanilla JS)
backend/server.py       — FastAPI endpoints (GET/POST /api/kanban)
backend/github_sync.py  — GitHub Issues → Kanban sync engine
kanban/data/state.json  — Server-side persistence (gitignored)
```

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/kanban` | Fetch full board state |
| POST | `/api/kanban` | Replace full board state |
| POST | `/api/kanban/task` | Upsert a single task |
| DELETE | `/api/kanban/task/{id}` | Remove a task |
| POST | `/api/kanban/sync/github` | Trigger GitHub Issues sync |

### GitHub Sync

Configured repos: `vteetime/teeos`, `vteetime/kucoin-bot`

Maps GitHub issues to Kanban cards:
- Open + unassigned → **To Do**
- Open + assigned → **In Progress**
- Closed → **Done**
- Issue labels → card tags

Auto-syncs every 5 minutes. Manual trigger via "Sync GitHub" button.

## Repos

- **Kanban Board**: [vteetime/kanban-board](https://github.com/vteetime/kanban-board) (this repo)
- **TeeOS**: [vteetime/teeos](https://github.com/vteetime/teeos) (main dashboard)
- **KuCoin Bot**: [vteetime/kucoin-bot](https://github.com/vteetime/kucoin-bot)
