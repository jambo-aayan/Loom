# 05 · First build plan: a safe demo day

**Status: Proposed as a whole.** S1, S2 and the path for S3 were agreed on 2026-12-01 (Q6, Q7, Q1). S3's switch-on (Q10) and S4 (Q8, Q9) are still open. Every check below is taken from a gate already written elsewhere: R1–R6 in [00](00-index.md), the #49 acceptance criteria, ADR-0014, and the Phase 0 gate on the `v4` branch. This plan only puts them together.

## The question it answers

> Can Loom be left alone with a real account for one trading day without sending a duplicate order, losing track of a holding, leaving a stop unenforced, or being controllable by a stranger?

On `main` today the answer is no (R1–R5). No strategy work and no live trading should happen until it is yes.

## Scope of the slice

| # | Change | Fixes | Decision needed first |
|---|---|---|---|
| S1 | Close the API: ADR-0017 (comes with the `vonwqj` merge) plus a password login on the Vercel site, checked before the proxy forwards | R1, R8 | **Agreed 2026-12-01** (Q6) |
| S2 | Implement the [ADR-0014 amendment](../../adr/0014-t212-order-idempotency.md#amendment-2026-12-01-record-the-order-before-sending-it): `submitting` row first, `unknown` outcome, resolve by T212 id, flag the rest | R2, R3 | **Agreed 2026-12-01** (Q7) |
| S3 | Exit enforcement on demo, in dry-run mode first, then live enforcement | R4 | Merge path agreed 2026-12-01 (Q1); when to switch to live is Q10 |
| S4 | Value held positions at live prices across the whole `Environment` for sizing, exposure and daily loss | R5, R6 (valuation part) | Q8, Q9 |

Out of the slice (see "What's not tested"): strategy changes, the UI rebuild, the budget fence, and market-hours gating, unless Q13 says otherwise.

## Setup

- **Environment:** `demo` only. Live trading gate **off**; auto-trading gate **on** for this test only. The owner flips both by hand.
- **Deploy:** the slice on `main` → Cloud Run (backend) and Vercel (frontend). Confirm the running build matches the commit (Q5; the `v4` branch adds a build SHA for this).
- **Data:** the existing demo account and its open positions, plus three test positions opened for the run (below).

## Test data

| Case | How it's set up | Expected |
|---|---|---|
| T1 · target | Demo position whose `Exit plan` target sits just above the current price | Sold by the exit layer when the target is hit, with no human click; notification sent |
| T2 · stop | Demo position whose stop sits just below the current price | Sold on the stop the same way |
| T3 · time | Demo position whose `Exit plan` time limit runs out that day | Sold at the time limit |
| T4 · lost response | Fake broker in tests that executes the order and then raises a timeout | One `Order` row with an "unknown" outcome; re-approving does **not** send a second order |
| T5 · slow fill | Fake broker that returns `NEW` and then `FILLED` after polling stops | The order isn't recorded as failed; the holding stays in the strategy's `Book`, not `Manual` |
| T6 · stranger | Call `POST /settings/live-trading-gate/enable` with no credential, directly on Cloud Run **and** through the Vercel `/api/loom/` proxy without a login session | Both rejected |
| T7 · two signals, one pass | Two auto-approved entries in the same pass | Together they never exceed cash or the exposure cap |

T4, T5 and T7 run as pytest against fakes, following the existing fake-boundary pattern. T1–T3 and T6 run against the deployed demo.

## Measures

- Duplicate orders: **0**. Check T212 demo order history against the `Order` table.
- Holdings in the wrong `Book` after `loom reconcile`: **0**.
- Exits T1–T3 executed without a human: **3/3**, each at the level in its `Exit plan`.
- Unauthenticated write calls accepted: **0**.
- Exposure after T7: at or below `max_total_exposure_pct` of account value at live prices.

## How the round runs

1. Owner puts `LOOM_API_KEY` and the login password in Secret Manager and Vercel. Then merge `vonwqj` into `main`; this deploys ADR-0017 and the exit pass in **dry-run** mode. Owner answers Q10 (and Q8/Q9 if S4 is in).
2. Build S1's login, S2 and S4 with the tests T4–T7. Merge to `main`, which deploys.
3. Let the exit pass record dry-run decisions for at least one full trading day, then review them as #60's comment asks (stops that fire within days of entry are measuring noise).
4. Owner turns on live enforcement for `demo`.
5. Open T1–T3, run a full demo trading day, then check the measures.
6. Review session: update [00](00-index.md) (clear R1–R6 that passed), [04](04-features.md) and [06](06-open-questions.md).

## What's not tested

- Whether any strategy has an edge (that's the research on `vonwqj` and `v4`).
- Live trading, real-money fees and FX, and T212's live-only behaviour.
- Notification delivery to a real phone (Q15; #39/#40 need a device).
- Orders placed outside market hours (Q13), unless S2's "unknown outcome" handling is judged enough.
- Rate limits at a larger universe size.
