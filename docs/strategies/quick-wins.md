# Quick wins

**Job (agreed):** many small trades on short dips, taking profit often. The most hands-off strategy, meant to run on auto in time. A trade that hasn't worked after a set time takes the loss, instead of waiting to get back into profit.

**Status:** not built. Everything below is a draft to test.

| | Draft |
|---|---|
| Choose from | 50 to 100 large stocks, picked by a rule and refreshed every quarter |
| Buy | A 3-day fall at least twice the stock's normal 3-day move and larger than its sector's fall, while the stock is above its 200-day average. Skip falls caused by company news, and stocks about to report results |
| Sell | At a profit target worth at least three times the trade's costs, at a hard stop, or after 5 trading days |
| Limits | A fixed size per trade, a cap on new trades per day, and a cap on the total tied up |
| Main risk | Costs. A round trip in a US share costs about 0.4%, and a time limit doesn't stop a sharp overnight fall |

**Must prove on demo:** 3 months and 50 finished trades, a profit per trade after costs, better results than buying the same stocks on random days, and no fall over 10%.

**Earlier research:** tests on the v4 branch (`docs/plan/08-research-log.md` there) found dip-buying worked better on funds than on single US stocks. Read them before settling the rules.
