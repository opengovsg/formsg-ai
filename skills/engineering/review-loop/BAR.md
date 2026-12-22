# The bar

The cleanest, simplest solution that solves the whole problem and leaves no debt behind. Reviewers look for where the change falls short of it; fixers write to it.

Read the callers and neighbouring modules before judging. The diff alone cannot show whether a pattern already exists.

- **Correct**: it does what the spec asks, including on failure paths. For a bug, trace the input that triggers it.
- **Simple**: look for the reframing that makes branches, flags, helpers or layers disappear, rather than moving them around. Every abstraction has a second real use today.
- **Consistent**: it solves the problem the way this repo already does, using the existing helper, layer and naming. If the existing pattern is itself a hack, say so instead of copying it.
- **Root cause**: it fixes the problem where it starts. Suspect casts, null guards, retries, special cases and swallowed errors that hide a broken contract.
- **Single source of truth**: each fact is stored once and everything else is derived from it. Suspect mirrored state, synced copies, flags that can contradict each other, and old and new paths kept alive together.
- **Deterministic**: the result does not depend on timing or order. Suspect sleeps, polling, races, and tests that rely on real time, the network or shared state.

Report only shortfalls with a concrete cost and a simpler or safer alternative. "I would have done it differently" is not a finding. No findings is a valid result.
