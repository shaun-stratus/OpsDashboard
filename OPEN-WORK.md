---
project: OpsDashboard
lane: ops-dash
template: v3
kind: project
state: warm
revisit: 2026-12-08
health: green
plugin: none
walked: s426 (2026-11-17)
last_session: s498 (2026-12-04)
---
Where it stands: **LIVE — the AI resources board** (built s339, fixed + refined s343): private page https://claude.ai/artifact/QRqdycfrDskhw9X4zBtZvr, pinned in Shaun's claude.ai sidebar (phone), plus the Acer LEFT-monitor kiosk; hourly job `scripts/ai_dashboard/` in the Ops repo (LaunchAgent `com.stratus.ai-dashboard`) → Notion page "AI dashboard data" → the page. Four tiles: usage + credits · retirements · system health · Claude Code sessions. **Shaun's KPI ideas / tweaks land in `NOTES.md` § Board ideas (KPI wishlist)** — the one place. The old Next.js app (`ops.stratus-holdings.com`) was **retired 2026-10-26 (s343)**: Vercel project deleted, DNS record removed, and the Next.js code deleted s344 (`projects/OpsDashboard/app/` no longer exists); a one-line build history stays below. **s347 (10-28):** the Acer kiosk copy now opens a tile on click (all rows, closes on click / Esc / 90 s); the three Acer wall displays restart nightly at 04:47 (`scripts/acer-wallboards/`).

## Live documents
Names from `SysRef/registries/document-names.yaml` (s449).

| Job | File | You might call it |
|---|---|---|
| work list | `OPEN-WORK.md` (this file) | the work list, next up |
| map: AI resources board | `artifact/ai-dashboard.html` | the AI resources board, the dashboard |
| report: attention-cue decision memo | `2026-11-25-attention-cue-memo.md` | the attention cue memo, the dashboard memo |
| report: telemetry lanes plan | `2026-11-25-telemetry-lanes-plan.md` | the monitoring plan, the credits poll plan |

## Next up
0. **Notion Dashboard (s363):** spec approved s369; **build plan written 2026-12-01 (14 tasks, 10 open questions at its foot) → `docs/superpowers/plans/2026-12-01-notion-dashboard.md`; GO (Shaun s491): build starts right after the rung 18 bookend sitting, sources adjusted to the board shape decided there; the plan's Open Questions (none block starting) get walked at build time** → spec `docs/superpowers/specs/2026-11-01-notion-dashboard-design.md`
1. Usage tile: reads the status line's rate-limit snapshot + credit ledger (`scripts/ai_dashboard/usage.py`); server-side usage reads DROPPED (container walk D2, s497: snapshot + credits poll enough, CodeBurn covers the rest)
2. #4 Command Centre slice: **APPROVED SHAPE (Shaun s497): CodeBurn feeds the board + build only the gaps (tool delays, edit acceptance, session outcomes) for a complete picture**; held to the 12-08 revisit; CC vets CodeBurn first (safety/install, no build) · outside check = Duet T187 (s497, `docs/drafts/2026-12-04-duet-batch-t186-t191.md`) · Duet T200 (s497): does Claude Code's own telemetry (OpenTelemetry) already cover the gaps (tool latency, edit acceptance, session outcomes)? (`docs/drafts/2026-12-04-duet-batch-t192-t202.md`) **Duet T187 (s498):** CodeBurn still v0.9.28 (npm re-checked), CLI has no telemetry, daily price download (off via CODEBURN_PRICING_SNAPSHOT_ONLY=1), no install scripts; avoid apps (telemetry on), "quota" (reads Claude Code login), "share" (0.0.0.0), "optimize" (edits config); none of the 4 missing metrics added. New: at the 12-08 revisit Shaun approves the install; if so run only the CLI with CODEBURN_PRICING_SNAPSHOT_ONLY=1 and CODEBURN_FX_NO_FETCH=1, pin 0.9.28, never quota/share/optimize --fix, log the install in the registry same commit → `docs/research-results/2026-12-04-duet-batch-t186-t202.md` § T187 **Duet T200 (s498):** built-in OTel covers tool latency (tool_result.duration_ms) and edit accept/reject (code_edit_tool.decision); session outcomes are the only gap to build; local-only via a collector on 127.0.0.1:4318 writing JSON, off until CLAUDE_CODE_ENABLE_TELEMETRY=1. New: shrink the build scope to session outcomes; first step = a 1-day local OTel collector trial, registered via trials.py add; do NOT set CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC (can break Remote Control) → `docs/research-results/2026-12-04-duet-batch-t186-t202.md` § T200
3. #3 Attention line (#3a): approved + queued, start when Shaun says go
4. **#3b Reservoir rows, then #3c Projects tile** — ⏸ approved + queued (Shaun 2026-11-25), start only when he says go (~1 session together), after #3a → `2026-11-25-attention-cue-memo.md` § 5–6

