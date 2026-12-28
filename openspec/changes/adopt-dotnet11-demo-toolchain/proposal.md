## Why

The demo host, sample plugin and tests currently use .NET 10. Infrastructure
[#173](https://gitlab.xnata.com/gzdkh/infra/DKH.Infrastructure/-/issues/173)
sets .NET 11 and C# 15 as the maintained application baseline.

## What Changes

- Pin SDK 11.0.101 and select .NET 11 and C# 15 for the host, plugin and tests.
- Verify the sample plugin lifecycle and its real SQLite database on the new
  runtime.
- Run build, tests and format through the accepted shared .NET 11 CI toolchain
  after its servicing update passes main CI.

## Capabilities

### New Capabilities

- `demo-runtime-toolchain` defines the demo SDK and plugin lifecycle acceptance.

### Modified Capabilities

None.

## Impact

The host and sample plugin migrate together. The plugin continues to resolve EF
and SDK assemblies from the host. The existing SQLite migration, seeded setting
and extension behavior are preserved.

## Follow-up for Demo.Plugins #9

Extend this change for [#9](https://gitlab.xnata.com/gzdkh/demos/DKH.Demo.Plugins/-/issues/9)
on branch `build/9-demo-net11-01a26b13` in `.worktrees/sdk11-9-01a26b13`.
At `756cd1b3`, the host uses Platform.MinimalApi 1.5.0. Its transitive HTTP
dependency loads ASP.NET Core OpenAPI 10.0.15, which requires OpenAPI below 3.
The central 2.13.1 pin in `Directory.Packages.props` also blocks the next
Platform update. Select the released Platform.Http 2.0.0 in the host and
align its OpenAPI dependencies. Move the SQLite provider and EF tools to
the same .NET 11 servicing line. Keep the existing schema and plugin package
boundary. Only this demo changes. Platform publication, plugin privileges
and deployment are outside this change.
