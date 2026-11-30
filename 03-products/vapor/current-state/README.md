# Current State

**Snapshot dated 2026-11-30. Draft for human review.** This page separates verified behavior from intended architecture; repository issues and source remain authoritative.

## Verified release state

- The standalone Vapor release workflow runs on Client dev. Run [#39](https://github.com/GHF-Studios/Vapor-Client/actions/runs/46150240859) built and staged Linux and Windows payloads, then passed package validation. It skipped signing/publication because that is restricted to main; that run published no stable release.
- The download feed still serves 0.5.0-pre-alpha-0.1.1. Linux install, repair, uninstall, and reinstall of that release were confirmed. Linux update and the new Windows candidate's install/update/repair/uninstall remain unproven.
- Client #3 remains open and active. Its gates are a signed release on the public feed and verified install/update/repair/uninstall lifecycle on both platforms. Vapor's standalone Player setup does not require Steam, Git, or Build Cache; launching the Steam-delivered Loo-Cast composition still uses Steam.

## Developer setup and managed tools

- Vapor #4 owns Developer source acquisition and managed Git. Linux Git 2.56.1 has been built with Vapor-managed inputs but remains cache-only pending redistribution review. Windows source/component/notice mapping is incomplete. No managed Git payload has been activated or published.
- The intended rule is that when Vapor provides a pinned tool, Vapor selects that managed realization rather than silently adopting a host-installed copy. Git-backed source operations belong behind Vapor's provider boundary and inside the canonical Vapor Superworkspace.
- This is separate from the Player install/launch path. Loo-Cast remains the content/game payload managed by Vapor, not a second Vapor bootstrap.

## Shared build snapshots

- Client #12 has core compatibility identity, signed archive verification, and local snapshot capture/activation groundwork with fixture-backed coverage. A restore-before-managed-build provider seam exists in source but is currently uncalled. It is not yet wired to a production caller.
- There is no production HTTP restore caller, Developer or CI restore hook, production trust pin, or measured cross-machine Cargo reuse result. The Build Cache server can verify and promote signed candidates, but no supported candidate is published. Client #13 owns portability measurement and remains gated on a real candidate.
- The intended model is one optional signed target-output seed for local Developer initialization and ephemeral CI. Compatible physical runners under the declared host, ABI, toolchain, and environment baseline share that same current snapshot; runner ID, user, home directory, and checkout path are not compatibility selectors. Offline continuation after initialization and cold-build fallback when a snapshot is missing or invalid are required behaviors, not yet end-to-end verified. The target snapshot does not include Cargo registry, index, or package source data; dependency acquisition is a separate path and has not been measured here.
- No branch-specific cache, continuous synchronization, or sccache lane is intended without evidence that the snapshot model leaves a concrete gap.
- Client #12 owns the shared restore/build path; Vapor-Platform-Server #3 owns candidate orchestration. The current Arch workstation is not the declared Ubuntu 22.04/glibc 2.35 Linux snapshot baseline. Windows snapshot activation is also unverified. A compatibility match does not establish that Cargo will reuse restored outputs.

## Primary sources

- [Client #3 — standalone releases](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Client #12 — shared snapshots](https://github.com/GHF-Studios/Vapor-Client/issues/12)
- [Client #13 — portability measurement](https://github.com/GHF-Studios/Vapor-Client/issues/13)
- [Vapor #4 — managed Git bootstrap](https://github.com/GHF-Studios/Vapor/issues/4)
- [Platform Server #3 — candidate orchestration](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3)
