# OpsDashboard

The live dashboard is the AI board artifact in `artifact/` (pinned claude.ai artifact).
The original Next.js app (ops.stratus-holdings.com on Vercel) was retired 2026-10-26 (s343) and its
code removed 2026-10-26 (s344, Dependabot cleanup) — recover it from git history (removed in `c9899ee`)
if ever needed. Work state: `OPEN-WORK.md` · `NOTES.md` · `LOOSE-ENDS.md` · `DECISIONS.md`.

## Concept

**What it is:** The AI resources board: a private live page of tiles for usage and credits, retirements, system health and Claude Code sessions.
**Who it's for:** Shaun, from his phone and the wall displays.
**How it works:** An hourly job collects the numbers, writes them to a Notion page, and the board page reads from there.
**What it isn't:** The old standalone web app, which has been retired. It is a status board, not a control panel.
