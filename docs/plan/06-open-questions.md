# 06 · Open questions and decisions

Question IDs are never reused. When a question is answered, it moves to the decision log with a date and a link to the ADR or document it landed in.

## Open questions

Owner is Aayan for every question (solo project). The ones that block real-money safety come first.

| ID | Question | Why it matters | Blocks | Status |
|---|---|---|---|---|
| Q4 | Is `loom-t212-live-api-key` filled in Secret Manager, and is the live trading gate on in production? Has a live order ever been placed? | Decides whether R1–R8 are demo bugs or live money risks today | Priority of everything in [00](00-index.md) | Open |
| Q6 | How should the API be closed? Adopt ADR-0017 from `vonwqj` (shared secret held server-side), or something else? Should the Cloud Run service be locked down before then? Also: should the T212 client keep logging full order payloads? | R1: anyone can turn on live trading or approve trades. R8: paid LLM spend | 05 S1; any live use | Open |
| Q7 | How should an order with an unknown outcome be recorded? ADR-0014 assumes a stuck `submitted` row, but the code writes nothing before the HTTP call and reverts to `pending` (R2). It also records `NEW` and partial fills as `failed` (R3). | Duplicate real orders; holdings untracked or filed under the wrong Book | 05 S2; ADR-0014 needs amending | Open |
| Q1 | Which line of work is canonical: `main`; `claude/loom-trading-strategy-logic-vonwqj` (exit enforcement, auth, ADRs 0017–0025, strategy research); or `claude/loom-v4-design-setup-oeyo7h` (rebuild plan D1–D33, calendars, symbol mapping)? `v4` was written without `vonwqj`'s work, and the two contradict each other (e.g. `v4` says exit enforcement is missing). | Issues #50–#59 and #61 are closed but their code isn't on `main` or deployed | P6 and everything after; 05 S3 | Open |
| Q2 | ADR-0017 is "API authentication" on `vonwqj` and "data sources by market" on `v4`. Which keeps the number? | Merging either branch breaks the other's ADR links | Merging either branch | Open |
| Q3 | Does this `docs/plan/` set (00–06) replace the `v4` branch's `docs/plan/` (01-current-state … 09, LAUNCH-TIMELINE), merge with it, or give way to it? | Two plan sets in one folder breaks "one home per fact" | Merging `v4` | Open |
| Q5 | What's actually deployed? `v4` says both services served `76770a6` on 2026-09-22. Was any `vonwqj` code ever deployed (e.g. by hand), and are the dry-run exit tables in the Neon schema? | Can't trust "where it stands" without it | 05 setup | Open |
| Q10 | Adopt #49 / ADR-0018 exit enforcement as built on `vonwqj`? When does `demo` switch from dry run to live enforcement? | R4: stops and targets need a human click on `main` | P6, #60, 05 S3 | Open |
| Q8 | What should sizing be based on: cash, account value, or a fixed Loom budget? Should exposure be per Book or per Environment? Should prices be live or the `reference_price`? (ADR-0020 on `vonwqj` and the `v4` sizing docs answer this differently.) | R5: caps are miscomputed today | 05 S4; any live use | Open |
| Q9 | Daily loss: value positions at live price instead of cost? How should a bad first snapshot be recovered? (BACKLOG has options.) | R6: false trips, or blind to real losses | 05 S4 | Open |
| Q12 | Should the Settings kill switch cover `live`, or be replaced by Pause/Halt (D33 on `v4`)? | R7: no one-tap live halt in the UI | Live use | Open |
| Q13 | Should passes and approvals be blocked outside exchange hours? (`v4` T0.3 adds calendars.) | Market orders queued overnight feed R3 | 05 scope | Open |
| Q19 | What must a strategy show before it's set to `live-enabled`? `v4` proposes a per-strategy promotion gate; nothing is agreed on `main`. | No exit criterion for demo | First live trade | Open |
| Q11 | What is the v1 strategy roster: ADR-0009's five, `vonwqj`'s ADR-0023/0025 (segments; Steady Dip retired; Deep Dip blocked on execution timing), or `v4`'s four (retire Compounder, Harvester and Trend Follower; rework Dip-Buyer)? | Decides whether #33–#35 are worth finishing | P2 close-out | Open |
| Q20 | Twelve Data's free tier doesn't cover LSE, so production LSE bars come from yfinance. Amend ADR-0008 (the `v4` D25 makes Yahoo primary for LSE)? | Production depends on a source ADR-0008 says not to rely on | Data reliability | Open |
| Q21 | Fix the backtest fills (signal close → next open), or hide the backtest (`v4` D4)? | Calibrated confidence and promotion decisions rely on backtest numbers | Q19 | Open |
| Q14 | Which schedule is intended? Trade-pass was changed by hand to every 30 minutes; `setup.sh` says 08:00 UTC, with no time zone. Should the live jobs be captured as code? | Infra drift; summer-time shift against LSE hours | Ops | Open |
| Q15 | Should real email (SMTP) and Web Push (VAPID) be configured? `setup.sh` has no secrets for them, so senders default to fakes. | Notifications, including kill-switch alerts, may never arrive | #39–#41 close-out; 05 measures | Open |
| Q22 | Is Loom meant to stay on Gemini only (no Anthropic key, ADR-0016), with the paid Sonnet tier unused? | Paid tier (F44) is dead code without it; cost exposure with it (R8) | #48 close-out | Open |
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
  Q4["Q4 is live on?"] --> PRI["Urgency of R1–R8"]
  Q6["Q6 API auth"] --> S1["05 · S1"]
  Q7["Q7 unknown-outcome orders"] --> S2["05 · S2"]
  Q1["Q1 canonical branch"] --> Q2["Q2 ADR-0017 clash"]
  Q1 --> Q3["Q3 which docs/plan"]
  Q1 --> Q10["Q10 exit enforcement"]
  Q1 --> Q11["Q11 roster"]
  Q10 --> S3["05 · S3"]
  Q10 --> I60["#60"]
  Q8["Q8 sizing basis"] --> S4["05 · S4"]
  Q9["Q9 daily loss"] --> S4
  Q21["Q21 backtest fills"] --> Q19["Q19 promotion bar"]
  S1 & S2 & S3 & S4 --> SAFE["Safe demo day (05)"]
  SAFE --> Q19
  Q12["Q12 live halt"] --> LIVE["First live trade"]
  Q19 --> LIVE
  Q11 --> P2["Close P2 (#33–#35)"]
