# themodelsway plugins

The marketplace for themodelsway's plugins, for Claude Code and Codex.

## Plugins

| Plugin | What it does | Setup and use |
|---|---|---|
| `jobkit` | Interview preparation toolkit for Claude Code and Codex — mock interviews, personalized tutoring, readiness assessment, and resume tailoring. | [JobKit README](https://github.com/themodelsway/jobkit#readme) |
| `dmem` | Decision memory for Claude Code and Codex — capture and recall decisions and their rationale across sessions and projects, with a browser-based UI to view, search, edit, and manage decision history. | [dmem README](https://github.com/themodelsway/dmem#readme) |

Each plugin's own setup, permissions and data locations are in its README. This page covers only how to get plugins from this marketplace.

## Before you begin

You need Claude Code or Codex, signed in, and recent enough to have plugin commands. Run `claude plugin --help` or `codex plugin --help` in a terminal to check. The computer must be online, because installing downloads the plugin from GitHub.

A marketplace is a list of plugins. You add the list once, then install plugins from it. Three names are involved: `themodelsway/plugins` is the GitHub repository, `themodelsway` is the marketplace, and `jobkit` (for example) is a plugin.

## Install on Claude Code

1. Add the marketplace, in Claude Code: `/plugin marketplace add themodelsway/plugins`
2. Install a plugin: `/plugin install <plugin>@themodelsway`. When asked for a scope, choose user scope ("install for you"), so the plugin works in every folder. In a terminal: `claude plugin install <plugin>@themodelsway --scope user`.
3. Start a new session.
4. Check: `claude plugin list` shows the plugin as enabled.

For example, `/plugin install jobkit@themodelsway`.

## Install on Codex

1. Add the marketplace: `codex plugin marketplace add themodelsway/plugins`
2. Install a plugin: `codex plugin add <plugin>@themodelsway`
3. Restart `codex`.
4. Check: `codex plugin list --marketplace themodelsway` lists the plugin as installed.

For example, `codex plugin add jobkit@themodelsway`.

## Update

Claude Code, in a terminal:

1. `claude plugin marketplace update themodelsway` refreshes the list of versions.
2. `claude plugin update <plugin>@themodelsway` updates the plugin. A new session applies it.

Codex:

1. `codex plugin marketplace upgrade themodelsway` refreshes the list of versions.
2. `codex plugin add <plugin>@themodelsway` again installs the new version.

## Remove

- Claude Code: `/plugin uninstall <plugin>@themodelsway`. To forget the marketplace too, `claude plugin marketplace remove themodelsway`.
- Codex: `codex plugin remove <plugin>@themodelsway`. To forget the marketplace too, `codex plugin marketplace remove themodelsway`.

Removing a plugin does not delete the data it saved. See the plugin's own README for where that data is and how to remove it.

## Notes for contributors

Maintainer notes are in [AGENTS.md](AGENTS.md).

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Each plugin has its own license in its own repository.
