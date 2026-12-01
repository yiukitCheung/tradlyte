<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="TradLyte app icon">
</p>

<h1 align="center">TradLyte</h1>

<p align="center"><b>Plan before you invest.</b></p>

<p align="center">
  <a href="https://tradlyte.com">tradlyte.com</a> ·
  <a href="https://apps.apple.com/app/tradlyte/id6780121732">iPhone app</a> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="docs/how-it-works.md">How it works</a>
</p>

---

TradLyte is an investing companion for people who pick their own stocks. It is
not a brokerage. It helps you test an idea before you put money on it, write
down why you bought, and hear your own reason again when the market moves.

The market is loud: tips, feeds, hot takes, red days. Most apps are built for
speed. TradLyte is built for the moment you need to think, and for one idea
that runs through every screen: **money is a means, not a trophy.** Remember why
you invest.

**Free while in beta.** On the web at [tradlyte.com](https://tradlyte.com) and
on [iPhone](https://apps.apple.com/app/tradlyte/id6780121732).

> This repository holds no product code. TradLyte's code is private. This is
> where we say what we are building, what has shipped and what comes next.

## Why

Canada's investment regulator asked investors what they would do in a 30% market
crash. **36% of 18–34-year-olds said they would sell, against 9% of people 65
and over.**<br>
<sub>Source: CIRO, *2024 Investor Survey*, p. 50.</sub>

Selling in a crash is rarely a plan. It is what happens when the reason you
bought is nowhere on the screen. TradLyte keeps that reason in front of you.

## How it works: one decision, six steps

| | Step | What happens |
|---|---|---|
| 1 | **Select** | Start from a short list, not 12,700 stocks. Every day our scan runs the same trend rule on every US stock and ETF. No hand-picking. You keep or pass each name. |
| 2 | **Test** | See it lose before it costs you. Test a rule on a stock against years of real market history, in plain English, always beside simply holding the stock. |
| 3 | **Seal** | Write down why, before the price has an opinion. One sentence, and the line that would make you sell. It locks with the date, so you can't rewrite it later. |
| 4 | **Hold** | Set your line, then stop watching. TradLyte checks your line every night, not every tick. |
| 5 | **Confront** | When the line is crossed, you hear yourself: not a headline, but your own words from a calmer day. Then you decide. |
| 6 | **Compound** | Each exit leaves a lesson. Your journal keeps what you learned, so the next decision starts smarter. |

<p align="center">
  <img src="assets/screens/02-select.jpg" width="200" alt="Select: the daily scan in Discover">
  <img src="assets/screens/03-test.jpg" width="200" alt="Test: a strategy tested beside simply holding">
  <img src="assets/screens/04-seal.jpg" width="200" alt="Seal: the reason and the sell line, locked">
</p>
<p align="center">
  <img src="assets/screens/06-confront.jpg" width="200" alt="Confront: your own words when the line is crossed">
  <img src="assets/screens/07-compound.jpg" width="200" alt="Compound: the lesson kept in the journal">
  <img src="assets/screens/01-today.jpg" width="200" alt="Today: the day at a glance">
</p>
<p align="center"><sub>App Store screenshots, October 2026, on a sample account.</sub></p>

## What's inside

- **Discover:** the day's scan, one card at a time. Keep a name for your
  watchlist or pass it. Beside it, the scan's own record, worst result next to
  the best.
- **Strategy Lab:** build a rule in four steps (setup, entry, exit, test) and
  run it on one stock or many. Every result sits beside simply holding.
- **Lessons:** a short lesson on a made-up chart for each indicator the Lab
  uses, so you know what a rule reads before you test it.
- **Journal:** your reasons, your exits and your lessons in one log, plus one
  question a day.
- **Your plan:** your goal, your net worth and your monthly check-ins on one
  page. It moves when you check in, never on market guesses.
- **The Analyst:** an AI companion on every page that answers from TradLyte's
  own data. It explains; it never tells you what to buy.
- **Strategy Alerts:** an email or an iPhone notification when a saved
  strategy's entry or exit rule matches one of its stocks.

## Our promises

What TradLyte will never do:

- **Touch your money.** TradLyte can't place trades and has no access to any
  brokerage account. A bank you choose to link is read-only.
- **Tell you what to buy.** It's research, not advice. A name the scan shows
  was flagged by our rules, and the decision stays yours.
- **Hide the misses.** The scan's record puts the worst result beside the best,
  and says so when there are too few to judge.
- **Sell your data.** No advertisers, and your records don't train our models.
  Delete your account and everything in it, any time.

The details are in our [privacy policy](https://tradlyte.com/privacy).

## An honest finding

We tested a set of trading strategies on 1,925 liquid US stocks, measuring each
on data held out from its own tuning. **For about half of them (51%), nothing we
tested beat simply buying and holding the stock.** For 43% we couldn't tell
either way. Only 5.6% came out ahead with confidence, and some of those are
likely luck.

So TradLyte doesn't hand you a "best strategy" for every stock. For each one it
says one of three things: *beats holding*, *loses to holding*, or *can't tell
yet*. Saying "nothing here beats holding" is the point.

<sub>Source: TradLyte's own research, September 2026. Combinatorial purged
cross-validation on held-out data, with a confidence interval on each stock's
return above buy-and-hold.</sub>

## Versions

| | Version | Date |
|---|---|---|
| iPhone | 1.0.2 | October 18, 2026 |
| iPhone | 1.0.1 | |
| iPhone | 1.0.0 (first release) | September 2026 |
| Web | updated continuously | latest: November 24, 2026 |

What changed, month by month: [CHANGELOG.md](CHANGELOG.md).

## Contact

Questions, feedback or a security report: **info@condvest.com**

---

<sub>This is education, not investment advice. Past performance doesn't predict
future results. © 2026 TradLyte. All rights reserved.</sub>
