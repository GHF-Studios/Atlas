# Current State

**Snapshot dated 2026-11-30.** This cross-boundary status summary complements the owning issues; source and issue state remain authoritative.

## Standalone Vapor Client

- Client [#3](https://github.com/GHF-Studios/Vapor-Client/issues/3) is open and ACTIVE. The live stable feed serves 0.5.0-pre-alpha-0.1.1. Linux install, repair, uninstall, and reinstall were confirmed for that release; Linux update and the new Windows lifecycle remain unproven.
- [Run #39](https://github.com/GHF-Studios/Vapor-Client/actions/runs/46150240859) built and staged Linux/Windows payloads and passed package validation at Client commit 44078c0c026572f62ad91af791119569b99da790. It did not sign or publish; its temporary artifacts expired. Package validation is not install/runtime proof.
- [Run #41](https://github.com/GHF-Studios/Vapor-Client/actions/runs/46396117146) is running on dev commit `522116d`. The signed bootstrap, Developer tool setup, and exact source resolution through Vapor succeeded; `Build with Vapor` is in progress. No package, runtime, signature, or publication result is established yet.
- Client dev is at `522116d` while run #41 executes. The previous promotion audit compared `a64b383` dev against `bda3b37` main and found all seven submodule pins differed, with no safe narrow release subset. The workflow-label fix itself does not establish a release source/pin set.
- Current local workflow changes add one-file process-start checks for staged Windows/Linux setup binaries and a post-publication Windows install smoke. These are not hosted or runtime evidence yet. The post-publication smoke verifies the exact signed stable manifest and setup executable before isolated install; because it runs after stable publication, it detects an exposed bad pre-alpha release rather than preventing the stable pointer from advancing.
- The bounded next release step is to review an exact Client source/pin set for standalone Vapor, keeping unrelated dev work out, then run a fresh hosted build and obtain bounded signed-publication and both-platform install/update/repair/uninstall evidence. Do not promote all of dev based on package checks alone.

## Developer setup and managed tools

- Vapor [#4](https://github.com/GHF-Studios/Vapor/issues/4) remains ACTIVE and owns managed Git/source bootstrap for Developer setup. It does not block Player installation or launch; Player setup remains independent of Git and Build Cache.
- A Linux Git 2.56.1 build exists only in Vapor's build cache and is ineligible for distribution. Its inventory still has unresolved link selectors, implicit Zig sysroot inputs, and unmapped archive members; Windows MinGit source/component/notice review is also incomplete. No Git payload has been activated or published.
- This is a managed-Git bootstrap candidate, not a Platform Cargo-snapshot candidate. Local Developer root build reaches the service boundary but is incomplete without a managed or explicitly linked Git provider. Ambient host Git is not silently adopted.

## Shared Cargo snapshots

- Client [#12](https://github.com/GHF-Studios/Vapor-Client/issues/12) owns one optional signed target-output seed shared by local Developer initialization and ephemeral CI. It is not a continuously synchronized or distributed compiler-result cache; sccache remains out of scope absent reuse evidence.
- Client source contains local capture, verification/restore groundwork, and a fixture-tested restore-before-managed-build seam, but no Developer/CI caller, compatible published candidate, production trust configuration, or measured cross-machine Cargo reuse.
- Platform [#3](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3) owns candidate production and still has no producer or supported published Cargo snapshot. The VPS lacks build capacity and is not a snapshot builder. Client [#13](https://github.com/GHF-Studios/Vapor-Client/issues/13) owns portability measurement and remains queued behind a candidate and restore path.
- Snapshots stay optional and never gate Player setup or launch. Keep this chain separate from the nearest Player release gate until a supported Cargo snapshot candidate and useful reuse evidence exist.

## Big-picture review checkpoint

Independent read-only reviews confirm the ownership split and recommend keeping the current release tranche on Client #3 while run #41 is in progress. Separately, Client #12 has a shared restore-before-managed-build API and signed HTTP adapter but no production Developer/CI caller, compatible candidate, or measured reuse. Its next evidence step is an unsigned Linux capture on the declared Ubuntu 22.04 baseline, with disk, duration, and archive size measured. Do not introduce sccache or make ordinary builds poll Build Cache. Keep snapshots optional and out of Player setup; revisit this checkpoint before changing release scope or enabling snapshot consumers.

## Primary sources

- [Client #3 — standalone releases](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Client #12 — shared snapshots](https://github.com/GHF-Studios/Vapor-Client/issues/12)
- [Client #13 — portability measurement](https://github.com/GHF-Studios/Vapor-Client/issues/13)
- [Vapor #4 — managed Git bootstrap](https://github.com/GHF-Studios/Vapor/issues/4)
- [Platform Server #3 — candidate orchestration](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3)
