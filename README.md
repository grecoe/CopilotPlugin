# Example Code Review Plugin

A small, report-only GitHub Copilot CLI plugin for reviewing local Git changes. It uses the portable Agent Plugins format with `plugin.json` at the repository root. It supports working-tree reviews and branch comparisons without modifying files or requiring an MCP server.

## Prerequisites

- GitHub Copilot CLI
- A current Git release
- A local Git repository to review

The plugin uses the local Git command-line interface. A Git or GitHub MCP server is not required.

## Repository development environment

When Copilot starts from this repository and the folder is trusted, it automatically
loads `.github/copilot-instructions.md`, `AGENTS.md`, and `.mcp.json`. The workspace
MCP configuration includes only the public Microsoft Learn documentation server. No
additional Git MCP is configured because review evidence comes from local read-only
Git commands, while Copilot already provides its own hosted GitHub capabilities.

## Enable it for one repository

The repository using this plugin can register and enable it through
`.github/copilot/settings.json`. Contributors do not need to clone the plugin first.
After they trust the repository folder, Copilot installs the plugin if needed and
enables it only for that repository.

```json
{
  "extraKnownMarketplaces": {
    "example-code-review-marketplace": {
      "source": {
        "source": "git",
        "url": "https://github.com/grecoe/CopilotPlugin.git"
      }
    }
  },
  "enabledPlugins": {
    "example-code-review@example-code-review-marketplace": true
  }
}
```

The plugin repository must be published at that URL, and each contributor must have
read access. Start Copilot from the configured repository and trust the folder when
prompted. The marketplace catalog in `.github/plugin/marketplace.json` tells Copilot
where the plugin is located.

## Use an unpublished plugin locally

Start Copilot from the repository you want to review and provide the plugin's local path:

```console
copilot --plugin-dir "<path-to-CopilotPlugin>" plugin list
copilot --plugin-dir "<path-to-CopilotPlugin>"
```

Confirm that `example-code-review` appears in the plugin list. In the Copilot session, `/skills list` should include `example-code-review:code-review`.

## Run a review

Review staged, unstaged, and untracked changes:

```text
/example-code-review:code-review scope=working-tree
```

Review the current branch against a base branch:

```text
/example-code-review:code-review scope=branch-diff base=origin/main
```

Limit the focus and reporting threshold:

```text
/example-code-review:code-review scope=working-tree focus=correctness,tests min-severity=high
```

### Options

| Option | Values | Default |
| --- | --- | --- |
| `scope` | `working-tree`, `branch-diff` | `working-tree` |
| `base` | A valid Git ref or commit; branch-diff only | Remote default branch when detectable |
| `focus` | `all` or a comma-separated subset of `correctness`, `tests`, `security`, `maintainability` | `all` |
| `min-severity` | `critical`, `high`, `medium`, `low` | `medium` |

The review is static and report-only. It does not edit files, change the index, run tests, or publish comments.

For safety, files with shell-sensitive path names, binary content, or excessive size are listed as not reviewed rather than passed to shell commands.

## Install globally after publication

To make the plugin available across repositories instead, install it directly from GitHub:

```console
copilot plugin install grecoe/CopilotPlugin
copilot plugin list
```

Start a new Copilot session after installing from a shell. Installing interactively with `/plugin install grecoe/CopilotPlugin` loads it in the current session.

The remote installation paths cannot be validated until these plugin files are committed and pushed.

## Manage an installed plugin

```console
copilot plugin disable example-code-review
copilot plugin enable example-code-review
copilot plugin update example-code-review
copilot plugin uninstall example-code-review
```

Changes made with `enable` or `disable` apply to future sessions.

## Troubleshooting

- **Plugin is missing:** Run `copilot plugin list`. If it is disabled, enable it and start a new session. For local development, include `--plugin-dir` each time Copilot starts.
- **Skill is missing:** Run `copilot --plugin-dir "<path-to-CopilotPlugin>" skill list` or `/skills list` in a session.
- **Base ref cannot be resolved:** Fetch or create the desired ref yourself, then pass it explicitly with `base=<git-ref>`. The plugin does not fetch remotes. Update Git if it does not recognize the safe ref-validation options.
- **Nothing is reviewed:** Confirm the selected scope contains changes. Working-tree scope includes untracked files; branch-diff scope includes committed changes after the merge base.

## License

MIT
