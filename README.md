# pargoo agent-lab

Plugins and standalone skills for AI coding agents, maintained by **pargoo**.

## Plugins

### pargoo Strapi (Apple Silicon)

Manage Strapi content through your agent, with a panel for projects, environments and publication approvals. Requires macOS 13+ on Apple Silicon.

**Installation prompt**

> Install pargoo Strapi from https://github.com/pargoo-GmbH/agent-lab. Follow the plugin's README to connect the marketplace, install the Apple Silicon package and verify that it starts.

[Plugin documentation](plugins/strapi-editor/README.md)

### pargoo DevFlow

A plugin for AI-assisted software development, from a task description or GitHub Issue to Pull Request.

GitHub CLI (gh) is recommended for full GitHub workflow support; otherwise equivalent GitHub tooling is required.

**Included skills:**

- `develop`
- `grilling`
- `get-help`
- `refine-issue-plan`
- `who-should-do-it`
- `split-issue-into-subissues`
- `report-implementation`
- `review-implementation`
- `creating-pull-requests`

DevFlow keeps workflow State in `.devflow/runtime-states/<session-id>.json` in the session's working directory. Use one DevFlow task per agent session; start a new session for a new task.

#### Install Plugin (Codex)

```bash
codex plugin marketplace add pargoo-GmbH/agent-lab
codex plugin add pargoo-devflow@pargoo-agent-lab
```

Start a new Codex session and select a skill from the installed Plugin.

#### Install Plugin (Claude Code)

```
/plugin marketplace add pargoo-GmbH/agent-lab
/plugin install pargoo-devflow@pargoo-agent-lab
```

**Enable automatic updates (recommended)**

In `~/.claude/settings.json`, set `"autoUpdate": true` in the `extraKnownMarketplaces` entry for `pargoo-agent-lab` (source `github`, repo `pargoo-GmbH/agent-lab`). Preserve existing settings and valid JSON.

Automatic updates may not be detected immediately. To update DevFlow on demand, follow the procedure below.

Start a new Claude Code session and invoke a skill, for example `/pargoo-devflow:develop`.

#### Update Plugin (Claude Code)

To update DevFlow to the latest version:

1. Refresh the marketplace and update the plugin:

   ```bash
   claude plugin marketplace update pargoo-agent-lab
   claude plugin update pargoo-devflow@pargoo-agent-lab
   ```

2. Verify the installed version of `pargoo-devflow@pargoo-agent-lab`:

   ```bash
   claude plugin list
   ```

3. To activate the updated plugin, run `/reload-plugins` in the conversation, start a new session, or restart Claude Desktop. If updating via an agent, it must prompt the user to complete this step.

## Install Individual Skills

Install any skill independently using the [Skills CLI](https://github.com/vercel-labs/skills).

**List available skills:**

```bash
npx skills add pargoo-GmbH/agent-lab --list
```

**Install a standalone skill:**

```bash
npx skills add pargoo-GmbH/agent-lab --skill building-components
```

Available standalone skills:

- `building-components`
- `init-ghp-labels`
- `organizing-classnames`
- [`strapi-editor`](skills/strapi-editor/README.md) — editorial workflows in Codex
  and Claude Code through connected Strapi MCP tools. Independent of the Apple
  Silicon plugin above.

**Install skills from the Plugin independently:**

```bash
npx skills add pargoo-GmbH/agent-lab/plugins/pargoo-devflow
```

Select the skills to install when prompted, or specify one with `--skill`:

```bash
npx skills add pargoo-GmbH/agent-lab/plugins/pargoo-devflow --skill develop
```

Replace `develop` with another Plugin skill name to install that skill.

Add `-g` to a Skills CLI installation command to install globally instead of into the current project.
