# NanoAssetSuite Design Principles (DRAFT)

Status: DRAFT. Allan must confirm this file before agents use it to decide on their own.
Project: NanoAssetSuite (CodexAsset), repo `A101llanW/Asset-Management`.
Proposed repo path after confirmation: `docs/DESIGN_PRINCIPLES.md`.
Sources: Allan's standing rules, repo `AGENTS.md`, `.cursor/rules/`, `docs/migration/net11-spike.md`, `docs/DEPLOYMENT-READINESS.md`, and recent reviews of `feature/recover-dc38f7d` and `net11`.

The principles are in priority order. P1 wins a conflict.

## Safety of live systems and data

### P1. Do not change live without Allan's approval
- Rule: Do not change the live NanoAssetSuite site, the live database, or live tenant data without Allan's explicit approval.
- Why: Live tenants such as NIS hold real asset records.
- Source: Allan's standing rule; memory note of 2026-11-19 (no live publish without Allan's go-ahead).
- Status: Confirmed
- Check: Each live change has a recorded approval from Allan.

### P2. Change live NIS data through the app UI
- Rule: Make live NIS asset data changes through the app UI. Use direct SQL only when Allan grants a one-off exception.
- Why: The UI applies validation, permissions, and audit rules.
- Source: Memory note of 2026-11-21 (NIS data and change rules).
- Status: Confirmed
- Check: Each live data change names the UI action, or names Allan's SQL exception.

### P3. Restore test data after QA on NIS
- Rule: After a QA check that changes a NIS asset, restore each touched asset to its exact initial state.
- Why: NIS is the live company tenant.
- Source: Memory note of 2026-11-25 (settled 2026-10-09).
- Status: Confirmed
- Check: The QA report lists each touched asset and its restored state.

### P4. Guard rollback scripts
- Rule: Keep rollback scripts in `database/scripts/ops/`. Each rollback script stops unless `ConfirmRollback=YES` is set.
- Why: The startup initializer walks all subfolders under `database/scripts`. An unguarded rollback can drop tables.
- Source: Review of `feature/recover-dc38f7d` at `dd2ee09` and `e51d9fd` (2026-12-28).
- Status: Confirmed
- Check: Each rollback script in `ops/` has the `ConfirmRollback=YES` guard and a unit test.

## Security and tenant isolation

### P5. Scope all data access by tenant
- Rule: Scope each data query and each data change by the tenant or organization ID.
- Why: One tenant must not read or change another tenant's data.
- Source: `AGENTS.md` conventions.
- Status: Confirmed
- Check: Each new query has a tenant filter and a test for cross-tenant access.

### P6. Enforce permission and scope checks on each endpoint
- Rule: Check the required permission and the department, custodian, or approver scope on each endpoint that returns or changes asset data.
- Why: A signed-in user without access must not read data by a numeric ID.
- Source: `AssetPhotosController` M1 fix in `e51d9fd` (2026-12-28).
- Status: Confirmed
- Check: Each new endpoint has a permission attribute, a scope check, and a test for denied access.

### P7. Fail closed
- Rule: When a security check fails or cannot complete, deny access.
- Why: A failed check must not grant access.
- Source: Allan's standing rule; `AssetManagementCookiePrincipalValidator` catch on `net11` PR 5 (2026-12-28).
- Status: Confirmed
- Check: Each error path in an auth or scope check rejects the request.

### P8. Keep secrets out of git
- Rule: Do not commit `Web.config` secrets, `connectionStrings.config`, `machineKey.config`, or `smtp.secrets.config`.
- Why: A committed secret is exposed to each reader of the repo.
- Source: `AGENTS.md`; `docs/DEPLOYMENT-READINESS.md`.
- Status: Confirmed
- Check: The diff of each commit has no secret files and no secret values.

### P9. Keep development security bypasses out of production
- Rule: Do not ship the MFA bypass, `SecurityDiagnostics`, `debug="true"`, or `customErrors="Off"` to production.
- Why: These settings expose codes, links, and error details.
- Source: `.cursor/rules/production-dev-security-cleanup.mdc`; `docs/DEPLOYMENT-READINESS.md`; NANOSEC follow-up M3/M4 (2026-12-28).
- Status: Confirmed
- Check: The Release configuration has the bypass and diagnostics off.

