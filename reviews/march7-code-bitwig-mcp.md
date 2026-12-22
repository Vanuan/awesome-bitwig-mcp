# March7-code/Bitwig-mcp

> Review date: 2026-12-22. Source-level review of repository README and documented MCP tool list; not installed or executed.

- Repository: <https://github.com/March7-code/Bitwig-mcp>
- Language: Java Bitwig extension (Gradle), embedded Streamable HTTP MCP server
- License: MIT
- Transport: MCP Streamable HTTP at `http://localhost:61169/mcp` (MCP Host/Port configurable in extension Network Settings; default `localhost:61169`; changing restarts the embedded server)
- Positioning: embedded MCP server with tracks, devices, scenes, launcher notes, arranger note-clip reads, and piano-roll image tools
- Signals: small/new project; port `61169` collides with `WigAI`

## Architecture

Like WigAI, this project embeds an MCP server directly in a Java Bitwig extension. It adds scene/harmony analysis and arrangement note-clip reading, including tools that return aligned piano-roll images. It supports client configuration via Codex TOML, Claude HTTP config, and `.mcp.json`.

## MCP tools (27)

### Project and transport

- `project_snapshot`
- `transport_start`
- `transport_stop`
- `transport_set_tempo`
- `transport_set_time_signature`

### Tracks, devices, and automation

- `list_tracks`
- `get_track_details`
- `get_device_details`
- `device_set_remote_controls`
- `automation_ramp_parameter`
- `instrument_search`
- `instrument_load`
- `create_track`

### Scenes and launcher clips

- `list_scenes`
- `get_clips_in_scene`
- `scene_manage`
- `launch_launcher_clip`
- `create_launcher_clip`
- `arrangement_apply_launcher_scenes`

### Notes and arrangement

- `note_read`
- `note_add`
- `note_delete`
- `note_update`
- `note_set_velocities`
- `arrangement_get_note_clips`
- `arrangement_read_note_range`
- `scene_analyze_harmony`

## Safety and verification behavior

- No documented read-back-verification contract or snapshot/rollback layer.
- `arrangement_read_note_range` and `scene_analyze_harmony` are documented as returning aligned piano-roll images rather than purely numeric data.
- Network Host/Port configuration is extension-side; changing it restarts the embedded server.

## Limits and caveats

- Small project with limited public validation at review time.
- Embedded server only; no stdio transport.
- Port `61169` collides with `WigAI`.
- No `.bwmcp`, drum-kit pad resolution, snapshots, DSP, plugins, or mixing tools.
- Image-returning tools may not suit all MCP clients.

## Relevance to a shared Bitwig MCP profile

A small reference for embedded MCP deployment and note/arrangement reading. `note_read`/`note_add`/`note_update`/`note_set_velocities` and `arrangement_get_note_clips` overlap with a portable core's note semantics; `scene_analyze_harmony` and piano-roll image tools are workflow extensions.

## Sources

- Repository and README: <https://github.com/March7-code/Bitwig-mcp>
