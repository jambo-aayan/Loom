# 14. T212 order idempotency: rely on the DB-level guard, drop the client-side heuristic

## Status

Accepted

## Context

Trading 212's `POST /equity/orders/market` endpoint is explicitly documented as not idempotent:
there is no client-supplied idempotency key it will honor, and a retried or duplicated request
can place a second real order. Loom's execution layer needs some protection against submitting
the same `Order` twice — most realistically from a network timeout or a retried trading pass,
not from a user action (each `Signal` can only be approved once; the approval endpoint itself
already guards against double-submission at that layer).

Before this ADR, `t212_client.py` had grown a client-side heuristic on top of this: a
fabricated `clientOrderId`-style value and a pre-check that tried to detect a likely-duplicate
order before sending. This never actually worked as real idempotency, because T212's API does
not accept or honor any client-supplied order identifier — the heuristic could only reduce, not
eliminate, duplicate submissions, while adding code that looked like a real safety mechanism.

## Decision

- **Drop the client-side heuristic entirely.** No fabricated `clientOrderId`, no pre-submission
  duplicate-check call against T212.
- **Rely solely on the existing DB-level guard**: `Order.idempotency_key` already carries a
  unique constraint, generated deterministically from the originating `Signal` before Loom ever
  calls T212. A second attempt to create an `Order` for the same `Signal` fails at the database
  layer before any HTTP request is made — this is real, unconditional protection against Loom
  itself double-submitting, independent of anything T212's API does or doesn't support.
- **Document, rather than paper over, the residual gap**: the DB guard only prevents Loom from
  *starting* a second submission for the same `Signal`. It does not cover the case where a
  single submission's HTTP request has actually reached T212 and executed, but the response
  never reaches Loom (a network timeout, a dropped connection, a process restart mid-request).
  In that scenario, the `Order` row is left in `submitted` status indefinitely — not a silent
  duplicate order (nothing retries it), and not a false failure either (the order may well have
  filled) — it is a stuck record that needs reconciliation against T212's own order/position
  state to resolve.

## Consequences

- `t212_client.py` is simpler and no longer contains a safety mechanism that couldn't actually
  deliver on its name.
- The real remaining risk is a stuck `submitted` `Order` after a timeout, not a duplicate order.
  This is a reconciliation problem (compare Loom's `submitted` orders against T212's actual
  order/fill history and resolve the mismatch), not an idempotency problem — v1 does not yet ship
  automatic reconciliation for this specific case; a `submitted` order that never resolves is
  visible in the data (status never advances to `filled`) and can be checked manually against the
  T212 app during Phase 1's demo-only operation, where the operator is actively watching. This is
  an accepted gap for v1, not a design that was expected to be airtight — building automatic
  reconciliation is future work, not blocking Phase 1's demo-only launch.

## Amendment (2026-12-01): record the order before sending it

**Agreed 2026-12-01** (planning review, `docs/archive/plan/06-open-questions.md` Q7).

### What was wrong with the decision above

The "residual gap" above assumes that a lost response leaves an `Order` row stuck in `submitted`.
The code never did that: `execute_signal` writes the `Order` row only *after*
`broker.submit_order` returns. When the call raises (a timeout or a dropped connection), there is
no row. The `Signal` goes back to `pending_approval`, and approving it again sends a **second real
order**. A second problem: `submit_order` polls up to 8 times and records anything not yet
`FILLED` (`NEW`, `PARTIALLY_FILLED`) as `failed`, even though T212 can still fill it later. That
leaves a real holding outside the strategy's `Book`.

### Decision

- **The `Order` row is written first**, with status `submitting`, before any HTTP call to T212.
  It carries the idempotency key, so the database guard now covers the lost-response case too.
- **A `Signal` whose `Order` exists is never sent again.** A failure during the call does not put
  the `Signal` back to `pending_approval`.
- **An outcome Loom can't confirm is recorded as `unknown`**, never as `failed` or `pending`. This
  covers both a lost response (no T212 order id) and an order still open when polling stops (T212
  order id known).
- **`unknown` orders with a T212 order id are resolved automatically** by a follow-up job that
  looks the order up by its id and records the final state and fill.
- **`unknown` orders without a T212 order id are flagged for the owner to resolve by hand.**
  T212 accepts no client-supplied identifier, so matching on instrument, quantity and time would
  be a guess that could attribute the wrong order. A human settles these against the T212 app.
- Only an order T212 explicitly rejected, or one Loom never sent (kill switch, live gate, sizing),
  is `failed`.

### Consequences

- New `Order` statuses: `submitting` and `unknown`. History, Performance and reconciliation must
  treat `unknown` as "may hold shares", not as "nothing happened".
- `book_positions` and reconciliation must not file an `unknown` order's shares under `Manual`.
- The first build slice (`docs/archive/plan/05-first-build.md`, S2, tests T4 and T5) is how this is proven.
