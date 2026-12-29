# NanoAssetSuite Project Goals (DRAFT)

Status: DRAFT. Allan must confirm the goals, the targets, and the owners.
Project: NanoAssetSuite (CodexAsset), repo `A101llanW/Asset-Management`.
Proposed repo path after confirmation: `docs/PROJECT_GOALS.md`.
Live site: https://nanosoft.africa/NanoAssetSuite/ with tenants NIS, Test-WF, and others.

## Project goals

### G1. Move NanoAssetSuite to .NET 11 without a break in behavior (Project)
- Goal: Run NanoAssetSuite on .NET 11 with the same behavior as the .NET Framework 4.x app.
- Metric: Migration PRs merged into `net11`; build errors; failed tests; behavior differences found in QA.
- Target: All planned migration PRs merged into `net11`; 0 build errors; 0 failed tests; 0 open behavior differences. Then one `net11` to `main` merge after hosting verification and Allan's approval.
- How to measure: `dotnet build` and `dotnet test` on .NET 11; QA pass on the `net11` build; GitHub PR list with base `net11`.
- Owner: Allan.
- Status: DRAFT: confirm with Allan
- Current: `net11` at `eba5c23` (2026-12-28) has PRs #29, #32, #33, and #34 merged. PR 5 (DI and auth, `005fb8c`) passed QA with notes. Not complete.

### G2. Keep live tenant data safe and correct (Project)
- Goal: Make no unapproved change to live data, and keep each tenant's data correct.
- Metric: Number of live changes without Allan's approval; number of NIS assets left changed after QA.
- Target: 0 unapproved live changes; 0 NIS assets left changed after QA.
- How to measure: Review the live deploy changelog, the NIS change log, and the QA reports.
- Owner: Allan.
- Status: DRAFT: confirm with Allan
- Current: Not measured.

### G3. Keep the app secure with a fail-closed posture (Project)
- Goal: Keep tenant isolation, permission checks, and scope checks correct on each endpoint.
- Metric: Number of open Medium or higher security findings from the security review.
- Target: 0 open Medium or higher findings before a merge or a release.
- How to measure: Security review by NANOSEC; security unit tests; live checks by QA.
- Owner: Allan. Reviewer: Papa Shirandula · NANOSEC.
- Status: DRAFT: confirm with Allan
- Current: `feature/recover-dc38f7d` at `e51d9fd` has final security clearance for local acceptance. M3/M4 pre-live hardening is open.

## Subsystem goals

### G4. Migration branch `net11` (Subsystem: .NET 11 migration) supports G1
- Goal: Keep each migration step building and tested on `net11`.
- Metric: Build errors; passed, failed, and skipped tests.
- Target: 0 build errors; 0 failed tests.
- How to measure: `dotnet build` and `dotnet test` on .NET 11.0.101 in Release.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: PR 5 at `005fb8c`: 0 errors; 1,600 passed, 0 failed, 22 skipped (2026-12-28).

### G5. Authentication and authorization (Subsystem) supports G3
- Goal: Deny access on each failed or incomplete security check, and enforce permission and scope on each endpoint.
- Metric: Number of endpoints without a permission or scope check; number of fail-open paths.
- Target: 0 endpoints without the required checks; 0 fail-open paths.
- How to measure: Code review of controllers; authorization unit tests; live access checks with users of different roles.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: `AssetPhotosController` fixed in `e51d9fd`. One fail-open edge case in `AssetManagementCookiePrincipalValidator` is open on `net11` PR 5.

### G6. Database migrations (Subsystem) supports G2
- Goal: Apply schema changes safely, and prevent an unconfirmed rollback.
- Metric: Number of rollback scripts without the `ConfirmRollback=YES` guard; number of held migrations run without approval.
- Target: 0 unguarded rollback scripts; 0 held migrations run without approval.
- How to measure: Unit tests for rollback guards; review of `database/scripts/`.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: Rollback scripts 118 and 119 are guarded in `e51d9fd`. Migration 112 stays held.

### G7. Label printing (Subsystem) supports G1
- Goal: Keep label printing on the client browser.
- Metric: Value of `SentByServer` on the label print dispatcher.
- Target: `SentByServer=false`.
- How to measure: QA check of `ILabelPrintDispatcher`; a print test with Zebra Browser Print.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: `ClientBrowserPrintDispatcher`, `SentByServer=false` on `net11` PR 5 (2026-12-28).

### G8. Deployment and configuration (Subsystem) supports G3
- Goal: Ship production configuration without debug settings, and with the security headers.
- Metric: Release settings for `debug`, `customErrors`, `AutoInitializeDatabase`, and security headers; number of committed secret files.
- Target: `debug="false"`; `customErrors="RemoteOnly"` or stricter; `AutoInitializeDatabase=false`; security headers present; 0 committed secret files.
- How to measure: Review of `Web.Release.config` and the published configuration; secret scan of the diff.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: `docs/DEPLOYMENT-READINESS.md` lists the Release settings. M3/M4 hardening is open before a non-local deploy.

### G9. Tests and QA (Subsystem) supports G1 and G2
- Goal: Prove each change with automated tests and a QA pass before clearance.
- Metric: Failed tests; QA verdict.
- Target: 0 failed tests; QA verdict PASS or PASS WITH NOTES with all blocking notes fixed.
- How to measure: `dotnet test`; QA report from Donna Paulsen · Asset Management QA; review from Rachel Zane · Version Control.
- Owner: DRAFT: confirm with Allan
- Status: DRAFT: confirm with Allan
- Current: `feature/recover-dc38f7d` at `e51d9fd`: 0 build errors; 2,216 passed, 0 failed, 20 skipped. Cleared by NANOSEC and Version Control.

### G10. Constrained hardware and older browsers (Subsystem: performance) supports G1
- Goal: Run and test Asset Suite on lower-powered devices and older or weaker browsers.
- Metric: Peak memory use of the app and the database on LAN1; page load time; pass result on the oldest supported browser.
- Target: DRAFT: confirm with Allan. Proposed: the app and SQL Server LocalDB run on LAN1 (2 GB RAM) without an out-of-memory error; each heavy UI effect has a lightweight fallback.
- How to measure: Run the app on LAN1 and record memory use; open key pages in the oldest supported browser.
- Owner: Allan.
- Status: DRAFT: confirm with Allan
- Current: On 2026-12-28 the full SQL Server 2022 Express installer failed on LAN1 with an out-of-memory error. Allan approved SQL Server 2022 Express LocalDB for LAN1. A finished LocalDB install is not confirmed.

## Conflicts

- G1 vs G3: The migration keeps the legacy SQL `Encrypt` default for compatibility. SQL encryption hardening waits for the post-quantum program. Proposed resolution: follow `docs/migration/net11-spike.md`. Decided by: DRAFT: confirm with Allan.
- G10 vs UI polish: UI effects can add memory and CPU load on LAN1. Proposed resolution: apply P18 and require a lightweight fallback. Decided by: principle P18 (DRAFT rank).

## Review

No review has run yet.