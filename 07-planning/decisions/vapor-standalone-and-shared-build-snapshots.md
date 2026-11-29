# Vapor standalone setup and shared build snapshots

Status: accepted direction; implementation and evidence remain in repository issues. Recorded 2026-11-29.

## Product boundary

- Vapor Client setup is a standalone per-user product for install, update, repair, role change, and uninstall. Steam is optional for obtaining Vapor and remains the Loo-Cast distribution/launch surface. Player launch of installed content must not require Git, Cargo, source checkout, or Build Cache availability.
- Developer setup is a separate Vapor-managed capability that provisions tools and sources under canonical Vapor homes. It does not gate Player setup.
- Rebuilding the Platform Server after catastrophic host/data loss is a third bootstrap problem and is out of the current Client milestone. Loo-Cast content is managed by Vapor and has no independent bootstrap here.

## Ownership of the host and tools

- The host operating system owns the kernel, libc, drivers, graphics stack, and its package database. Vapor declares its minimum supported host baseline and reports unmet prerequisites. Normal per-user Linux setup uses XDG locations and needs no sudo or silent package-manager mutation. Native distro packages may later wrap the same manager.
- Vapor owns the versions of tools and runtimes it explicitly provides. Normal setup, CI, and managed operations use those pinned Vapor realizations even when the host has a matching installation; ambient host copies do not satisfy readiness or reproducibility. Source checkouts live under the canonical Vapor Superworkspace, separate from installed app and User Data paths.
- Tool acquisition, verification, readiness/repair, and invocation belong behind Vapor. Cargo keeps its specialized managed-toolchain and target-directory contract. Generalize other tool support only around real consumers.

## Shared signed build snapshot

- One current signed Cargo target-directory snapshot per supported target is a bootstrap seed for both Developer environments and ephemeral CI. Both use the same Vapor restore and managed-build path. Once restored, a local workspace remains usable with the server offline; CI has a cold Vapor-managed build fallback. No supported target is configured or published yet.
- Build Cache Server owns opaque snapshot bytes, signature/identity verification, atomic promotion, and factual availability. Platform owns candidate scheduling/execution and durable build-operation state. Vapor owns identity evaluation, safe restore, local diagnostics, source/tool policy, and Cargo invocation.
- Desired, building, and last-published identities may temporarily differ. A new candidate never removes the last verified publication before successful validation and atomic promotion. Build-operation status is not snapshot status.
- Keep compatibility strict and publication simple: no historical snapshot pool, branch-specific snapshot selection, continuous sync, workspace policy in the cache server, or distributed per-compile cache. Source/build provenance should be recorded, but do not automatically make source branch or commit a compatibility selector; Cargo may invalidate changed units after restore.
- Exclude physical runner ID, username, home, checkout path, and CI job ID from compatibility identity. The builder-environment digest describes stable artifact-relevant inputs, tolerates different ephemeral instances of a compatible environment, and distinguishes unsupported host ABI/tool inputs. Target triple and lockfiles alone do not prove portability.
- A Cargo target directory can contain host-built build-script and proc-macro outputs, especially during cross-compilation. Test those outputs across distinct compatible builder instances and establish that Cargo safely reuses or invalidates them before production publication; encode or partition host-specific artifacts only if evidence requires it.
- Cargo fingerprint invalidation is safe loss of reuse, not presumed corruption. Measure actual reuse and setup time; do not assume path or timestamp normalization guarantees portability.
- Do not ship an sccache/WebDAV compiler-result lane unless portability measurements identify a specific Cargo-target-snapshot gap that it uniquely solves.

## Work owners and evidence

- [Vapor-Client #3](https://github.com/GHF-Studios/Vapor-Client/issues/3): signed standalone Player setup and cross-platform lifecycle.
- [Vapor #4](https://github.com/GHF-Studios/Vapor/issues/4): managed Git for Developer source bootstrap; related to Client #3 but not a Player gate.
- [Vapor-Platform-Server #3](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3): candidate orchestration and atomic publication through Build Cache.
- [Vapor-Client #12](https://github.com/GHF-Studios/Vapor-Client/issues/12): one restore/build API for Developer setup and ephemeral CI; the approved runner Git seed remains temporary.
- [Vapor-Client #13](https://github.com/GHF-Studios/Vapor-Client/issues/13): queued empirical portability and performance evidence across distinct clean machines; blocked by Client #12 and Platform-Server #3 until a real snapshot can be restored.

The portability gate compares cold build against download, verification, extraction, and post-restore build; records actual reuse/invalidation; tests a source edit and offline use; and smoke-checks correctness on every declared target baseline. CI must use different compatible runner instances through the same restore path. Extend Linux distribution coverage only when the support contract includes it. Accept partial reuse when total setup improves; do not invent thresholds before measuring a cold baseline.

## Out of scope for this decision

Platform disaster-recovery installer, APT/RPM/AUR/AppImage adapters, privileged package-manager orchestration, Workshop taxonomy/republication, Steam depot cleanup, branch protection cleanup, a generalized package-manager framework, historical snapshots, distributed compilation, and sccache remain separate or deferred. The pre-alpha compatibility track remains pinned at 0.5.0-pre-alpha followed by the three-part inner SemVer, as recorded in the versioning policy.
