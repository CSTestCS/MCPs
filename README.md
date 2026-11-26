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
