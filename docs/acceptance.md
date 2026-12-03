# Selected-Surface Acceptance Matrix

This document is the live-API release gate for the provider's selected public
surface. Unit tests remain the fast default. Acceptance tests that stay inside
one project run in the `Acceptance` workflow after changes reach `main` and on
manual dispatch. The rest need an API key for the whole organization and run
only through explicit local opt-in.

The selected surface contains four managed resources and four read-only data
sources. It does not claim coverage for future or unregistered Kernel objects.

## Gate Rules

- Set both `TF_ACC=1` and `KERNEL_ACC=1`.
- Use unique `kernel-tf-*` names for every created fixture.
- Register cleanup as soon as a canonical ID exists.
- Verify deletion through a follow-up API read.
- Keep browser-pool deletion non-forceful.
- Do not exercise runtime state except for the browser-pool update regression,
  which explicitly enables `rebuild_idle_browsers_on_update`, acquires one
  replacement, and releases it with `reuse=false`.
- Keep live tests out of pull-request CI.
- Run the complete matrix against the release commit before tagging.

## Environment

```sh
export TF_ACC=1
export KERNEL_ACC=1
export KERNEL_API_KEY=...
export KERNEL_PROJECT_ID=...
export KERNEL_ALT_PROJECT_ID=... # optional second project
export KERNEL_BASE_URL=...       # optional non-production API
export KERNEL_AUDIT_EXPORT_BUCKET=...   # audit log export destination only
export KERNEL_AUDIT_EXPORT_REGION=...
export KERNEL_AUDIT_EXPORT_ROLE_ARN=...
```

`KERNEL_PROJECT_ID` is required for the browser-pool resource and all four data
sources. The project and telemetry destination resources are organization-scoped
and do not require it; the telemetry destination test needs an API key that is
not bound to a project.

The audit log export destination resource is organization-scoped too. Its test
needs an API key that is not bound to a project, on a Kernel plan that includes
audit logs, plus an S3 bucket, its region, and a role that Kernel can assume. The
test skips when those three variables are unset, so check that it ran.

## Matrix

| Surface | Package | Live scenario |
| --- | --- | --- |
| `kernel_project` resource | `./internal/resources/project` | Create, rename with stable ID, no-drift plan, canonical-ID import, post-import no drift, delete, and HTTP 404 verification. |
| `kernel_browser_pool` resource | `./internal/resources/browserpool` | Create, durable update with stable ID, opt into rebuilding and acquire an idle browser after a configuration change, no-drift plan, provider-default and explicit project scope, bare and project-qualified import, non-force delete, and HTTP 404 verification. |
| `kernel_telemetry_destination` resource | `./internal/resources/telemetrydestination` | Create with headers, update name, endpoint, description, and headers with stable ID, remove all headers, verify header names through the API, no-drift plan, canonical-ID import, delete, and HTTP 404 verification. |
| `kernel_audit_log_export_destination` resource | `./internal/resources/auditlogexportdestination` | Create paused with a unique prefix, verify computed `external_id` and `kernel_role_arn`, activate explicitly, update the prefix and pause with stable ID, verify the paused status through the API, no-drift plan, canonical-ID import, delete, and HTTP 404 verification. |
| `kernel_project` data source | `./internal/datasources/project` | Create a unique project fixture, read it by ID and exact name, read the provider-default project, verify durable metadata and no drift, then delete and require coded `not_found`. |
| `kernel_profile` data source | `./internal/datasources/profile` | Create a durable profile fixture through the SDK, read it by ID and exact name with explicit and default project scope, verify durable metadata and no drift, then delete and require coded `not_found`. |
| `kernel_proxy` data source | `./internal/datasources/proxy` | Create a managed datacenter proxy fixture through the SDK, read it by ID and exact name with explicit and default project scope, verify durable masked metadata and no drift, then delete and require coded `not_found`. |
| `kernel_extension` data source | `./internal/datasources/extension` | Upload a durable extension fixture through the SDK, read it by ID and exact name with explicit and default project scope, verify durable metadata excludes runtime usage, verify no drift, then delete and require coded `not_found`. |

