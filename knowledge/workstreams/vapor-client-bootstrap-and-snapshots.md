+++
id = "vapor-client-bootstrap-and-snapshots"
kind = "workstream"
title = "Vapor Client bootstrap and shared snapshots"
claim_status = "owner-directed"
parent = "atlas"
relations = [{ type = "follows", target = "vapor-standalone-and-shared-snapshot-boundaries" }]
+++

Bounded outcome: establish and prove Vapor Client's standalone user setup and Developer bootstrap, the reusable Vapor-managed explicitly pinned tool boundary (with Cargo specialized), and one signed Cargo-build parent bundle consumed by both local Developer setup and ephemeral CI. It contains isolated target roots per stable workspace identity for the seven registered Client workspaces; Core crate outputs are covered through those workspaces. The separate Core root for generated/native Core operations is outside this initial recipe. Cargo registry and dependency sources remain a separate managed Cargo-home concern. Keep Player setup independent of developer tools and snapshots.

The workstream must establish rootless per-user Linux install/update behavior outside the OS package database; ensure provided tools ignore host copies; define compatibility identity separately from signed source provenance; and measure restore, Cargo reuse, and correctness across clean machines, homes, checkout paths, and representative CPUs. Initially, each target has one supported host OS/ABI baseline, and distinct physical runners within that baseline share one current snapshot. Other host OS/ABI combinations cold-build unless evidence and an explicit support decision justify another baseline. Add no compiler-result cache without a measured snapshot-specific reuse gap.

Platform Server disaster-recovery bootstrap is a separate future workstream. Branch and CI/CD governance remains repository-specific. Workshop policy remains separate, while Loo-Cast content/runtime continues to be managed through Vapor and does not acquire a separate bootstrap requirement here.

The architecture decision is recorded in `vapor-standalone-and-shared-snapshot-boundaries`. Current implementation status and executable evidence remain in the owning repositories and issues; this owner-directed record does not imply that restore, candidate orchestration, or portability proof is complete.

## Historical checkpoint — 2026-11-29 (superseded by 2026-11-30)

Client #3 is active on the standalone Player install/release path; Client #12
is active on shared Developer/CI snapshot restore; Platform #3 owns candidate
production; Client #13 remains queued for empirical portability. Vapor #4 is
the managed Git/source-bootstrap dependency. The current Client CI candidate
passed build, staging, and package checks on `dev`, but main-only publication
was skipped. The signed feed still serves `0.5.0-pre-alpha-0.1.1`.

Client Core now has fixture-backed signed schema-v2 manifest/archive
verification, bounded zstd decoding, complete inventory and strict USTAR/PAX
validation, lock-bound local capture, deterministic archive writing, inactive
extraction, and Linux journaled target activation/recovery. The latest full
managed Vapor test suite passed these local archive/activation fixtures. This
is still groundwork rather than a usable shared cache: there is no production
trust pin, HTTP fetch, published candidate, Developer bootstrap caller, CI
restore/build caller, or clean cross-machine Cargo reuse measurement. Core's
recipe-wide build and local archive APIs are not yet connected to a Vapor CLI
or workflow candidate operation, so no complete candidate has been produced.
Windows activation remains fail-closed pending a verified durable directory
strategy. No target is published and no setup-time improvement has been
demonstrated.

The primary Installer role-change UI already routes through Core's
`DeveloperEnvironment::reconcile`. Only the legacy
`vapor-installer dev-env install` CLI retains separate overlapping provisioning
and its own receipt; SteamCMD is included there and Linux extraction uses host
`tar`. Keep this a secondary cleanup with a clear capability owner, not a claim
that the primary Installer flow is split. CI also has a temporary runner-Git
fallback; retire it only after the signed managed Git payload is available and
usable on a clean runner.

