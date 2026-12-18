# Synthetic Risk Event Examples

Every file here is a made-up example that shows how a risk event record is
structured. None of them describes a real event, account or engine, and they
must never be copied into the real records as facts.

Each example sets `x-example-only: true`, and its summary starts with
"Synthetic example". The dates are arbitrary.

Check them with:

```bash
python scripts/validate_public_surface.py --check schemas
```

See [risk event records](../../risk-events/README.md) for what each field
means.
