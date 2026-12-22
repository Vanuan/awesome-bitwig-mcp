# bedri/bitwig-gemini-mcp

> Review date: 2026-12-22. Source-level review of the repository README; not installed or executed.

- Repository: <https://github.com/bedri/bitwig-gemini-mcp>
- Language: Node.js MCP server (`mcp-server.js`) + Bitwig JS controller script (`AntigravityController.control.js`)
- License: none detected at review time
- Transport: MCP over stdio; OSC/UDP from Node to controller script on ports `9000` (listen) and `9001` (status back to Node)
- Positioning: minimal Gemini-targeted transport/track/scene controller
- Signals: small experimental project; 14 MCP tools

## Architecture

A Node.js stdio MCP server maps tool calls to OSC messages over UDP. A Bitwig JavaScript controller script (`AntigravityController`) listens on port `9000` and pushes real-time status updates back to Node on port `9001`. The README notes Flatpak network permission requirements for Bitwig on Linux (`flatpak override --user --share=network com.bitwig.BitwigStudio`).

## MCP tools (14)

- `get_state` — transport play state, BPM, arranger loop status, and list of existing tracks
- `play`
- `stop`
- `record` — toggles arranger recording
- `toggle_loop`
- `set_tempo` — `bpm`
- `set_track_volume` — `track_index`, `volume` (0.0–1.0)
- `set_track_pan` — `track_index`, `pan` (0.0–1.0; 0.5 center)
- `set_track_mute` — `track_index`, `mute`
- `set_track_solo` — `track_index`, `solo`
- `set_track_arm` — `track_index`, `arm`
- `launch_scene` — `scene_index`
- `undo`
- `redo`

## Safety and verification behavior

- Minimal; direct OSC calls with no documented read-back verification or rollback.
- Uses native Undo/Redo tools.

## Limits and caveats

- No license detected.
- Very small surface: no clip/note creation, devices, browser, mixing beyond track volume/pan/mute/solo/arm, or arrangement editing.
- OSC/UDP only; requires the custom controller script and ports `9000`/`9001`.
- Flatpak network override needed on Linux.
- Node server path in README is machine-specific (author's home directory); adapt configuration.

## Relevance to a shared Bitwig MCP profile

A minimal reference for transport/track/scene basic operations over OSC. Not a candidate conformance implementation beyond the simplest transport/mixer subset.

## Sources

- Repository and README: <https://github.com/bedri/bitwig-gemini-mcp>