## Recently done
- #8 Credits morning poll built + merged: `scripts/credit_poll.py` polls Firecrawl, OpenRouter, Tavily, context.dev at morning-prep Leg 1h → `SysRef/state/credit-poll.jsonl`; Sync Up 💳 line only when a pool runs out within 7 days before it refills; Usage-tile balance rows; Anthropic + OpenAI stay on the Monday credits nag (no balance API); open F3 (Tavily reset assumed the 1st) stays in row #8 (s463 build, s465 review fixes + merge, ops `fece76401`)
- s490: Notion dashboard build plan written (14 tasks, 10 open questions) (s490)
- CodeBurn slice held to the 12-08 revisit (Shaun) (s485)
- Attention-cue memo + telemetry plan; Shaun yes to all four leans; builds queued, not started (s462)
- #3 + #5 decisions made (Shaun 2026-11-25, yes to all four leans); builds queued as #3a–#3c and #8, not started (s461)
- Row #1 closed: app retired s343, code deleted s344; ideas combed into NOTES § Board ideas (s444 audit; closed s343)
- Walked onto template v3; Active → Warm, revisit 2026-12-08: write the Notion Dashboard plan or drop it (s426)

## Build status (historical)

The Next.js app (Next.js 14 on Vercel, `ops.stratus-holdings.com`; Phase 1 shipped 2026-04-04, paused 2026-09-24) was **retired s343 (2026-10-26): Vercel project and DNS deleted, code deleted s344** — nothing to restart. Its "Known issues" and restart recipe are void; the live surface is the AI resources board above.

## Work table

