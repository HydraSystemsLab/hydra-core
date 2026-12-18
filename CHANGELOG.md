# Changelog

## 0.2.0 (18 December 2026)

A full rewrite of the public repository, from a governance specification into
a plain-English public record.

### Added

- New README with the research funnel, the test gates, and current status.
- [How we test](docs/how-we-test.md): the gates and the rules that keep tests honest.
- [Research log](docs/research-log.md): ideas tested and where they failed, with the ledger fingerprint.
- [Products](docs/products.md) page for Hydra Guard.
- Research funnel graphics for light and dark themes.
- Plain-English `title` field for risk event records.
- LICENSE: CC BY 4.0 for documentation, MIT for code.

### Changed

- Risk log moved to [docs/risk-log.md](docs/risk-log.md). Titles and summaries
  of all 23 records were reworded into plain English. No facts, dates, event
  types or evidence fields changed; the original wording is in the repository
  history.
- The February to June 2026 entries moved unchanged to their own
  [archive page](docs/risk-log-archive-2026-h1.md).
- Track record, risk controls, FAQ, security and contributing pages rewritten
  in plain English.
- Validation checks updated for the new layout.

### Removed

- The architecture, governance, operations, product, status and release-notes
  folders, the glossary, the documentation map and the dated public posture
  records. Their useful content was folded into the new pages, and everything
  removed remains in the repository history.

## 0.1.0 pre-alpha (superseded)

### Added

- plain-English front door in the README with reader paths for investors, traders and engineers
- `overview/` pages for non-engineers: what Hydra is, how risk is controlled, track record policy, FAQ
- Hydra Guard in the public surface registry and glossary, with a Guard versus Guardian naming note
- founder and enquiries sections
- canonical dated public operating posture in Markdown and JSON with a strict schema
- public surface registry and planned Hydra Quant private-alpha contract
- conceptual Hydra Control Room specification with explicit sanitization boundaries
- five-tier public evidence policy and compact result-card contract
- multi-axis trust, permission, lifecycle, and operating-mode model
- structured risk-event V1 schema, contract, and synthetic examples
- expanded failure modes and public threat model
- repository security and contribution policies, issue and pull request templates
- documentation validator, tests, and read-only quality workflow
- proposed `v0.1.0-pre-alpha.2` release notes
- validated `risk-events/YYYY/` publication store and 18 reviewed structured events
- material-change and monthly risk-event review process with sanitized issue coordination
- weekly dated-posture freshness enforcement

### Changed

- removed unverified changing engine, model, and account-posture claims from evergreen architecture
- clarified Hydra Systems, Core, Quant, Guardian, Predict, and Ember public classifications
- contextualized the preserved legacy risk-event ledger as historical and non-authorizing
- replaced absolute safety language with bounded enforcement language
- separated release posture, versioning semantics, and ledger policy responsibilities
- added advisory-authority and maintenance-transport recovery contracts
- renewed the public-user posture through its next dated review boundary

### Not Changed

- no private strategy or execution implementation was published
- no public-user broker connection, order submission, or live execution was enabled
- no license, tag, or GitHub release was created
