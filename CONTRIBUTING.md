# Contributing

This repository is Hydra's public record. Corrections and clarity
improvements are welcome.

## Before you open a pull request

- Keep it public-safe: no strategy details, credentials, account details,
  server details, private file locations or logs.
- Write in plain English. If a sentence needs a glossary, rewrite it.
- Do not change the facts of a published risk event. Corrections are new
  records that point to the one they correct.

## Checks

Run these locally before opening a pull request:

```bash
python -m pip install -r requirements-docs.txt
python -m unittest discover -s tests
python scripts/validate_public_surface.py --check all
npm ci --ignore-scripts && npm run lint:markdown
```

The same checks run automatically on every pull request.

## Reporting problems

Open an issue for documentation problems. For anything security related, see
[SECURITY.md](SECURITY.md).
