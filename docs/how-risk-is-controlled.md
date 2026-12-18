# How Risk Is Controlled

We assume that losses and failures will happen. The controls aim to keep each
one small, visible and recoverable.

## Three parts that check each other

Think of Hydra as an autopilot with circuit breakers.

1. **The strategies** decide what to trade, by fixed rules that have passed
   every test in [how we test](how-we-test.md).
2. **The executor** places each order through MetaTrader 5 with a stop-loss
   attached, so every trade has a maximum loss before it opens.
3. **The supervisor** is separate from both. It checks every proposed trade
   against risk limits and system health, and can refuse a trade, stop trading
   for the day, or switch trading off entirely. Strategies cannot overrule it.

## Layers of protection

| Layer | What it does |
| --- | --- |
| Per-trade limit | Every trade opens with a stop-loss held at the broker. |
| Exposure caps | Limits on how much can be at risk at once, per market and in total. |
| Loss limits | Trading stops for the day, or entirely, as losses approach a threshold. |
| Fail closed | Old prices, missing data or unclear records stop new trading. |
| No silent restarts | Restarting or waiting never switches trading back on by itself. |
| Approved changes only | Software and platform updates are blocked until tested and approved. |
| No AI in the order path | No AI model decides, sizes or places trades. |

Our own limits are set tighter than any broker or prop firm rule we trade
under, so normal bad days stay well inside the line.

## When something goes wrong

1. **Stop.** New trading halts for the affected part of the system.
2. **Keep the evidence.** Logs and records are preserved.
3. **Reconcile.** Our records are checked against the broker's.
4. **Review.** A person decides what happened and approves the fix.
5. **Record.** The event goes into the private log and, without private
   details, into the public [risk log](risk-log.md).
6. **Restart deliberately.** Only after the checks pass.

## Limits of these controls

Controls reduce risk; they do not remove it. Markets can gap past a stop, a
broker can fail, and software can have faults nobody has found yet. See
[why trading bots fail](why-trading-bots-fail.md) for the failure modes we
design against.
