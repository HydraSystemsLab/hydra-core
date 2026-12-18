# Hydra Systems

Hydra is a systematic trading research lab. We test trading ideas the way a
scientist tests a drug: the pass marks are set before the results exist, most
ideas fail, and every failure is logged.

This repository is our public record. It shows how we test, how many ideas
survive, and every time our safety controls had to step in. The strategies
themselves stay private.

## The research funnel

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/research-funnel-dark.svg">
  <img src="assets/research-funnel-light.svg" alt="Research funnel: 135 ideas tested, 19 beat random entries, 12 survived trading costs, 10 survived double costs, 4 were stable across settings, 2 passed unseen data" width="680">
</picture>

Since 4 December 2026 we have tested 135 distinct trading ideas, made up of
3,913 counted variants. Two survived every test so far. Both now go through a
forward test on a demo account before any real money is involved.

Most ideas die at the first gate: they do no better than random entries with
the same exits. The [research log](docs/research-log.md) has the full numbers
and is updated as the ledger grows.

## How an idea earns real money

Every idea has to clear these gates in order. Failing any one ends it.

1. **Beat random entries.** The idea must do clearly better than random trades
   that use the same exits, before any costs.
2. **Survive costs.** Spreads, commissions and overnight charges are included.
3. **Survive double costs.** Costs are doubled, to allow for bad fills.
4. **Stay stable.** Nearby settings must work too, not just one lucky value.
5. **Pass unseen data.** One final check on recent data that played no part in
   designing it. That data can only be used once.
6. **Forward test.** At least 21 days on a demo account, with real orders.
7. **Go live.** Only then, at a small, fixed risk per trade.

The more ideas we test in a family, the higher the bar each one must clear, so
luck cannot pass as skill. Details are in [how we test](docs/how-we-test.md).

## Where things stand

| Area | Status |
| --- | --- |
| Live trading | Not live yet. Planned after the forward test, early 2027. |
| Forward test | Starts January 2027 on a broker demo account. |
| Verified track record | None yet. Only third-party verified results will be published. |
| Products | Hydra Guard for MetaTrader 5, planned for early 2027. |

## What is in this repository

| Page | What it covers |
| --- | --- |
| [How we test](docs/how-we-test.md) | The gates, and the rules that keep the tests honest |
| [Research log](docs/research-log.md) | How many ideas we tested and where they died |
| [Risk log](docs/risk-log.md) | Every time a safety control stopped, refused or repaired something |
| [How risk is controlled](docs/how-risk-is-controlled.md) | The protections around live trading |
| [Track record](docs/track-record.md) | What counts as evidence, and where results will appear |
| [Products](docs/products.md) | Tools we plan to sell |
| [Why trading bots fail](docs/why-trading-bots-fail.md) | The failure modes we design against |
| [FAQ](docs/faq.md) | Common questions, including what stays private |

## What we do not claim

- We do not claim future profits. Tests describe the past under stated
  assumptions.
- We do not sell signals or give investment advice.
- We do not publish screenshots, self-reported returns or hand-picked periods.

Trading leveraged products carries a high risk of loss.

## Contact

For questions, open an issue. For security reports, see
[SECURITY.md](SECURITY.md).

Documentation is licensed under CC BY 4.0 and code under MIT. See
[LICENSE](LICENSE).
