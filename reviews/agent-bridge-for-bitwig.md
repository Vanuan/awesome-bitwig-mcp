# agent-bridge-for-bitwig

> Review date: 2026-12-22. Source-level review of the repository README/documentation; not installed or executed.

- Repository: <https://github.com/zkyron-de/agent-bridge-for-bitwig>
- Language: Node.js 20+ MCP server + Bitwig local controller script
- License: MIT
- Transport: MCP over stdio; local controller script; per-install secret
- Positioning: strict-schema, read-back-verified writes with track-ID targeting and exact-name guards
- Signals: derived from the Bitwig Control Deck lineage; tested with Bitwig 6.1.7 / Controller API 25

## Architecture

The server is a stdio MCP process connected to a local Bitwig controller script. A per-install secret authenticates the local connection. The design emphasizes target safety and verification:

- Tracks are addressed by stable Bitwig track IDs, which survive rename and move.
- Devices, scenes, and clips are addressed by index plus exact current name.
- Stale targets are refused rather than guessed.
- Writes are only reported as done after Bitwig read-back confirms the result.
- Input schemas reject unknown fields; commands are strict rather than permissive.

## MCP tools

The reviewed release exposes 24 tools:

### Status and actions

- `bitwig_status`
- `bitwig_actions`
- `bitwig_invoke_action`

### Transport and mixer

- `bitwig_transport`
- `bitwig_track_meters`
- `bitwig_tracks`
- `bitwig_create_track`
- `bitwig_set_track`
- `bitwig_delete`

### Clips, launcher, and arrangement placement

- `bitwig_read_clip`
- `bitwig_write_clip`
- `bitwig_edit_clip`
- `bitwig_arrange_launcher_clips`
- `bitwig_cue_markers`
- `bitwig_launcher`
- `bitwig_edit_scene`
- `bitwig_launch`

### Devices and browser

- `bitwig_devices`
- `bitwig_browser_search`
- `bitwig_insert_device`
- `bitwig_insert_sample`
- `bitwig_set_device`
- `bitwig_device_parameters`
- `bitwig_set_device_parameters`

## Safety and verification behavior

This project is the clearest example of a **verified-write** MCP design in the surveyed ecosystem:

- Exact track IDs are used for track targeting.
- Exact current names guard device, scene, and clip operations.
- Unknown fields are rejected by strict schemas.
- Writes require read-back confirmation before being reported complete.
- Stale targets fail instead of being silently reinterpreted.

## Limits and caveats

- Tool surface is focused on common edits; it is not a full device/Grid modulation controller.
- Tested primarily against Bitwig 6.1.x / Controller API 25; other versions may differ.
- Requires a local controller script and secret setup, not a standalone extension.
- No drum-machine kit resolution, `.bwmcp`, snapshots, or DSP analysis.

## Relevance to a shared Bitwig MCP profile

`agent-bridge-for-bitwig` is the best reference for write-safety semantics: stable IDs, exact-name guards, strict schema rejection, and read-back verification. Its 24-tool set maps well to a minimal core profile for transport, tracks, clips, scenes, devices, and browser insertion. Its verification vocabulary is a useful alternative or complement to `bitwig-agent`'s outcome enum.

## Sources

- Repository and README: <https://github.com/zkyron-de/agent-bridge-for-bitwig>
- Project lineage: <https://github.com/remymazmanian/bitwig-control-deck>
