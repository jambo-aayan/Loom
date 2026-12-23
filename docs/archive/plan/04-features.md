# 04 · Features

Each feature is one row. Status comes from the code on `main` and the #1 sub-issue audit (2026-09-15). The issue-tracker status is shown where it disagrees with the code.

**Statuses:**

- **Done:** meets its issue's criteria.
- **Built, issue open:** the code and tests exist, but the issue hasn't been checked against its criteria (Q16).
- **Partial:** some criteria are met.
- **On branch:** built only on an unmerged branch (Q1).
- **Broken:** built but defective.
- **Proposed:** not built.

**Release:** v1 means issue #1's scope; "Later" means `BACKLOG.md`; "?" means not decided.

**Owner:** Aayan for every row. It's a solo project.

## Core money path

| ID | Feature | Release | Status | Done means | Ref |
|---|---|---|---|---|---|
| F01 | Trading pass entrypoint, demo and live | v1 | Done | #25 criteria; a demo pass produces real pending signals | #25, ADR-0002 |
| F02 | Approve / reject with a note | v1 | Done | #25, #27 criteria | #25 |
| F03 | Risk and sizing layer | v1 | **Broken** (R5) | Caps computed across the whole `Environment` at live prices (ADR-0010). Basis is open (Q8) | ADR-0010, Q8 |
| F04 | Order submission with idempotency | v1 | **Broken** (R2, R3); fix agreed 2026-12-01 | Per the ADR-0014 amendment: `Order` row before the call; `unknown` never re-sent; resolved by T212 id, or by hand if there is no id. Proven by 05 T4/T5 | ADR-0014 |
| F05 | Kill switch (database, checked before every order) | v1 | Done (backend); UI is demo only (R7) | #29: the toggle blocks the next order in either env | #29, Q12 |
| F06 | Live trading gate and auto-trading gate | v1 | Done | CONTEXT.md definitions | CONTEXT.md |
| F07 | Daily loss limit that auto-engages the kill switch | v1 | **Broken** (R6) | Uses live value; a bad snapshot can be recovered without database surgery | BACKLOG, Q9 |
| F08 | Exit enforcement (exit pass, trailing stop, dry run, notify on exit) | v1 | **On branch** `vonwqj` (#50–#59 closed, not merged) | #49 criteria | #49, Q10 |
| F09 | Remove strategies' own target/stop checks | v1? | Proposed. Deliberately not started | #60 criteria, after live enforcement is on | #60 |
| F10 | API authentication | v1 | **On branch** `vonwqj` (ADR-0017); site login not built. Agreed 2026-12-01 | Unauthenticated write calls through either the Cloud Run URL or the Vercel URL are rejected (05 T6) | R1, Q6 |
| F11 | Signal expiry; a pass doesn't re-propose a still-pending signal | v1 | Done. Exit signals still expire on `main` (#52 is on the branch) | — | #52 |

## Strategies

| ID | Feature | Release | Status | Done means | Ref |
|---|---|---|---|---|---|
| F20 | Strategy interface and shared contract tests | v1 | Done | — | #23 |
| F21 | Low-Vol Compounder | v1 | Done (by #24/#25). Superseded by ADR-0021/0025 on `vonwqj` and retired on `v4` (Q11) | #24, #25 | ADR-0009 |
| F22 | Volatility Harvester, with always-manual add-on | v1 | Done | #32 | #32 |
| F23 | Trend Follower | v1 | Partial: reverse crossover can't fire (needs 201 bars, gets ~145); no trailing stop | #33 | #33, #50 |
| F24 | Volatility Breakout | v1 | Partial: no trailing stop | #34 | #34 |
| F25 | Value/Quality Dip-Buyer, with fundamentals | v1 | Partial: can't produce a signal on the current universe | #35 | #35 |
| F26 | Confidence calibration from backtest buckets | v1 | Done | #36 | ADR-0009 |
| F27 | Config versions: draft → backtest → diff → promote | v1 | Done. Numbering is broken on Postgres (#61, fixed on branch only) | #28, #31, #61 | ADR-0011 |
| F28 | Signal volume limits | Later | Proposed | — | BACKLOG, Q24 |

## Evaluation and backtest

| ID | Feature | Release | Status | Done means | Ref |
|---|---|---|---|---|---|
| F30 | Backtest engine and CLI | v1 | Done. Fills at signal close overstate the edge (Q21) | #24 | #24 |
| F31 | Counterfactual outcomes on rejected or expired signals | v1 | Done | #27 | ADR-0011 |
| F32 | Metrics and benchmark overlay | v1 | Done | #37 | #37 |
| F33 | Correlation and instrument/sector drill-down | v1 | Done | #38 | #38 |
| F34 | Booked trade on History (FIFO) | v1 | Done | ADR-0015 | ADR-0015 |
| F35 | Per-Book P&L on Overview/Performance | v1 | Built, issue open | #46 criteria (Playwright with 2+ Books) | #46 |

## Portfolio and Insights

| ID | Feature | Release | Status | Done means | Ref |
|---|---|---|---|---|---|
| F40 | `Manual` Book reconciliation (`loom reconcile`) | v1 | Built, issue open | #43 | #43 |
| F41 | Insight screening | v1 | Done (on Gemini) | #30 | ADR-0016 |
| F42 | Position commentary on any Book | v1 | Built, issue open | #44 | #44 |
| F43 | Ask about a stock or topic | v1 | Built, issue open | #45 | #45 |
| F44 | Research tier (Gemini auto, Sonnet paid with confirm) | v1 | Built, issue open. Paid path exposed by R8 | #48 | ADR-0013 |
| F45 | Insight digest with chart-annotated trigger | v1 | Done | #42 | #42 |
| F46 | Manual trading in Loom (a `Signal` with no `Strategy`) | ? | Proposed (ADR-0022 on `vonwqj`) | — | Q1 |

## Dashboard, mobile, notifications

| ID | Feature | Release | Status | Done means | Ref |
|---|---|---|---|---|---|
| F50 | Overview and Approvals, mobile and desktop | v1 | Done | #26 | #26 |
| F51 | History, Strategies, Strategy detail, Backtest, Insights, Performance, Settings pages | v1 | Done as a functional scaffold; doesn't match the prototype | — | `design/HANDOVER.md` |
| F52 | Settings: risk limits shown and configurable | v1 | Proposed | #29, first criterion | Q23 |
| F53 | Mobile pass on five pages | v1 | Partial | #47 (375px Playwright) | #47 |
| F54 | Installable PWA | v1 | Done | — | ADR-0012 |
| F55 | Web Push approve/reject on Android | v1 | Partial (not checked on a device; no VAPID secrets in `setup.sh`) | #39 | Q15 |
| F56 | iOS deep-link fallback | v1 | Partial (needs a device) | #40 | ADR-0012 |
| F57 | Email with signed action links | v1 | Done in code. Real SMTP delivery not confirmed | #41 | Q15 |
| F58 | Build SHA in `/health` and the footer | ? | On branch `v4` | — | Q1 |

## Later (from `BACKLOG.md`, not scoped)

No-code parameter tuning; RL / auto-tuning; auto-promotion to live; a sixth strategy; Pies mirroring; an LLM-driven strategy; an event-driven strategy; multi-tenancy; Landing/Onboarding UI; Telegram; FMP fallback; Playwright E2E; risk-aware sizing (Q8).