At this earlier checkpoint, the proposed sequence was to finish standalone
Player and Developer/CI bootstrap before a snapshot experiment. The newer
2026-11-30 evidence supersedes that ordering: the bounded #12 snapshot proof can
proceed now, while #3 Player lifecycle and #4 managed Git bootstrap remain
parallel owner tracks. Snapshots stay optional for Developer and ephemeral CI
and never gate Player setup or a managed cold build. Platform disaster recovery,
Workshop work, broad provider-framework expansion, and sccache remain outside
this sequence.

The local native Linux target parent is mixed and incomplete: about 4.7 GiB in
`projects/` and 6.8 GiB in legacy direct `debug/`; the absence of `core/` is
expected because it is outside the initial recipe. Adjacent legacy
host-level `debug/` and `release/` are about 12 GiB and 2.4 GiB. About 30 GiB
remains free, so a broad all-project dev+release rebuild before filtering and
archive sizing is not justified. The local mixed tree cannot serve as a
complete candidate, and the local Arch/glibc 2.44 host cannot produce the
declared Ubuntu 22.04/glibc 2.35 baseline.
Build Cache has not published a target. Production signing custody remains an
owner decision; a protected isolated signer is only a candidate direction, not
an approved key or workflow. The installed root CLI also rejects
`root build --project` while checked-out source supports it; this is recorded
for a later source/release alignment and is not being fixed by rebuilding the
entire root now.

## Evidence update — 2026-11-29

The local deterministic unsigned archive writer is now exercised by the full
Vapor-managed test suite. That run exposed and fixed two concrete contract
issues: the test's decoder window was below the managed encoder's 128 KiB
frame window, and USTAR emission removed directory trailing slashes required
by the strict archive validator. Directory path selection now preserves those
slashes even when using PAX for long names. The compressed-sink cancellation
regression also passes and proves capture stops reading target files after a
sink failure rather than draining the tree under the Cargo host lock.

This is fixture-level evidence for deterministic local archive output, not a
candidate or end-to-end cache proof. No fetch/restore caller, test-key
capture/restore/build run, production snapshot, Developer/CI integration, or
measured cross-home Cargo reuse exists. Big-picture and implementation review
resolved the root-set mismatch: Client #12 now matches the source recipe and
declares only the seven registered `projects/<stable-id>/` roots. Core crate
outputs are included through those registered workspaces; the separate
`core/` target root is for generated composition/native Core operations that
are outside this stable Developer/CI recipe. Add it only when a real consumer
and reproducible inputs enter the contract. Keep the Arch/glibc 2.44 workstation ineligible for
the Ubuntu 22.04/glibc 2.35 Linux candidate; use a clean baseline runner for
that experiment. Player release #3 and Vapor Git/source bootstrap #4 remain
parallel, distinct gates and must not be treated as completed by this cache
progress.

## Big-picture readiness review — 2026-11-29

Two independent reviews confirmed the active boundaries remain intact:
standalone Player release #3, Developer source/tool bootstrap Vapor #4, and
the optional shared Developer/CI snapshot path #12 are separate gates. They
also confirmed the next snapshot step is not production signing or a restore
caller: first connect the existing recipe-wide build and archive primitives
to a bounded Vapor-owned local candidate operation, then measure it on a clean
Ubuntu 22.04/glibc 2.35 runner. Only after a candidate can be restored under a
different canonical User Data root and checkout path and followed by a managed
build should production trust, publication, or shared Developer/CI restore
wiring advance. Keep Windows snapshot support gated and keep snapshots out of
the Player install path.

## Big-picture checkpoint — 2026-11-30

