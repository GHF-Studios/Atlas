# Architecture Overview

**Direction snapshot — 2026-11-30. Draft for human review.** The boundaries below describe the intended design. They are not a claim that every path is implemented; see the [current-state evidence](../../current-state/README.md) and linked issues for what exists today.

## Product and installation

Vapor is a standalone client and environment manager for creating, composing, and launching content. Vapor Setup is intended to own installation, upgrade/downgrade, repair, role changes, normal removal, and an explicit full wipe of Vapor-owned state. Steam is an optional Loo-Cast distribution and launch path, not Vapor's installation home.

Vapor-managed applications, tools, sources, caches, logs, and outputs belong under Vapor's canonical managed locations, separate from the Loo-Cast install directory. The exact OS-specific paths are owned by Vapor source and lifecycle documentation.

## Player and Developer capabilities

- **Player:** install and launch the packaged Loo-Cast experience without first installing Vapor's development toolchain, Git, or Build Cache. Keep this release path independent from Developer setup.
- **Developer / Composer:** use Vapor role setup to provision source access, managed tools, and creation workflows. Creating or changing content requires Vapor; launching an already packaged composition does not.

These are distinct capability paths in one Vapor product. Loo-Cast content and game payloads remain managed by Vapor. Platform Server disaster recovery/bootstrap is a separate concern from the client installer.

## Tool and source ownership

Vapor should provide pinned versions of tools it promises to manage and invoke them through Vapor's provider boundary. A host-installed copy must not silently satisfy such a managed-tool requirement. Source checkouts belong in the canonical Vapor Superworkspace, and Git-backed operations go through Vapor's Git provider. The minimum supported OS substrate remains an explicit compatibility assumption; manage or provision additional tools where Vapor promises them.

## Shared Cargo snapshot — intended contract

The Build Cache is intended as a signed distribution mechanism for an optional Cargo target-output seed shared by local Developer initialization and ephemeral CI. It is not a compiler-result cache or workspace synchronization service. The target flow is:

1. Platform orchestration prepares a candidate with Vapor-managed source, tools, and Cargo.
2. Build Cache verifies and atomically publishes the current snapshot for a declared host/target compatibility identity.
3. Vapor's same restore/build path offers the optional seed to local Developer setup and ephemeral CI.
4. Vapor continues with ordinary managed Cargo. After initialization, a Developer workspace must not depend on Build Cache availability; a missing or invalid seed should allow a managed cold build.

This flow is **not yet wired end to end**. Core compatibility, signed archive verification, and local capture/activation groundwork exist with fixtures; the restore-before-build seam currently has no production caller. There is no production HTTP restore, Developer/CI integration, published supported candidate, or measured reuse result.

A target snapshot does not provide Cargo registry/index/package sources. Dependency acquisition is a separate responsibility and must be measured alongside snapshot transfer when evaluating total bootstrap time. Build Cache independence after initialization and cold-build fallback are acceptance requirements, not verified behavior today; they do not imply that all Cargo dependencies are locally available offline.

Only one current snapshot for a declared host/target baseline is intended. Branch history and continuous synchronization are out of scope. Cargo fingerprints determine actual artifact reuse, so compatibility identity alone is insufficient evidence. Validate different workspace paths and machines experimentally; until then, no portability or speed benefit is established. Keep sccache removed unless measurements identify a concrete need the target snapshot cannot address.

## Ownership map

| Concern | Owner |
| --- | --- |
| Standalone setup and Player release | [Vapor-Client #3](https://github.com/GHF-Studios/Vapor-Client/issues/3) |
| Managed Git and Developer source bootstrap | [Vapor #4](https://github.com/GHF-Studios/Vapor/issues/4) |
| Shared Developer and ephemeral-CI restore/build | [Vapor-Client #12](https://github.com/GHF-Studios/Vapor-Client/issues/12) |
| Candidate orchestration and publication request | [Vapor-Platform-Server #3](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3) |
| Cross-machine portability measurement | [Vapor-Client #13](https://github.com/GHF-Studios/Vapor-Client/issues/13) |

The Player path must not wait on managed Git or a published snapshot. Once initialized, a Developer workspace must not depend on Build Cache availability.
