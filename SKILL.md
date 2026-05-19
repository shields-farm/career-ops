---
name: career-ops
description: "AI-powered job search pipeline for OpenClaw — forked from santifer/career-ops"
metadata:
  {
    "openclaw":
      {
        "emoji": "💼",
        "requires": { "bins": ["node", "npm"] },
      },
  }
---

# Career-Ops for OpenClaw

AI-powered job search automation: pipeline tracking, offer evaluation, CV generation, portal scanning, batch processing.

Forked from [santifer/career-ops](https://github.com/santifer/career-ops) and ported to run natively on OpenClaw.

## Differences from Upstream

| Feature | Claude Code | OpenClaw |
|---------|-------------|----------|
| Slash commands | `/career-ops` | Trigger phrases + skill routing |
| Browser automation | Playwright MCP | `canvas` tool + `browser_navigate` equivalent |
| Headless workers | `claude -p` | `sessions_spawn` with `mode=run` |
| Scheduling | `/loop`, `/schedule` | Cron jobs in `openclaw.json` |
| PDF generation | Playwright + Puppeteer | Same Node.js scripts (unchanged) |

## Commands

Trigger the skill with any of these phrases:
- `evaluate this job` / `career ops evaluate` — Runs auto-pipeline on a URL or JD text
- `scan jobs` / `career ops scan` — Scans portals for new listings
- `job tracker` / `career ops tracker` — Shows application tracker
- `generate cv` / `career ops pdf` — Generates tailored PDF CV
- `batch evaluate` / `career ops batch` — Batch processes multiple jobs
- `interview prep` / `career ops interview` — Prepares for specific company/role

## Setup

```bash
cd projects/career-ops
npm install
npx playwright install chromium
```

Configure:
```bash
cp config/profile.example.yml config/profile.yml
cp templates/portals.example.yml portals.yml
```

Add your CV as `cv.md` in the project root.

## Architecture

The system uses **modes** (Markdown files in `modes/`) as system prompts for different operations:

| Mode | File | Purpose |
|------|------|---------|
| auto-pipeline | `modes/auto-pipeline.md` | Full evaluation + PDF + tracker |
| scan | `modes/scan.md` | Portal discovery |
| tracker | `modes/tracker.md` | Application tracking |
| oferta | `modes/oferta.md` | Single job evaluation (A-F scoring) |
| interview-prep | `modes/interview-prep.md` | Interview preparation |
| pdf | `modes/pdf.md` | CV/PDF generation |
| batch | `modes/batch.md` | Batch processing |

## OpenClaw-Specific Tool Mapping

| Upstream Tool | OpenClaw Equivalent |
|---------------|---------------------|
| `browser_navigate` + `browser_snapshot` | `canvas` tool with `browser_navigate` + `browser_snapshot` |
| `WebFetch` | `read` tool for local files, `canvas` for remote |
| `WebSearch` | SearXNG at `http://localhost:8888` or `canvas` search |
| `Agent` subagents | `sessions_spawn` with `mode=run` |
| `Read` tool | `read` tool |
| `Edit` tool | `edit` tool |

## Batch Processing

Uses `sessions_spawn` for parallel evaluation:
```
sessions_spawn with mode=run, task="Evaluate job #NNN: [URL]"
```

Results are written to `batch/tracker-additions/` and merged with `node merge-tracker.mjs`.

## Data Contract

Same as upstream — user layer (CV, profile, tracker) is sacred, system layer (modes, scripts) is auto-updatable.

## License

MIT — see upstream [santifer/career-ops](https://github.com/santifer/career-ops).
