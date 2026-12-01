# 00 · Index and where Loom stands

Retrofit planning set for Loom, written 2026-12-01 from `main` at `b9e3396`. The app code on `main` has not changed since `76770a6` (2026-09-11). Inputs: `CONTEXT.md`, `BACKLOG.md`, `docs/adr/`, `docs/deployment.md`, open and closed issues on `jambo-aayan/Loom` (formerly `trader_bot_t212`), git history on `main` and on the two unmerged branches named below, and a read of the code.

Decisions are not repeated here. They live in [`docs/adr/`](../adr/), and [06](06-open-questions.md#decision-log) links to each one.

## Where it stands

### First: anything that could affect real money

Every item below is in the code on `main` today. Whether it can touch real money depends on **Q4**: is the live T212 key filled in, and is the live trading gate on in production? Until Q4 is answered, treat these as live risks.

| ID | Risk | Evidence | What it could do | Tracked in |
|---|---|---|---|---|
| R1 | **The API is open to the internet with no authentication.** | No auth dependency in `backend/loom/api/`; `infra/gcp/setup.sh:141` deploys with `--allow-unauthenticated`; CORS is `allow_origins=["*"]` (`api/main.py:32`). The backend URL is in the public frontend bundle. | Anyone with the URL can turn on the live trading gate and the auto-trading gate, resume the kill switch, approve signals, set a strategy to `auto` or `live-enabled`, run a trading pass, or trigger the paid Sonnet research tier. | Q6. A fix exists only on an unmerged branch (ADR-0017 on `vonwqj`). |
| R2 | **An order whose response is lost can be sent a second time.** | `execute_signal` (`trading_pass.py`) writes the `Order` row only *after* `broker.submit_order` returns. If the call raises (timeout, dropped connection), the signal goes back to `pending_approval` with no `Order` row, so approving it again submits a new order. | A duplicate real order. This contradicts what ADR-0014 assumes: that a lost response leaves a stuck `submitted` row. | Q7 |
| R3 | **Orders that don't fill straight away are recorded as failed.** | `t212_client.submit_order` polls up to 8 times, then maps anything except `FILLED` (including `NEW` and `PARTIALLY_FILLED`) to `failed`. | A market order placed outside exchange hours, or one that fills slowly, is logged as failed but can still fill at T212. The holding is then missing from the strategy's `Book`. Reconciliation later files it under `Manual`, and the strategy may buy the same instrument again. | Q7, Q13 |
| R4 | **Stops and targets need a human click, so nothing protects open positions unattended.** | Plan-based exits on `main` exist only inside three strategies' own signal generation. Those exit `Signal`s follow `Approval mode`, which is `manual` by default (ADR-0005), and they expire after 24h. Nothing else checks open positions. | A stop is only as fast as the next time someone approves it. An exit left unapproved expires. | Q10. Built in dry-run mode on unmerged `vonwqj` (#49). |
| R5 | **Sizing and exposure checks use the wrong numbers.** | `execute_signal` values *every* held position at the *current signal's* `reference_price` (`trading_pass.py`, `account_value = ...`; also `risk.py:58`). Exposure counts only the strategy's own `Book`, not the whole `Environment` that ADR-0010 requires. Cash is read once per pass and reused for every auto-approved signal. `reference_price` can be up to 24h old when an approval is made (BACKLOG). | Position caps and the 90% exposure cap can be wrong in either direction. Several auto-approved signals in one pass can spend the same cash. The pounds spent can drift from the intended amount. | Q8 |
| R6 | **The daily loss limit can trip falsely and keep re-tripping.** | `daily_loss._account_value` values positions at cost basis, so it can't see unrealised losses. The day's first snapshot is never corrected; a bad one re-engaged the kill switch on every run (confirmed live, BACKLOG). | It misses real intraday losses, or locks trading until someone deletes a database row. | Q9 |
| R7 | **The kill switch screen only controls demo.** | `frontend/app/settings/page.tsx` hardcodes `"demo"`. | No one-tap way in the UI to halt the live environment. | Q12 |
| R8 | **Paid LLM calls are reachable by anyone.** | `POST /signals/{id}/research` → Claude Sonnet (ADR-0013). With no auth (R1), the cost-confirm dialog is the only gate, and it exists only in the frontend. | Unbounded spend on the Anthropic key if it's ever filled in. ADR-0016 says it currently isn't. | Q6, Q22 |

### What works (on `main`, verified by the issue #1 sub-issue audit of 2026-09-15 and the code)

- Demo trading pass end to end: strategies → `Signal` → approve in the UI or by email link → real T212 Demo order fills (#25, confirmed by real Demo positions).
- Kill switch and both global gates: stored in the database, checked right before every order.
- History with counterfactual outcomes and notes. Strategy detail page with versioned config, draft backtest and diff (#27, #28, #31).
- Backtest engine and CLI, with calibration from backtest buckets (#24, #36).
- Evaluation metrics, benchmark, correlation, and drill-down by instrument and sector (#37, #38).
- `Manual` Book reconciliation (`loom reconcile`), position commentary, the "ask" feature, and the research tier. Code and tests exist, but issues #43, #44, #45 and #48 are still open (Q16).
- Insight screening, running on Gemini because no Anthropic key is set (ADR-0016).
- Deploy: backend to Cloud Run through GitHub Actions on pushes to `main`; frontend on Vercel; Neon database ([`docs/deployment.md`](../deployment.md)).

### Half-done

- **Trend Follower, Volatility Breakout, Value/Quality Dip-Buyer** (#33, #34, #35). Entries exist. On `main`, the live pass fetches about 145 bars, but these strategies need 200 or more, so some rules can never fire. Trailing stops were never built. On the current universe, Dip-Buyer cannot produce a signal at all.
- **Web Push and the iOS deep link** (#39, #40). The code exists, but delivery has never been checked on a real device. Email and push default to fake senders unless SMTP and VAPID are configured (Q15).
- **Settings** (#29). The kill switch works (demo only). Risk limits aren't shown or configurable anywhere.
- **Mobile pass** (#47). History, Settings, Strategies and Backtest have a few breakpoints; Insights has none.
- **Per-Book P&L** (#46). Code exists on Overview and Performance; it hasn't been checked against the issue's acceptance criteria.
- **Two unmerged lines of work** (Q1):
  - `claude/loom-trading-strategy-logic-vonwqj` (vonwqj): exit enforcement in dry-run mode (#50–#59), the config-numbering fix (#61), API authentication (ADR-0017), and ADRs 0018–0025 with measured strategy research. GitHub shows those issues as **closed**, but the code is **not on `main`**, so it isn't deployed.
  - `claude/loom-v4-design-setup-oeyo7h` (v4): a separate "rebuild plan" in its own `docs/plan/`, with decisions D1–D33, a four-strategy roster, a Loom budget, Phase 0 work (calendars, symbol mapping, build SHA), and a *different* ADR-0017. It was written without the `vonwqj` work.

### Broken

- R1–R8 above.
- Config version numbering on Postgres: every promoted version after the first is numbered 1 (#61, fixed only on `vonwqj`).
- Twelve Data's free tier doesn't cover LSE listings, and symbols are passed through without mapping. LSE bars in production most likely come from the yfinance fallback, which ADR-0008 says must not be a production dependency (finding recorded on `v4`).
- The backtest fills at the signal bar's close, which overstates the edge (finding recorded on both branches).
- The scheduler runs in UTC with no time zone set, and the live trade-pass schedule was changed by hand, so it no longer matches `setup.sh` (Q14).

### What to do next

1. Answer **Q4** (is live on?) and **Q6** (close the API). Together they decide how urgent R1–R8 are.
2. Answer **Q1–Q3**: which branch is canonical, the ADR-0017 number clash, and which `docs/plan/` wins.
3. Run the slice in [05](05-first-build.md) (Proposed).

## The documents

| # | Document | Answers | Update when |
|---|---|---|---|
| 00 | [Index](00-index.md) (this file) | Where the project stands; what each document is for | After every review, and when a risk changes |
| 01 | [Scope](01-scope.md) | Who it's for, what's in and out, what "done" means | Scope changes (usually through a new ADR) |
| 02 | [Roadmap](02-roadmap.md) | Phases and their gates | A phase closes or a gate changes |
| 03 | [High-level design](03-design.md) | How it works; where each decision lives | Architecture changes |
| 04 | [Features](04-features.md) | Every feature, its status and what "done" means | A feature changes status |
| 05 | [First build plan](05-first-build.md) | The smallest slice that proves the core is safe | Before and after the slice runs |
| 06 | [Open questions and decisions](06-open-questions.md) | Everything undecided; an index of everything decided | Every review |

Other sources of truth (linked to, not copied):

- **Glossary:** [`CONTEXT.md`](../../CONTEXT.md). Every capitalised domain term in these docs (`Signal`, `Book`, `Exit plan`, and so on) is defined there.
- **Decision log:** [`docs/adr/`](../adr/).
- **Parked ideas:** [`BACKLOG.md`](../../BACKLOG.md).
- **Product spec:** issue [#1](https://github.com/jambo-aayan/Loom/issues/1), with user stories numbered 1–78.
- **Deployment:** [`docs/deployment.md`](../deployment.md).
- **UI design:** [`design/HANDOVER.md`](../../design/HANDOVER.md), `design/canvas/` and `design/prototype/`.

## Rules for this set

- **One home per fact.** A fact lives in one document; the others point to it by ID (R3, F12, Q7, P2, ADR-0014).
- **Every decision has a status:** Proposed, Agreed [date], Open (Qn) or Closed [date]. Anything without a status is a proposal.
- **Gates, not dates.** A phase ends when its test passes.
- **Decisions are logged with their reason**, as an ADR in `docs/adr/`. These docs link to ADRs and never restate them.
- **Don't invent decisions.** Anything this set could not trace to an ADR, an issue or the code is in 06 as an open question.
- **Plan for AI-assisted build speed.** Size work in slices and gates, not weeks.

## How we work

- Solo project. The owner is Aayan. Reviews are short decision sessions: go through the 06 questions that block the next phase, then update the docs (skill: `project-doc-set`, steps 4–5).
- Work moves from an issue on `jambo-aayan/Loom`, to a branch, to `main`, which deploys. The issue tracker conventions are in [`docs/agents/issue-tracker.md`](../agents/issue-tracker.md).
- When the build changes a decision, the ADR changes first, then these docs.
- Real money: no agent enables the live trading gate, points a job at `live`, or sets a strategy to `auto` or `live-enabled`. The owner does these by hand. *(This restates a working rule written on the `v4` branch; status Proposed until Q1.)*
