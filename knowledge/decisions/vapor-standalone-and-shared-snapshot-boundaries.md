+++
id = "vapor-standalone-and-shared-snapshot-boundaries"
kind = "decision"
title = "Vapor standalone bootstrap and shared snapshot boundaries"
summary = "Client standalone setup, Vapor-managed tools, and one shared signed Cargo target snapshot have explicit ownership and compatibility boundaries."
claim_status = "owner-directed"
parent = "atlas"
relations = [{ type = "scopes", target = "vapor-client-bootstrap-and-snapshots" }]
+++

This records desired architecture, not a claim that every part is implemented or proven. The current owner-directed specification is `sources/Vapor-Client/docs/superpowers/specs/2026-11-29-vapor-standalone-and-shared-snapshots.md`; the Platform snapshot contract is `sources/Vapor-Platform-Server/docs/vapor-build-snapshot-contract.md`.

## Product and installation boundaries

- Vapor Client has its own standalone user bootstrap. On Linux it installs per-user, rootless, and Vapor-managed; the OS package database is outside Vapor's install/update authority. A future distro package may deliver the same manager, but does not create a second tool store or lifecycle.
- Platform Server disaster-recovery bootstrap is a separate future workstream. It is not part of Client setup or its release gate.
- Loo-Cast remains Vapor-managed content/runtime and has no separate standalone bootstrap requirement here. Workshop distribution semantics and branch/CI/CD governance remain separate decisions and work packages.

## Managed tools and shared build input

