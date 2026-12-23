# 01 · Scope

The full product spec is issue [#1](https://github.com/jambo-aayan/Loom/issues/1) (user stories 1–78). This page summarises the parts you need for planning and links to the rest.

## Goal

Trade one Trading 212 Invest/Stocks ISA systematically. Strategies propose trades; each trade is sized and checked by the same risk layer; by default a human approves it; it is executed through T212. The owner can always see what is happening to the money and why, and whether each strategy, and his own approve/reject judgment, is adding value. (Problem statement and solution in #1.)

## Users and roles

| Role | Who | What they do | Source |
|---|---|---|---|
| Owner / operator | Aayan (single user) | Approves or rejects `Signal`s, mostly on a phone; flips the kill switch and gates; promotes strategies to live by hand | #1; ADR-0004; ADR-0012 |
| Scheduler | Cloud Scheduler → Cloud Run Jobs | Runs the trading pass, screening, research and reconciliation | ADR-0002; `docs/deployment.md` |
| Developer agents | Claude Code sessions | Build tickets from issues on `jambo-aayan/Loom` | `CLAUDE.md`; `docs/agents/` |

There are no other users. Multi-tenancy is out of scope (ADR-0004).

## In and out

| Area | In v1 | Out of v1 (parked in `BACKLOG.md` or #1 "Out of Scope") |
|---|---|---|
| Strategies | The roster in ADR-0009. **Open: Q11**, because both unmerged branches replace it | A sixth strategy; RL or auto-tuning; an LLM-driven `Strategy`; an event-driven strategy |
| Approval | Manual by default, auto opt-in per strategy (ADR-0005); auto-trading gate | Auto-promotion from demo to live |
| Environments | Demo and live side by side (ADR-0007); live trading gate | — |
| Attribution | Software `Book`s plus a `Manual` Book (ADR-0010) | Mirroring Books as T212 Pies |
| Evaluation | Full signal log, counterfactuals, config versions, metrics, drill-down (ADR-0011) | — |
| Backtesting | Same strategy code; draft-config backtest and diff | No-code parameter tuning UI |
| Insights | Screening, research tier, ask, position commentary; advisory only (ADR-0009, -0013, -0016) | — |
| Mobile & notifications | PWA, Web Push, email action links (ADR-0012) | Native apps; guaranteed inline actions on iOS; Telegram |
| Exits | ADR-0018's exit layer, arriving with the `vonwqj` merge (Q1, 2026-12-01). When `demo` switches to live enforcement: Q10 | — |
| Auth | ADR-0017 (shared secret via the Vercel proxy) plus a site password login. Agreed 2026-12-01 (Q6); ADR-0004's single user still stands | Per-user auth and billing |
| Data | Twelve Data primary, yfinance supplement (ADR-0008) | FMP fallback |
| Testing | Backend pytest; OpenAPI contract to the frontend | Playwright E2E (BACKLOG) |
| Onboarding | Env-configured keys (ADR-0004) | Landing and onboarding UI |

## Assumptions (taken from the sources; none has been re-checked)

- A1. Only demo has been traded so far (ADR-0014 "Phase 1's demo-only operation"; the #1 audit cites "real Demo positions"). **Confirmed by the owner 2026-12-01 (Q4): no live key is set.**
- A2. T212 live supports market orders only, its order endpoints are not idempotent, and rate limits are per account (#1 problem statement; ADR-0006, ADR-0014).
- A3. The universe on `main` is a handful of LSE ETFs in Yahoo format (`cli/main.py`). Growing it is discussed on `vonwqj` and `v4` (Q11).
- A4. Free tiers (Twelve Data, Gemini) are enough at single-user volume (ADR-0008, ADR-0016).

## What "done" means for v1

The acceptance criteria written in issue #1 and its sub-issues are the measurable definition. Restated as a checklist (each item links to where it is defined):

- [ ] Every sub-issue of #1 is closed against its own acceptance criteria. Still open: #29, #33, #34, #35, #39, #40, #43–#48. See [04](04-features.md).
- [ ] No open real-money risk in [00](00-index.md#first-anything-that-could-affect-real-money) without an Agreed decision on how it is handled.
- [ ] A strategy is enabled for live only after a manual review of its demo track record (CONTEXT.md, `Strategy`).

**Open:** the bar a strategy must clear to go live has not been agreed on `main` (Q19). The `v4` branch proposes one (a promotion gate per strategy in `LAUNCH-TIMELINE.md`).
