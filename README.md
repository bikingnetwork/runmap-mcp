<p align="center">
  <a href="https://runmap.app/mcp"><img src="https://runmap.app/og-en.jpg" alt="Runmap: running routes from your door" width="100%"></a>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Runmap&connectorUrl=https%3A%2F%2Frunmap.app%2Fmcp"><img src="https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add to Claude"></a>
  <a href="https://runmap.app/mcp"><img src="https://img.shields.io/badge/How_to-connect-10142B?style=for-the-badge" alt="How to connect"></a>
  <a href="https://runmap.app"><img src="https://img.shields.io/badge/runmap.app-1F3BFF?style=for-the-badge" alt="runmap.app"></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-bikingnetwork-runmap-mcp-2aec64a0"><img src="https://mcp-index.tensorblock.co/v1/servers/github-bikingnetwork-runmap-mcp-2aec64a0/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

# Runmap MCP

A free remote [MCP](https://modelcontextprotocol.io) server that plans runs anywhere in the world and shows them on a live map in the chat. No sign-up, no API key.

```
https://runmap.app/mcp
```

## Connect

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector → paste the address.

**ChatGPT**: Plugins → Add → Add custom MCP server → paste the address, no authentication.

**Claude Code**

```bash
claude mcp add --transport http runmap https://runmap.app/mcp
```

Or install it as a plugin:

```
/plugin install runmap --marketplace bikingnetwork/runmap-mcp
```

**Cursor, Windsurf and others**

```json
{ "mcpServers": { "runmap": { "url": "https://runmap.app/mcp" } } }
```

## Try asking

- Suggest three 10 km running loops from Plaça de Catalunya in Barcelona.
- I have 45 minutes to run near Hyde Park Corner in London. Where should I go?
- Plan a run from Roma Termini to the Colosseum and back by different streets.
- Give me mile splits to finish this run in 54 minutes.
- Find me a 12 km trail run from Zakopane.

## Runs on a live map

| Loops to choose from | Splits for a target time |
|---|---|
| ![Three 10 km loops from Plaça de Catalunya in Barcelona](https://runmap.app/github/loops.jpg) | ![Mile splits for a run through Central Park](https://runmap.app/github/splits.jpg) |
| **Past the sights and back** | **Water, toilets and coffee on the way** |
| ![A run from Roma Termini to the Colosseum and back](https://runmap.app/github/sights.jpg) | ![Places along a run near Hyde Park](https://runmap.app/github/water.jpg) |

The map opens inside apps that support MCP Apps. Everywhere else you get a link and GPX or FIT files.

## Tools

| Tool | What it does |
|---|---|
| `plan_loop` | Round runs by distance or time, through parks and along water, away from big roads |
| `plan_run_to` | A run to a place or past sights, one way or there and back |
| `change_run` | Go past a place, avoid a street, reverse, flatter, no stairs, trail or asphalt |
| `pace_plan` | Splits per kilometre or mile for a target time, adjusted for hills |
| `find_on_run` | Drinking water, toilets, cafés and shops on the way |
| `show_run` | Runs again on the map, side by side |
| `export_run` | GPX and FIT files for watches and apps |

Every change makes a new version, so earlier ones stay.

## Good to know

- Transport: Streamable HTTP. Authentication: none.
- Official MCP Registry: `app.runmap/runs`.
- The server runs at runmap.app. This repository holds its description and registry file.
- A run is kept for 180 days under a random number, without your name. Anyone with its link can open it.
- Times are estimates. Street lighting, safety at night and closures are not on the map.
- Map data © OpenStreetMap contributors (ODbL), OpenFreeMap, OpenMapTiles. Terrain © Mapterhorn.
- [Terms](https://runmap.app/terms/) · [Privacy](https://runmap.app/privacy/)

Made by the team of [Biking Network](https://biking.network), which has [the same for cycling](https://github.com/bikingnetwork/biking-network-mcp). Questions? [Open an issue](https://github.com/bikingnetwork/runmap-mcp/issues) or write to team@biking.network.
