# Current State

**Snapshot dated 2026-11-30.** This cross-boundary status summary complements the owning issues; source and issue state remain authoritative.

## Standalone Vapor Client

- Client [#3](https://github.com/GHF-Studios/Vapor-Client/issues/3) is open and ACTIVE. The live stable feed serves 0.5.0-pre-alpha-0.1.1. Linux install, repair, uninstall, and reinstall were confirmed for that release; Linux update and the new Windows lifecycle remain unproven.
- [Run #39](https://github.com/GHF-Studios/Vapor-Client/actions/runs/46150240859) built and staged Linux/Windows payloads and passed package validation at Client commit 44078c0c026572f62ad91af791119569b99da790. It did not sign or publish; its temporary artifacts expired. Package validation is not install/runtime proof.
- Current Client dev is a64b383c69d2cdb72bdf68f9183c121d78f97638, one commit after the tested root. Against main bda3b373ffce19744b47fcd5b07806bd3758ce0d, the tested root was 142 commits ahead and current dev is 143 ahead. All seven submodule pins differ in the tested graph; those broad ranges do not identify a safe release subset.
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

Independent read-only reviews confirm the ownership split and release-first ordering. They recommend finishing Client #3 against the tested graph or a semantically justified narrower pin set, then getting a fresh hosted build and bounded lifecycle proof. Keep Vapor #4 and Client #12 separate; do not promote all of dev or pull snapshot activation into the Player release. The post-publication smoke is detection, not a publication gate. Re-run this checkpoint before changing the release scope or activating a snapshot consumer.

## Primary sources

- [Client #3 — standalone releases](https://github.com/GHF-Studios/Vapor-Client/issues/3)
- [Vapor #4 — managed Git bootstrap](https://github.com/GHF-Studios/Vapor/issues/4)
- [Client #12 — shared snapshots](https://github.com/GHF-Studios/Vapor-Client/issues/12)
- [Client #13 — portability measurement](https://github.com/GHF-Studios/Vapor-Client/issues/13)
- [Platform Server #3 — candidate orchestration](https://github.com/GHF-Studios/Vapor-Platform-Server/issues/3)
