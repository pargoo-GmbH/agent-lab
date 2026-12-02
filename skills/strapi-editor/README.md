# Strapi editor skill

An editorial workflow for Codex and Claude Code that works on Strapi content
through Strapi MCP tools the user has connected in their agent. `SKILL.md` is the
only source of workflow instructions. This skill is independent of the macOS
plugin in `plugins/strapi-editor`.

## Requirements

The skill relies only on the tools' contract, not on who serves them:

- `get_project_context` and `get_content_guide` with `contractVersion: 1`, plus
  the content tools the guide names. These are offered by pargoo Strapi projects;
  the skill is not meant for other Strapi servers. If either tool is missing or
  the contract does not match, the skill only reads content.
- For images: `begin_image_upload` and `finish_image_upload`, the media folder
  tools (`media_list_folders`, `media_create_folder`, `media_get_asset`), `curl`
  and network access for it, and the original image as a local file.

Tool names may carry a connection prefix such as `strapi-develop_`. The skill
contains no MCP server, credentials or endpoints, and installing it grants no
CMS access.

## Install

Install it with the [Skills CLI](https://github.com/vercel-labs/skills) for
Codex, Claude Code or both:

```bash
npx skills add pargoo-GmbH/agent-lab --skill strapi-editor -a codex -a claude-code
```

Add `-g` to install globally instead of into the current project. Connect the
Strapi MCP server in the same agent separately.

## Extend the workflow

| Material                                                           | Location                                                                                  |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| A rule needed throughout the existing editing workflow             | `skills/strapi-editor/SKILL.md`                                                           |
| A detailed guide needed only for a particular editing task         | `skills/strapi-editor/references/<topic>.md`, linked from `SKILL.md` with when to read it |
| A separate task with its own trigger, such as a content audit      | A sibling `skills/<skill-name>/SKILL.md`                                                  |
| A customer's tone, terminology, content formats, fields or locales | That project's `get_project_context` and `get_content_guide`                              |
| Mechanics of gateway tools (uploads, connect links, error fields)  | The gateway's tool descriptions and results, not this skill                               |

Keep each rule in one source. Project guides describe content requirements;
they do not override prefix selection or publication confirmation rules.
