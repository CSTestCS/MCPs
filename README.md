# MCPs

MCP server configuration for Claude Code (`.mcp.json`).

## Blender MCP

Uses [blender-mcp](https://github.com/ahujasid/blender-mcp) (`uvx blender-mcp`).
The MCP server talks to a socket server that an add-on runs inside Blender
(default `localhost:9876`, override with `BLENDER_HOST` / `BLENDER_PORT`).

Setup on the machine running Blender:

1. Install [uv](https://docs.astral.sh/uv/) so `uvx` is on your PATH.
2. Download `addon.py` from the blender-mcp repo.
3. In Blender: Edit > Preferences > Add-ons > Install..., pick `addon.py`, enable "Interface: Blender MCP".
4. In the 3D View sidebar (press N), open the "BlenderMCP" tab and click "Connect to Claude".
5. Start Claude Code in this repo and approve the `blender` server.

## Blockbench MCP

Uses the [Blockbench MCP plugin](https://github.com/jasonjgardner/blockbench-mcp-plugin),
which runs an HTTP MCP server inside Blockbench desktop at `http://localhost:3000/bb-mcp`.

Setup on the machine running Blockbench:

1. Open Blockbench desktop, go to File > Plugins > "Load Plugin from URL" and paste
   `https://jasonjgardner.github.io/blockbench-mcp-plugin/mcp.js`.
2. Keep the defaults under Settings > General (MCP Server Port `3000`, Endpoint `/bb-mcp`),
   or update the URL in `.mcp.json` to match.
3. Keep Blockbench open, then start Claude Code in this repo and approve the `blockbench` server.
