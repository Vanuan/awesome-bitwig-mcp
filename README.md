# Awesome Bitwig MCP [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of MCP servers, bridges, and tools for controlling Bitwig Studio with AI agents, LLMs, and scripts.

Bitwig Studio exposes a Controller API that runs inside the host. The projects below make that surface (or deeper internal and mod access) available to Model Context Protocol clients such as Claude, Codex, Zed, and custom agents. Entries are grouped by primary workflow orientation; status and license notes are included where they matter.

## Contents

- [Full DAW control](#full-daw-control)
- [Grid, modulators, and deep project access](#grid-modulators-and-deep-project-access)
- [Read-back verification and focused tools](#read-back-verification-and-focused-tools)
- [Clip Launcher, arrangement, and orchestration](#clip-launcher-arrangement-and-orchestration)
- [Mixing, measurement, and audio analysis](#mixing-measurement-and-audio-analysis)
- [Drum machine and DSP](#drum-machine-and-dsp)
- [Vocal alignment and voice](#vocal-alignment-and-voice)
- [Embedded MCP servers](#embedded-mcp-servers)
- [OSC and alternative transports](#osc-and-alternative-transports)
- [Early and experimental projects](#early-and-experimental-projects)
- [In-depth reviews](#in-depth-reviews)
- [Port notes](#port-notes)
- [Related resources](#related-resources)

## Full DAW control

- [bitwig-mcp-rs](https://github.com/sorinirimies/bitwig-mcp-rs) - Rust MCP server with a bundled Bitwig extension (`:8417`) and optional DrivenByMoss OSC backend; ~55 bridge tools for tracks, clips, devices, mixing, arrangement recording, export, music generators, and hardware synths (MIT OR Apache-2.0).
- [LogicCuteGuy/bitwig-mcp](https://github.com/LogicCuteGuy/bitwig-mcp) - Python MCP server plus Java extension (`:8417`) with access to Bitwig's internal document model and raw reflection; offline render, plugin state editing, Serum 2 presets, crash recovery, and an expression escape hatch (MIT; Windows-tested).
- [bitwig-api-mcp](https://github.com/JeXTCy/bitwig-api-mcp) - Node.js MCP server (`:8875`) plus Java Controller API 25 extension (`:8876`) exposing 192 tool definitions with an extensive offline test/ledger apparatus (no license detected; experimental, native acceptance mostly pending).
- [maestro-bridge](https://github.com/Evreke/maestro-bridge) - Java extension that embeds Jetty and the MCP Java SDK, serving 166 atomic `verb_noun` tools at `:61170/mcp` with a frozen tool contract and an audio-probe verification tool (no license detected; early).
- [bitwig-claude-connector](https://github.com/stuart170180/bitwig-claude-connector) - Python MCP server plus Bitwig controller script over OSC/UDP (`:8765` with reply ports `:8766-8771`), 142/155 tools for song sketching, mixing, mastering measurement, live capture, and a native Qt "Bitwig Remote" companion (AGPL-3.0; Windows-focused).

## Grid, modulators, and deep project access

- [bitwig-agent](https://github.com/BANANASJIM/bitwig-agent) - Python CLI/MCP server (`bitwig-agent-mcp`) plus Java extension (`:61172`) with project editing, arrangement, mixing, rendering, audio analysis, The Grid patch authoring, and modulators; version-gated private access uses exact host JAR SHA-256 checks to expose the live project file (`document.filePath`/`app.projectsRoot`), while other file operations take explicit absolute paths (MIT; experimental).
- [openwig](https://github.com/Axyom/openwig) - Patchbay mod that embeds an MCP server at `http://127.0.0.1:7779/mcp` with token auth for direct project, automation, Grid, routing, and export/render access, plus opt-in tools that build and install new mods (GPL-3.0; Windows x64 and Bitwig 6.1.7 only; early alpha).

## Read-back verification and focused tools

- [agent-bridge-for-bitwig](https://github.com/zkyron-de/agent-bridge-for-bitwig) - Node.js stdio MCP server and local controller script with 24 strict-schema tools; track-ID targeting, exact-name guards, read-back verification, and a per-install secret (MIT; Bitwig 6 / Controller API 25).
- [bitwig-control-deck](https://github.com/remymazmanian/bitwig-control-deck) - macOS-first MCP bridge over authenticated UDP (`:50701`) with read-back-verified edits, a local plugin inventory, a status service (`:50702`), and a Next.js dashboard (`:50703`); the lineage of `agent-bridge-for-bitwig` (MIT).

## Clip Launcher, arrangement, and orchestration

- [daw-mcp](https://github.com/ptaczek/daw-mcp) - TypeScript MCP server plus Bitwig Java extension (`:8181`) and Ableton Remote Script (`:8182`); Clip Launcher/Session-only MIDI clip reading and writing, batch operations, Euclidean rhythms, and cross-DAW transfer (MIT).
- [beat-twin](https://github.com/junek-pikovy/beat-twin) - Node.js 26 orchestration workspace with a 187-tool Bitwig bridge (TCP JSON-RPC `:8888`), policy-gated writes, optional tool discovery (`search_tools`/`call_tool`), a NanoDAW browser app, and a human-confirmation gateway (MIT; experimental).

## Mixing, measurement, and audio analysis

- [MixBridge](https://github.com/rkkmkkfx/MixBridge) - macOS VST3 measurement plugin plus Bitwig controller extension (API 19+) and Ableton Max-for-Live adapter; measures LUFS, true peak, stereo correlation, bands, and level changes over time, with MCP access over credential-bearing HTTP (AGPL-3.0).

## Drum machine and DSP

Public drum-machine and DSP-focused Bitwig MCP servers are still scarce. The reference DrumsMCP implementation is now published as separate repositories: [bitwig-mcp-backend](https://github.com/Vanuan/bitwig-mcp-backend) (bridge extension), [drum-mcp](https://github.com/Vanuan/bitwig-drum-mcp) (kit-specific pad resolution, step-grid ASCII grammar, `.bwmcp`, snapshots, and CPU DSP), [voice-mcp](https://github.com/Vanuan/bitwig-voice-mcp) (two-take vocal alignment), and [bitwig-core-mcp](https://github.com/Vanuan/bitwig-core-mcp) (shared core client and tools); entries are listed under OSC and alternative transports, Vocal alignment and voice, and Early and experimental projects. Contributions are welcome.

## Vocal alignment and voice

- [voice-mcp](https://github.com/Vanuan/bitwig-voice-mcp) - Python stdio FastMCP server for two-take vocal alignment: measures global offset and phrase drift, builds sparse warp anchors, and emits `.bwmcp` audio-warp clips (or pitch-preserving WSOLA WAV) for Bitwig import, using live project tempo when the bridge is reachable (no license detected; experimental).

## Embedded MCP servers

- [WigAI](https://github.com/fabb/WigAI) - Java extension that embeds an MCP server at `http://localhost:61169/mcp` for transport, selected-device parameters, and clip/scene launching (MIT; archived, with community forks).
- [Bitwig-mcp](https://github.com/March7-code/Bitwig-mcp) - Java extension embedding a Streamable HTTP MCP server at `http://localhost:61169/mcp` with tracks, devices, scenes, launcher notes, and arranger clip reads returning piano-roll images (MIT; small project).

## OSC and alternative transports

- [bitwig-bridge](https://github.com/CurePortal/bitwig-bridge) - Node daemon, controller script, and stdio MCP wrapper that tunnel JSON-RPC over virtual MIDI SysEx, with an HTTP/WebSocket API on `:8765` (no license detected; Linux `snd-virmidi` prototype).
- [bitwig-mcp-backend](https://github.com/Vanuan/bitwig-mcp-backend) - Java Bitwig Studio 5.2 controller extension (DrumsMCP Bridge) serving a stateless localhost JSON HTTP API on `:8182` for transport, tracks, scenes, Drum Machine pads, clip grids, `.bwmcp` import, and version-gated 5.2 reflection endpoints (no license detected; experimental).
- [bitwig-mcp-server](https://github.com/WeModulate/bitwig-mcp-server) - Python MCP server using DrivenByMoss OSC (`:8000`/`:9000`) for transport, mixer, device parameters, and project information (MIT; earlier work in progress).

## Early and experimental projects

- [dada-vibe-connector](https://github.com/dadavibe/dada-vibe-connector) - Local MCP server covering eight DAWs including Bitwig on macOS and Windows (license not OSI-standard; minimal public documentation).
- [bitwig-claude](https://github.com/sebbekarlsson/bitwig-claude) - Early Python MCP experiment for Bitwig (MIT).
- [bitwig-core-mcp](https://github.com/Vanuan/bitwig-core-mcp) - Python stdio FastMCP server and reusable client for the generic `bitwig-mcp-core/v0` subset (session, transport, tracks, scenes, clip slots/notes, devices) over the DrumsMCP bridge HTTP API (`:8182`), with profile-gated Bitwig 5.2 reflection tools for Arrangement clips, audio events, and clip containers plus realtime PipeWire/Pulse monitor-capture WAV rendering (no license detected; experimental).
- [bitwig-gemini-mcp](https://github.com/bedri/bitwig-gemini-mcp) - Small experimental JavaScript MCP project (no license detected).
- [drum-mcp](https://github.com/Vanuan/bitwig-drum-mcp) - Python stdio FastMCP server for Bitwig Drum Machine control — kit-specific pad resolution, step-grid ASCII grammar, `.bwmcp` clips, snapshots, and micro-timing edits — plus CPU DSP tools for drum-pattern extraction, audio analysis, and sample matching (no license detected; experimental).

## In-depth reviews

Detailed per-project reviews list the specific MCP tools, transport and architecture, safety behavior, limitations, and relevance to a shared Bitwig MCP profile. See the [reviews index](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/README.md) for the full table and review method.

- [bitwig-mcp-rs](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bitwig-mcp-rs.md) - Rust full-DAW server with a bundled extension and optional OSC; tool inventory, resources, prompts, and limits.
- [bitwig-agent](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bitwig-agent.md) - Python/Java project editor with Grid, modulator, Sampler, and arrangement access; profiles, verification outcomes, and tool list.
- [agent-bridge-for-bitwig](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/agent-bridge-for-bitwig.md) - Strict-schema, read-back-verified writes with stable track IDs; full 24-tool inventory.
- [bitwig-control-deck](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bitwig-control-deck.md) - Read-back-verified bridge with browser, preset, sample, automation, and remote-control tools; all 41 tools.
- [LogicCuteGuy/bitwig-mcp](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/logiccuteguy-bitwig-mcp.md) - Internal-model and reflection access, offline render, plugin state, and crash recovery; documented tools and caveats.
- [openwig](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/openwig.md) - Patchbay mod with deep Grid, pad, sampler, routing, and render access; MCP dispatchers and bridge-method coverage.
- [bitwig-api-mcp](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bitwig-api-mcp.md) - 192-tool inventory with offline evidence, quarantine, and safety apparatus; full grouped tool catalog.
- [maestro-bridge](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/maestro-bridge.md) - 166 atomic `verb_noun` tools with error/event taxonomies and audio-probe verification.
- [bitwig-claude-connector](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bitwig-claude-connector.md) - Broad OSC songwriting, mixing, mastering, measurement, and Grid workflow; count discrepancy and tool list.
- [WeModulate/bitwig-mcp-server](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/wemodulate-bitwig-mcp-server.md) - Minimal DrivenByMoss OSC server; all 11 tools, resources, and prompts.
- [daw-mcp](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/daw-mcp.md) - Cross-DAW Bitwig/Ableton Clip Launcher MIDI editing; all 19 batch-oriented tools.
- [beat-twin](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/beat-twin.md) - Policy-gated orchestration bridge with original 57 tools plus newer groups and optional discovery.
- [MixBridge](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/mixbridge.md) - Measurement-first mixing with LUFS/true-peak analysis, guarded edits, and rollback journal; all 27 tools.
- [WigAI](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/wigai.md) - Archived embedded MCP extension; exact 15-tool registration and validation behavior.
- [March7-code/Bitwig-mcp](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/march7-code-bitwig-mcp.md) - Embedded Streamable HTTP server with launcher/arranger note tools and piano-roll images; all 27 tools.
- [CurePortal/bitwig-bridge](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/cureportal-bitwig-bridge.md) - Virtual-MIDI SysEx bridge and thin MCP wrapper; named tools and full command set.
- [sebbekarlsson/bitwig-claude](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/sebbekarlsson-bitwig-claude.md) - Minimal three-tool arranger-writing project and its API workaround.
- [bedri/bitwig-gemini-mcp](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/bedri-bitwig-gemini-mcp.md) - Minimal OSC transport/track/scene controller; all 14 tools.
- [dadavibe/dada-vibe-connector](https://github.com/Vanuan/awesome-bitwig-mcp/blob/main/reviews/dadavibe-dada-vibe-connector.md) - Commercial multi-DAW connector with an open-source dispatcher wrapper and MCP manifest.

## Port notes

Several projects use the same localhost ports by default; configure distinct ports before enabling more than one Bitwig extension. `8417` is used by `bitwig-mcp-rs` and `LogicCuteGuy/bitwig-mcp`; `8182` by `daw-mcp`'s Ableton extension (its Bitwig extension uses `8181`) and DrumsMCP's Bitwig extension; `61169` by `WigAI` and `March7-code/Bitwig-mcp`; and `8765` by `bitwig-claude-connector` (request port) and `CurePortal/bitwig-bridge` (HTTP/WS API).

## Related resources

- [Model Context Protocol](https://modelcontextprotocol.io/) - The open protocol these servers implement.
- [Bitwig Studio](https://www.bitwig.com/) - The host application; Controller API documentation ships with Bitwig.
- [DrivenByMoss](https://www.mossgraves.de/Software/Bitwig/Bitwig.html) - Controller extension with an OSC backend used by several projects.
- [DAW MCP Specification](https://github.com/Vanuan/daw-mcp-specification) - Shared `bitwig-mcp-core/v0` profile, extension tool catalog, cross-project support matrix, and conformance fixture format.
- [MCP specification](https://github.com/modelcontextprotocol/modelcontextprotocol) - Specification and SDK links.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), keep entries factual, and follow the existing format: `- [Name](url) - Description.` Detailed project reviews live in the `reviews/` directory.

Licensed under MIT; see [LICENSE](LICENSE). Listed projects retain their own licenses.
