# How TradLyte works

A plain-language look at what happens behind the screens. No code here: just
what each part does and the rules it keeps.

```mermaid
flowchart LR
  M[Market data<br/>every US stock and ETF] --> D[Daily pipeline<br/>after the US close]
  D --> S[The daily scan]
  M --> W[Weekly research<br/>strategy tests per stock]
  W --> V[Three-way verdict<br/>beats / loses to / can't tell]
  S --> A[Web and iPhone apps]
  V --> A
  A --> U[Your private data<br/>reasons, lines, plan, journal]
  U --> N[Nightly checks<br/>your lines and your alerts]
  N --> A
```

## 1. The daily scan

Every weekday after the US market closes, a pipeline collects the day's prices
for every US stock and ETF, about 12,700 names. It runs the same trend rules
over all of them in one pass, with no hand-picking, and ranks the names that
turned that day. That list is what you see in Discover.

Two pieces of quiet work keep those prices honest:

- **Prices are settled.** The first copy of a day's prices comes before the
  closing auction. The next two runs fetch that day again, so the stored price
  is the final one.
- **Splits and spin-offs are handled.** When a company splits its stock, its
  whole price history is restated, so a 4-for-1 split never shows up as a 75%
  crash in a backtest.

## 2. The backtest engine

When you test a rule in the Strategy Lab, the engine replays it over real daily
prices:

- **The same code everywhere.** The rule that runs in your test is the same code
  that runs in the daily scan. There is one version of each strategy.
- **Always beside holding.** Every test also runs the plainest strategy there
  is, buying and holding the same stock with the same money, and shows both.
- **Long only.** Tests only buy and later sell.
- **Honest about thin results.** When a result rests on too few trades, or on
  one trade that made most of the gain, the Lab says so before the number.

## 3. Weekly research: does anything beat holding?

Once a week a research pipeline asks a harder question about each liquid stock:
*is any strategy worth using on it at all?*

1. It generates thousands of strategy variants and backtests them.
2. A fast model **triages** them, picking a shortlist worth a closer look.
3. A **real backtest confirms** the shortlist. The model only narrows the
   search; it never supplies the numbers you see.
4. Each stock gets one of three verdicts, with a confidence interval on its
   return above buy-and-hold: **beats holding**, **loses to holding**, or
   **can't tell yet**.

Each new version of the model must earn its place. It is scored on stocks it
never saw, and it replaces the model in use only when the whole confidence
interval of its score clears a fixed bar. If the run can't tell, the model
already in use stays.

## 4. The Analyst

The Analyst is an AI companion (powered by Anthropic's Claude) that answers
questions about stocks, sectors and ideas.

- **It answers from tools,** not from memory: prices, a stock's facts, the scan,
  the verdicts. Figures in its answers are checked against what those tools
  returned.
- **It explains; it doesn't advise.** It won't tell you to buy or sell.
- **It runs only with your consent,** and the consent screen says exactly what
  each AI feature sends.
- **Your plan's money figures are never sent to it.**

## 5. Your data

Your reasons, your lines, your plan and your journal are private to your
account: only you can read them through TradLyte, and no advertiser ever sees
them. Delete your account, and everything in it goes with it.

## 6. Nightly checks

Every night, two checks run for you:

- **Your lines.** For every reason you sealed with a line ("sell if it closes
  below its 200-day average", "sell if it falls 15%"), TradLyte checks the day's
  close. When a line is crossed, Needs you brings your own words back.
- **Your alerts.** Each saved strategy is replayed on its stocks. When its entry
  rule matches, or its exit rule matches a stock you hold, you get an email or
  an iPhone notification.

## Built with

React and TypeScript on the web, React Native on iPhone, Postgres with per-user
access rules, and a serverless data and research platform on AWS written in
Python.

---

<sub>This is education, not investment advice. Past performance doesn't predict
future results.</sub>
