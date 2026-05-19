# Career-Ops for OpenClaw

This is a fork of [santifer/career-ops](https://github.com/santifer/career-ops) adapted to run on OpenClaw.

## What Was Changed

| Original | OpenClaw Port |
|----------|---------------|
| `AGENTS.md` + `CLAUDE.md` context | `SKILL.md` + `OPENCLAW.md` context |
| `/career-ops` slash commands | Trigger phrases + skill routing |
| `browser_navigate` + `browser_snapshot` (Playwright MCP) | `canvas` tool with browser automation |
| `claude -p` headless workers | `sessions_spawn` with `mode=run` |
| `/loop`, `/schedule` for cron | Native OpenClaw cron jobs |
| `Read`, `Edit`, `WebFetch` tools | Native `read`, `edit`, `canvas` tools |

## Installation

```bash
cd projects/career-ops
npm install
npx playwright install chromium
```

## Configuration

```bash
cp config/profile.example.yml config/profile.yml
cp templates/portals.example.yml portals.yml
# Edit with your details
```

Create `cv.md` in the project root with your CV in markdown.

## Usage

The OpenClaw skill is triggered by phrases like:
- "evaluate this job" — Runs full auto-pipeline
- "scan jobs" — Scans portals
- "job tracker" — Shows tracker
- "generate cv" — Creates PDF
- "batch evaluate" — Batch processing
- "interview prep" — Interview preparation

## Tool Mapping

| Upstream | OpenClaw |
|----------|----------|
| `browser_navigate` + `browser_snapshot` | `canvas` with `browser_navigate` + `browser_snapshot` |
| `WebFetch` | `read` for local, `canvas` for remote |
| `WebSearch` | SearXNG or `canvas` search |
| `Agent` subagents | `sessions_spawn` with `mode=run` |
| `Read` | `read` |
| `Edit` | `edit` |

## Batch Processing

Parallel evaluation uses `sessions_spawn`:
```
sessions_spawn with mode=run, task="Evaluate job: [URL]"
```

## Data Contract

Same as upstream:
- **User layer** (CV, profile, tracker, reports) — never auto-updated
- **System layer** (modes, scripts) — auto-updatable

## License

MIT — see upstream [santifer/career-ops](https://github.com/santifer/career-ops).
