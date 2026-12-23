# CLAUDE.md

## Start here

Loom is Aayan's personal trading app for Trading 212. Read `docs/ARCHITECTURE.md` before proposing or building anything.

- `docs/ARCHITECTURE.md`: what is agreed, and what is built. It changes only when Aayan agrees.
- `docs/STRETCH.md`: ideas and open questions. Add to it freely. Nothing is built from it.
- `docs/strategies/`: one spec per strategy.
- `docs/archive/`: old plans, for reference only. Don't edit them or build from them.

Keep each fact in one place and link to it.

## How we work

**Ideas**

- Add every idea Aayan mentions to `docs/STRETCH.md` the same day, in its five-line format. Check the code before calling an idea new.
- "That sounds good" keeps an idea in the stretch document. "Let's do it" moves it to the architecture document and a spec.
- Once a week, bring Aayan the few ideas that are ready, with a recommendation for each: do, park or drop.

**What each kind of work needs before building**

| Kind of work | Needs |
|---|---|
| Small fix | A ticket with a few lines on what's wrong and how we'll know it's fixed. That is its spec |
| New feature | A one-page spec Aayan agrees to, then tickets |
| New strategy, or a changed buy or sell rule | A spec, a test on past prices, then a fresh demo run |
| Anything touching orders, limits or real money | A spec, tests for what happens when it goes wrong, and Aayan's own approval of the change |

**Building**

- One ticket, one short branch, one small pull request into `main`. Open it with two plain sentences on what changes for Aayan, who often reviews on a phone.
- Backend changes on `main` deploy to production, so never merge half-finished work.
- Run the backend tests before opening a pull request. GitHub runs them only after a merge today.
- If a change alters the architecture, update `docs/ARCHITECTURE.md` in the same pull request.
- Changes to the documents need no ticket.

**Real money**

- Only Aayan turns on the real-money gate, adds a real-money key, or sets a strategy to auto or live. Never do any of these.

**This repo is public.** Never write account balances, personal holdings, keys or passwords in it.

## Agent skills

### Issue tracker

Tickets will live in Linear, which is not set up yet. Older issues are on GitHub, on `jambo-aayan/Loom`. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Working agreement

### Never write production code without a spec and a ticket

The order is **spec → ticket → implement**, in that order, every time. Do not skip to
implementation because a change looks small, obvious, or already agreed in conversation.

Agreement on *what to do next* is not authorisation to build it. When the user approves a
recommendation, that approves the next planning step — writing the spec — not the code. If a
decision has been made but no spec and ticket exist for it, the next move is `/to-spec`, not an
editor.

What this does **not** cover, and which needs no ticket:

- Writing and editing docs: ADRs, `CONTEXT.md`, `BACKLOG.md`, analysis notes.
- Throwaway analysis in the scratchpad directory — simulations, measurements, one-off scripts
  used to answer a design question. These inform the spec; they are not the product.

If you are unsure which side of the line something falls on, ask before writing it.
