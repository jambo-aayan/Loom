# 06 · Open questions and decisions

Question IDs are never reused. When a question is answered, it moves to the decision log with a date and a link to the ADR or document it landed in.

## Open questions

Owner is Aayan for every question (solo project). The ones that block real-money safety come first.

| ID | Question | Why it matters | Blocks | Status |
|---|---|---|---|---|
| Q3 | When `v4` is reconciled (after `vonwqj`, per Q1), which of its decisions D1–D33 become ADRs, and what happens to its `docs/plan/` files (01-current-state … 09, LAUNCH-TIMELINE) next to this set? | Two plan sets in one folder breaks "one home per fact"; some D-decisions contradict `vonwqj` ADRs | Merging `v4`; P? | Open (re-scoped 2026-12-01) |
| Q5 | What's actually deployed? `v4` says both services served `76770a6` on 2026-09-22. Was any `vonwqj` code ever deployed (e.g. by hand), and are the dry-run exit tables in the Neon schema? Does the deploy run Alembic migrations, or will the `vonwqj` merge need a manual migration? | The `vonwqj` merge adds tables | `vonwqj` merge | Open |
| Q10 | Adopt #49 / ADR-0018 exit enforcement as built on `vonwqj`? When does `demo` switch from dry run to live enforcement? | R4: stops and targets need a human click on `main` | P6, #60, 05 S3 | Open |
| Q8 | What should sizing be based on: cash, account value, or a fixed Loom budget? Should exposure be per Book or per Environment? Should prices be live or the `reference_price`? (ADR-0020 on `vonwqj` and the `v4` sizing docs answer this differently.) | R5: caps are miscomputed today | 05 S4; any live use | Open |
| Q9 | Daily loss: value positions at live price instead of cost? How should a bad first snapshot be recovered? (BACKLOG has options.) | R6: false trips, or blind to real losses | 05 S4 | Open |
| Q12 | Should the Settings kill switch cover `live`, or be replaced by Pause/Halt (D33 on `v4`)? | R7: no one-tap live halt in the UI | Live use | Open |
| Q13 | Should passes and approvals be blocked outside exchange hours? (`v4` T0.3 adds calendars.) | Market orders queued overnight feed R3 | 05 scope | Open |
| Q19 | What must a strategy show before it's set to `live-enabled`, and what must be true of the system before a live key goes in at all (R1–R8 fixed)? `v4` proposes a per-strategy promotion gate; nothing is agreed on `main`. | No exit criterion for demo | Putting in a live key; first live trade | Open |
| Q11 | What is the v1 strategy roster: ADR-0009's five, `vonwqj`'s ADR-0023/0025 (segments; Steady Dip retired; Deep Dip blocked on execution timing), or `v4`'s four (retire Compounder, Harvester and Trend Follower; rework Dip-Buyer)? | Decides whether #33–#35 are worth finishing | P2 close-out | Open |
| Q20 | Twelve Data's free tier doesn't cover LSE, so production LSE bars come from yfinance. Amend ADR-0008 (the `v4` D25 makes Yahoo primary for LSE)? | Production depends on a source ADR-0008 says not to rely on | Data reliability | Open |
| Q21 | Fix the backtest fills (signal close → next open), or hide the backtest (`v4` D4)? | Calibrated confidence and promotion decisions rely on backtest numbers | Q19 | Open |
| Q14 | Which schedule is intended? Trade-pass was changed by hand to every 30 minutes; `setup.sh` says 08:00 UTC, with no time zone. Should the live jobs be captured as code? | Infra drift; summer-time shift against LSE hours | Ops | Open |
| Q15 | Should real email (SMTP) and Web Push (VAPID) be configured? `setup.sh` has no secrets for them, so senders default to fakes. | Notifications, including kill-switch alerts, may never arrive | #39–#41 close-out; 05 measures | Open |
| Q22 | Is Loom meant to stay on Gemini only (no Anthropic key, ADR-0016), with the paid Sonnet tier unused? | Paid tier (F44) is dead code without it | #48 close-out | Open |
| Q27 | The T212 client logs every request and response body, including order payloads. Keep that, trim it, or turn it off before a live key goes in? | Logs could hold account and order details | Live use | Open (raised 2026-12-01) |
| Q16 | #43, #44, #45, #46 and #48 have code and tests on `main` but are open. Check each against its criteria and close or re-scope it. | The tracker understates progress (the 2026-09-15 audit didn't cover these) | Accurate 04 | Open |
| Q23 | Should risk limits be shown and editable in Settings? Are per-strategy limits wanted? (#29's first criterion; there's no schema for per-strategy limits.) | #29 can't close | P1 close-out | Open |
| Q17 | Record hosting (Vercel, Neon, Cloud Run) as an ADR, and remove the stale "Deployment target not yet decided" entry in `BACKLOG.md`? | Contradictory sources | — | Open |
| Q18 | `CLAUDE.md` names `jambo-aayan/trader_bot_t212` as the tracker; `docs/agents/issue-tracker.md` says it was renamed to `jambo-aayan/Loom`. Update `CLAUDE.md`? | Agents may file issues in the wrong place | — | Open |
| Q24 | Signal volume limits: per strategy, per instrument, or a cooldown? (BACKLOG) | Approvals could flood once the universe grows | Universe growth | Open |
| Q25 | Aayan's forgotten "one more thing" (BACKLOG, Open loops). | Could change the spec | — | Open |
| Q26 | What's the term for a strategy's target universe? (CONTEXT.md, "Open / not yet resolved") | Glossary gap | — | Open |

## What waits on what

```mermaid
flowchart LR
  SEC["Secrets: LOOM_API_KEY + login password<br/>(Secret Manager + Vercel)"] --> MRG["Merge vonwqj → main"]
  Q5["Q5 what's deployed / migrations"] --> MRG
  MRG --> S1["05 · S1 site login"]
  MRG --> DRY["Exit pass in dry run"]
  DRY --> Q10["Q10 switch demo to live enforcement"]
  Q10 --> S3["05 · S3"]
  Q10 --> I60["#60"]
  S2["05 · S2 (ADR-0014 amendment)"]
  Q8["Q8 sizing basis"] --> S4["05 · S4"]
  Q9["Q9 daily loss"] --> S4
  MRG --> Q3["Q3 reconcile v4"]
  Q3 --> Q11["Q11 roster"]
  Q11 --> P2["Close P2 (#33–#35)"]
  Q21["Q21 backtest fills"] --> Q19["Q19 promotion bar / live key"]
  S1 & S2 & S3 & S4 --> SAFE["Safe demo day (05)"]
  SAFE --> Q19
  Q12["Q12 live halt"] --> LIVE["First live trade"]
  Q27["Q27 order logging"] --> LIVE
  Q19 --> LIVE
```

## Decision log

These are the decisions on `main`. Each row gives the question in one line and links the ADR; the ADR holds the answer and the reasoning. Dates are when the ADR was added on `main`.

| ID | Question | Answer | Date | Landed in |
|---|---|---|---|---|
| ADR-0001 | Which stack? | [ADR-0001](../../adr/0001-tech-stack.md) | 2026-09-07 | 03 |
| ADR-0002 | Daemon or scheduled passes? | [ADR-0002](../../adr/0002-scheduled-single-pass-runtime.md) | 2026-09-07 | 03 |
| ADR-0003 | What does Loom store versus fetch from T212? | [ADR-0003](../../adr/0003-own-audit-trail-plus-live-t212-as-ground-truth.md) | 2026-09-07 | 03 |
| ADR-0004 | Single user or multi-tenant? | [ADR-0004](../../adr/0004-single-user-v1-with-multi-tenancy-seams.md) | 2026-09-07 | 01, 03 (challenged: Q6) |
| ADR-0005 | Default approval mode? | [ADR-0005](../../adr/0005-manual-approval-by-default.md) | 2026-09-07 | 01, 03 |
| ADR-0006 | Community SDK or own T212 client? | [ADR-0006](../../adr/0006-custom-trading212-client.md) | 2026-09-07 | 03 |
| ADR-0007 | Demo/live as phases or in parallel? | [ADR-0007](../../adr/0007-demo-and-live-as-parallel-environments.md) | 2026-09-07 | 01, 03 |
| ADR-0008 | Market-data provider? | [ADR-0008](../../adr/0008-twelve-data-for-market-data.md) | 2026-09-07 | 03 (challenged: Q20) |
| ADR-0009 | Strategy roster, confidence, Insight tiers? | [ADR-0009](../../adr/0009-v1-strategy-roster.md) | 2026-09-07 | 01, 04 (challenged: Q11) |
| ADR-0010 | How to attribute P&L per strategy? | [ADR-0010](../../adr/0010-portfolio-attribution-books.md) | 2026-09-07 | 03, 04 (code drift: Q8) |
| ADR-0011 | What gets logged and evaluated? | [ADR-0011](../../adr/0011-evaluation-and-logging.md) | 2026-09-07 | 04 |
| ADR-0012 | How does mobile and notification work? | [ADR-0012](../../adr/0012-mobile-and-notifications.md) | 2026-09-07 | 04 |
| ADR-0013 | Which providers for the research tier? | [ADR-0013](../../adr/0013-dual-provider-insight-research.md) | 2026-09-07 | 04 |
| ADR-0014 | How are duplicate orders prevented? | [ADR-0014](../../adr/0014-t212-order-idempotency.md) | 2026-09-07 | 03 (code drift: Q7) |
| ADR-0015 | How is realised P&L surfaced? | [ADR-0015](../../adr/0015-live-trade-ledger.md) | 2026-09-07 | 04 |
| ADR-0016 | What if there's no Anthropic key? | [ADR-0016](../../adr/0016-screening-and-ask-fall-back-to-gemini.md) | 2026-09-09 | 03, 04 |
| — | Where is it hosted? | [`docs/deployment.md`](../../deployment.md) (not an ADR; Q17) | in use | 03 |

### Answered in review

| ID | Question | Answer | Date | Landed in |
|---|---|---|---|---|
| Q4 | Can Loom reach the live T212 account? | No. No live key is set (owner's statement, not re-checked). R1–R8 hit demo only, and each must be fixed before a live key goes in (Q19). | 2026-12-01 | 00 |
| Q6 | How should the API be closed? | ADR-0017 from `vonwqj` (server-side key, Vercel proxy, fails closed, CORS narrowed) **plus** a password login on the Vercel site: an httpOnly same-origin session cookie, checked before the proxy forwards. Why: as built, the proxy adds the key to any request that reaches it, so ADR-0017 alone moves the open door from the Cloud Run URL to the Vercel URL. Same-origin also removes the cross-site cookie problem ADR-0017 had with option 3. ADR-0017's text gets an amendment when `vonwqj` merges. | 2026-12-01 | 00 R1, 03, 04 F10, 05 S1 |
| Q7 | How is an order with an unknown outcome recorded? | Write the `Order` row first; never re-send; record `unknown`; resolve by T212 order id when there is one, otherwise flag it to the owner. | 2026-12-01 | [ADR-0014 amendment](../../adr/0014-t212-order-idempotency.md#amendment-2026-12-01-record-the-order-before-sending-it), 05 S2 |
| Q1 | Which line of work is canonical? | Merge `vonwqj` into `main` first, since it holds the safety code and tests. Then reconcile `v4`: bring its code across and fold in the decisions that still hold as ADRs (Q3). | 2026-12-01 | 00, 02 |
| Q2 | Who keeps ADR-0017? | `vonwqj`'s "API authentication" keeps it. `v4`'s "data sources by market" gets the next free number when `v4` is reconciled. Follows from Q1. | 2026-12-01 | Q3 |

### Decisions recorded only on unmerged branches

These are **not** on `main` yet. Q1 (2026-12-01) decided that `vonwqj`'s ADRs come over first; they count as decisions on `main` once merged. `v4`'s decisions stay open under Q3. Links point at the branch.

- `vonwqj`: [ADR-0017 API authentication](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0017-api-authentication.md), [ADR-0018 exit enforcement](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0018-exit-enforcement.md), [ADR-0019 costs and volatility-scaled exits](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0019-trading-costs-and-volatility-scaled-exits.md), [ADR-0020 sizing, capital budget, co-holding](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0020-position-sizing-capital-budget-and-co-holding.md), ADR-0021 (superseded), [ADR-0022 manual trading](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0022-manual-trading.md), [ADR-0023 strategy segments](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0023-strategy-structure-segments-and-shared-implementations.md), ADR-0024 (superseded), [ADR-0025 reversion measured](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0025-reversion-measured-steady-dip-retired.md). Also the audits in `docs/*-audit.md` and `docs/strategy-and-universe-gap-analysis.md` on that branch.
- `v4`: [decisions D1–D33](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/plan/02-decisions.md), [ADR-0017 data sources by market](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/adr/0017-data-sources-by-market.md), [launch timeline](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/plan/LAUNCH-TIMELINE.md).
