# 03 · High-level design

This describes how Loom on `main` works today. Each decision is described in one line and linked to its ADR; the reasoning lives in the ADR. Domain terms are defined in [`CONTEXT.md`](../../../CONTEXT.md).

## Architecture

```mermaid
flowchart TB
  subgraph Phone["Owner (phone / desktop)"]
    PWA["Next.js PWA on Vercel<br/>frontend/app/*"]
    Mail["Email with signed action links"]
  end

  subgraph GCP["Google Cloud (europe-west2)"]
    API["FastAPI · Cloud Run 'loom-api'<br/>backend/loom/api<br/>⚠ unauthenticated (R1)"]
    Sched["Cloud Scheduler (UTC)"] --> Jobs["Cloud Run Jobs · same image<br/>trade-pass · screen-insights ·<br/>research-insights · reconcile"]
    SM["Secret Manager<br/>DB URL, T212 demo/live, Twelve Data,<br/>Google, Anthropic<br/>(no SMTP/VAPID secrets → Q15)"]
  end

  DB[("Neon Postgres<br/>Signals, Orders, Books,<br/>config versions, gate/kill events")]
  T212["Trading 212 API<br/>demo · live<br/>(ground truth for positions)"]
  MD["Twelve Data (primary)<br/>yfinance (fallback + fundamentals)"]
  LLM["Gemini (screening, ask, auto research)<br/>Claude Sonnet (paid research, manual)"]

  PWA -- REST / OpenAPI --> API
  Mail -- one-tap approve/reject --> API
  API --> DB
  Jobs --> DB
  API --> T212
  Jobs --> T212
  Jobs --> MD
  API --> MD
  API --> LLM
  Jobs --> LLM
  API -. Web Push / SMTP .-> Phone
  SM -.-> API
  SM -.-> Jobs
```

## The money path (one trading pass)

```mermaid
sequenceDiagram
  participant S as Scheduler / POST /trading-pass/run
  participant P as run_trading_pass(env)
  participant St as Strategies (registry)
  participant R as risk.size_and_check
  participant X as execute_signal
  participant T as T212 client
  S->>P: env
  P->>P: live gate off and env=live → stop
  P->>P: expire stale signals, refresh counterfactuals
  P->>T: get_cash() once per pass (R5)
  P->>St: generate_signals(market data, Book positions)
  St-->>P: proposed Signals (entry / exit with Exit plan)
  P->>P: calibrate confidence, decide approval mode / auto gate
  alt auto_approved
    P->>X: execute now
  else pending_approval
    Note over P: waits for UI / email / push approve
  end
  X->>X: idempotency key signal-{id} exists? return it
  X->>X: kill switch engaged or live gate off → failed Order
  X->>R: size against cash + this Book's positions (R5)
  X->>T: POST market order, poll ≤8× (R3)
  T-->>X: FILLED → Order filled, else failed
  Note over X: an exception reverts the Signal to pending, with no Order row (R2)
```

Positions are not stored. They are derived from filled `Order`s (`book_positions`, FIFO in `trade_reconstruction.py`) and reconciled against T212 into the `Manual` Book (`reconciliation.py`).

## Key decisions