The tests exist in the repository. That does not prove they passed against a
particular release commit; the release record supplies that evidence.

Browser-pool acceptance does not yet exercise Kernel's conditional default for
`refresh_on_profile_update`. A future live test should create durable profile
fixtures through the SDK and cover attaching a profile, changing profiles, and
clearing the profile while the attribute is omitted. Unit and fake-API tests
cover those transitions today.

## Commands

Run packages independently for fast failure isolation:

```sh
go test -count=1 -timeout=30m -v ./internal/resources/project -run TestAcc
go test -count=1 -timeout=30m -v ./internal/resources/browserpool -run TestAcc
go test -count=1 -timeout=30m -v ./internal/resources/telemetrydestination -run TestAcc
go test -count=1 -timeout=30m -v ./internal/resources/auditlogexportdestination -run TestAcc
go test -count=1 -timeout=30m -v ./internal/datasources/project -run TestAcc
go test -count=1 -timeout=30m -v ./internal/datasources/profile -run TestAcc
go test -count=1 -timeout=30m -v ./internal/datasources/proxy -run TestAcc
go test -count=1 -timeout=30m -v ./internal/datasources/extension -run TestAcc
```

### In the workflow

The `Acceptance` workflow runs four matrix jobs with `fail-fast: false` after
changes reach `main` and on manual dispatch: the profile, proxy and extension
data sources, and `TestAccBrowserPoolLifecycle`. Each stays inside one project.

Those jobs hold no stored API key. Each exchanges its GitHub OIDC token for a Kernel access token through
[workload identity federation](https://www.kernel.sh/docs/info/workload-identity/github-actions)
and passes it to the provider as `KERNEL_API_KEY`. The token lasts about five
minutes and cannot be renewed mid-test, so `go test` runs with a four-minute
timeout. The federation rule's ID comes from the
`KERNEL_FEDERATION_RULE_ID_ACCEPTANCE` repository variable, and the rule
accepts this workflow on `main` only.

### Locally only

The workflow does not run these, and the repository stores no API key for them:

- the project resource, the project data source and the audit log export
  destination, which act on the organization;
- the telemetry destination, which Kernel refuses to change from any credential
  that is limited to one project;
- `TestAccBrowserPoolProjectScoped`, which uses a second project.

A federated token is limited to one project, so each needs an API key that is
not bound to one. Run them before tagging a release, and after changing any of
those packages:

1. In the Kernel dashboard, create an API key that is not bound to a project.
   Give it the shortest expiry that covers the run.
2. Export it as `KERNEL_API_KEY` with the other variables under
   [Environment](#environment). Set `KERNEL_ALT_PROJECT_ID` to a second project
   for the browser-pool test.
3. Run:

   ```sh
   go test -count=1 -timeout=30m -v ./internal/resources/project -run TestAcc
   go test -count=1 -timeout=30m -v ./internal/resources/telemetrydestination -run TestAcc
   go test -count=1 -timeout=30m -v ./internal/resources/auditlogexportdestination -run TestAcc
   go test -count=1 -timeout=30m -v ./internal/datasources/project -run TestAcc
   go test -count=1 -timeout=30m -v ./internal/resources/browserpool -run '^TestAccBrowserPoolProjectScoped$'
   ```

4. Delete the API key.

## Outside The Selected Surface

The release does not include a browser-pool data source or profile, proxy,
extension, deployment, app, or API-key resources. Runtime/session operations
remain outside Terraform. Unregistered surfaces are not acceptance blockers for
this selected release.

## Release Record

Record the following in the release PR or release issue:

```text
Commit:
Workflow run URL:
Local run by:
API environment:
Started at:
Completed at:
Package results:
Interrupted or timed-out jobs:
Leaked-resource audit completed:
```

Do not record credentials or secret values. A process-level timeout can bypass
`t.Cleanup`; follow the cleanup procedure in
[Release And Security Checklist](release.md) before rerunning or tagging.
