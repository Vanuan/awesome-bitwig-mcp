# dadavibe/dada-vibe-connector

> Review date: 2026-12-22. Source-level review of the repository README and `lhm.plugin.json`; not installed or executed.

- Repository: <https://github.com/dadavibe/dada-vibe-connector>
- Language: Node.js open-source stdio MCP server (`bin/dada-vibe-mcp.js`) + proprietary native DAW desktop app (macOS/Windows 11)
- License: MCP server code and docs MIT; companion Dada Vibe Connector 2.0 native app is proprietary commercial software
- Transport: MCP over stdio; local IPC (`mcp.sock` / local TCP) to the native connector app
- Platform: macOS 15+ and Windows 11 x64; supports Bitwig Studio plus 7 other DAWs
- Positioning: commercial multi-DAW AI connector with MPE, arrangement, plugin parameter units, automation, mixing, LUFS/true-peak measurement, and audio export
- Signals: commercial product with 7-day trial; open-source wrapper + manifests; license metadata not OSI-standard in the repo API at review time

## Architecture

The open-source Node MCP server is a dispatcher over a local IPC socket to the proprietary native DAW connector. The native app implements the actual DAW integrations; the repo contains client plugin manifests, documentation, and the MCP wrapper. The README describes 8 DAWs on macOS / 7 on Windows 11 including Bitwig Studio.

## MCP tools (1 dispatcher tool)

The MCP surface exposes a single broad dispatcher:

- `dada_vibe_connector` — arguments `{ "tool": <feature area or "guide">, "arguments": <object> }`

Because the tool surface is a single dispatcher, individual operations are selected through the `tool` argument rather than named MCP tools. The reviewed manifest does not enumerate the underlying feature-area names.

### Prompts (7)

- `compose_part`
- `build_arrangement`
- `mix_tracks`
- `shape_sound`
- `write_automation`
- `prepare_mastering`
- `project_overview`

### Resources (2)

- `dadavibe://supported-daws`
- `dadavibe://getting-started`

## Documented capabilities (Bitwig and other DAWs)

- Compose/edit MIDI and MPE v1.0 (per-note pitch bend, CC74 slide, channel pressure, lift velocity; 65+ MPE synths recognized).
- Read notes and modify pitch/timing/duration/velocity/controllers.
- Arrangement editing: create, select, repeat, split, join, duplicate, move clips/regions; rename/color tracks; section markers.
- Load instruments/presets and third-party plugins; read/set exposed parameters in units (Hz, dB, ms, %).
- Automation curves/ramps; mixing (faders, pan, mute, solo, sends, buses, sidechain ducking).
- Capture audio from tracks or master; measure LUFS/LRA/true peak; analyze reference tracks; save/export mixes/stems.

## Safety and verification behavior

- README states the native connector executes verified operations in the DAW and reads back results.
- Local execution; no cloud relay of music/chat history.
- Privacy/telemetry details documented: update checks, offline Ed25519 licence activation, privacy-safe diagnostics with whitelisted technical codes.
- MCP wrapper itself is thin; safety behavior lives in the proprietary backend.

## Limits and caveats

- Commercial/proprietary backend; not a self-contained open-source MCP server. Requires a paid licence after trial.
- Platform limited to macOS 15+ / Windows 11 x64.
- Single dispatcher tool means MCP clients cannot discover per-operation schemas via `tools/list`; the underlying feature-area catalog is not enumerated in the reviewed manifest.
- Bitwig-specific limits are not independently documented in this repo; cross-DAW behavior may differ.
- Open-source repo license metadata in the GitHub API may not reflect the mixed MIT/proprietary arrangement; read LICENSE and product terms carefully.
- No public evidence of a Bitwig-specific drum-machine/kit/.bwmcp/snapshot contract comparable to DrumsMCP.

## Relevance to a shared Bitwig MCP profile

A reference for the commercial multi-DAW product shape and MPE/units/measurement capabilities. Because the actual implementation is closed and exposed via a single dispatcher, it is not a reference implementation for a transport-neutral Bitwig core. Its prompt set and feature-area organization are useful for thinking about user-level workflow extensions.

## Sources

- Repository and README: <https://github.com/dadavibe/dada-vibe-connector>
- Product site: <https://dadavibe.com/>
- MCP manifest: `lhm.plugin.json`
