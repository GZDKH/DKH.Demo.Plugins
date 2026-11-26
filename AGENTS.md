# DKH.Demo.Plugins


<!-- BEGIN REQUIRED-READING -->

## Required Reading (MUST read before working)

Before starting any task in this repository, read the shared DKH.AgentRules entrypoint:

1. `agents/DKH.AgentRules/AGENTS.md` — shared Codex entrypoint.
2. `agents/DKH.AgentRules/rules/codex/triggers.md` — select the rules and skills for the current task.

Resolve these paths from the GZDKH workspace root. In a linked worktree, locate
that workspace through the primary checkout reported by
`git rev-parse --path-format=absolute --git-common-dir`. Load profiles and
procedures only when the trigger index calls for them.

---

<!-- END REQUIRED-READING -->
Demo repository for validating the DKH.Platform plugin system.

## Build and test

```bash
dotnet build DKH.Demo.Plugins.slnx -c Release   # 0 errors, 0 warnings
dotnet test DKH.Demo.Plugins.slnx -c Release     # all tests pass
```

## Key conventions

- SamplePlugin uses `ExcludeAssets="runtime"` for Platform/EF packages (assembly isolation)
- Plugin output is copied to `src/DKH.Demo.Plugins.Host/plugins/sample-plugin/` by MSBuild target
- The `plugins/` directory is gitignored
- Host uses `Platform.CreateWeb(args)` entry point
- All Platform config under `Platform:*` prefix in appsettings.json
