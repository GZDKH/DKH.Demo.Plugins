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
