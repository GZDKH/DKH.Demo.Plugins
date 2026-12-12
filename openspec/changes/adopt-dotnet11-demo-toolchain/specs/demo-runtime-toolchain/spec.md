## ADDED Requirements

### Requirement: Stable .NET 11 demo toolchain

The demo host, sample plugin and maintained tests SHALL target `net11.0` and use
C# 15 with exact SDK 11.0.101. Required CI SHALL inherit accepted immutable
shared build and test templates and use an SDK image matching the repository pin.

#### Scenario: Normal build

- **WHEN** a developer or CI builds the solution using its normal entry point
- **THEN** all maintained projects build and tests run on .NET 11 with the exact SDK

### Requirement: Plugin lifecycle and SQLite compatibility

The demo host SHALL retain its discovery and extension behavior, with host-owned
EF and SDK assemblies and real SQLite persistence.

#### Scenario: Sample plugin lifecycle

- **WHEN** an operator runs a freshly built host, disables and re-enables the sample plugin, then restarts the host
- **THEN** the plugin is discovered, enrichment follows its enabled state, and the migrated SQLite database retains the same seeded setting