The live issue graph still separates Client #3 (Player standalone release),
Vapor #4 (managed Git and clean Developer source bootstrap), and Client #12
(optional shared Developer/ephemeral-CI Cargo snapshot). Two independent
reviews confirmed the new capture slice belongs to #12 and does not gate the
other two. Core now exposes a Vapor-managed recipe build plus local unsigned
archive operation, and the source CLI exposes `snapshot prepare-local` with
explicit measured ceilings. Invalid ceilings are rejected before the build
matrix; successful capture retains one completed archive per host/target.
Matching crash-left partial archives are removed only after a new archive is
synced, while the exclusive Cargo host lock is still held. Core's full
Vapor-managed suite passed the preflight and retention regressions (the
partial-cleanup regression was first observed failing, then passing). The
source CLI lockfile was refreshed offline through its own Vapor-managed
`sdk workspace resolve-lockfile` command, using the source-built CLI in
managed output and the local standalone bundle as `VAPOR_HOME`; this added the
cached `ruzstd 0.9.1` dependency. Vapor-managed CLI tests passed (20
`vapor_cli`, 2 `vapor_sdk_cli`), the managed CLI build passed, and the built
`snapshot prepare-local --help` path ran successfully. Existing unrelated
warnings remain. No candidate has been captured.

The next high-value proof is a bounded capture on a clean Ubuntu 22.04/glibc
2.35 environment, followed by restore under different canonical User Data and
checkout paths and a Vapor-managed build that records actual reuse, rebuilds,
correctness, size, and duration. Local Arch/glibc 2.44 is not eligible evidence.
Do not add a CI-only cache path: the intended snapshot remains one optional
Developer and ephemeral-CI bootstrap with managed cold-build fallback. Do not
advance signing/publication or caller wiring until the cross-machine result is
known.

An independent big-picture review after the lock/build breakthrough found no
scope drift. It confirmed the source CLI tooling gate is cleared, Client #12
still lacks candidate/restore/consumer evidence, Client #3 and Vapor #4 remain
separate owners, and Ubuntu baseline portability is the strongest next test.

## Managed lock-refresh gate — 2026-11-30

The installed Vapor shell's SDK facade offers `status` and `sync`, but
rejects `workspace resolve-lockfile`. This was resolved by starting the
source-built Vapor CLI from managed output with the local standalone bundle as
its home, then invoking its managed offline lock-refresh operation. The lock
update added cached `ruzstd 0.9.1`; Vapor-managed CLI tests/build and the
compiled command help path passed. No raw/system Cargo was used. This dated
gate is resolved and retained here as history, not as the current blocker.

The next cache proof is to run a bounded candidate capture on a clean Ubuntu
22.04/glibc 2.35 machine, then restore/build it under a different canonical
User Data root and checkout path. Record archive size, free-space needs,
restore/build time, reused units, rebuilds, and correctness. The CLI currently
has candidate preparation but no user-facing restore command; exercise the
existing restore API through a bounded Vapor-managed diagnostic/test path before
wiring persistent Developer or ephemeral CI callers. Do not promote, sign,
publish, or claim portability before the cross-machine proof. The current
Arch/glibc 2.44 workstation is ineligible for the baseline. Keep sccache gone
absent evidence it addresses target-directory portability, and keep snapshots
optional for Developer and CI only.

## Shared restore/build provider seam — 2026-11-30

Client now exposes `run_selected_with_snapshot_restore` in the workspace-build
provider. It accepts a caller-owned transport/trust adapter, resolves the host
default target, skips snapshot lookup for formatting and lockfile-only work,
then runs the requested operation through the same Vapor-managed Cargo path
exactly once. Missing, incompatible, or rejected candidates do not block the
build; managed build errors are returned without retry. Cancellation is
checked on both sides of restore and passed to both phases. Restore outcome is
reported per target because one target may restore while another falls back;
no all-target atomicity or “cold build” claim is implied.

Focused tests cover target-mode selection, host target resolution, successful,
unavailable, incompatible, rejected, and mixed per-target outcomes, restore
ordering, exactly-one build, no retry after a build failure, and cancellation
before restore. Installed Vapor formatting and the full managed
`test --project vapor` suite pass on this host. A big-picture review approved
the boundary and identified the partial-target reporting issue; that was fixed
before final verification.

