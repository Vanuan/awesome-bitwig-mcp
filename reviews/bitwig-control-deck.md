# bitwig-control-deck

> Review date: 2026-12-22. Source-level review of the repository documentation; not installed or executed.

- Repository: <https://github.com/remymazmanian/bitwig-control-deck>
- Language: Node.js 20+ MCP server + Bitwig controller script (plus a macOS CoreMIDI helper/native wrapper)
- License: MIT
- Transport: controller script UDP `:50701` with per-install secret; MCP over stdio (`src/index.mjs`); status API `:50702`; dashboard `:50703`
- Platform: currently macOS 13+ only; Node 20+ (excluding 26.0–26.15.0)
- Signals: lineage of `agent-bridge-for-bitwig`; Bitwig 6.x / Controller API 18 at review time

## Architecture

`bitwig-control-deck` is the broader predecessor/companion to `agent-bridge-for-bitwig`. A Bitwig controller script communicates with a Node process over authenticated UDP on port `50701`. The Node side exposes a stdio MCP server, a local status service on `50702`, and a Next.js dashboard on `50703`. It supports a plugin index, device browser workflows, automation writing, remote controls, and placed audio files.

The project emphasizes exact-target checks and read-back verification, with explicit refusals for duplicate track names and unsupported or unreadable targets.

## MCP tools

The reviewed release documents 41 tools:

### Status, actions, and transport

- `bitwig_status`
- `bitwig_actions`
- `bitwig_invoke_action`
- `bitwig_transport`
- `bitwig_track_meters`

### Tracks and mixer

- `bitwig_tracks`
- `bitwig_create_track`
- `bitwig_set_track_mix`
- `bitwig_rename_track`
- `bitwig_delete_track`

### Clips, arranger, and scenes

- `bitwig_arranger_clips`
- `bitwig_rename_clip`
- `bitwig_clips`
- `bitwig_clip_notes`
- `bitwig_create_note_clip`
- `bitwig_arrange_launcher_clips`
- `bitwig_launch_scene`
- `bitwig_cue_markers`

### Devices

- `bitwig_devices`
- `bitwig_find_devices`
- `bitwig_insert_device`
- `bitwig_insert_stock_device`
- `bitwig_insert_clap_device`
- `bitwig_nest_device`
- `bitwig_find_presets`
- `bitwig_load_preset`
- `bitwig_save_device_preset`
- `bitwig_delete_device`
- `bitwig_open_device_window`

### Samples and audio files

- `bitwig_find_samples`
- `bitwig_insert_sample`
- `bitwig_insert_sample_file`
- `bitwig_place_audio_file`

### Parameters, automation, and remote controls

- `bitwig_device_parameters`
- `bitwig_set_device_parameter`
- `bitwig_write_automation`
- `bitwig_remote_controls`
- `bitwig_selected_device_remote_controls`
- `bitwig_set_remote_control`

### Plugin index

- `bitwig_plugins`
- `bitwig_refresh_plugin_index`

## Safety and verification behavior

- Exact-target + read-back verification is part of the tool contract.
- Duplicate track names are refused rather than guessed.
- Device insertion uses the Bitwig browser; presets are handled separately.
- `bitwig_place_audio_file` intentionally reports raw length without placing the file because of a Controller API 18 limitation.
- Arranger clip names and stretch values are documented as unreadable.

## Limits and caveats

- Currently macOS 13+ only.
- Node 26.0–26.15.0 is excluded due to compatibility issues.
- Some operations are blocked by Bitwig Controller API limitations and are reported honestly.
- No drum-machine kit-specific semantics, `.bwmcp`, snapshots, or DSP analysis.

## Relevance to a shared Bitwig MCP profile

`bitwig-control-deck` is a good reference for browser/preset/sample workflows, automation writing, remote controls, and an explicit read-back contract. Its 41 tools are a broader extension set around a similar core to `agent-bridge-for-bitwig`; the extra device/plugin/preset/sample tools are useful workflow extensions rather than required core semantics.

## Sources

- Repository and `HELP.md`: <https://github.com/remymazmanian/bitwig-control-deck>
