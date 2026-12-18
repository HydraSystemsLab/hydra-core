# Risk Event Records

Each file here is the full record behind one entry in the
[risk log](../docs/risk-log.md). Files are grouped by the year the event
happened and must match the [risk event schema](../schemas/risk-event.schema.json).

## What a record contains

| Field | Meaning |
| --- | --- |
| `title` | A short plain-English headline. |
| `occurred_at` | When the event happened, in UTC. |
| `recorded_at` | When the public record was written. It can be later. |
| `event_type` | The kind of event, such as a safety stop or a fix. |
| `public_summary` | What happened, in plain English. |
| `historical_context` | Extra detail that helps interpret the event. |
| `evidence` | What evidence supports the record, and what is withheld. |
| `after_state` | Whether trading was switched on or off afterwards. |

Every record ends with a reminder that it describes a past moment, not what is
allowed to trade today.

## Adding a record

1. Write the JSON file under the year the event happened, named after its
   `event_id`.
2. Run `python scripts/render_risk_event_index.py` to update the risk log.
3. Run `python scripts/validate_public_surface.py --check all` before opening a
   pull request.

Published records are not edited for facts. Corrections are new records that
point to the one they correct. Synthetic teaching examples live separately in
[`examples/risk-events`](../examples/risk-events/README.md) and never count as
history.
