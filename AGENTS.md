# DKH.Demo.Plugins

<!-- BEGIN REQUIRED-READING -->

Before GZDKH work, read `agents/DKH.AgentRules/AGENTS.md` and
`agents/DKH.AgentRules/rules/codex/triggers.md`. Use the GZDKH workspace
supplied for the task if it contains both files. Otherwise search the ancestors
of `git rev-parse --path-format=absolute --git-common-dir` for both files.
If neither location contains both files, ask for the GZDKH workspace path.
Open further rules only when triggered.

<!-- END REQUIRED-READING -->

Owns the plugin host demonstration and its sample plugin. The host loads the
plugin through its real lifecycle and the sample persists to SQLite; do not
qualify its migrations using PostgreSQL or an in-memory substitute.

Preserve `ExcludeAssets="runtime"` for host-owned SDK/EF assemblies to avoid type
identity conflicts. The `CopyPluginToHost` output is the plugin DLL, deps.json and
manifest; do not treat arbitrary files under the plugin output directory as
trusted generated artifacts.

For setup or current verification commands, read `README.md` and the actual
project manifests/CI.