Status for decisions on `main` is the date the ADR was added in git. Decisions recorded only on unmerged branches are listed under [06](06-open-questions.md#decisions-recorded-only-on-unmerged-branches).

| Area | Decision (one line) | Record | Status |
|---|---|---|---|
| Stack | FastAPI, Next.js, Neon Postgres | [ADR-0001](../../adr/0001-tech-stack.md) | Agreed 2026-09-07 |
| Runtime | Scheduled single-pass jobs, not a daemon | [ADR-0002](../../adr/0002-scheduled-single-pass-runtime.md) | Agreed 2026-09-07 |
| Persistence | Own audit trail; T212 is ground truth for positions | [ADR-0003](../../adr/0003-own-audit-trail-plus-live-t212-as-ground-truth.md) | Agreed 2026-09-07 |
| Tenancy | Single user, no auth, with seams for more later | [ADR-0004](../../adr/0004-single-user-v1-with-multi-tenancy-seams.md) | Agreed 2026-09-07. Still holds; access control added by ADR-0017 + site login (Q6, agreed 2026-12-01) |
| Approval | Manual by default, auto opt-in | [ADR-0005](../../adr/0005-manual-approval-by-default.md) | Agreed 2026-09-07 |
| Broker client | Own thin T212 client; rate limits confirmed against the real API | [ADR-0006](../../adr/0006-custom-trading212-client.md) | Agreed 2026-09-07 |
| Environments | Demo and live run in parallel | [ADR-0007](../../adr/0007-demo-and-live-as-parallel-environments.md) | Agreed 2026-09-07 |
| Market data | Twelve Data primary, yfinance supplement | [ADR-0008](../../adr/0008-twelve-data-for-market-data.md) | Agreed 2026-09-07. **Challenged by Q20** |
| Strategies | Five-strategy roster, style, calibrated confidence, two-tier Insight | [ADR-0009](../../adr/0009-v1-strategy-roster.md) | Agreed 2026-09-07. **Challenged by Q11** |
| Attribution | Software `Book`s, not T212 Pies; account-wide risk limits | [ADR-0010](../../adr/0010-portfolio-attribution-books.md) | Agreed 2026-09-07. **Code doesn't match (R5, Q8)** |
| Evaluation | Log everything, counterfactuals, config versions, metrics | [ADR-0011](../../adr/0011-evaluation-and-logging.md) | Agreed 2026-09-07 |
| Mobile | PWA, Web Push, email action links | [ADR-0012](../../adr/0012-mobile-and-notifications.md) | Agreed 2026-09-07 |
| Research tier | Gemini auto (free) and Sonnet manual (paid); only `investment` style | [ADR-0013](../../adr/0013-dual-provider-insight-research.md) | Agreed 2026-09-07 |
| Idempotency | Database unique key only; a lost response is a known gap | [ADR-0014](../../adr/0014-t212-order-idempotency.md) | Agreed 2026-09-07; **amended 2026-12-01** (record before sending, `unknown` outcome; Q7). Code not yet changed (05 S2) |
| Trade ledger | Reuse FIFO reconstruction, no `Trade` table | [ADR-0015](../../adr/0015-live-trade-ledger.md) | Agreed 2026-09-07 |
| LLM fallback | Screening and ask fall back to Gemini | [ADR-0016](../../adr/0016-screening-and-ask-fall-back-to-gemini.md) | Agreed 2026-09-09 |
| Hosting | Vercel, Neon, Cloud Run, Cloud Scheduler | [`docs/deployment.md`](../../deployment.md) | In use; no ADR, and `BACKLOG.md` still says "not decided" (Q17) |

## Security and data handling

- **Secrets:** env config only, never stored in the database (ADR-0004). In production they come from Secret Manager (`infra/gcp/setup.sh`). Demo and live T212 keys are separate secrets.
- **API access:** none on `main` today. The service is public with `allow_origins=["*"]` (R1). The only signed endpoints are the email action links (`action_links.py`), which are single-use and expire quickly (ADR-0012). **Agreed 2026-12-01 (Q6):** ADR-0017 (a server-side key added by the Vercel proxy, failing closed, with CORS narrowed), plus a password login on the Vercel site using an httpOnly same-origin session cookie, checked before the proxy forwards anything. Email action links stay exempt and keep their signed tokens. Push approve/reject from the service worker goes through the same logged-in origin.
- **Safety checks at the chokepoint:** `execute_signal` checks the idempotency key, the kill switch and the live gate before sending any order, on every path (UI, email, push, auto). Approval through any channel re-runs sizing on the server (ADR-0012, "Safety is unchanged").
- **LLM output is advisory only:** an `Insight` can't create an `Order` (CONTEXT.md, `Insight`).
- **Personal data:** one user's brokerage positions and orders in Neon. There's no per-user isolation, by design (ADR-0004).
- **Logging:** the T212 client logs every request and response body (`t212_client._request`), including order payloads. Whether that's acceptable for the live account is unreviewed (Q27).
