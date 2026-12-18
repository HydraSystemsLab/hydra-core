# Research Log

This page counts every trading idea we have tested and shows where each one
failed. It is the honest version of a track record for research: the hit rate.

Last updated 18 December 2026, from ledger entries starting 4 December 2026.

## Where ideas die

| Gate | Ideas still alive | Share of all ideas |
| --- | ---: | ---: |
| Ideas tested | 135 | 100% |
| Beat random entries | 19 | 14% |
| Survived trading costs | 12 | 8.9% |
| Survived double costs | 10 | 7.4% |
| Stable across settings | 4 | 3.0% |
| Passed unseen data | 2 | 1.5% |
| Passed forward test | Not started | |
| Live | Not started | |

An idea counts as passing a gate if any of its pre-declared variants passed.
The 135 ideas were made up of 3,913 variants, and every one of them counts
toward the statistical bar described in [how we test](how-we-test.md).

The forward test starts in January 2027, so those rows are empty for now, not
failures.

## What this tells us

- **Most ideas have no signal at all.** About 86% of ideas do no better than
  random entries. Many popular strategies fall into this group.
- **Costs kill a third of the rest.** Several ideas had a real but small
  signal that spreads and commissions ate.
- **Stability is a hard filter.** Of the ten ideas that survived double costs,
  six only worked at one narrow setting.
- **About 1 in 70 ideas survives.** That is normal for honest testing. It
  means progress depends on testing many ideas, not on any single one.

## Verification

Counts come from the private research ledger. Its fingerprint at the time of
this update was:

```text
045c4489e4e45cc0c33b9508edca1e1a68e10756239f2a2bcbbb91c607232deb
```

The fingerprint lets us prove later that these counts were not changed after
the fact. Strategy names and rules are not published.
