# Loom: stretch

In short:

- Ideas, options and open questions. Nothing here is agreed, and nothing is built from this file.
- Anyone can add to it freely. Every idea goes in the day it comes up.
- When Aayan says "let's do it", the idea moves to [ARCHITECTURE.md](ARCHITECTURE.md) and gets a spec.

**Status** is one of: new, exploring, ready for Aayan to decide, or parked.

To add an idea, copy this:

```
### Short name
- **Idea:** one sentence.
- **Why:** what it would improve.
- **Status:** new.
- **Open question:** what we don't know yet.
- **Touches:** which strategy or safety rule it would change.
```

## Ideas in play

### Letting the research bot suggest trades
- **Idea:** let the bot suggest trades inside its own small share, with Aayan approving every one, and never on auto.
- **Why:** the bot is one of the five strategies, but today's rule is that AI only advises.
- **Status:** ready for Aayan to decide.
- **Open question:** is Aayan happy to change the rule this way? The bot still couldn't change another strategy's confidence, size or approvals.
- **Touches:** the "AI only advises" principle, Research bot.

### How the money is split
- **Idea:** give each strategy a fixed share, with some cash kept free. The draft is Leaders 30%, Ballast 30%, Keepers 15%, Quick wins 10%, Research bot 5% and cash 10%.
- **Why:** the riskier strategies can't take more than their share.
- **Status:** ready for Aayan to decide.
- **Open question:** do these shares look right? The live amount is left until a strategy is close to promotion.
- **Touches:** all strategies, the budget.

### What a strategy must prove before real money
- **Idea:** set the pass marks before a strategy starts on demo: a minimum time, a number of trades, a result after costs and a largest fall. Each strategy file has a draft.
- **Why:** a lucky streak can't change the rules afterwards.
- **Status:** ready for Aayan to decide.
- **Open question:** are the drafts right? The slow strategies trade too rarely for demo to prove they make money, so they also need a test on past prices.
- **Touches:** all strategies, "demo first".

