# Maintainer notes

This repository holds only the plugin marketplace for Claude Code and Codex, plus its README and these notes. The marketplace is named `themodelsway`. Each plugin lives in its own repository.

## Files

- `.claude-plugin/marketplace.json`: the Claude Code marketplace.
- `.agents/plugins/marketplace.json`: the Codex marketplace.
- `README.md`: install, update and remove steps for users, and a table of plugins.

Both marketplace files list the same plugins at the same commit. Change them together. Paths differ: Claude Code writes `plugins/<plugin>`, Codex writes `./plugins/<plugin>`. A marketplace entry's `name` must equal the plugin's manifest `name`.

## Releasing a plugin version

1. In the plugin's repository, bump the version in both its manifests (`.claude-plugin/plugin.json` and `plugin.json`) and push. Tag it if wanted.
2. Here, set the entry's `sha` (and `ref`, if the plugin is tagged) to that commit in both marketplace files.
3. Run the checks below.
4. Commit.

## Adding a plugin

1. The plugin's folder must hold both manifests and must not depend on anything outside the folder.
2. Add an entry to both marketplace files. The repository must be public, or installs break.
3. Add a row to the README table.
4. Run the checks.

## Checks

1. `claude plugin validate .`, and both JSON files parse.
2. Fresh install on each host from this folder: add it as a local marketplace, install the plugin, and confirm it is listed at the pinned commit. Claude Code: `claude plugin list`. Codex: `codex plugin list --marketplace themodelsway`.

Tests never touch the maintainer's real agent configuration. Registering a marketplace named `themodelsway` there would replace the real one. Use throw-away folders for every run: `CLAUDE_CONFIG_DIR=<tmp>/claude` for Claude Code and `CODEX_HOME=<tmp>/codex` for Codex. The runs need the network to fetch the plugin repositories.