### P10. Block impersonated users from sensitive actions
- Rule: Block an impersonating admin from tenant feedback actions and other sensitive tenant actions.
- Why: An impersonated session must not act as the tenant user in these flows.
- Source: `dd2ee09` fix on `feature/recover-dc38f7d` (2026-12-28).
- Status: DRAFT: confirm with Allan

## Process and version control

### P11. Keep changes on a branch until Allan approves the merge
- Rule: Put each change on a feature branch with a pull request. Do not merge to `main` without Allan's explicit approval.
- Why: Allan reviews each change before it lands on `main`.
- Source: `.cursor/rules/branch-until-approve.mdc`.
- Status: Confirmed
- Check: `main` has no unapproved commits.

### P12. Merge migration work into `net11` only
- Rule: Merge each .NET 11 migration pull request into `net11`. Merge `net11` into `main` one time, after the migration is complete, CI is green, and Allan approves.
- Why: `main` stays on .NET Framework 4.x until the hosting supports .NET 11.
- Source: `docs/migration/net11-spike.md`; Allan's standing rule.
- Status: Confirmed
- Check: Each migration PR has base branch `net11`.

### P13. Author commits as Allan with no bot trailers
- Rule: Author each commit as `A101llan`. Do not add `Co-authored-by` or other bot trailers.
- Why: Allan owns the commit history.
- Source: Allan's standing rule; Version Control reviews of `dd2ee09` and `e51d9fd`.
- Status: Confirmed
- Check: `git log` shows Allan as author and no trailers.

### P14. Verify before you report done
- Rule: Build, run the tests, and check the running app before you report a change as done.
- Why: A report must rest on evidence.
- Source: Recent fix passes on `feature/recover-dc38f7d` (build, tests, HTTP checks on LAN and LAN1).
- Status: DRAFT: confirm with Allan

## Product behavior

### P15. Keep label printing on the client
- Rule: Print labels from the client browser with Zebra Browser Print. Do not send print jobs from the server.
- Why: The Zebra ZD421 printer connects to the user's PC over USB.
- Source: `net11` PR 5 QA (`ILabelPrintDispatcher` is `ClientBrowserPrintDispatcher`, `SentByServer=false`); memory notes on the Zebra ZD421.
- Status: Confirmed
- Check: The print dispatcher reports `SentByServer=false`.

### P16. Keep product rules that Allan set
- Rule: Keep the settled product rules. Examples: each company defines its own sections; purchase-order creation is permission-based; users with no department get an org-wide view; large lists paginate.
- Why: Allan settled these rules for the product.
- Source: Memory notes of 2026-11-19 and 2026-11-20; `AGENTS.md`.
- Status: Confirmed
- Check: A change that alters a settled rule has Allan's approval.

### P17. Ask Allan about product-intent questions
- Rule: When a change depends on product intent that no rule states, ask Allan.
- Why: Only Allan decides product scope.
- Source: NANOSEC review of M2, org-wide requisition target-asset search (2026-12-28).
- Status: DRAFT: confirm with Allan

## Performance on constrained hardware

### P18. Support lower-powered devices and older browsers
- Rule: Make each feature work on lower-powered devices and older or weaker browsers. Use progressive enhancement and lightweight fallbacks. Do not add heavy effects or heavy processes on constrained hardware.
- Why: Allan tests Asset Suite from LAN1, a Dell OptiPlex with 2 GB RAM. The full SQL Server 2022 Express installer failed there with an out-of-memory error.
- Source: Allan's standing rule of 2026-12-18; memory notes of 2026-12-28 and 2026-12-29.
- Status: Confirmed
- Check: The change has a fallback, and it runs on LAN1 or under a matching memory limit.

## Evaluation

No evaluation has run yet. The file stays thin until Allan confirms the DRAFT items and accepts one evaluation result.