- When Vapor explicitly provides a tool, it owns and pins that tool. Normal setup, development, and CI ignore host-installed copies and ambient `PATH` versions; matching host versions do not satisfy the managed-tool contract. Cargo remains on its specialized Vapor-managed path and does not gain a generic ambient-Cargo escape hatch.
- The durable provider boundary is shared, but acquisition remains tool-specific: identity/version, acquisition, verification, managed storage, capability/readiness, repair, and controlled invocation belong to Vapor; archive formats, trust rules, and licensing notices remain with each provider. Direct CLI access to an underlying tool must go through that provider boundary and select the same Vapor-managed realization as higher-level workflows; a bare executable name must not silently fall through to host `PATH`. An explicitly selected external path remains visibly distinct and never satisfies managed readiness. Current source already has `ManagedToolRequest`, signed managed Git installation, pinned Zig/LLVM-MinGW acquisition, and a bespoke SteamCMD path. Do not replace those with an imagined universal downloader.
- Current Developer ownership is more converged than an earlier audit said: the primary Installer role-change UI already calls Core's `DeveloperEnvironment::reconcile`. Only the legacy `vapor-installer dev-env install` CLI retains an overlapping `app_setup` path and its separate receipt, including SteamCMD. Linux SteamCMD extraction still invokes host `tar`; CI still has a temporary runner-Git fallback. Treat the legacy command as a bounded cleanup: preserve its CLI contract and decide whether SteamCMD is an explicit Core capability before retiring its duplicate provisioning. The runner-Git exception remains temporary and retires only after managed Git is available in the signed bootstrap. An explicit external Git provider remains operator-selected and never satisfies managed readiness.
- Vapor `root build --project <PROJECT>` exists in current CLI source and has parser coverage, but the installed 0.1.1 binary does not expose it; current CI still requests the full build matrix. Bootstrap the matching Vapor CLI before relying on targeted builds. Full matrix remains the default.
- One signed, strictly identified Cargo-build parent bundle is the shared optional bootstrap input for local Developer setup and ephemeral CI. The initial recipe contains isolated Cargo roots for the seven registered Client workspaces at `projects/<stable-workspace-id>/`; Core crate outputs are covered through those workspaces. A separate `core/` root for generated compositions/native Core operations is excluded until a real consumer and reproducible input contract require it. The parent is one rollback-safe restore transaction, while workspaces never share one Cargo output namespace. Linux activation has a durable journal and startup recovery; Windows activation remains disabled pending a verified durable directory-sync strategy. Both consumers restore through Vapor, then run the normal requested Cargo operation with Vapor's pinned toolchain. Missing, unavailable, or incompatible snapshots fall back to a managed cold build.
- For a persistent Developer installation, restore is a one-time seed at first target-workspace initialization or an explicit Vapor refresh/recovery action. The outcome is recorded locally; ordinary builds never poll or synchronize with Build Cache. A cold build after an unavailable snapshot still initializes the workspace. Ephemeral CI runs the same Vapor restore/build implementation with a fresh workspace each time.
- The restore hook belongs at the shared Vapor workspace-build operation after target/profile resolution and before Cargo execution, not in role promotion/tool provisioning. CI must call that same Vapor path; its current Windows-only build leg cannot establish the Linux-native baseline while Linux is only a packaging runner.
- Snapshot compatibility describes reusable build inputs: Vapor and toolchain lock digests, host and target triples, `build_recipe_sha256`, and stable artifact-relevant builder-environment identity. The signed `vapor_version` names the producer release as provenance; it does not select the current reusable snapshot. The current API request still requires the supported Client release, and each candidate operation ticket pins the exact producer release and source provenance. The recipe owner derives its digest from a canonical resolved descriptor; Build Cache checks digest shape/equality but cannot attest descriptor derivation. Environment digest generation has the same boundary. The signed source-manifest digest and source revision map are provenance for audit; they do not select or fragment the shared current snapshot. Cargo determines which units need rebuilding for the consumer's checkout.
- Current Client source derives canonical `Vapor.lock` and toolchain-lock bytes from registered workspaces and managed toolchain/provider configuration, and resolves the snapshot recipe/environment identities. Core provides schema-v2 signature and archive verification, bounded extraction, Linux journaled activation/recovery, and a local unsigned capture operation exposed as `vapor snapshot prepare-local`. There is still no separately provisioned production Build Cache trust pin, HTTP restore caller, signed/published candidate, or shared Developer/CI restore-build consumer; the source capture path is not yet a producer or portability proof. The application-release key is not a substitute for Build Cache trust.
- Initially declare one supported build-host OS/ABI baseline per target. Physical runners that satisfy the same host/target/environment contract may share its single current snapshot; another host OS/ABI cold-builds unless portability evidence and an explicit support decision justify another baseline.
- For the initial baseline, prefer the target-native OS/ABI (Linux host for the Linux target, Windows host for the Windows target) so local developers and CI on that platform can share it. The current Windows-only release job cross-compiles Linux; those outputs do not prove or seed a Linux-native baseline.
- Current root builds use separate `output/{dev|release}/{project}` Cargo target directories; ordinary Core Cargo operations use `cache/build/<host-target>`. The selected snapshot parent is `cache/build/<build-host-triple>/<runtime-target-triple>`, containing only the registered `projects/<stable-workspace-id>/` roots for the initial Developer/CI recipe. This avoids binary filename collisions across workspaces while allowing one parent tree to be restored as a transaction. Stable IDs derive from explicit workspace identity and a validated relative Cargo manifest path, not display names or absolute checkout paths. Client materializes declared binaries/libraries into existing staging paths. Snapshot coverage contains the full declared project/profile inventory independently of `--project`; full supported-baseline compressed size still needs measurement against the 16 GiB limit. Cargo registry/source caches remain outside the snapshot; clean CI dependency-fetch cost is measured separately.
- The Vapor-side target tree is coordinated with cross-process locks outside snapshot contents: workspace operations share a build-host lock and take a stable-project lock, while replacement/activation of the host snapshot takes the exclusive host lock. This preserves parallel builds across independent workspaces and prevents cleanup, materialization, or activation racing target use. Paths distinguish the Rust compiler-host triple from runtime target. Linux journaled activation/recovery exists; Windows activation remains fail-closed pending durable directory-sync validation.
- The candidate protocol currently requires an Ed25519 signature from the long-lived Build Cache key, while the documented boundary excludes that key from ephemeral workers and Platform. No separate signer path is implemented. Candidate production must wait until its signing authority is explicitly owned and the client trust anchor is separately provisioned; do not reuse the Vapor application-release key or VPS SSH key.
- SDK Steam status/login now defaults to SteamCMD under Vapor User Data, and only uses an explicitly supplied executable override when requested. The ordered provider-root lookup is shared with Client Steam publishing; neither default silently searches host `PATH`. The CLI acquisition/setup path is still fragmented from Core Developer reconciliation, and Linux SteamCMD extraction still invokes host `tar`, so the full managed-provider lifecycle is not complete.
- SDK Rustup status/install no longer adopts an ambient `PATH` Rustup when Vapor's managed copy is absent. The managed-tool contract ignores a host copy rather than allowing it to change the tool Vapor invokes.
- Matching triples do not prove portability. Portability and useful reuse must be measured across distinct clean machines, users/homes, checkout paths, supported host baselines, and representative CPUs, including host-built outputs and post-restore Cargo behavior.
- The previous archive-index draft schema 1 listed roots but no complete file inventory, so it could not support exact bounded extraction. The accepted pre-publication schema 2 contract adds a canonical sorted payload inventory, exact per-file sizes/modes, aggregate bytes, and entry count before the first candidate. Require one ordinary zstd frame and a narrow POSIX PAX subset. Choose target-specific expanded/index/entry/path/window ceilings only after measuring a full candidate against the supported clean-install disk baseline; until then the target is not publishable/restorable.
- Do not add sccache or another compiler-result cache unless that portability evidence demonstrates a concrete reuse gap that target snapshots cannot address.

