# How We Test

Most trading ideas that look good on a chart are noise. Our job is to find out
which ones, cheaply and honestly, before any money is at risk. This page
explains the tests in plain English.

## The gates

An idea has to pass every gate, in this order. Failing one ends it.

| Gate | The question it answers | How it is checked |
| --- | --- | --- |
| 1. Beat random entries | Is there any signal at all? | The idea is compared with thousands of random trades that use the same exits on the same market. It must beat almost all of them before costs. |
| 2. Survive costs | Is the signal big enough to pay for itself? | Spreads, commissions and overnight financing are charged on every trade. |
| 3. Survive double costs | Does it still work if trading is more expensive than expected? | All costs are doubled. |
| 4. Stay stable | Is it real, or one lucky setting? | Settings near the chosen ones must also work. A lone spike fails. |
| 5. Pass unseen data | Does it work on data it has never seen? | One check on recent data that played no part in designing the idea. |
| 6. Forward test | Does it behave the same with real orders? | At least 21 days on a broker demo account, compared trade by trade with the test. |
| 7. Live | Does it hold up with real money? | Small, fixed risk per trade, with every safety control in place. |

## Rules that keep the tests honest

**The pass marks come first.** Gates, costs and settings are written down
before an idea is scored. Nothing is adjusted after seeing the result.

**Every variant is counted.** Testing 100 versions of an idea and keeping the
best one is a lottery, not research. We record every variant tried. The more
variants a family of ideas uses, the higher the statistical bar each one must
clear. The bar only ever goes up.

**Unseen data is used once.** Each market's most recent data is sealed while
ideas are designed. It is opened once, for the final check. After that it is
spent, and later ideas on that market go straight to forward testing instead.

**Fills are assumed to go against us.** When a price bar touches both a
strategy's stop and its target, we cannot tell which came first. We assume the
stop did. An idea that only works with lucky fills fails.

**Unknown costs are charged at the worst case.** If we do not know what a
broker charged on a particular night, we charge the worst plausible amount.

**One rescue attempt at most.** If an idea dies on costs but showed a real
signal, we may try one round of changes, chosen for a reason (for example,
trading less often) and declared before scoring. The rescue must also work on
a market it was not designed on. If it fails, the idea is closed.

**Failures stay in the log.** Nothing is deleted. The research log is how we
measure our own hit rate.

## What a pass does not mean

Passing every gate means an idea behaved well on past data, under the costs
and rules above, and in a short forward test. It does not mean it will make
money in future. Markets change and edges fade. Live strategies are compared
with their tests continuously and are switched off if they drift further than
luck would explain.

## Who decides

The tests are run by automated research tools and reviewed by a separate
checker. A person approves anything that touches live trading or unseen data.
No AI model decides or sizes trades.
