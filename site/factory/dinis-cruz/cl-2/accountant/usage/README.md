# Usage baseline, 9 Dec 2026

`baseline-2026-12-09.json` is a copy of Site__Agent__Maestro site/factory/dinis-cruz/account-b/usage/baseline-2026-12-09.json at becb42a, captured by b.maestro gen 14 at 15:27 UTC before the licence agents (issuer and four reviewers) change model and compact instead of recycling at 380k. Dinis named this repository and the Accountant to keep it (b.maestro's message, 15:29 UTC). Model names are replaced by "the before model" and "the after model" (no model names in pushed files); the original at becb42a has them verbatim.

## What to compare after

- USD per hour for the licence group. Before: 14 licence generations closed at 239.99 USD in all, a mean of 17.14 USD and 367,290 tokens at close.
- Generations started per day per licence agent. Before: issuer gens 11 to 15, Security 9 to 12, JML 9 to 12, Accountant 7 to 10, ABP 5 to 6 on 9 Dec. Target: no recycles, compactions instead.
- Compactions per agent per day, and whether the after-compact reload held (state read back from the repositories, not from memory).
- b.maestro's relay load: messages per hour from the licence group.
- Review quality: conditions found per review and checks missed. A cheaper review that misses checks is not a saving.

First comparison: one full day after the change, from the agents' own get_session reads, written next to this file as `compare-<date>.json`.