### A skill or luck score
- **Idea:** show how likely it is that a strategy's results come from its rules and not from chance, and roughly how many more trades would settle it.
- **Why:** a few good weeks can look like proof. This could be one of the [pass marks](#what-a-strategy-must-prove-before-real-money).
- **Status:** new.
- **Open question:** what score is good enough? Prototype A uses 90%. The slow strategies trade too rarely to get a useful score.
- **Touches:** all strategies, the results page.

### Approving a buy also approves its exit
- **Idea:** one approval covers the buy and its stop. Loom places the stop with Trading 212 straight after the buy.
- **Why:** the shares are protected even when Aayan is asleep or the phone is off.
- **Status:** ready for Aayan to decide.
- **Open question:** does Trading 212 count this as automated trading?
- **Touches:** exits, approvals.

### Opening access in steps
- **Idea:** Loom starts with its own budget, then manages some of Aayan's shares stock by stock, then the whole portfolio except any stock switched off. Only Aayan moves it to the next step.
- **Why:** trust grows with evidence.
- **Status:** exploring.
- **Open question:** what record is good enough for each step?
- **Touches:** access, Aayan's own shares.

### Trust earned in steps
- **Idea:** each strategy starts by asking every time, then makes small trades alone, then asks Aayan to let it do more. [Opening access in steps](#opening-access-in-steps) is about which money and shares Loom can use. This is about how much it does without asking.
- **Why:** Aayan answers fewer questions as a strategy earns it, and a mistake early on stays small.
- **Status:** new.
- **Open question:** how small is small, and what earns each step? Trading alone also waits on what Trading 212 allows, and the research bot would stay on asking.
- **Touches:** approvals, all strategies, "only Aayan switches it on".

### Permission that runs out
- **Idea:** Aayan lets Loom trade until a set date. If it isn't renewed, Loom stops buying but still runs the exits on what it holds.
- **Why:** Loom never keeps buying for months because nobody looked.
- **Status:** new.
- **Open question:** how long should it last, and is it one date for all of Loom or one per strategy?
- **Touches:** access, exits. It needs the same "stop buying, keep selling" switch as [the loss limits](#loss-limits-that-pause-buying-but-keep-selling).

### When two settings disagree
- **Idea:** the stricter setting wins. A stock on auto still needs approval when the trade comes from the research bot or a newly promoted strategy. Closing the exit-plan question without choosing keeps the plans.
- **Why:** a slip never makes Loom less careful.
- **Status:** ready for Aayan to decide.
- **Open question:** any case where the looser setting should win?
- **Touches:** access, approvals.

### Extra confirmation for more freedom
- **Idea:** a change that makes Loom more careful applies at once. A change that gives it more freedom, such as a higher limit or auto, needs a second confirmation. This goes with [the stricter setting winning](#when-two-settings-disagree).
- **Why:** a mistaken tap on a phone can't loosen a limit.
- **Status:** new.
- **Open question:** which settings count as more freedom, and is a second tap enough?
- **Touches:** settings, access, approvals.

### Lowering the limit below what Loom holds
- **Idea:** Loom stops buying until it is back under the limit, and doesn't sell in a hurry to get there.
- **Why:** avoids forced sales at bad prices.
- **Status:** ready for Aayan to decide.
- **Open question:** none yet.
- **Touches:** access.

### Loss limits that pause buying but keep selling
- **Idea:** hitting a loss limit, daily or weekly, stops new buys only. Stopping everything, sells included, stays a manual emergency button.
- **Why:** today's stop button blocks sells too, which leaves shares unprotected in a falling market.
- **Status:** exploring.
- **Open question:** what size of loss should trigger it?
- **Touches:** the stop button, R6, R7.

### Alert when Loom goes quiet
- **Idea:** each scheduled run reports in, and Aayan gets an alert when one is missed.
- **Why:** if the server or Trading 212 goes down, someone finds out.
- **Status:** new.
- **Open question:** which channel?
- **Touches:** scheduled jobs. The duplicate-order fault (R2) is separate and already agreed.

### A different expiry for each strategy
- **Idea:** a Quick wins suggestion expires sooner than a Leaders one, and Loom checks the price again on approval, cancelling if it has moved too far.
- **Why:** a buy can't be approved at yesterday's price.
- **Status:** new.
- **Open question:** how long for each, and how far is too far?
- **Touches:** suggestions, approvals.

### A fee check before every trade
- **Idea:** Loom compares the likely profit with the full cost of buying and selling, and skips the trade if the profit doesn't clearly beat it.
- **Why:** small trades can win often and still lose money after costs. It matters most for [Quick wins](strategies/quick-wins.md), whose draft already asks for a target of three times the costs.
- **Status:** new.
- **Open question:** should every strategy have the same margin? Loom counts no fees today, so that comes first.
- **Touches:** all strategies, above all Quick wins.

### View-only connection to the real account
- **Idea:** connect with a key that can look but not trade, so the research bot can watch Aayan's shares.
- **Why:** useful advice with no risk of a wrong order.
- **Status:** exploring.
- **Open question:** does Trading 212 allow such a key? Its help page says permissions are chosen when a key is created, and a forum reply (not confirmed as staff) says the trading ones can be unticked. Check the list in the app. A login and a separate place for the key must come first. With this key, Aayan would place any suggested sale in Trading 212.
- **Touches:** Research bot, R1.

### Rules for Loom's budget
- **Idea:** Loom spends no more than the smaller of its own cash and the account's free cash. Losses are never topped up automatically. Buying pauses if Loom's value falls 15% below its budget, or if its records don't match Trading 212's.
- **Why:** the budget is the most Loom can lose, and a small problem can't grow.
- **Status:** ready for Aayan to decide.
- **Open question:** is 15% right? It comes from the v4 plan.
- **Touches:** the budget, "Aayan's own money is safe".

### When Aayan sells shares Loom also holds
- **Idea:** if Aayan sells in Trading 212 and the total falls below what Loom's record holds, Loom stops trading that stock and asks whose shares were sold.
- **Why:** Trading 212 shows one combined position, so Loom can't tell by itself.
- **Status:** new.
- **Open question:** what happens to the exit plans while Loom waits for an answer?
- **Touches:** Aayan's own shares, exits.

### A separate Trading 212 account for Loom
- **Idea:** Loom trades in its own Invest account, away from the ISA.
- **Why:** the ISA is out of reach of any bug.
- **Status:** exploring.
- **Open question:** gains there can be taxed, and Loom couldn't manage shares in the ISA.
- **Touches:** the budget, access.

### Settings for a single stock
- **Idea:** override size and results-date avoidance for one stock, never beyond the shared limits.
- **Why:** some stocks need more care.
- **Status:** exploring.
- **Open question:** buy and sell rules would stay per strategy, because one stock makes too few trades to learn from. Does that suit Aayan?
- **Touches:** settings, all strategies.

### A bad week test
- **Idea:** pick a market drop, such as 10%, and see what it would do to the shares, the stops and the cash.
- **Why:** Aayan sees the size of a bad week before it happens, and can lower the risk in time.
- **Status:** new.
- **Open question:** how should it treat prices that jump past a stop, and should it include shares Aayan bought as well as Loom's?
- **Touches:** the results page, risk limits. It changes no trades.

### Hunches
- **Idea:** Aayan logs a stock they have a feeling about, Loom follows it with pretend money, and shows how it turned out.
- **Why:** a tip can be tested without buying it, and Aayan learns how good their hunches are.
- **Status:** new.
- **Open question:** how long is a hunch followed, and should Loom give a second opinion when it is logged?
- **Touches:** none. It stays separate from every strategy's results.

### The ones it let go
- **Idea:** list the trades a strategy wanted but a rule blocked, grouped by reason, with what each would have made or lost after costs.
- **Why:** it shows whether Loom's rules are helping or costing money. Loom already works out how trades Aayan turned down would have gone, so this would extend that to blocked ones.
- **Status:** new.
- **Open question:** how many blocked trades are needed before they say anything about a rule? A few winners shouldn't loosen a limit.
- **Touches:** the results page, limits, [the fee check](#a-fee-check-before-every-trade).

### Your time
- **Idea:** show how many minutes a week Aayan spends supervising Loom.
- **Why:** it should fall as Aayan trusts Loom more.
- **Status:** new. Low priority, because Aayan isn't very keen on it.
- **Open question:** is it worth having at all, and how would the minutes be measured?
- **Touches:** the results page only.

### Build order
- **Idea:** start with approving by notification, then Leaders, Ballast, Quick wins and Keepers, with the research bot recording forecasts in the background.
- **Why:** every strategy relies on approvals, and Leaders is simple to check.
- **Status:** exploring.
- **Open question:** is this the right order? Versions and milestones come later.
- **Touches:** all strategies.

## Parked

| Idea | Why it waits |
|---|---|
| Tuning strategy settings in the app, with a backtest | Backtesting can wait. See the backtest question below |
| Strategies that tune themselves | Needs a long record of real trades first |
| Moving a strategy to real money automatically | Clashes with "only Aayan switches it on" |
| Avoiding results dates in every strategy | Needs a source of results dates |
| Limit on suggestions per day, for all strategies | Needed before the list of stocks grows |
| Size that adapts to risk or confidence | Fix the sizing faults first (R5) |
| Showing each strategy as a Trading 212 Pie | That part of the Trading 212 API is not dependable |
| Telegram alerts | Phone and email come first |
| Buttons on iPhone notifications | Needs a test on a real iPhone |
| Paid price data | Only if the free sources hold Loom back |
| Automated browser tests | Once the new front end settles |
| Other users, sign-up and a landing page | Loom is for one person |

## Open questions

The numbers in brackets are from the [archived list](archive/plan/06-open-questions.md), which has more detail.

| Question | Why it matters |
|---|---|
| Does Trading 212 accept trades that Loom suggests and Aayan approves, and automatic exits? | Needs a written answer before real money |
| What is worth keeping from the v4 branch? (Q3) | Ends the last overlapping version |
| When do automatic exits on demo go from recording to selling? (Q10) | Closes R4 |
| What should trade size and exposure be measured against until the budget exists? (Q8) | Closes R5 |
| How should the daily loss limit value shares, and recover from a bad first reading? (Q9) | Closes R6 |
| Should Loom refuse to trade outside market hours? (Q13) | Orders placed overnight feed R3 |
| Which source should UK prices come from? (Q20) | They most likely come from Yahoo, which was meant to be a backup |
| Fix the backtest, or hide it? (Q21) | It flatters results, and the confidence figures come from it |
| Is what's deployed the same as `main`? (Q5) | Safe merging of PR 62 |
| Which job schedule is the intended one, and in which time zone? (Q14) | It was changed by hand |
| Should real email and phone notifications be set up? (Q15) | Alerts may not be arriving |
| Should the logs keep full order details? (Q27) | Privacy, before real money |
| Is the paid Claude research still wanted? (Q22) | It has no key today |
| Which risk limits should show in Settings? (Q23) | None show today |
| What was Aayan's forgotten "one more thing"? (Q25) | It might matter |
