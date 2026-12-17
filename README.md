# RhinoAiMCP for Claude

Connect Claude to [Rhino](https://www.rhino3d.com/) through the RhinoAiMCP plugin. Claude can then help with 3D
modeling, 2D drawing and Grasshopper workflows by talking to a local MCP server that runs inside Rhino.

This repository is a Claude plugin bundle. It contains only the `.mcpb` bundle that connects Claude to the server;
the skills live inside the RhinoAiMCP plugin for Rhino.

## Requirements

- Rhino 7, 8 or 9 (Windows or Mac) with the [RhinoAiMCP](https://www.rhinoaimcp.com) plugin installed.
- The RhinoAiMCP server running on port **3001** (the default).
- A RhinoAiMCP license or its free trial. See [rhinoaimcp.com](https://www.rhinoaimcp.com) for the current plans.

## Installation

1. Install the RhinoAiMCP plugin in Rhino from [rhinoaimcp.com](https://www.rhinoaimcp.com).
2. Start the RhinoAiMCP server in Rhino and confirm that it is listening on port 3001.
3. Install this plugin bundle from the Claude plugin directory.
4. Ask Claude to do something in your open Rhino document.

## Troubleshooting

- **Claude cannot connect:** make sure Rhino is open and the RhinoAiMCP server is running.
- **Port 3001 is busy:** another program may be using it. Close that program, or change the server port in the plugin
  and make the same change in the bundle settings.
- **Check the port on Windows:** run `netstat -ano | findstr :3001` in a terminal.
- **Check the port on Mac:** run `lsof -i :3001` in a terminal.
- **Firewall or security software:** allow local connections to `localhost` on that port.

## License

The files in this repository are released under the [MIT License](LICENSE). The RhinoAiMCP plugin for Rhino is a
separate product with its own [terms](https://www.rhinoaimcp.com/terms).

The RhinoAiMCP name and logo (including ssets/icon.png) are not covered by the MIT License. They remain the
property of Averden LLC. See [NOTICE.md](NOTICE.md).

## Privacy

The MCP server runs on your own computer and the bundle connects to it locally. RhinoAiMCP does not receive your
models. When the plugin checks your license or trial, it shares basic technical details (plugin, Rhino and system
versions). Content you send to Claude is handled by Anthropic under its own terms. Full details:
[rhinoaimcp.com/privacy](https://www.rhinoaimcp.com/privacy).
