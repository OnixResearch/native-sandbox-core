## ADDED Requirements

### Requirement: Complete sandbox profile
r[onix.native_sandbox.complete_profile] The core MUST require an explicit versioned profile that names every authority, isolation mechanism, executable fact, and resource limit.

#### Scenario: Complete profile passes
r[onix.native_sandbox.complete_profile.valid]
- GIVEN a supported profile with explicit roots, executable identity, namespace policy, syscall policy, environment, and positive limits
- WHEN the core admits the profile
- THEN it returns a deterministic sandbox plan and identity

#### Scenario: Missing limit fails
r[onix.native_sandbox.complete_profile.missing]
- GIVEN a profile that omits one required resource or cleanup limit
- WHEN the core admits the profile
- THEN admission fails without an execution plan

#### Scenario: Stale executable fact fails
r[onix.native_sandbox.complete_profile.executable]
- GIVEN an executable observation that does not match the profile identity
- WHEN the core admits the request
- THEN admission fails before process creation

### Requirement: Linux host preflight
r[onix.native_sandbox.host_preflight] The Linux shell MUST preflight every required kernel, namespace, filesystem, seccomp, and process-control mechanism before guest execution.

#### Scenario: Supported host passes
r[onix.native_sandbox.host_preflight.valid]
- GIVEN a host observation that satisfies the selected profile
- WHEN preflight runs
- THEN the shell can continue to sandbox setup

#### Scenario: Missing mechanism fails closed
r[onix.native_sandbox.host_preflight.missing]
- GIVEN a host without one required mechanism
- WHEN preflight runs
- THEN execution is denied without a reduced-security fallback

#### Scenario: Unsupported platform fails closed
r[onix.native_sandbox.host_preflight.platform]
- GIVEN a platform without the reviewed Linux implementation
- WHEN sandbox execution is requested
- THEN the shell returns an unsupported-platform denial

### Requirement: Namespace isolation
r[onix.native_sandbox.namespace_isolation] The Linux shell MUST create the exact user, mount, process, and network namespace profile before guest execution.

#### Scenario: Exact namespace plan starts
r[onix.native_sandbox.namespace_isolation.valid]
- GIVEN an admitted plan and a supported host
- WHEN the shell creates the sandbox
- THEN the guest starts only after every required namespace exists

#### Scenario: Partial namespace setup fails
r[onix.native_sandbox.namespace_isolation.partial]
- GIVEN setup that creates only part of the required namespace set
- WHEN the shell observes the setup error
- THEN the guest does not start and cleanup runs

### Requirement: Network denial
r[onix.native_sandbox.network_denial] The initial Linux profile MUST deny external network access through an isolated network namespace.

#### Scenario: External connection is denied
r[onix.native_sandbox.network_denial.external]
- GIVEN a guest that attempts an external network connection
- WHEN the guest runs under the initial profile
- THEN the connection cannot use a host network interface

#### Scenario: Input cannot enable network
r[onix.native_sandbox.network_denial.input]
- GIVEN guest arguments or environment entries that request network access
- WHEN the shell executes the admitted plan
- THEN those values cannot change the network namespace policy

### Requirement: Capability-based filesystem access
r[onix.native_sandbox.filesystem_capabilities] Every guest filesystem object MUST derive from a caller-opened directory capability and a no-follow capability-relative operation.

#### Scenario: Admitted relative object passes
r[onix.native_sandbox.filesystem_capabilities.valid]
- GIVEN a lexical path beneath an authorized directory capability
- WHEN the shell maps the object into the sandbox
- THEN the guest receives only the declared access mode

#### Scenario: Parent escape fails
r[onix.native_sandbox.filesystem_capabilities.parent]
- GIVEN a path with an ambient root, platform prefix, or parent escape
- WHEN `cap-root` admits the path
- THEN mapping fails before sandbox setup

#### Scenario: Symlink substitution fails
r[onix.native_sandbox.filesystem_capabilities.symlink]
- GIVEN a no-follow lookup that observes an escaping or substituted symlink
- WHEN the shell opens the object
- THEN the operation fails without following the link

### Requirement: Seccomp enforcement
r[onix.native_sandbox.seccomp] The Linux shell MUST install one compiled reviewed syscall profile with no-new-privileges before guest code executes.

#### Scenario: Allowed syscall continues
r[onix.native_sandbox.seccomp.allowed]
- GIVEN a guest syscall admitted by the selected profile
- WHEN the guest invokes it
- THEN seccomp does not deny that syscall

#### Scenario: Denied syscall is blocked
r[onix.native_sandbox.seccomp.denied]
- GIVEN a guest syscall outside the selected profile
- WHEN the guest invokes it
- THEN the kernel applies the reviewed denial action

#### Scenario: Payload cannot widen profile
r[onix.native_sandbox.seccomp.widen]
- GIVEN guest input that names an additional syscall
- WHEN the shell executes the plan
- THEN the input cannot modify the compiled profile

### Requirement: Explicit environment
r[onix.native_sandbox.explicit_environment] The shell MUST start from an empty environment and add only validated explicit entries from the admitted plan.

