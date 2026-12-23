# Loom: architecture

In short:

- Loom suggests and places trades on Trading 212 through five strategies, each with one job.
- Everything runs on the demo account first. Real money comes only once a strategy has proven itself, and only Aayan switches it on.
- The core runs on demo today, but the faults listed under [Known faults](#known-faults) must be fixed before any real money is involved.

This file holds what Aayan has agreed. Ideas and open questions live in [STRETCH.md](STRETCH.md). Agreed doesn't mean built, so each part says where it stands. It changes only when Aayan agrees.

Last checked against the code on `main`: 23 December 2026.

## Purpose

Make money through efficient trades, eventually with little supervision.

## Principles

| Principle | What it means |
|---|---|
| Demo first | Every strategy starts on the demo account. It moves to real money only once proven, and only Aayan makes that switch |
| Aayan's own money is safe | Loom must not put the money and shares already in the account at risk |
| Profit means after fees | Fees count as costs in every profit figure, both estimated and real. If a trade's likely profit doesn't clearly beat its fees, Loom skips it |
| One job per strategy | Each strategy makes one kind of trade and is judged on its own results |
| Approval by default | A trade needs Aayan's approval unless Aayan has set it to auto |
| Always clear whose shares are whose | The app shows shares Loom bought apart from shares Aayan bought, even in the same stock |
| Nothing is forgotten | Every suggestion is kept, including rejected and expired ones, and followed to see what would have happened |
| Trust is earned in steps | A strategy starts by asking every time, then makes small trades alone. It only moves up a step when Aayan says so |
| The stricter setting wins | When two settings disagree, Loom follows the more careful one |
| AI only advises, with one exception | AI output can't place a trade or change a strategy's decision. The exception is the research bot, which can suggest trades from its own small share of the money. Aayan approves every one, and it never runs on auto |

## The five strategies

| Strategy | Its job | Status |
|---|---|---|
| [Leaders](strategies/leaders.md) | Buy stocks already rising strongly and hold them for months | Not built |
| [Ballast](strategies/ballast.md) | The steady part: a few broad funds, each moving to cash in a downtrend | Not built |
| [Quick wins](strategies/quick-wins.md) | Many small trades on short dips, each ended by a set time | Not built |
| [Keepers](strategies/keepers.md) | Buy good companies at fair prices and hold them for a year or more | Not built |
| [Research bot](strategies/research-bot.md) | Read news and sentiment, and forecast price moves over days | Not built |

The five strategies in the code today (Low-Vol Compounder, Volatility Harvester, Trend Follower, Volatility Breakout and Dip-Buyer, from [ADR-0009](adr/0009-v1-strategy-roster.md)) are from the earlier line-up. They stay in the code until they are replaced.

## How a trade flows

```mermaid
flowchart LR
  A[Strategy finds a trade] --> B[Confidence, reason,<br/>size and planned exit]
  B --> C{Approval or auto?}
  C -- approval --> D[Aayan approves<br/>or rejects]
  C -- auto --> E
  D -- approved --> E[Safety checks:<br/>stop button, gates, limits]
  D -- rejected or expired --> H[Kept, and followed to see<br/>what would have happened]
  E --> F[Order sent to<br/>Trading 212]
  F --> G[Position watched<br/>until its exit]
```

1. A strategy suggests a trade, with a confidence figure, the reason, the size and the planned exit.
2. Aayan approves or rejects it. A suggestion that isn't answered expires, sooner for a fast strategy like Quick wins than for a slow one like Leaders. When Aayan approves, Loom checks the price again and cancels if it has moved too far. Approving a buy also approves its stop, so the shares are protected while Aayan is asleep. This still needs Trading 212 to confirm it's allowed.
3. Loom checks the stop button, the real-money gate and the risk limits just before it sends any order. It also skips any trade whose likely profit doesn't clearly beat its fees.
4. Trading 212 fills the order. Loom records it under the strategy that made it.
5. The position is sold at its target, its stop or its time limit.

[CONTEXT.md](../CONTEXT.md) defines the words Loom uses, such as `Signal` (a suggested trade) and `Book` (a strategy's own record of its shares).

## What Loom can touch

Aayan controls access at two levels, and a trade needs both to allow it.

- **Whole portfolio:** how much Loom can use, from a small portion to all of it.
- **Each stock:** Loom on or off. Off means no buying and no selling, just holding. When it's on, a second switch chooses approval or auto.

Auto on a stock doesn't override a more careful setting. A trade from the research bot, or from a strategy that still asks every time, needs approval even when the stock is on auto.

Turning Loom off for a stock that has exit plans asks Aayan whether to keep or remove them.

The research bot also watches the shares Aayan bought. It may suggest trades in them, but nothing is sold unless Aayan approves that exact trade. Those suggestions are scored separately. This is where things start. The end goal is for Loom to have the whole portfolio, once Aayan is confident in it.

## Protecting the money

- **Budget:** Loom can never spend more than its own budget, and losses are never topped up automatically.
- **Split between strategies:** each strategy has a share of the budget, and some is kept as cash. Aayan can change the split in Settings at any time, with something like sliders. The starting values are Leaders 30%, Ballast 30%, Keepers 15%, Quick wins 10%, Research bot 5% and cash 10%.
- **Loss limit:** hitting one pauses new buys. Loom can still sell, to protect Aayan. Stopping everything, sells included, is a separate emergency button.
- **Lowering how much Loom can use:** if Loom holds more than the new limit, it stops buying until it is back under, and doesn't sell in a hurry to get there.
- **Changing a setting:** a change that makes Loom more careful applies at once. A change that gives it more freedom needs an extra confirmation.

The exact numbers are [still open](STRETCH.md#open-questions).

## When something goes wrong or changes

- **A scheduled run is missed:** Aayan gets an alert, so Loom never goes quiet without them knowing.
- **Aayan sells shares in a stock Loom also holds:** Loom stops trading that stock and asks whose shares were sold. Trading 212 shows one combined position, so Loom can't tell by itself.

What's undecided about these is in the [open questions](STRETCH.md#open-questions).

## How Loom proves itself

- **Pass marks first:** what a strategy must achieve before real money is set before it starts on demo, so a lucky streak can't change the rules afterwards.
- **Skill or luck score:** each strategy shows whether it has enough results to be trusted yet.
- **The ones it let go:** Loom follows the trades a strategy wanted but a rule blocked, to show whether the rules are helping or costing money.
- **Hunches:** Aayan logs an idea of their own, Loom follows it with pretend money, and shows how it turned out. Hunches are kept apart from every strategy's results.

The pass marks themselves are [drafts](STRETCH.md#the-pass-marks-for-each-strategy), not agreed.

## Where the build stands

| Part | Today |
|---|---|
| Suggest, approve and fill a trade on demo | Built |
| Stop button and the two gates (real money, auto trading) | Built. The button in the app covers demo only (R7) |
| Every suggestion kept, with Aayan's note and what would have happened | Built |
| The strategy's own reason for a trade | Partly: worked out, but not saved |
| Suggestions that expire | Partly: built at 24 hours for every strategy. A different time for each strategy isn't built |
| Price checked again on approval | Not built |
| Following trades that a rule blocked | Not built. Only trades Aayan turned down or let expire are followed |
| Skill or luck score, and hunches | Not built |
| Comparison with an index fund | Built, per strategy and overall |
| Confidence figure | Built, from backtest results. Its known weakness is in [STRETCH.md](STRETCH.md#open-questions) |
| Loss limit that pauses buys but still allows sells | Partly: a daily limit is built, but it is faulty (R6) and stops sells too |
| Automatic exits | On the September branch ([PR 62](https://github.com/jambo-aayan/Loom/pull/62)), in a trial mode that only records what it would sell |
| Approving from a phone notification | Code exists, never tested on a real phone |
| Approving by email link | Code exists, real delivery not confirmed |
| Login | Not built. An API key arrives with PR 62 |
| Fees counted in profit | Not built. A design exists on the September branch |
| A fixed budget for Loom | Not built. Trades are sized from all the cash in the connected account |
| Portfolio limit and per-stock switches | Not built |
| Split between strategies, changed in Settings | Not built |
| Alert when a scheduled run is missed | Not built |
| Asking whose shares were sold | Not built |
| Fee check before every trade | Not built. Needs fees to be counted first |
| Extra confirmation for more freedom | Not built |
| One approval for a buy and its stop | Not built. Waits for Trading 212's answer |
| Trust steps for each strategy | Not built. What counts as a small trade, and what earns each step, are [still open](STRETCH.md#open-questions) |
| Shares shown as Loom's or Aayan's | Partly: Loom keeps a separate record per strategy and counts the rest as Aayan's, but R3 can mix them up |
| The new front end | Prototypes only |

## Known faults

Each of these must be fixed before a real-money key is added. The evidence for R1 to R8 is in the [archived review](archive/plan/00-index.md).

| ID | Fault | Where it stands |
|---|---|---|
| R1 | The API has no login | API key in PR 62. A password login is agreed, not built |
| R2 | An order whose reply is lost can be sent twice | Fix agreed in [ADR-0014](adr/0014-t212-order-idempotency.md), not built |
| R3 | An order that fills slowly is recorded as failed, so Loom's shares can look like Aayan's | Same fix as R2 |
| R4 | Stops and targets wait for a human click | PR 62, in trial mode |
| R5 | Size and exposure checks use the wrong prices and only part of the account | Open |
| R6 | The daily loss limit misses losses on shares still held, and can trigger by mistake | Open |
| R7 | The stop button in the app covers demo only | Open |
| R8 | Paid AI calls can be made without a login | Closes with R1 |
| R9 | When Aayan and Loom hold the same stock, Aayan's shares get Trading 212's combined average price, so the profit shown for them is wrong (`backend/loom/reconciliation.py`) | Open |

## How it is put together

| Piece | What it is |
|---|---|
| App | Next.js web app on Vercel, installable on a phone |
| Backend | Python (FastAPI) on Google Cloud Run |
| Scheduled jobs | Cloud Run Jobs, started by Cloud Scheduler |
| Database | Postgres, hosted on Neon |
| Broker | Trading 212 API, demo and real money kept separate |
| Prices | Twelve Data first, Yahoo as the fallback |
| AI | Gemini for screening and questions. Claude for paid research, only when Aayan asks for it |

A backend change merged to `main` deploys automatically. [deployment.md](deployment.md) has the details, and [adr/](adr/) records why each choice was made.

## One home per fact

| What | Where |
|---|---|
| What is agreed, and what is built | This file |
| Ideas and open questions | [STRETCH.md](STRETCH.md) |
| How each strategy works | [strategies/](strategies/README.md) |
| Why a big decision was made | [adr/](adr/) |
| What Loom's words mean | [CONTEXT.md](../CONTEXT.md) |
| How we work | [CLAUDE.md](../CLAUDE.md) |
| How it is deployed | [deployment.md](deployment.md) |
| Tickets | Linear, once it is set up. See [issue-tracker.md](agents/issue-tracker.md) |
| Old plans | [archive/](archive/README.md), for reference only |
