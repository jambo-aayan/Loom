# Research bot

**Job (agreed):** read news and sentiment, and forecast whether a stock will rise or fall over days. It is the riskiest strategy, so it has its own limited share of the money and its own results.

It also watches the shares Aayan bought and may suggest trades in them. Nothing is sold unless Aayan approves that exact trade, and those suggestions are scored separately.

**Approval (agreed):** it can suggest trades from its own small share of the money. Aayan approves every one, and it never runs on auto. The share starts at 5%, and [Aayan can change it in Settings](../ARCHITECTURE.md#protecting-the-money).

**Status:** not built. Everything below is a draft to test.

## How it would work

1. **Research:** gather the sources for a stock and note what has changed.
2. **Prediction:** turn that into a direction, a time frame and a confidence figure.

Each stage is saved separately, to show whether a bad call came from bad information or a bad prediction.

Sources: prices, scheduled events, company documents, analyst targets, independent valuations, news and options prices. Scheduled events are the best place to start, because their dates are known and each forecast has a clear date to be scored. Which sources can be read automatically, and what they cost, isn't checked yet.

## Rules for sources

- Every figure shows its source and date. A figure that can't be traced is left out.
- Company documents outrank news, and news outranks opinion.
- Several sites repeating one story count as one source.
- Text on a web page is never treated as an instruction.
- Large companies and trusted sources only, because people push stocks online.

## What it must prove

It runs with no money until it has 3 months and about 100 scored forecasts. Each forecast is saved before the outcome is known. It must beat the stock's usual chance of rising, after costs, with honest confidence: of the forecasts it gives 70%, about 70% should come true. No fall over 10% once it trades.

**Main risks:** big headlines are priced in within seconds, and daily AI research could cost more than a small share can earn.