```

## Decision log

These are the decisions on `main`. Each row gives the question in one line and links the ADR; the ADR holds the answer and the reasoning. Dates are when the ADR was added on `main`.

| ID | Question | Answer | Date | Landed in |
|---|---|---|---|---|
| ADR-0001 | Which stack? | [ADR-0001](../adr/0001-tech-stack.md) | 2026-09-07 | 03 |
| ADR-0002 | Daemon or scheduled passes? | [ADR-0002](../adr/0002-scheduled-single-pass-runtime.md) | 2026-09-07 | 03 |
| ADR-0003 | What does Loom store versus fetch from T212? | [ADR-0003](../adr/0003-own-audit-trail-plus-live-t212-as-ground-truth.md) | 2026-09-07 | 03 |
| ADR-0004 | Single user or multi-tenant? | [ADR-0004](../adr/0004-single-user-v1-with-multi-tenancy-seams.md) | 2026-09-07 | 01, 03 (challenged: Q6) |
| ADR-0005 | Default approval mode? | [ADR-0005](../adr/0005-manual-approval-by-default.md) | 2026-09-07 | 01, 03 |
| ADR-0006 | Community SDK or own T212 client? | [ADR-0006](../adr/0006-custom-trading212-client.md) | 2026-09-07 | 03 |
| ADR-0007 | Demo/live as phases or in parallel? | [ADR-0007](../adr/0007-demo-and-live-as-parallel-environments.md) | 2026-09-07 | 01, 03 |
| ADR-0008 | Market-data provider? | [ADR-0008](../adr/0008-twelve-data-for-market-data.md) | 2026-09-07 | 03 (challenged: Q20) |
| ADR-0009 | Strategy roster, confidence, Insight tiers? | [ADR-0009](../adr/0009-v1-strategy-roster.md) | 2026-09-07 | 01, 04 (challenged: Q11) |
| ADR-0010 | How to attribute P&L per strategy? | [ADR-0010](../adr/0010-portfolio-attribution-books.md) | 2026-09-07 | 03, 04 (code drift: Q8) |
| ADR-0011 | What gets logged and evaluated? | [ADR-0011](../adr/0011-evaluation-and-logging.md) | 2026-09-07 | 04 |
| ADR-0012 | How does mobile and notification work? | [ADR-0012](../adr/0012-mobile-and-notifications.md) | 2026-09-07 | 04 |
| ADR-0013 | Which providers for the research tier? | [ADR-0013](../adr/0013-dual-provider-insight-research.md) | 2026-09-07 | 04 |
| ADR-0014 | How are duplicate orders prevented? | [ADR-0014](../adr/0014-t212-order-idempotency.md) | 2026-09-07 | 03 (code drift: Q7) |
| ADR-0015 | How is realised P&L surfaced? | [ADR-0015](../adr/0015-live-trade-ledger.md) | 2026-09-07 | 04 |
| ADR-0016 | What if there's no Anthropic key? | [ADR-0016](../adr/0016-screening-and-ask-fall-back-to-gemini.md) | 2026-09-09 | 03, 04 |
| — | Where is it hosted? | [`docs/deployment.md`](../deployment.md) (not an ADR; Q17) | in use | 03 |

No questions from this set have been closed yet. Answers from the first review go here.

### Decisions recorded only on unmerged branches

These are **not** decisions on `main`. They're listed so nothing is lost; their status is Open (Q1) until a branch is merged. Links point at the branch.

- `vonwqj`: [ADR-0017 API authentication](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0017-api-authentication.md), [ADR-0018 exit enforcement](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0018-exit-enforcement.md), [ADR-0019 costs and volatility-scaled exits](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0019-trading-costs-and-volatility-scaled-exits.md), [ADR-0020 sizing, capital budget, co-holding](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0020-position-sizing-capital-budget-and-co-holding.md), ADR-0021 (superseded), [ADR-0022 manual trading](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0022-manual-trading.md), [ADR-0023 strategy segments](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0023-strategy-structure-segments-and-shared-implementations.md), ADR-0024 (superseded), [ADR-0025 reversion measured](https://github.com/jambo-aayan/Loom/blob/claude/loom-trading-strategy-logic-vonwqj/docs/adr/0025-reversion-measured-steady-dip-retired.md). Also the audits in `docs/*-audit.md` and `docs/strategy-and-universe-gap-analysis.md` on that branch.
- `v4`: [decisions D1–D33](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/plan/02-decisions.md), [ADR-0017 data sources by market](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/adr/0017-data-sources-by-market.md), [launch timeline](https://github.com/jambo-aayan/Loom/blob/claude/loom-v4-design-setup-oeyo7h/docs/plan/LAUNCH-TIMELINE.md).