This is a shared provider seam, not production wiring: no local Developer or
ephemeral-CI call site supplies an adapter yet, and there is still no supported
baseline candidate, pinned production trust configuration, or measured restore
limit. Keep those gates explicit. Client #3 remains the standalone Player
path; Vapor #4 remains managed Git/source bootstrap; Platform #3 remains
candidate ownership/publication; Client #13 remains portability evidence.

## Independent review guardrail — 2026-11-30

Use read-only big-picture reviews at architecture/tranche boundaries, not for
routine edits. Each review checks the live issue owners and dependencies,
source/runtime evidence, the immediate Vapor standalone/tool/snapshot goals,
and which adjacent work is intentionally deferred. Record material findings
here and in the owning Client workstream before widening scope.

The latest cross-boundary review confirmed the `run_selected_with_snapshot_restore`
provider seam as the shared Developer/ephemeral-CI composition point, with no
ordinary-build polling. It also confirmed the Client #3 Windows setup smoke is
currently post-publication and cannot be promoted as a pre-publication gate:
its verifier reads the stable pointer, so validating an unpublished exact
candidate needs a separate candidate-aware install path. Keep the smoke's
claim limited to what it actually checks; do not reorder the current job and
accidentally test the previous stable release. Client #3 remains independent
of #12; broad `dev` promotion remains out of scope.

The next #12 implementation slice remains fixture-backed transport through
the existing restore/build composition, with test-only trust/identity/limits.
Production transport remains disabled until an actual compatible candidate,
separate public trust configuration, measured extraction ceilings, and
cross-machine reuse evidence exist. Do not start generic provider expansion,
Platform candidate production, sccache, or Platform disaster recovery as part
of this slice.

## Fixture transport checkpoint — 2026-11-30

The Client provider now has an explicit fixed-route current-snapshot adapter.
It takes trust keys and ceilings from its caller, uses the active standalone
release version plus Core-registered compatibility identity, verifies the
signed manifest before downloading the archive, and hands restore to Core's
registered activation primitive. A shared restore-before-managed-build API
continues through one Vapor-managed build after unavailable, incompatible, or
rejected candidates. A fresh independent review found no routine polling,
embedded production trust, or Player/Platform scope drift.

The signed HTTP fixtures prove route/header construction, verification order,
size bounds, status mapping, and exactly-one fallback. They do not exercise
registered activation, a Developer/CI caller, post-restore Cargo compilation,
or actual artifact reuse. The fixture cannot manufacture the registered
source/toolchain legitimately, so no Core authority check was bypassed. Tests
were not run because the available Vapor-managed test command covers the
whole workspace; diff checks passed. Before wiring a user-facing caller, make
response-body reads now check cancellation between reads; request connection
and header waits remain bounded by the explicit timeout and are checked
immediately afterward. Production trust/ceilings, a real candidate, producer
publication, and cross-machine reuse remain open gates.

## Trust-delivery compatibility review — 2026-11-30

An independent read-only review found the signed immutable App Release
manifest is a sound potential channel for a separate Build Cache public-key
delegation, consumed only by explicit Developer/CI bootstrap. It must not gate
Player install, update, or launch. The current strict Client verifier accepts
schemas 1/2, while Artifact bundle validation and Admin audit currently expect
schema 1; directly publishing a new schema risks leaving existing updaters
unable to read the latest manifest. Before schema expansion, ship a bridge
release or choose a separate compatibility-safe delegation resource, then
verify old schema-1/2 install/update paths. Any delegation stays purpose-typed,
separate from app-release and SSH signing authorities, and cannot select the
Build Cache endpoint or resource ceilings. No production key or release-schema
change is part of the fixture-transport tranche; missing delegation remains a
cold-build outcome. A follow-up payload audit found no existing Build Cache
trust file. A dedicated key pinned in the new Client release is the shortest
no-stranding path for initial proof; if key rotation independent of Client
releases becomes necessary, use a separate versioned signed delegation
resource rather than changing the strict App Release schema. Do not rely on an
unsigned extracted metadata file: it is not re-verified when bootstrap reads
it.

## Generation-consistent current reads — 2026-11-30

