# Architecture Overview

**Direction snapshot — 2026-11-30. Draft for human review.** This page summarizes the intended boundaries; implementation and release evidence live in the linked repositories and issues.

## Product and installation

Vapor is a standalone client and environment manager for creating, composing, and launching content. Its setup application owns installation, upgrade/downgrade, repair, role changes, normal removal, and an explicit full wipe of Vapor-owned state. Steam is an optional Loo-Cast distribution and launch path, not Vapor's installation home.

Vapor-managed applications, tools, sources, caches, logs, and outputs belong under Vapor's canonical managed locations. They must not be stored in a Loo-Cast install directory. The exact OS-specific path layout is recorded in Vapor source and lifecycle documentation, rather than inferred here.

## Player and Developer capabilities

- **Player:** install and launch the packaged Loo-Cast experience without first installing Vapor's development toolchain, Git, or Build Cache. The standalone Player path must remain independent of Developer setup.
- **Developer / Composer:** use Vapor's role setup to provision source access, managed tools, and creation workflows. Creating or changing content requires Vapor; merely launching an already packaged composition does not.

These are separate capability paths in one Vapor product. Loo-Cast content and game payloads remain managed by Vapor; the Platform Server has its own disaster-recovery/bootstrap concern and is outside this client setup flow.

## Tool and source ownership

Vapor provides pinned versions of the tools it explicitly owns and invokes them through Vapor's provider boundary. An arbitrary system-installed copy must not silently satisfy a managed-tool requirement. Source checkouts belong in the canonical Vapor Superworkspace, and Git-backed operations go through Vapor's Git provider. The minimum host OS substrate remains an explicit compatibility assumption; additional tools are Vapor-managed when the product promises them.

## Shared Cargo snapshot

The Build Cache is a signed distribution mechanism for an optional Cargo target-output seed, not a compiler-result cache or workspace synchronization service:

1. Platform orchestration prepares a candidate on a capable runner using Vapor-managed source, tools, and Cargo.
2. Build Cache verifies and atomically publishes the current signed snapshot for a declared host/target identity.
3. Vapor uses the same restore/build API when initializing a local Developer workspace and an ephemeral CI workspace.
4. Vapor then runs ordinary managed Cargo. A local workspace remains usable offline after initialization; a missing or rejected snapshot falls back to a managed cold build.

Only one current snapshot per declared host/target baseline is intended. Branch-specific history and continuous syncing are out of scope. Cargo's own fingerprints and incremental behavior decide which restored outputs are reusable; compatibility assumptions must be checked by cross-machine experiments. No portability or speed benefit is established until those experiments measure reuse and rebuilds. sccache remains removed unless measured evidence shows a problem that a Cargo target snapshot cannot solve.

## Ownership map

| Concern | Owner |
| --- | --- |
| Standalone setup and Player release | [Vapor-Client #3](https://github.com/GHF-Studios/Vapor-Client/issues/3) |
| Managed Git and Developer source bootstrap | [Vapor #4](https://github.com/GHF-Studios/Vapor/issues/4) |
| Shared Developer and ephemeral-CI restore/build | [Vapor-Client #12](https://github.com/GHF-Studios/Vapor-Client/issues/12) |
| Candidate orchestration and publication request | [Vapor-Platform-Server #3](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3) |
| Cross-machine portability measurement | [Vapor-Client #13](https://github.com/GHF-Studios/Vapor-Client/issues/13) |

Player setup does not wait for managed Git or a published build snapshot. Build Cache availability is never required to continue an initialized Developer workspace.
