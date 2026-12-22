# Design brief

The bar: the cleanest, simplest solution that solves the whole problem and leaves no debt behind. Reviewers look for where the change falls short of it; fixers write to it.

Read the standards docs, the callers and the neighbouring modules before judging. The diff alone cannot show whether a pattern already exists.

- **Simple**: look for the reframing that makes branches, flags, helpers or layers disappear, rather than moving them around. Every abstraction passes the deletion test: deleting it would spread complexity to its callers.
- **Consistent**: it follows the documented standards, and solves the problem the way this repo already does, using the existing helper, layer and naming. Cite the rule or the existing code. If that pattern is itself a hack, say so instead of copying it.
- **Root cause**: it fixes the problem where it starts. Suspect casts, null guards, retries, special cases and swallowed errors that hide a broken contract.
- **Single source of truth**: each fact is stored once, each question is decided in one place, and everything else is derived. Suspect mirrored state, synced copies, flags that can contradict each other, and old and new paths kept alive together.
- **Deterministic**: the result does not depend on timing or order. Suspect sleeps, polling, races, and tests that rely on real time, the network or shared state.

Take the overall approach as given; another reviewer judges it. Respect decisions recorded in ADRs.
