## Context

Existing OnixResearch repositories separate process bounding, lexical path admission, and build sandboxing. None exposes one product-neutral security boundary for untrusted native workers.

The new component must make every authority and resource limit explicit. Process separation alone is not a sandbox.

## Decisions

### Decision: Split policy from operating-system effects

**Choice:** `native-sandbox-core` validates profiles, builds deterministic plans, and classifies observations. A Linux shell performs namespace, filesystem, seccomp, resource, and process effects.

**Rationale:** Policy and classification require direct tests without privileged host fixtures.

### Decision: Start with one fail-closed Linux profile

**Choice:** The first implementation supports one reviewed Linux namespace profile. Unsupported kernels and platforms return preflight denial.

**Rationale:** A portable fallback that removes security mechanisms would widen authority silently.

### Decision: Deny network by construction

**Choice:** The sandbox receives a new network namespace with no external interfaces. Network enablement requires a separate future profile and review.

**Rationale:** An empty application policy is not equivalent to operating-system network denial.

### Decision: Use directory capabilities

**Choice:** Callers open and authorize filesystem roots. The shell uses capability-relative, no-follow operations and `cap-root` lexical admission.

**Rationale:** Host paths must not become ambient authority inside the worker.

### Decision: Apply seccomp after setup

**Choice:** The shell installs a reviewed syscall profile with no-new-privileges before guest execution. Input cannot add syscalls.

**Rationale:** Namespace isolation does not constrain all kernel attack surfaces.

### Decision: Require every limit

**Choice:** Profiles include named positive limits for wall time, CPU, address space or memory, processes, input, output streams, polling, and teardown.

**Rationale:** A missing limit must not become an unlimited default.

### Decision: Clear the environment

**Choice:** The shell starts from an empty environment and adds only validated explicit entries. Duplicate keys and denied loader variables fail closed.

**Rationale:** Inherited environment state can grant hidden filesystem, credential, locale, or loader authority.

### Decision: Own the full process tree

**Choice:** The shell combines process-group ownership with the admitted namespace or control group. It terminates and joins descendants before returning a settled result.

**Rationale:** A direct-child result cannot establish cleanup of descendants.

### Decision: Preserve uncertainty

**Choice:** Cleanup, deadline, and post-effect observation errors produce explicit uncertain outcome classes. The shell never changes them into ordinary guest failure or success.

**Rationale:** A visible exit code can coexist with leaked descendants or incomplete cleanup.

## Risks / Trade-offs

- Kernel and sandbox-tool behavior remain trusted platform dependencies.
- Rootless namespace support varies by host policy.
- Strict loader and filesystem rules can reject existing tools.
- A passing result proves the selected controls were observed. It does not prove kernel integrity, guest correctness, or hermeticity against unknown kernel defects.
