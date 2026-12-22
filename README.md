# auxi for Claude

The auxi plugin for Claude. It lets Claude work on PowerPoint presentations through [auxi](https://www.auxi.ai).

## What is in it

- **The connector** (`.mcp.json`): auxi's remote MCP server, `https://mcp.auxi.ai/mcp`. It gives Claude the auxi tools: checking and editing decks, brand and theme workflows, the library of slides, bios and tombstones, and the Darwin screens.
- **The skill** (`skills/auxi/`): guidance that teaches Claude which auxi tool answers which request and when to confirm before changing a deck. `SKILL.md` is the short core, and the detail sits in `skills/auxi/references/`.

## What you need

- An auxi account with a seat. auxi checks the seat when you connect.
- For most tools, PowerPoint on your desktop with the auxi add-in running. A few features also work from Claude in a browser.

## Getting started

How to connect auxi to Claude, including what an administrator needs to do, is described at [auxi.ai/claude-connector](https://www.auxi.ai/claude-connector).

## Support and privacy

- Support: [auxi.ai/support](https://www.auxi.ai/support)
- Privacy policy: [auxi.ai/privacy-policy](https://www.auxi.ai/privacy-policy)

## Licence

This plugin is proprietary software of auxi Inc. and is not open source. Using it requires a valid auxi license, and seeing this repository does not grant one. The full terms are in [LICENSE](LICENSE).
