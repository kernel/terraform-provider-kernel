# Terraform Provider Kernel

Terraform provider for durable Kernel infrastructure configuration.

This provider manages desired state only. Browser/session runtime operations stay in the Kernel SDK and API.

## Supported

Provider configuration:

- `api_key`
- `base_url`
- `project_id`

Resources:

- `kernel_browser_pool`
- `kernel_project`
- `kernel_telemetry_destination`
- `kernel_audit_log_export_destination`

Data sources:

- `kernel_project`
- `kernel_profile`
- `kernel_proxy`
- `kernel_extension`

Import:

- `kernel_browser_pool` by canonical browser pool ID
- `kernel_project` by canonical project ID
- `kernel_telemetry_destination` by canonical telemetry destination ID
- `kernel_audit_log_export_destination` by canonical audit log export destination ID

## Not Supported

The provider intentionally does not manage:

- browser sessions
- acquire, release, or flush
- app invocation
- logs, screenshots, or live view
- audit log search, download, or destination test deliveries
- runtime status or standby state
- force-release or recovery operations
- API key, profile, proxy, or extension resources
- extension upload, download, delete, or Chrome Store operations

## Quickstart

Configure credentials with environment variables:

```sh
export KERNEL_API_KEY="..."
export KERNEL_PROJECT_ID="..."
```

Use the provider:

```hcl
terraform {
  required_providers {
    kernel = {
      source = "kernel/kernel"
    }
  }
}

provider "kernel" {}

resource "kernel_browser_pool" "example" {
  name                 = "example-pool"
  size                 = 1
  headless             = true
  kiosk_mode           = false
  stealth              = false
  start_url            = "https://example.com"
  timeout_seconds      = 90
  fill_rate_per_minute = 0
}
```

Import existing resources by canonical ID. For browser pools, the bare form
resolves the project like create (provider default, else the API key's binding);
use the project-qualified form to import from a different project:

```sh
terraform import kernel_browser_pool.example <browser-pool-id>
terraform import kernel_browser_pool.example <project-id>/<browser-pool-id>
terraform import kernel_project.example <project-id>
terraform import kernel_telemetry_destination.example <telemetry-destination-id>
terraform import kernel_audit_log_export_destination.example <audit-log-export-destination-id>
```

Kernel never returns telemetry destination header values, so an imported
destination has empty header values in state and the next apply sends the
configured values.

See the [first public release guide](docs/first-release.md) for the exact public
surface and for adopting existing Kernel projects or browser pools.

## Local Development

Build the provider:

```sh
go build -o terraform-provider-kernel ./cmd/terraform-provider-kernel
```

Run unit tests:

```sh
go test ./...
```

Run vet:

```sh
go vet ./...
```

## Local Terraform Testing

For local Terraform CLI testing, build the provider binary and use Terraform development overrides. The override value must be the absolute directory containing the `terraform-provider-kernel` executable.

```hcl
# ~/.terraformrc
provider_installation {
  dev_overrides {
    "kernel/kernel" = "/absolute/path/to/terraform-provider-kernel"
  }

  direct {}
}
```

Then run Terraform from a directory containing provider configuration:

```sh
terraform plan
```

Do not run `terraform init` solely to exercise a locally built provider through
`dev_overrides`; `init` still resolves provider dependencies through configured
installation methods. Use `init` when the configuration also needs other
providers or modules.

## Acceptance Tests

Acceptance tests that stay inside one project run automatically after changes
reach `main` and can also be started manually through the `Acceptance`
workflow. Tests that act on the organization or use two projects run locally
only, with a temporary API key. Local runs remain opt-in because they create
real Kernel resources.

Required for all acceptance tests:

```sh
export TF_ACC=1
export KERNEL_ACC=1
export KERNEL_API_KEY="..."
```

Browser-pool and data-source acceptance tests additionally require:

```sh
export KERNEL_PROJECT_ID="..."
```

The tests create uniquely named durable resources and register independent
cleanup. Browser-pool deletion remains `force=false`. One update regression
opts into rebuilding idle browsers, acquires a replacement, and releases it
with `reuse=false`; the remaining tests do not acquire, release, or recover
browsers.

Use the commands in the [selected-surface acceptance matrix](docs/acceptance.md).
It is the source of truth for current live coverage and the pre-tag release run.

## Architecture

See [docs/architecture.md](docs/architecture.md) for package layout, Terraform semantics, testing strategy, and release planning.