## Historical evidence checkpoint — 2026-11-29 (superseded by 2026-11-30)

- Client #12 is active and owns the shared restore/build consumer. Platform #3 is open and owns candidate lifecycle/production. Client #13 is queued behind those prerequisites and owns measurement. Client #3 remains the independent Player release/bootstrap owner; Vapor #4 owns managed Git source bootstrap. These paths do not make Player setup depend on Git or Build Cache.
- At this historical checkpoint, Vapor Core's `build_snapshot` module verified signed schema-v2 manifests and archives and extracted into inactive staging. The then-missing identity, activation, and capture facilities were implemented later; production trust, HTTP restore, candidate production, Developer/CI integration, and end-to-end portability remain open.
- `build_snapshot` preserves exact UTF-8 archive path spelling while using a deterministic Unicode-uppercase key for collision checks. It rejects traversal, absolute paths, backslashes, Windows-invalid characters/device names, and trailing dots/spaces. The schema-v2 inventory parser uses no default quota; restore remains disabled until a complete candidate is measured and identical explicit target limits are enforced in local Vapor and CI.
- Build Cache has no supported target configured or published. The server stores opaque archive bytes; manifest, signature, and archive `current` reads can race and the client must restart the complete sequence after mismatch. The previous `snapshot.json` schema 1 listed only roots; the updated pre-publication contract requires schema 2's complete inventory and bounded-format rules. Multi-rename activation requires a durable journal/recovery gate before Cargo may use the root.
- The Build Cache service loads only one public key/key ID, pins them into a short-lived operation ticket, and verifies candidate signatures; it never reads a private key. Deployment scripts do not provision the public key, so snapshots remain unavailable. Production signing custody is still undecided; a separate protected signer is only a candidate design, not an owner-approved deployment plan.
- The installed Vapor shell exposes less functionality than the current source CLI. The decoder dependency was added through the source's Vapor-managed lock refresh and verified by the managed test suite. The installed `root build` still rejects `--project` although current source implements the selector; do not trigger a broad rebuild merely to address that source/release divergence.
- CI run #39 completed Vapor-managed build/staging and Linux/Windows package checks on Client `dev`; signing/publication was skipped because it is main-only. The live feed was `0.5.0-pre-alpha-0.1.1` at this checkpoint. These are package checks, not Windows lifecycle proof or a published cache result.

## Historical big-picture review — 2026-11-29 (superseded by 2026-11-30)

