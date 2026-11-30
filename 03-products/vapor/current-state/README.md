# Current State

**Snapshot dated 2026-11-30. Draft for human review.** This page separates verified behavior from the intended architecture; repository issues and source remain authoritative.

## Verified release state

- The standalone Vapor release workflow runs on Client dev. Run [#39](https://github.com/GHF-Studios/Vapor-Client/actions/runs/46150240859) built and staged the Linux and Windows payloads, then passed package validation. It skipped signing/publication because that is restricted to main; no stable release was published by that run.
- The download feed still serves 0.5.0-pre-alpha-0.1.1. Linux install, repair, uninstall, and reinstall of that release were confirmed; Linux update and the new Windows candidate's install/update/repair/uninstall remain unproven.
- Client #3 remains open and active. Its completion gates are a signed release on the public feed and a verified install/update/repair/uninstall lifecycle on both platforms. Player setup and launch do not require Steam, Git, or Build Cache.

## Developer setup and managed tools

- Vapor #4 owns Developer source acquisition and managed Git. Linux Git 2.56.1 has been built with Vapor-managed inputs but remains cache-only pending redistribution review; Windows source/component/notice mapping is also incomplete. No managed Git payload has been activated or published.
- When Vapor provides a pinned tool, Vapor selects that managed realization rather than silently adopting a host-installed copy. Git-backed source operations remain behind Vapor's provider boundary and inside the canonical Vapor Superworkspace.
- This is separate from the Player install/launch path. Loo-Cast remains the content/game payload managed by Vapor, not a second Vapor bootstrap.

## Shared build snapshots

- Client #12 now contains compatibility identity, signed archive verification and local restoration machinery, plus a reusable restore-before-managed-build provider seam for Developer and ephemeral-CI callers.
- The Build Cache server can verify and promote signed candidates, but no supported candidate is published. There is no production HTTP restore caller, production trust pin, or measured cross-machine Cargo reuse result. Client #13 owns portability measurement and remains gated on a real candidate.
- The intended snapshot is a one-time optional seed for both local Developer initialization and ephemeral CI. After restoration, local builds use ordinary Vapor-managed Cargo and remain usable offline; unavailable or invalid snapshots fall back to a managed cold build. No branch-specific cache, continuous synchronization, or sccache lane is intended without evidence that the snapshot model leaves a concrete gap.
- Client #12 owns the restore/build path; Vapor-Platform-Server #3 owns candidate orchestration. The current Arch workstation is not the declared Ubuntu 22.04/glibc 2.35 Linux snapshot baseline, and Windows snapshot activation is not yet verified.

## Primary sources

- [Client #3 — standalone releases](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Client #12 — shared snapshots](https://github.com/GHF-Studios/Vapor-Client/issues/12)
- [Client #13 — portability measurement](https://github.com/GHF-Studios/Vapor-Client/issues/13)
- [Vapor #4 — managed Git bootstrap](https://github.com/GHF-Studios/Vapor/issues/4)
- [Platform Server #3 — candidate orchestration](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3)
