# GetLayers — Claude Code plugin

Installs everything needed to build with GetLayers, in one step:

- **Registers the remote MCP** `getlayers` → `https://mcp.getlayers.ai/mcp`
  (OAuth-gated; the first tool call opens a Supabase login).
- **Bundles the `getlayers` skill**, which drives the MCP through its correct flow
  (call `getlayers_start` first, present the modes, compose before laying out, one
  Style, tint through CONFIG) so builds use the library instead of generic output.

## Install

```
/plugin marketplace add textura-agency/getlayers-plugin
/plugin install getlayers@getlayers
```

On enable, the skill auto-loads and Claude Code prompts once to allow the MCP
server. After that, both are active on every session in that scope.

Then just ask:

> Build me a website with GetLayers. I want **[…]**

## Maintainers

`skills/getlayers/SKILL.md` is **generated** from the canonical skill in the
private `getlayers-mcp` repo (`npm run sync:plugin`). Don't edit it here.
