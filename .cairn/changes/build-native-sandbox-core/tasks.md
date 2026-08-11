## Phase 1: Source and host baseline

- [ ] [serial] r[onix.native_sandbox.source_inventory] Record Mantle, `bounded-exec`, and `cap-root` source identities, boundaries, and reusable functions.
- [ ] [serial] r[onix.native_sandbox.host_preflight] Define the supported Linux capability matrix and negative host fixtures.
- [ ] [serial] r[onix.native_sandbox.source_revision] Create the core and shell packages with immutable Cargo and Nix source identities.

## Phase 2: Functional core

- [ ] [serial] r[onix.native_sandbox.complete_profile] Implement complete profile admission with named positive limits and explicit authority.
- [ ] [serial] r[onix.native_sandbox.namespace_isolation] Build deterministic namespace and mount plans.
- [ ] [serial] r[onix.native_sandbox.filesystem_capabilities] Build capability-relative filesystem plans and path denials.
- [ ] [serial] r[onix.native_sandbox.seccomp] Admit compiled syscall profiles and deny payload-selected widening.
- [ ] [serial] r[onix.native_sandbox.explicit_environment] Implement clear-environment planning and denied-key checks.
- [ ] [serial] r[onix.native_sandbox.structured_outcomes] Implement stable outcome and uncertainty classification.

## Phase 3: Linux shell

- [ ] [serial] r[onix.native_sandbox.network_denial] Implement and probe new-network-namespace denial.
- [ ] [serial] r[onix.native_sandbox.resource_limits] Apply CPU, memory, process, time, input, output, and teardown limits.
- [ ] [serial] r[onix.native_sandbox.process_tree_cleanup] Implement process-tree termination, join, and leak observation.
- [ ] [parallel] r[onix.native_sandbox.negative_fixtures] Add escape, network, syscall, environment, output-flood, timeout, and descendant-leak tests.

## Phase 4: Pilots and release

- [ ] [serial] r[onix.native_sandbox.consumer_pilots] Cut Mantle over to the focused component and add one independent consumer pilot.
- [ ] [parallel] r[onix.native_sandbox.structured_outcomes.redaction] Add redaction tests for paths, environment values, and captured output.
- [ ] [serial] r[onix.native_sandbox.source_revision] Run Linux behavior probes, repository checks, Cairn validation, and all change gates.
