# themes.dev agent skills

Design skills and a Claude Code plugin for [themes.dev](https://www.themes.dev/?ref=github-agent-skills) UI: shadcn/ui
blocks, components and page templates for React, Astro and plain HTML.

| Path | What |
|---|---|
| `skills/themesdev-ui/` | The free design skill (Agent Skills `SKILL.md`): how the blocks fit together. MIT. |
| `plugins/themesdev-ui/` | Claude plugin: the skill plus the themes.dev MCP server (`https://www.themes.dev/mcp`). |
| `.claude-plugin/marketplace.json` | Marketplace `themesdev`. |

## Install

Claude Code plugin (skill and MCP server):

```
/plugin marketplace add themesdev/agent-skills
/plugin install themesdev-ui@themesdev
```

The skill only, in Claude Code, Cursor, Codex and other agents:

```
npx skills add themesdev/agent-skills
```

or through the shadcn registry: `npx shadcn@latest add https://www.themes.dev/r/ui/skill-ui.json`.

## UI Pro skills

UI Pro (paid) comes with `skill-ui-pro` and one skill per website theme. They are installed from the UI Pro registry
with your API key and are not part of this repository. Details: https://www.themes.dev/ai/skills/?ref=github-agent-skills

MIT licensed.