Prioritize by user-facing gate: (1) standalone Client signed distribution and
Windows/Linux lifecycle; (2) Developer/CI source and tool bootstrap, including
the legacy CLI provisioning overlap and temporary Git fallback; (3) one
bounded local snapshot capture/restore/build experiment, followed by remote
production only if measured reuse justifies it. Snapshots accelerate Developer
and ephemeral CI only; they never gate Player setup or managed cold builds.
Platform disaster recovery, Workshop work, generic provider expansion, and
sccache are outside this active sequence.

At this checkpoint, the native Linux target parent was mixed and incomplete: about 4.7 GiB in
`projects/`, 6.8 GiB in legacy direct `debug/`, and no `core/`; adjacent legacy
host-level `debug/` and `release/` are about 12 GiB and 2.4 GiB. The machine has
about 30 GiB free, so broad all-project dev+release rebuilding before filtering
and archive sizing was not justified. At that time Vapor could not capture a
complete snapshot. Since then, canonical identity resolution, recipe-wide
managed build, deterministic local archive capture, and Linux journaled
activation/recovery have been implemented; no candidate has yet been captured.

The linked workstream covers Client standalone bootstrap, Vapor-managed tool
bootstrap, and the shared snapshot contract. Platform disaster recovery,
branch governance, Workshop policy, and Loo-Cast product changes remain outside
this implementation scope.

## Current evidence checkpoint — 2026-11-30

The current GitHub ownership is Client #3 for Player distribution/lifecycle,
Vapor #4 for managed Git and clean Developer source bootstrap, Client #12 for
the shared Developer/ephemeral-CI restore/build consumer, Platform #3 for
durable candidate orchestration, and Client #13 for portability measurement.
The Player path remains independent of Git and Build Cache.

Client Core now derives lock and recipe/environment identity, runs the
registered workspace/profile matrix through Vapor, captures a deterministic
unsigned local archive, and has bounded signed verification/extraction plus
Linux journaled activation/recovery. A canonical Core entry point now derives
restore identity, registered roots, host, and User Data from the active Vapor
installation before activating supplied signed bytes under the host lock.
`vapor snapshot prepare-local` remains local unsigned candidate preparation,
not publication; no user-facing restore command, HTTP restore caller,
separately provisioned production trust pin, shared Developer/CI restore-build
consumer, target candidate, or measured cross-machine Cargo reuse exists. The
managed `test --project vapor` suite passes, but it does not exercise an
end-to-end registered restore with a real candidate. Windows activation
remains disabled pending its durability contract.

Build Cache validates and atomically promotes one signed current snapshot per
target. Platform still lacks durable build-operation lifecycle and candidate
production; the primary VPS is not a target builder. The next proof is a
bounded clean Ubuntu 22.04/glibc 2.35 capture, followed by restore under a
different canonical User Data root and checkout path through a bounded,
Vapor-managed diagnostic/test path (there is no user-facing restore command
yet), then a Vapor-managed build that records size, transfer/restore time,
reuse, invalidations, and correctness. Do not treat the local Arch/glibc
2.44 tree as Linux-baseline evidence or add sccache absent a measured
snapshot-specific reuse gap.

## Rolling-release compatibility correction — 2026-11-30

Two independent reviews of the current implementation found that requiring
the exact rolling Client version for a current snapshot would discard
otherwise compatible target outputs after every pre-alpha release. Client
compatibility and Build Cache current-pointer matching now treat the signed
producer version as provenance; candidate issuance still pins the full
producer identity, and the API still rejects requests from an unsupported
Client release. Build Cache's focused suite passed 11 unit and 7 contract
tests through Vapor. The Client managed test run compiled the changed Core
code but failed one existing Developer-role process test; the new Core
regression test was not separately observed passing. No restore consumer,
published candidate, or cross-machine Cargo reuse is proven. The GitHub issue
comment could not be posted because the connected GitHub integration returned
403 and the local CLI credential is invalid; the local workstream and this
Atlas decision record carry the correction pending issue synchronization.

## Restore primitive boundary — 2026-11-30