The current-snapshot transport pins its three HTTP reads to one manifest
generation. The server returns a strong manifest ETag, requires it as
`If-Match` for signature/archive reads, and returns `412` when the pointer no
longer names that generation. Per-target read/write locks coordinate those
reads with promotion and cleanup; archive streaming owns its read guard until
the body finishes or is dropped. Client retries the bounded full read on
generation changes and refetches once on archive size/digest mismatch. It
also verifies that the ETag is the SHA-256 digest of the exact signed manifest
bytes, then retains the Vapor-managed cold-build path. Independent big-picture review
found no concrete protocol or ownership defect. This remains non-production
transport groundwork: no Developer/CI caller, production key/limits,
compatible signed candidate, or reuse measurement exists. Diff checks passed;
Cargo tests were not run because the available installed Vapor launcher
resolved the Steam depot as Vapor home. No ordinary build or Player path
consumes the transport.

## Managed validation follow-up — 2026-11-30

The installed standalone Vapor Shell was invoked directly with canonical app
and User Data roots, then ran `resolve-lockfile --project vapor` and
`test --project vapor` through Vapor-managed Cargo. This resolved the
previously misidentified CLI boundary; no raw Cargo/Rust command was used.
The first managed test attempt caught transport adapter import/dependency and
fixture compile errors, which were corrected. The next test run compiled the
adapter; the `vapor_client_service --test process` integration target reported
12 passed and 1 failed in
`player_service_rejects_workspace_run_configuration_without_developer_setup`.
The canonical host role is `ecosystem-developer` while the installed Shell
reports Developer tools not installed, so this test is not isolated from host
role state. The overall workspace test command is not green; the 12/1 count is
for that integration target, not the whole workspace. The run did not measure
snapshot restore or cross-machine Cargo reuse.

Big-picture boundary remains: Client #12 owns one shared optional bootstrap
path for Developer setup and ephemeral CI. Player release #3, managed Git #4,
Platform candidate publication #3, and portability evidence #13 remain
separate gates. This transport checkpoint adds no production caller, trust
key, measured limit, or candidate.

## Cross-workstream release gate review — 2026-11-30

Correction to the preceding test status: the host-dependent process assertion
was changed to check the stable `Rejected/ActionUnavailable` contract, and a
session-level test with an explicit Player role retains the exact Player-only
message check. The full `vapor test --project vapor` workspace command then
completed successfully through the installed standalone Vapor CLI on this
host. This validates current dirty source only; it does not validate snapshot
restore, portability, publication, or reuse.

An independent big-picture review keeps Client #3 release isolation as the
nearest product delivery gate. The live Client `dev` tip is 142 commits and
70 changed paths ahead of `main`; the root delta combines standalone work
with Alpha, MadMax, Workshop, Steam, and SSH work. The release workflow
publishes from `main` after candidate validation, so promoting the entire
channel would promote an unnecessarily broad scope. Run #39 completed build,
staging, and package checks, but did not sign or publish; its temporary
artifacts have expired. No stable release is thereby established by that
run.

The release closure is not a root-only workflow change: all seven Client
submodule pins differ between `main` and `dev`, and several pinned submodule
histories themselves combine the standalone path with adjacent product or
tooling work. Keep the bounded next deliverable as an exact, reviewable set of
required Client files and submodule pins. Do not merge all of `dev`, create a
new persistent branch, or treat dirty snapshot implementation as release
payload. Client #12 remains optional shared Developer/ephemeral-CI bootstrap;
it still lacks a production caller, compatible published candidate, trusted
production configuration, measured limits, and cross-machine Cargo reuse.
No code, branch, publication, or deployment was changed by this review.

## Cross-boundary status refresh — 2026-11-30