#### Scenario: Declared entry is present
r[onix.native_sandbox.explicit_environment.valid]
- GIVEN one admitted environment key and value
- WHEN the guest starts
- THEN the guest receives that exact entry

#### Scenario: Host entry is absent
r[onix.native_sandbox.explicit_environment.host]
- GIVEN a host environment entry that is not in the plan
- WHEN the guest starts
- THEN the guest does not receive that entry

#### Scenario: Denied loader key fails
r[onix.native_sandbox.explicit_environment.loader]
- GIVEN a profile entry for a denied loader or injection variable
- WHEN the core admits the profile
- THEN admission fails

### Requirement: Explicit resource limits
r[onix.native_sandbox.resource_limits] The shell MUST enforce admitted positive limits for CPU, memory, process count, wall time, input, output, polling, and teardown.

#### Scenario: Work within limits completes
r[onix.native_sandbox.resource_limits.valid]
- GIVEN a guest that stays within every admitted limit
- WHEN the shell executes it
- THEN the outcome records observed usage and the guest exit class

#### Scenario: Resource exhaustion is classified
r[onix.native_sandbox.resource_limits.exhausted]
- GIVEN a guest that exceeds one admitted resource limit
- WHEN the shell observes enforcement
- THEN the outcome records the matching resource-exhaustion class

#### Scenario: Output flood stays bounded
r[onix.native_sandbox.resource_limits.output]
- GIVEN a guest that writes beyond an output-stream limit
- WHEN capture reaches the limit
- THEN retained output stays bounded and the outcome records truncation

### Requirement: Process-tree cleanup
r[onix.native_sandbox.process_tree_cleanup] The shell MUST own, terminate, join, and observe the complete sandbox process tree before it reports a settled outcome.

#### Scenario: Descendants exit normally
r[onix.native_sandbox.process_tree_cleanup.valid]
- GIVEN a guest whose descendants exit before the guest
- WHEN the shell joins the sandbox
- THEN the outcome records complete cleanup

#### Scenario: Descendant survives deadline
r[onix.native_sandbox.process_tree_cleanup.leak]
- GIVEN a descendant that remains after the execution deadline
- WHEN teardown runs
- THEN the shell terminates the owned tree and records cleanup success or uncertainty

### Requirement: Structured redaction-safe outcomes
r[onix.native_sandbox.structured_outcomes] The component MUST return a closed outcome that separates setup, resource, guest, cancellation, truncation, and cleanup facts.

#### Scenario: Guest failure remains distinct
r[onix.native_sandbox.structured_outcomes.guest]
- GIVEN a guest that exits with a denied product exit code after successful setup
- WHEN the shell classifies the observation
- THEN the outcome records guest failure rather than sandbox setup denial

#### Scenario: Cleanup uncertainty remains visible
r[onix.native_sandbox.structured_outcomes.uncertain]
- GIVEN an observed guest exit followed by an unconfirmed cleanup operation
- WHEN the shell classifies the observation
- THEN the outcome is cleanup uncertain and not ordinary success

#### Scenario: Sensitive values stay absent
r[onix.native_sandbox.structured_outcomes.redaction]
- GIVEN paths, environment values, or output that contain a secret marker
- WHEN the component emits metadata
- THEN the structured outcome contains no raw secret marker

### Requirement: Negative sandbox fixtures
r[onix.native_sandbox.negative_fixtures] The repository MUST include negative behavior tests for every denied authority, setup error, limit, and cleanup path.

#### Scenario: Denial matrix remains complete
r[onix.native_sandbox.negative_fixtures.complete]
- GIVEN the reviewed sandbox profile
- WHEN the negative fixture suite runs
- THEN it covers path escape, network, syscall, environment, output, deadline, and descendant failures

### Requirement: Independent consumer pilots
r[onix.native_sandbox.consumer_pilots] Mantle and at least one independent consumer MUST pass behavior pilots before stable publication.

#### Scenario: Two consumers pass
r[onix.native_sandbox.consumer_pilots.valid]
- GIVEN Mantle and one Lattice, Animus, or Octet pilot
- WHEN both run the shared behavior cohort
- THEN both use the focused sandbox without product authority in the shared core

#### Scenario: Reduced-security adapter fails readiness
r[onix.native_sandbox.consumer_pilots.reduced]
- GIVEN a consumer adapter that skips one required mechanism
- WHEN release readiness is evaluated
- THEN the stable sandbox claim is denied

### Requirement: Immutable component source
r[onix.native_sandbox.source_revision] Cargo and Nix consumers MUST select the same immutable reviewed component revision.

#### Scenario: Source declarations agree
r[onix.native_sandbox.source_revision.agree]
- GIVEN Cargo and Nix declarations
- WHEN source validation runs
- THEN both declarations select the same full revision

### Requirement: Reviewed source inventory
r[onix.native_sandbox.source_inventory] The component MUST record every imported Mantle, `bounded-exec`, and `cap-root` mechanism and retained authority boundary.

#### Scenario: Imported source is attributable
r[onix.native_sandbox.source_inventory.complete]
- GIVEN the component source tree
- WHEN provenance validation runs
- THEN each imported mechanism maps to one reviewed source identity
