# DOOMSCROLLR Agent Skill

This repo hosts the **DOOMSCROLLR** Agent Skill — an open-standard skill (per the [Agent Skills specification](https://agentskills.io/specification)) that teaches AI agents how to build and operate owned-audience websites with [DOOMSCROLLR](https://doomscrollr.com).

## Use it

The skill is in [`SKILL.md`](./SKILL.md). Drop it into your agent's skills directory (or install via your platform's skill installer) and the agent will activate it whenever the user asks for owned audience / Linktree / Shopify / Substack / membership / ticket / capture-form work.

## Companion MCP server

This skill pairs with the official DOOMSCROLLR MCP server:

- **Hosted MCP:** `https://mcp.doomscrollr.com/mcp` (OAuth + Bearer)
- **Official MCP Registry:** `com.doomscrollr/mcp`
- **npm:** [`@doomscrollr/mcp-server`](https://www.npmjs.com/package/@doomscrollr/mcp-server)
- **Source:** <https://github.com/DOOMSCROLLR/mcp>

## Distribution

The same skill is also published to:

- **OpenClaw / ClawHub:** <https://clawhub.ai/aaayersss/doomscrollr>
- **Anthropic Connectors Directory:** submitted (paired with the DOOMSCROLLR MCP connector)

## License

MIT.
