# RoboDK Antigravity Copilot

> **Work in Progress (WIP):** This project is an active experimental prototype. Nothing is guaranteed to work out of the box across all RoboDK versions, robot models, or OS configurations — use at your own risk (and always in simulation first).

A local **FastMCP server (`robodk-mcp`)** and a native **PySide6 RoboDK Add-in (`AntigravityCopilot`)** that connect [RoboDK](https://robodk.com/) to AI coding agents (such as Antigravity / MCP-compatible clients) for robot cell building, online library search, kinematics, Pick & Place simulation events, and offline programming.

---

## How It Works

```text
+-----------------------------------+        stdio JSON-RPC 2.0        +-----------------------------+
| RoboDK 6.x                        | <------------------------------> | Antigravity CLI (`agy acp`) |
|  └─ AntigravityCopilot (PySide6)  |    live selection + snapshots    |  └─ LLM + RoboDK Skills     |
+-----------------+-----------------+                                  +--------------+--------------+
                  |                                                                   |
                  | RoboDK Socket API (localhost:20500+)                              | MCP stdio
                  v                                                                   v
         +--------+-------------------------------------------------------------------+--------+
         | robodk-mcp (Local FastMCP Server — 33 hardened simulation-first tools)             |
         |  • Warm single-thread Robolink() worker (no socket corruption on concurrent calls)  |
         |  • Online Library search & cached CDN download (1,800+ robots, axes, tools)        |
         |  • Kinematics (FK / nested-frame IK / batch IK up to 50 poses) & collisions        |
         |  • Native Pick & Place Simulation Events (INS_TYPE_EVENT Attach / Detach)          |
         |  • License-free external scene export/import (.robodk-scene.json, multi-robot OK)  |
         +------------------------------------------------------------------------------------+
```

### Main Components

1. **`mcp_server/` (`robodk-mcp` — 33 MCP Tools)**
   - **Session & Free-License Persistence:** `station_status`, `start_robodk`, `new_station`, `open_station`, `save_station`, `export_scene_json`, `import_scene_json`, `set_run_mode`. External `.robodk-scene.json` export/import rebuilds multi-robot stations without calling `rdk.Save()` (useful on RoboDK Free licenses).
   - **Inspection, Online Library & Visual Feedback:** `list_items`, `get_item_details`, `get_active_context` (bounded untrusted-data envelope), `list_library_files`, `search_online_library`, `load_online_library_model` (official `cdn.robodk.com` catalog with 24h local cache), `list_post_processors`, `render_snapshot` (PNG viewport capture with LRU cache).
   - **Cell & Scene Editing:** `add_file`, `add_frame`, `add_tool`, `add_target`, `set_item_pose`, `reparent_item`, `configure_item`, `delete_item`.
   - **Kinematics, Collisions & Gripper:** `solve_kinematics` (FK, nested-frame IK, batch IK), `check_collisions`, `set_robot_joints`, `move_robot`, `gripper_action` (immediate `attach`/`detach`).
   - **Offline Programming & Native Pick & Place:** `create_program` (supports ordered `instructions` mixing `movej`, `movel`, native `INS_TYPE_EVENT` `attach`/`detach`, `pause`, `set_do`, `set_speed`, `set_frame`, `set_tool`, `call_program`), `add_program_event`, `run_program`, `generate_program`.
   - **Simulation-First Safety:** Hardware run modes (`RUNMODE` 4/5/6) are blocked by default (`ROBODK_ALLOW_REAL_ROBOT=false`), UNC paths and writes to protected directories (`Posts`, `bin`, `Addins`, Startup) are rejected, and `run_program` blocks embedded Python instructions unless explicitly opted in.

2. **`addin/com.robodk.app.antigravity/` (Native PySide6 RoboDK Add-in)**
   - Docks next to (or embeds inside) RoboDK on Windows, polls the active station & selection in a background thread, and communicates with `agy acp` over stdio JSON-RPC.
   - Supports **Fast / Deep** model presets, compact major-step thinking view, deterministic auto-approve for non-destructive simulation tools (while prompting for destructive/security actions), one-shot viewport snapshots, and **license-free JSON Undo** (in-place scene revert without calling `rdk.Save()`).

---

## Known Issues

- **Collision handler can get stuck:** When the agent attempts to resolve collisions iteratively (e.g., adjusting targets, joints, or approach paths around obstacles with collision checking enabled), it can sometimes loop or get stuck trying to find a collision-free configuration.
- **Work in Progress / experimental:** Tested primarily on **Windows 11 + RoboDK 6.2.3** (Embedded Python 3.10 for the Add-in, Python 3.12–3.14 via `uv` for the MCP server). Linux/macOS window-docking utilities in `_win32_utils.py` are Windows-specific.
- **Online library & Free-license JSON export:** Rebuilding a `.robodk-scene.json` scene relies on recorded local file paths or matching RoboDK online/local library assets; custom ad-hoc geometry meshes created in memory without a source file cannot yet be round-tripped from JSON alone.
- **Simulation Events in headless `-NOUI` mode:** RoboDK's `-NOUI` flag can crash when executing live `Attach`/`Detach` simulation events; run RoboDK with its normal GUI (or minimized).

---

## Quick Setup (Windows)

### 1. Set up the MCP server (`robodk-mcp`)

```powershell
cd mcp_server
uv venv
uv pip install -e .
```

Configure your MCP client using [`plugin/mcp_config.example.json`](plugin/mcp_config.example.json) (replace `<PATH_TO_REPO>` with your local path and keep `"ROBODK_ALLOW_REAL_ROBOT": "false"` for simulation-only safety).

*(Optional)* For official RoboDK authoring skills (`robodk-api`, `robodk-addin`, `robodk-post-processor-builder`, etc.), clone [`RoboDK/RoboDK-Agent-Skills`](https://github.com/RoboDK/RoboDK-Agent-Skills) alongside the plugin.

### 2. Install the RoboDK Add-in (Official `.rdkp` Package or Manual)

- **1-Click Official `.rdkp` Package:** Download `com.robodk.app.antigravity-v1.1.0.rdkp` from [GitHub Releases](https://github.com/Mr-Span/robodk-antigravity-copilot/releases) (or the primary repo [`Mr-Span/robodk-mcp-gemini`](https://github.com/Mr-Span/robodk-mcp-gemini)) and drag-and-drop it into RoboDK (**Tools → Add-in Manager → Load Add-in**).
- **Manual Dev Install:** Copy `addin/com.robodk.app.antigravity` into `C:\RoboDK\Addins\com.robodk.app.antigravity`, restart RoboDK, and enable **Antigravity Copilot** from **Tools → Add-ins**. Requires `agy` CLI installed and authenticated.

### 3. Run Tests

```powershell
# MCP server unit tests (+ live integration tests if RoboDK is running on localhost:20500)
.\mcp_server\.venv\Scripts\python.exe -m unittest discover -s .\mcp_server\tests -v

# RoboDK Add-in unit tests (using RoboDK's bundled Python)
C:\RoboDK\Python-Embedded\python.exe -B -m unittest discover -s .\addin\com.robodk.app.antigravity\AntigravityCopilot\_tests -v
```

---

## License

MIT — see [LICENSE](LICENSE). RoboDK is a trademark of RoboDK Inc.; this is an independent community integration.
