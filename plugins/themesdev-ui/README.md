# themes.dev UI plugin for Claude

Gives Claude two things for building pages with [themes.dev UI](https://www.themes.dev/ui/?ref=claude-plugin), the
free library of shadcn/ui page blocks and components (MIT):

- **MCP server `themesdev`** (`https://www.themes.dev/mcp`, Streamable HTTP, no sign-in). Four read-only tools:
  `search_items`, `list_items`, `show_item` and `install_item`. Search finds blocks, components, app screens and page
  templates by purpose ("pricing table", "sign in form"). `install_item` does not install anything itself: it returns
  the `npx shadcn add @themesdev/<name>` command and the `components.json` registry entry for you to run.
- **Skill `themesdev-ui`**: the design rules for the free blocks (tokens, type scale, spacing, props, photos, what not
  to do), so Claude fills blocks instead of restyling them.

## Install

```
/plugin marketplace add themesdev/agent-skills
/plugin install themesdev-ui@themesdev
```

## What it connects to

Only `https://www.themes.dev/mcp`, and only when Claude calls one of its tools. The queries Claude sends are search
words and item names. Nothing else leaves your machine, and the plugin runs no scripts or hooks. Free items need no
account. Items from UI Pro need your UI Pro API key, which this plugin does not ask for or store.

## More

- Skills page: https://www.themes.dev/ai/skills/?ref=claude-plugin
- UI Pro (paid blocks, templates and 29 themes, each with its own design skill): https://www.themes.dev/?ref=claude-plugin
- Privacy: https://www.themes.dev/privacy/

MIT licensed.