A fresh issue/source review found no ownership or workflow contradiction: Client
#3 remains the nearest Player-facing delivery gate; Vapor #4 is still marked
ACTIVE and owns optional Developer Git/source bootstrap; Client #12 and Platform
#3 are the shared Developer/ephemeral-CI snapshot restore and candidate-producer
tracks; Client #13 owns portability evidence and remains queued behind a
candidate and restore path. Git is not a Player install or launch dependency.

The newest Vapor #4 Linux evidence is specifically a managed **Git** build
candidate, not a Cargo target-snapshot candidate. It is cache-only and
`distribution_eligible=false`: the schema-4 inventory records 226 payloads,
nine link invocations, 18 resolved archives, and nine unresolved selectors,
while implicit Zig sysroot inputs and selected archive members remain
unmapped. The source-built CLI exposes `root build --project`; the attempted
scoped build reached the Developer service boundary and stopped because no
managed Git provider is installed or explicitly linked. Do not use that Git
candidate as evidence that Platform #3 has produced a Cargo snapshot.

The nearest concrete next action is still a bounded Client #3 release closure:
derive and review the exact Client files and seven submodule pins needed for the
package-validated candidate, keeping unrelated `dev` work out; then validate
signed publication and the Windows/Linux install lifecycle. Run #39 was build,
staging, and package validation only; it did not publish, and the live stable
feed remains `0.5.0-pre-alpha-0.1.1`. Keep Vapor #4's source/component/legal
gates independent, and do not widen #12/Platform #3/#13 into production cache
work until a supported Cargo snapshot candidate and useful reuse evidence
exist. Player setup remains independent of Git and Build Cache.

The exact package-validated Client root was `44078c0c026572f62ad91af791119569b99da790`;
current `dev` is `a64b383c69d2cdb72bdf68f9183c121d78f97638`, one commit later.
Against `main` (`bda3b373ffce19744b47fcd5b07806bd3758ce0d`), the tested root was
142 commits ahead and current `dev` is 143 ahead. All seven submodule pointers
in the tested graph differ from `main`:

| Submodule | `main` pin | #39 tested pin | Commits ahead |
| --- | --- | --- | ---: |
| Vapor | `c882bfc847a3590cd41b100e1126906c9bb9e30a` | `c882131f81fd1cbd6971c8fb70b925e589a54a4f` | 60 |
| Vapor-CLI | `ad6ab3c0961c6c30686c502ef809173f571305f5` | `ff3afe494ca239c9b655dc85c965043198b12f99` | 38 |
| Vapor-Examples | `80a30d2882ac210277d84c490a193106014602e1` | `f0a1929b0431eeb4f86c3f80942c51bf70fcca57` | 2 |
| Vapor-GUI | `c8c82ea3308adffa700de9f6a4692483a2316de6` | `9ae571a62cc8e23ac67b750c494754ff89bc578c` | 21 |
| Vapor-Installer | `97b4737c98dec1dea46c85056a805438b9cba8cc` | `1714c8fa61004125d0c97b586bb1dbb4a96db42f` | 27 |
| Vapor-Steam-Entrypoint | `82fc82a828617c9839b416b30134eafc394381b5` | `a7ae9679e2a6cac72e5140fdbeb22e2a8f32febe` | 15 |
| Vapor-Studio | `7b69cc5b75f50b7d9cb0b1263f476ca51c25215d` | `73088c01b4dbe969c2ad121dde23b53be3a85cd9` | 7 |

These ranges span substantial setup, runtime, publication, Steam/content, and
other tooling changes; commit counts do not identify a safe release subset.
Use the tested graph as evidence of what passed package checks, not as
authorization to promote all of `dev`. The standalone source/pin set still
needs a semantic review before changing `main`.

An independent read-only big-picture review confirmed this ordering and called
out the Git-candidate/Cargo-snapshot distinction. No release, branch, issue
workflow state, or server deployment changed during this review.

## Evidence refresh and portability review — 2026-11-30