A fresh independent big-picture review found no ownership or scope conflict in
the current restore slice. Client #12 still owns a single restore/build path
for Developer initialization and ephemeral CI; Client #3 Player distribution
is independent, Vapor #4 owns managed Developer source/tool bootstrap, Platform
#3 owns candidate publication, and Client #13 owns later portability evidence.
Platform disaster recovery, generalized provider expansion, and sccache remain
deferred.

The registered Core restore primitive verifies and extracts the archive before
acquiring Cargo's host lock, then re-derives its compatibility identity, roots,
and User Data location while holding the lock immediately before activation.
Prepared staging is cleaned on all failures before a durable activation journal
takes ownership; journaled transactions remain available to recovery. This
limits lock time without promoting a candidate prepared against stale inputs.
The entry point still accepts caller-provided archive bytes, trust keys, and
resource limits. It is not the production HTTP restore API or the shared
restore-then-build consumer and must not gate ordinary setup or CI yet.

Vapor-managed formatting passed. The full managed workspace test command
compiled the change but exited on the existing Developer-role process test;
the Vapor-built Core unit test executable passed 146/146 tests, including the
pre-journal staging cleanup regression. No real candidate restore, supported
baseline capture, publication, or cross-machine reuse is proven. The next
implementation gate remains shared workspace-build restore/cold-build fallback
with signed fixture coverage, while production trust, resource ceilings, and
the clean supported baseline remain explicit prerequisites for production use.

## Registered Cargo cache identity alignment — 2026-11-30

A fresh implementation review found that root builds and signed snapshot roots
used the same hash function with different identity inputs. Root builds used
the enclosing App identity plus a root-relative manifest path, while snapshots
used each declared workspace identity plus its workspace-relative `Cargo.toml`.
The provider now derives one canonical cache identity from the registered
workspace marker and reuses it for root/workspace builds, release artifact
lookup, and project locks. Markerless legacy children preserve their existing
identity. Explicit cleanup takes sorted, deduplicated locks for canonical and
legacy IDs and removes both without touching unrelated project caches; normal
builds do not migrate or delete old cache directories.

The registered-root and markerless compatibility fixtures pass, as does a
cleanup regression for both IDs and unrelated-cache preservation. Vapor-managed
formatting and the full `test --project vapor` suite pass on the current Arch
host. A big-picture review confirmed this is still Client #12 shared
Developer/ephemeral-CI groundwork, with Player setup #3 and managed source/tool
bootstrap Vapor #4 separate. This does not prove archive restore, candidate
publication, supported-baseline portability, or Cargo reuse; the shared
restore-then-build caller remains the next integration gate.

## Shared provider restore/build composition — 2026-11-30

Client's workspace-build provider now exposes one optional restore-then-build
operation for future local Developer and ephemeral-CI callers. The caller
supplies transport and trust; the provider applies the candidate before the
requested operation and then uses the existing Vapor-managed Cargo build
path. It skips cache lookup for formatting and lockfile-only work, reports
restore status per target to represent partial availability accurately, and
executes the requested build once without retrying a build failure.

This keeps the distribution server factual and keeps workspace semantics and
Cargo execution in Vapor Client. The shared API is not yet called by Developer
setup or CI because there is no supported-baseline candidate, production trust
configuration, or measured restore ceiling. Do not wire it into role setup or
Player launch; those remain separate lifecycles.

## Trust/transport checkpoint — 2026-11-30

A fresh read-only big-picture review recommends keeping the Build Cache URL
fixed in Vapor code and keeping hard restore ceilings in Vapor's verifier.
Candidate metadata must not choose its own resource limits; target-specific
ceilings await a measured candidate and supported-host measurements. The
already signed App Release manifest could later carry only the Build Cache
public key as an authenticated trust channel, but that requires a coordinated
manifest-schema rollout and persistence of the verified key in Vapor User
Data. No such schema or production key is authorized or needed for fixture
work, and the Build Cache signing authority remains unassigned. The next #12
implementation slice stays on fixture-backed transport plus a shared
restore-to-managed-build caller. This does not establish production trust,
restore, candidate publication, or portability.
