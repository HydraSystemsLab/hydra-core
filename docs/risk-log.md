# Risk Log

Every automated trading system has things go wrong. This log records each
time one of our safety controls had to act: it stopped trading, refused
something unsafe, was repaired, or let trading restart only after checks
passed.

Most entries are the controls working as designed. None of them is a
performance record, and an old entry says nothing about what is allowed to
trade today.

## How to read it

| Type | Meaning |
| --- | --- |
| Safety stop | A control switched trading off because something could not be trusted. |
| Paused | A run was halted before it could act. |
| Restarted after checks | Trading was switched back on only after recovery checks passed. |
| Fix | A fault in a control was repaired and verified. |
| Rule breach caught | A rule was broken, and the breach was caught and contained. |
| Manual action | A person stepped in outside the automated path. |
| Risk limit breach | A configured risk limit was exceeded. |

Times are UTC. Entries on the same day usually describe one incident: the
stop, the fix and the restart. Each entry links to its full record, which also
says what evidence supports it and what is withheld.

## Entries

<!-- BEGIN GENERATED STRUCTURED EVENT INDEX -->

| Date (UTC) | Type | Event | What happened | Details |
| --- | --- | --- | --- | --- |
| `2026-07-09 20:14:28` | Fix | Old program files retired | Outdated program files lost any power to affect trading. They are kept only as a historical record. | [JSON](../risk-events/2026/HRE-2026-07-STALE-RUNTIME-ARTIFACT-RETIREMENT.json) |
| `2026-07-11 09:39:48` | Fix | Order handling hardened | Order handling was made safer: every order is traceable, only one component may send orders, a retried order cannot be placed twice, and unclear outcomes are kept for review instead of being guessed. | [JSON](../risk-events/2026/HRE-2026-07-PRIVATE-DIGITAL-OPERATIONAL-REPAIR.json) |
| `2026-07-25 09:08:11` | Fix | Risk system recovered in a safe mode | After a fault, the risk system was brought back in a mode that cannot send orders or be promoted to live use. | [JSON](../risk-events/2026/HRE-2026-07-RISK-PLANE-NONROUTING-RECOVERY.json) |
| `2026-08-26 11:02:17` | Manual action | Old trading program switched off | An older program that was still able to trade was switched off and removed. A later check confirmed it had not come back. | [JSON](../risk-events/2026/HRE-2026-08-LEGACY-RUNTIME-AUTHORITY-REMOVED.json) |
| `2026-08-27 11:43:13` | Fix | Price feed with bad timestamps fixed | A price feed sometimes reported times that ran backwards. Those prices were isolated and corrected in a read-only area, with trading disabled throughout. | [JSON](../risk-events/2026/HRE-2026-08-GATEWAY-TIMESTAMP-INTEGRITY-REPAIR.json) |
| `2026-09-12 00:54:11` | Fix | Stricter checks before any trade | Before any trade could be accepted, the supervisor began requiring a confirmed account state, a current list of open positions, a recorded reservation for the trade, and explicit operator controls. | [JSON](../risk-events/2026/HRE-2026-09-ACCOUNT-BOUND-GUARDIAN-ADMISSION.json) |
| `2026-09-15 07:38:11` | Fix | Gaps in monitoring now block trading | If monitoring loses its data source or misses a stretch of time, the system is no longer treated as ready to trade that day, and the cause is kept for the recovery review. | [JSON](../risk-events/2026/HRE-2026-09-HEARTBEAT-CONTINUITY-INVALIDATION.json) |
| `2026-09-18 15:59:31` | Manual action | Supervisor given the power to veto trades | The supervisor moved from watching only to actively blocking trades that fail its checks. Position sizing stayed with the trading engine. | [JSON](../risk-events/2026/HRE-2026-09-SUPERVISORY-ENFORCEMENT-PROMOTION.json) |
| `2026-09-20 15:47:13` | Manual action | Outdated fixed limits replaced | Old fixed-amount limits were retired. The percentage-based limits and existing loss locks stayed in force. | [JSON](../risk-events/2026/HRE-2026-09-RISK-POLICY-CONSTRAINT-CORRECTION.json) |
| `2026-09-21 02:07:41` | Safety stop | Trading stopped after an unclear connection | The connection to the trading platform became uncertain, so the system stopped treating itself as ready and required a full recovery check. | [JSON](../risk-events/2026/HRE-2026-09-CONNECTION-CONTINUITY-DISARM.json) |
| `2026-09-21 07:57:39` | Fix | Connection recovery verified | Recovery was approved only after checks showed no open positions, a complete record of the outage, intact risk records, the correct account, and a fresh response from the platform. | [JSON](../risk-events/2026/HRE-2026-09-EVIDENCE-BOUND-CONNECTION-RECOVERY.json) |
| `2026-09-21 14:07:41` | Safety stop | Trading stopped after garbled platform replies | Replies from the trading platform could not be read reliably. This was treated as a separate incident and the system stopped treating itself as ready. | [JSON](../risk-events/2026/HRE-2026-09-RESPONSE-FRAMING-CONTINUITY-DISARM.json) |
| `2026-09-21 15:27:29` | Fix | Recovery from garbled replies verified | A sealed record confirmed that positions and records matched and that the connection was sound again. | [JSON](../risk-events/2026/HRE-2026-09-RESPONSE-FRAMING-RECOVERY.json) |
| `2026-09-21 16:00:00` | Rule breach caught | Test sizing value reached a live check | A trade size from a test-only calculator wrongly replaced the engine's real size in a safety check. The check rejected the requests, so seven proposed trades were refused and none were placed. | [JSON](../risk-events/2026/HRE-2026-09-SHADOW-SIZING-AUTHORITY-VIOLATION.json) |
| `2026-09-21 23:23:25` | Safety stop | Planned pause triggered a safety stop | Pausing a component for maintenance caused a timeout, and the system correctly stopped and required a full recovery check, as designed. | [JSON](../risk-events/2026/HRE-2026-09-MAINTENANCE-TRANSPORT-DISARM.json) |
| `2026-09-22 07:02:21` | Fix | Maintenance recovery verified | Recovery was approved the same day after checks covered the exact outage, open positions, complete history, pending requests, risk records, the account, and a fresh response from the platform. | [JSON](../risk-events/2026/HRE-2026-09-MAINTENANCE-TRANSPORT-RECOVERY.json) |
| `2026-09-22 07:07:21` | Fix | Sizing check fixed | The supervisor was corrected to check the engine's real trade size. The test-only calculator was kept for observation only. This was verified by replaying past data, with no test trade. | [JSON](../risk-events/2026/HRE-2026-09-NATIVE-SIZING-BOUNDARY-REPAIR.json) |
| `2026-09-22 07:07:36` | Restarted after checks | Trading restarted after checks | After the recovery was verified, normal trading controls were switched back on. | [JSON](../risk-events/2026/HRE-2026-09-MAINTENANCE-TRANSPORT-REARM.json) |
| `2026-10-25 01:57:00` | Safety stop | Old engine stopped itself after an unclear order | An older strategy program could not confirm what happened to an order in time, so it stopped taking new trades and froze its records until checked. The practice account was flat. | [JSON](../risk-events/2026/HRE-2026-10-LIFECYCLE-TIMEOUT-QUARANTINE.json) |
| `2026-10-28 22:17:10` | Safety stop | Old trading server stopped itself | An older trading server missed its health check and locked itself out of trading rather than run unsupervised. The account was flat. The alert was sent but missed, and was found five days later. | [JSON](../risk-events/2026/HRE-2026-10-EXECUTION-HOST-HEARTBEAT-LATCH.json) |
| `2026-11-02 07:12:16` | Paused | Unapproved platform update blocked | The trading platform updated itself automatically. Because the new version had not been approved, the system refused to log in or run. | [JSON](../risk-events/2026/HRE-2026-11-PLATFORM-UPDATE-HASH-HOLD.json) |
| `2026-11-02 07:33:39` | Fix | Platform update tested and approved | The new platform version was verified, the trading program was rebuilt, and all checks passed before the update was approved. | [JSON](../risk-events/2026/HRE-2026-11-PLATFORM-UPDATE-REQUALIFIED.json) |
| `2026-11-02 08:04:41` | Paused | Old price refused during a demo test | During a demo test, a safety check was handed a price several seconds old. It refused, the test run stopped, and no trade request was sent. | [JSON](../risk-events/2026/HRE-2026-11-STALE-QUOTE-FLOOR-REFUSAL.json) |

<!-- END GENERATED STRUCTURED EVENT INDEX -->

## Rules for this log

- Entries are added when a safety control changes behaviour, stops or restarts
  trading, or is repaired.
- Published facts are not rewritten. Corrections are added as new, linked
  entries. In December 2026 the titles and summaries were reworded into plain
  English with no change to any fact; the original wording is in the
  repository history.
- Private details such as accounts, amounts, thresholds and logs are withheld.
  Each record says what was withheld.
- Leaving something out of this log does not prove nothing happened. It is a
  reviewed public summary, not a complete incident register.

Entries from February to June 2026, before this format existed, are kept
unchanged in the [archive](risk-log-archive-2026-h1.md).

The table above is generated from the records in
[`risk-events/`](../risk-events/README.md) by
`python scripts/render_risk_event_index.py`. The checks fail if it is out of
date.
