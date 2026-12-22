# bitwig-mcp-rs

> Review date: 2026-12-22. Source-level review of the repository README and documented MCP surface; not installed or executed.

- Repository: <https://github.com/sorinirimies/bitwig-mcp-rs>
- Language: Rust MCP server + bundled Java 17 Bitwig extension
- License: MIT OR Apache-2.0 (dual-licensed in the README)
- Transport: MCP over stdio; TCP/JSON bridge to the bundled extension on `127.0.0.1:8417`; optional DrivenByMoss OSC backend via `--backend osc`
- Positioning: broad Rust full-DAW controller with composition, mixing, arrangement recording, export, music generators, and hardware synth helpers
- Signals: crates.io package (v0.2.4 at review time), small but active project; port `8417` collides with `LogicCuteGuy/bitwig-mcp`

## Architecture

`bitwig-mcp-rs` is the most complete Rust-hosted Bitwig MCP server in the surveyed set. The Rust process owns the MCP stdio surface and talks to a bundled Bitwig extension over a local TCP/JSON protocol on port `8417`. A second backend mode can speak DrivenByMoss OSC instead of the bundled extension, which makes the server useful both with its own extension and in existing DrivenByMoss setups.

It exposes MCP resources and prompts in addition to tools, and documents bounded bank/window limits (for example, the first 64 main tracks, 16 effect tracks, 64 scenes, and 16 devices per track).

## MCP tools

The README documents roughly 55 bridge tools (plus a larger low-level OSC surface). Names below are the documented tool names:

### Reading and inspection

- `get_project`
- `get_meters`
- `get_track`
- `get_device`
- `read_notes`
- `get_song_plan`
- `status`
- `list_devices`
- `list_instruments`

### Track, scene, and clip creation

- `create_track`
- `create_scene`
- `create_clip`
- `copy_clip`
- `transform_clip`

### Notes and musical generators

- `write_notes`
- `write_chords`
- `write_bassline`
- `write_arp`
- `write_drums`
- `write_melody`

### Devices, chains, and kits

- `insert_device`
- `insert_chain`
- `create_return`
- `build_drum_kit`
- `set_device_param`
- `set_device_params`
- `set_track`
- `master_chain`

### Transport, recording, and export

- `transport`
- `set_transport`
- `clip_action`
- `scene_action`
- `play_notes`
- `record_clip`
- `record_arrangement`
- `record_automation`
- `capture_audio`
- `export_midi`
- `save_project`

### Actions, history, and MIDI hardware

- `list_actions`
- `invoke_action`
- `history`
- `send_midi`
- `program_change`
- `hardware_program_change`
- `hardware_set`
- `send_sysex`

### Planning

- `build_song`
- `set_song_plan`

### Resources

- `bitwig://project`
- `bitwig://instruments`
- `bitwig://protocol`

### Prompts

- `sketch_song`
- `mix_check`
- `setup_hardware_synth`

## Safety and verification behavior

- Uses Bitwig's Controller API through its own extension; editing operations can move selection.
- Documents bounded bank windows rather than claiming whole-project access.
- Arrangement work is exposed through `record_arrangement` and planning/song actions; the launcher clip tools are the primary clip-editing path.
- No read-back-verification contract comparable to `agent-bridge-for-bitwig` is described in the reviewed README.

## Limits and caveats

- No drum-machine-specific kit resolution or step-grid ASCII grammar (as found in DrumsMCP); drum kit building is a generic device/chain workflow.
- No `.bwmcp` audio-warp import/export, snapshot/restore contract, or CPU DSP analysis.
- The bundled extension and optional DrivenByMoss mode mean the effective capability surface depends on backend choice.
- `bitwig-mcp-rs` and `LogicCuteGuy/bitwig-mcp` both default to port `8417`; only one extension can own that port unless reconfigured.
- The surveyed tool list is documentation-derived; regenerate it from `tools/list` against a running instance before relying on exact schema compatibility.

## Relevance to a shared Bitwig MCP profile

`bitwig-mcp-rs` is a strong candidate reference for the transport/session, tracks, clip slots, devices, and export portions of a shared core. Its gaps relative to DrumsMCP are the differentiators worth keeping as extensions: kit-specific pad semantics, `.bwmcp`, snapshots, and DSP. If a transport-neutral core profile is drafted, `bitwig-mcp-rs` is one of the implementations whose tool semantics should be compared first.

## Sources

- Repository README: <https://github.com/sorinirimies/bitwig-mcp-rs>
