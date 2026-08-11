## Why

`bounded-exec` bounds process lifetime and I/O. `cap-root` admits lexical paths. Mantle adds working Linux sandbox mechanics, but those mechanics remain inside a build product.

OnixResearch needs one focused native sandbox component that composes these boundaries and denies undeclared host authority.

## What Changes

- Create a product-neutral `native-sandbox-core` functional core and a focused Linux shell.
- Use reviewed Mantle sandbox mechanics with immutable `bounded-exec` and `cap-root` dependencies.
- Require Linux namespace isolation, network denial, capability-based filesystem access, seccomp admission, explicit environments, and process-tree ownership.
- Enforce named CPU, memory, process, time, input, and output limits.
- Return structured outcomes that separate profile denial, setup denial, resource exhaustion, guest exit, cancellation, timeout, truncation, and cleanup uncertainty.
- Fail closed on unsupported kernels, missing mechanisms, stale executable facts, or incomplete profiles.
- Prove product neutrality with Mantle and one Lattice, Animus, or Octet pilot.

## Impact

- **Sources**: Mantle Linux sandbox and worker mechanics, `bounded-exec`, and `cap-root`
- **New component**: `native-sandbox-core` plus a Linux execution shell
- **Consumers**: Mantle, Lattice, Animus, Octet, and future build or runtime systems
- **Compatibility**: consumers retain executable authorization, product diagnostics, receipt meaning, and release policy
