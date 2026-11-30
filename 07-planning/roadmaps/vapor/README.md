# Vapor Roadmap

**Work-stack snapshot — 2026-11-30. Draft for human review; not a delivery schedule.** Repository issues own implementation and completion evidence.

## Integrated immediate program

The immediate program connects three separate responsibilities toward a standalone Vapor client and repeatable Developer setup:

1. **Standalone Player install and release — Vapor-Client #3.** Keep the packaged Player install, update, repair, remove, and full-wipe lifecycle independent of Steam, Git, and Build Cache.
2. **Developer bootstrap and managed tools — Vapor #4.** Establish Vapor-owned source acquisition and pinned tools behind their providers; do not silently adopt arbitrary host-installed copies.
3. **Shared build snapshot — Vapor-Client #12.** Provide one optional, signed Cargo target-output seed for both local Developer initialization and ephemeral CI. This is a one-time bootstrap aid, not ongoing synchronization or a replacement for managed Cargo builds.

The Build Cache Server's storage and verification boundary stays separate from candidate orchestration, which is owned by Vapor-Platform-Server #3. Portability is an experimental gate owned by Vapor-Client #13; no production snapshot, end-to-end restore path, or cross-machine reuse result is yet established.

## Boundaries and deferred work

- Player delivery must not wait on Developer tools or a build snapshot.
- After initialization, a Developer workspace must not depend on Build Cache availability. A missing or invalid seed should permit a managed cold build. These are acceptance behaviors, not end-to-end verified; this does not promise that all Cargo dependency sources are locally available offline.
- Platform Server disaster recovery/bootstrap is separate from the Vapor Client installer and is outside this immediate program.
- Do not add sccache, branch-specific snapshots, continuous cache sync, or broad root-command selector work without evidence and a deliberate scope update.
- Existing chapter order is historical context, not schedule. The active issue graph and current evidence are authoritative.

## Work owners

- [Vapor-Client #3 — standalone release lifecycle](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Vapor #4 — managed Git and Developer source bootstrap](https://github.com/GHF-Studios/Vapor/issues/4)
- [Vapor-Client #12 — shared Developer and ephemeral-CI restore/build](https://github.com/GHF-Studios/Vapor-Client/issues/12)
- [Vapor-Platform-Server #3 — snapshot candidate orchestration](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3)
- [Vapor-Client #13 — empirical portability measurement](https://github.com/GHF-Studios/Vapor-Client/issues/13)

Use the [current-state evidence page](../../../03-products/vapor/current-state/README.md) for the dated checkpoint and [architecture overview](../../../03-products/vapor/architecture/overview/README.md) for intended boundaries.
