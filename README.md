# GetLayers — Claude Code marketplace

Public marketplace for the **GetLayers** Claude Code plugin. Installing the plugin
registers the remote GetLayers MCP **and** the skill that drives its build flow, so
Claude builds design-led sites, 3D scenes, and motion using the real library.

## Install

```
/plugin marketplace add textura-agency/getlayers-plugin
/plugin install getlayers@getlayers
```

Enable it, allow the MCP server when prompted, and the first tool call opens the
GetLayers login (a paid GetLayers plan is required). Then:

> Build me a website with GetLayers. I want **[…]**

## What's here

```
.claude-plugin/marketplace.json     marketplace catalog
plugins/getlayers/
├── .claude-plugin/plugin.json      manifest (registers the remote MCP)
├── skills/getlayers/SKILL.md       the build-flow skill (generated)
├── skills/website-art-director/    stage 1: direction, Style, page (generated)
├── skills/creative-production-studio/  stage 2: the pictures, clips and 3D (generated)
├── skills/website-motion-developer/    stage 3: the motion pass (generated)
├── skills/website-design-critic/       stage 4: review of the built page (generated)
└── README.md
```

This repo is **generated / assembled** from the private `getlayers-mcp` source repo
(the skill is synced via `npm run sync:plugin`). The plugin only references the
hosted MCP endpoint — no library source ships here.