| # | Item | Size | Status / next step | Detail |
|---|---|---|---|---|
| 1 | Ops Dashboard Phase 2+ (Tier 2/3/4) — restart or not | ✅ | **Closed s343: app retired (Vercel project + DNS deleted), `app/` code deleted s344; ideas combed into NOTES § Board ideas.** Restart recipe dropped (nothing left to restart; in git history). | specs `docs/superpowers/specs/2026-04-03-ops-dashboard-design.md` + `…/2026-04-16-ops-dashboard-phase-2-design.md` · access paths ch.22 (its `docs/deployment.md` (gone) went with the app, s344) |
| 2 | 📊 Live-data dashboard at a stable Artifact URL | ✅ | **Superseded by the AI resources board (s339/s343)** — `scripts/ai_dashboard/` + `artifact/ai-dashboard.html`, hourly publish; system health, drift, TLD size live at a pinned private URL. | `SysRef/procedures/task-dashboard-procedure.md` · CAPABILITIES Artifacts + Dashboards rows |
| 3 | 📺 System-health dashboard on the Acer screens | ◐ | **Kiosk shipped (s339/s347: Acer LEFT monitor; Infra tile + "needs you" banner shipped s344, row 7).** Decisions closed s461 (DECISIONS 2026-11-25): the static kiosk page + the artifact from one payload; the TLD tune-up stays separate (the board reads its rows); the cue lights on `watch` too. **Queued, approved, not started (Shaun 2026-11-25; start only when he says go, ~½ session for #3a): #3a is a small rules score over the System health tile's rows, a "Most attention" line + tile highlight, lighting on `watch` items not just `act`** (memo § 4): #3a attention line → #3b reservoir rows → #3c Projects tile (Next up). Later: a doc-size history line (`instruction-load-trend.jsonl` has 1 line, from July); the reaching-outside-working-memory count last (no hook or log exists yet). | `2026-11-25-attention-cue-memo.md` · `projects/system/ProcessDoctrineHealth/2026-10-11-system-health-dashboard.md` | `projects/system/ProcessDoctrineHealth/2026-10-11-system-health-dashboard.md` (moved s321) |
| 4 | Command Centre — local CC-observability slice | ◐ | **CodeBurn check DONE (Codex x6a, 2026-11-23, `docs/research-results/2026-11-23-codex-batch-2/x6a.md`): it covers tokens/cost/cache-hit/sessions, tool + MCP frequency, retries and one-shot edits (free, MIT, v0.9.28 2026-11-08); it does NOT cover MCP per-tool p95, tool latency, edit acceptance or session outcomes. Next: feed CodeBurn's JSON into the board and build only those gaps (OTel gives tool durations + edit decisions; outcomes need separate analysis).** _(Duet T187/T200, s498: see Next up #2 — outcomes are the only gap to build; CLI-only, pinned CodeBurn.)_ Pre-decided slicing (06-05): STEAL the observability core (JSONL + Claude Code's native OpenTelemetry → MCP per-tool p95, cache-hit rate, session outcomes, tool latency, edit acceptance — a continuous `/insights`); SKIP the Mission Control dispatcher (a second task system) and the Telegram bridge. OTel ruling: adopt for native emitters only, not a universal bus. Next: check whether CodeBurn (trial s299) already covers the continuous-`/insights` slice; if yes, drop or shrink to the gaps. Unpark: Shaun calls the dashboard discussion, after that check. | `docs/archive/research-results/2026-06-05-command-centre-dashboard-prompt-THIRD-PARTY.md` · Graphite recon `docs/research-results/2026-06-06-graphite-metrics-recon.md` |
| 5 | Ops telemetry lanes (Phase 3) | 🏔 | Platform/vendor telemetry, distinct from the audit's own `health-trend.jsonl`: Supabase platform health depth (disk I/O, sizes, latency p50/p95, log errors) · API balance / credit / usage vs tier limits (partial: `SysRef/state/credit-balances-ledger.md`; an API-balance morning-prep poll is planned) · un-inventoried surfaces (Worker invocations, Actions minutes, Tailscale, AgentMail volume; n8n, tunnel, brew/npm and gitleaks turned out to be covered already, s461). **Stays PARKED (Shaun 2026-11-25)**, except the credits poll, split off as #8. Trigger: 3+ sessions in a row where Shaun had to check N surfaces to answer X (the render surface is now the AI resources board). | `2026-11-25-telemetry-lanes-plan.md` |
| 6 | Dependency Lifecycle Console (DLC) — a thin read-only view | ◐ | Re-scoped 06-09: NOT a cadence engine (morning-prep + the health audit already poll). A view over the running cadences mapping APIs / tokens / SDKs / models → what depends on each, so blast radius is known up front ("model X deprecates in 30 d → migration arc"). Open: dependency-map storage (Supabase vs a `SysRef/registries/` markdown file) · presentation (a panel on #1/#2). Promote on bandwidth or a dependency incident. | `docs/research-results/2026-06-07-recurring-checks-dossier-reconciliation.md` §5 |
| 8 | 💳 Credits morning poll (split from #5, s461) | ✅ | **Built + merged s465** (ops `fece76401`; Opus review F1 tile-stale + F2 redirect fixed). Warn rule: runs out within 7 days before it refills. Tavily reset assumed the 1st (F3, free plan OK). | `2026-11-25-telemetry-lanes-plan.md` § 3 Lane A |
| 7 | Board build batch ① — Infra tile (C1 + C5 jobs + C6 n8n + tunnel) + the "needs you" banner (C2) | ✅ | **CLOSED s420 (2026-11-16, evidence check): shipped s344 (2026-10-27, archive)** Brief `docs/superpowers/plans/2026-10-26-ai-board-batch1-infra-banner.md` (Ops repo), queue row § Background Candidates; then batches ②–⑤ in NOTES § Board ideas (carry-over walk done s343). Dependabot backlog + Next.js code removal done s344, `c9899ee`. | NOTES § Board ideas |
