# Installing GodotBridge (guide for AI agents such as Cline)

GodotBridge has two parts that must both be installed:

1. **The MCP server**, a Python package on PyPI (`godotbridge`).
2. **The Godot editor plugin** in this repository (`addons/godot_mcp_bridge`), which must be inside the user's Godot project and enabled.

No API key or account is needed. The free Lite tier works without a license key.

## Requirements

- Python 3.10 or later on PATH
- Godot 4.2 or later
- A Godot project folder (the one that contains `project.godot`)

## Step 1: Install the MCP server

```bash
pip install godotbridge
```

Check it with `pip show godotbridge`. Do not run `godotbridge` by hand to test it: it is a stdio MCP server and waits for an MCP client.

## Step 2: Add the plugin to the user's Godot project

Ask the user for the path of their Godot project (the folder that contains `project.godot`) if you do not know it.

Copy the folder `addons/godot_mcp_bridge` from this repository into `<project>/addons/godot_mcp_bridge`. For example:

```bash
git clone --depth 1 https://github.com/godotbridge/addon.git godotbridge-addon
# macOS / Linux
cp -r godotbridge-addon/addons/godot_mcp_bridge <project>/addons/
# Windows (PowerShell)
Copy-Item -Recurse godotbridge-addon\addons\godot_mcp_bridge <project>\addons\
```

The plugin can also be installed from the Godot Asset Library by searching for "GodotBridge".

## Step 3: Enable the plugin (the user does this in Godot)

Tell the user to open the project in Godot and enable the plugin:
**Project → Project Settings → Plugins → GodotBridge → Enable**.

The plugin then listens on `ws://127.0.0.1:8765`. The Godot editor must stay open while the agent works.

## Step 4: Register the MCP server in Cline

Add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "godot-bridge": {
      "command": "godotbridge",
      "args": [],
      "disabled": false
    }
  }
}
```

If `godotbridge` is not found on PATH (common on Windows when Python's Scripts folder is not on PATH), use the Python module instead:

```json
{
  "mcpServers": {
    "godot-bridge": {
      "command": "python",
      "args": ["-m", "godot_mcp"],
      "disabled": false
    }
  }
}
```

## Step 5: Verify

With the Godot editor open and the plugin enabled, call the `get_bridge_status` tool. It should report that the editor is connected. Then `get_project_info` returns the project name and Godot version.

If the editor is not connected: make sure the plugin is enabled, the editor is open, and nothing else uses port 8765.

## More

- Website and docs: https://godotbridge.com/docs
- Issues: https://github.com/godotbridge/addon/issues
