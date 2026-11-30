# Vapor

**Product:** a standalone client and environment manager for creating, composing, and launching content.

**Architecture direction — 2026-11-30; draft for human review.** Vapor is intended to provide distinct Player and Developer capabilities through one product. A Player should be able to install and launch an already packaged Loo-Cast composition without installing Vapor's development toolchain. Creating or changing content requires Vapor's Developer/Composer capabilities.

Vapor Setup is intended to own install, update/downgrade, repair, role changes, normal removal, and an explicit full wipe of Vapor-owned state. App versions, tools, source checkouts, data, caches, logs, and outputs belong in Vapor-managed canonical locations, separate from the Loo-Cast Steam install. Steam remains an optional game distribution and launch path.

The Platform Server is a separate system with its own service and disaster-recovery/bootstrap responsibility; it is not the client installer. Loo-Cast remains the game and content product managed through Vapor, not a second standalone Vapor bootstrap.

- [Architecture overview](architecture/overview/README.md)
- [Current evidence and open release/bootstrap gates](current-state/README.md)
- [Standalone Vapor release — Vapor-Client #3](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Managed Git bootstrap — Vapor #4](https://github.com/GHF-Studios/Vapor/issues/4)
- [Shared build snapshots — Vapor-Client #12](https://github.com/GHF-Studios/Vapor-Client/issues/12)