The live issue graph and source now refine the prior checkpoint. Client #3
remains the standalone Player release/lifecycle owner; its latest completed
package evidence is run #39, which did not sign or publish. Run #41 is currently
in progress on `dev` at `522116d`; it is not yet new release or runtime
evidence. Vapor #4 remains the separate managed-Git Developer/source-bootstrap
gate. Client #12 is In progress for the shared optional Developer/ephemeral-CI
snapshot consumer, Platform #3 is In progress for candidate lifecycle and
production, and Client #13 remains Todo behind the restore and producer
prerequisites. None of these gates makes Git or Build Cache a Player setup
dependency.

Core now derives canonical ephemeral `Vapor.lock` and toolchain-lock bytes and
digests from its registered workspaces and managed toolchain/provider
configuration. Its capture path also records canonical source provenance
through Vapor-managed Git. These generated identities are real implementation
now; they do not amount to a signed candidate. Platform must still bind clean
source/provenance and the candidate bytes to an operation ticket, preserve
desired/building/published identity separation, and submit the candidate for
Build Cache verification and promotion.

Independent API, harness, and big-picture reviews agree on the next useful
portability proof: make an opt-in capture with the real Vapor recipe on the
declared Ubuntu 22.04 baseline, transfer that exact archive and identity to a
separate compatible runner with a different home, User Data root, and source
checkout, then restore through Core's signed verification/activation API and
run the shared Vapor-managed build path. A per-run disposable Ed25519 key may
sign this experiment only; it must not enter production trust or publication.
Capture Cargo's structured artifact freshness, archive size, capacity, capture,
transfer, restore, and build timings, plus correctness. This proves neither
the production HTTP route nor the trust-distribution lifecycle.

Keep the experiment manual/opt-in and off ordinary release or push workflows:
the registered capture is a full 14-build matrix, and standard-runner free
space has not been shown sufficient. Preflight actual capacity rather than
shrinking the recipe or selecting a larger runner without measured need. Do
not add an unsigned restore bypass. Keep snapshots as one optional shared
Developer/CI seed with managed cold-build fallback; do not add ordinary-build
polling, sccache, branch-specific/history snapshots, production signing, or
Player coupling. The preceding Cross-boundary status refresh is historical
where its exact `dev` commit and run details differ from this live refresh.

## Big-picture sequencing review — 2026-11-30

An independent scope review evaluated adding durable Cargo `fresh`/rebuild
counters now. The counters are required evidence for Client #13's first real
restored-versus-cold snapshot comparison, but no compatible signed candidate
or production restore caller exists yet. Implementing them now would only
measure ordinary managed builds and would not advance the foreground
standalone Player release gate. Defer the metrics API until a proof run can
compare an actually restored snapshot with a cold managed build.

At that point, keep instrumentation opt-in and limited to the experiment;
count Cargo compiler-artifact compilation-step records rather than filenames,
preserve per-invocation totals, mark missing freshness or truncated records as
unknown/incomplete, and report reuse separately from timing and restore
outcomes. Do not make the cache server authoritative for workspace freshness,
add ordinary-build polling, create a separate CI cache protocol, or reintroduce
sccache.

Current release-side evidence: Client #3 records run #39 as build/package
validation without publication, while run #41 is pending and must not be
polled per the user's instruction. Earlier promotion review found broad `dev`
cannot safely be merged into auto-publishing `main`; keep release promotion
bounded and independent of snapshot work. This review changes sequencing only;
it does not prove a release, candidate, restore, or portability.

## Windows standalone maintenance handoff — 2026-11-30

Client #3 now has a local change for repair and data-preserving uninstall when
the installed Windows process is running from its own immutable release
directory: it stages the existing signed setup worker and DLL sidecars under
canonical Vapor User Data, waits for the caller to exit, then reuses the
existing repair or uninstall path and records a result log. Vapor-managed
Installer/GUI tests and release-verifier tests passed. This is implementation
and host-side test evidence only; Windows process/file-lock behavior, a
published candidate, and any branch promotion remain unproven. The change
supports the standalone lifecycle without changing the settled boundary that
Player installation is independent of Git and Build Cache.
