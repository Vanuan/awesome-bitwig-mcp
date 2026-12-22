# In-depth reviews

Project-by-project reviews of the Bitwig MCP ecosystem, including specific MCP tool inventories, transport/architecture notes, safety behavior, limitations, and relevance to a shared Bitwig MCP core profile.

**Review date:** 2026-12-22.

**Method:** These reviews are based on each project's README, documentation, and where useful its source files. Projects were not installed, executed, or validated against a live Bitwig session for this pass. Tool names are exact where the source/documentation enumerated them; counts and capabilities are snapshots and may change upstream. License and platform notes reflect repository metadata/documentation at the review date. Check the upstream project and its LICENSE before reusing code.

## Reviews by project

| Project | Language | License | Transport | Tools | Review |
|---|---|---|---|---|---|
| bitwig-mcp-rs | Rust + Java extension | MIT OR Apache-2.0 | stdio → TCP `:8417`; optional OSC | ~55 bridge tools | [Review](bitwig-mcp-rs.md) |
| bitwig-agent | Python + Java extension | MIT | CLI/MCP stdio → TCP `:61172` | 25–135 by profile | [Review](bitwig-agent.md) |
| agent-bridge-for-bitwig | Node.js + controller script | MIT | stdio + local controller | 24 | [Review](agent-bridge-for-bitwig.md) |
| bitwig-control-deck | Node.js + controller script | MIT | stdio → UDP `:50701` | 41 | [Review](bitwig-control-deck.md) |
| LogicCuteGuy/bitwig-mcp | Python + Java extension | MIT | stdio → TCP `:8417` | ~28 | [Review](logiccuteguy-bitwig-mcp.md) |
| openwig | Java Patchbay mod | GPL-3.0 | embedded HTTP `:7779/mcp` | 4 core + optional mod tools; 146 bridge methods | [Review](openwig.md) |
| bitwig-api-mcp | Node.js + Java extension | no license detected | HTTP `:8875`, bridge `:8876` | 192 definitions | [Review](bitwig-api-mcp.md) |
| maestro-bridge | Java extension | no license detected | embedded HTTP `:61170/mcp` | 166 | [Review](maestro-bridge.md) |
| bitwig-claude-connector | Python + OSC + Qt/VST3 | AGPL-3.0 | OSC/UDP `8765` + replies `8766–8771` | 142/155/156 (docs disagree) | [Review](bitwig-claude-connector.md) |
| WeModulate/bitwig-mcp-server | Python | MIT | DrivenByMoss OSC `8000`/`9000` | 11 | [Review](wemodulate-bitwig-mcp-server.md) |
| daw-mcp | TypeScript + Java/Ableton | MIT | stdio → Bitwig `:8181`, Ableton `:8182` | 19 | [Review](daw-mcp.md) |
| beat-twin | Node.js + controller script | MIT | stdio → TCP `:8888` | original 57; ~190 in current source | [Review](beat-twin.md) |
| MixBridge | VST3 + Java/Ableton | AGPL-3.0 | local HTTP with credential | 27 | [Review](mixbridge.md) |
| WigAI | Java extension | MIT | embedded HTTP `:61169/mcp` | 15 | [Review](wigai.md) |
| March7-code/Bitwig-mcp | Java extension | MIT | embedded HTTP `:61169/mcp` | 27 | [Review](march7-code-bitwig-mcp.md) |
| CurePortal/bitwig-bridge | Node.js + controller script | no license detected | MIDI SysEx daemon; HTTP `:8765`; MCP stdio | 4 wrappers + 34 commands | [Review](cureportal-bitwig-bridge.md) |
| sebbekarlsson/bitwig-claude | Python + Java extension | MIT | stdio → TCP `:43117` | 3 | [Review](sebbekarlsson-bitwig-claude.md) |
| bedri/bitwig-gemini-mcp | Node.js + controller script | no license detected | stdio → OSC/UDP `9000`/`9001` | 14 | [Review](bedri-bitwig-gemini-mcp.md) |
| dadavibe/dada-vibe-connector | Node.js + proprietary app | MIT wrapper / proprietary app | stdio → local IPC | 1 dispatcher + 7 prompts | [Review](dadavibe-dada-vibe-connector.md) |

## Cross-project observations

- **Core overlap:** transport, tracks, scenes/clips, device parameters, and browser/insertion are the most commonly repeated capabilities. A small transport-neutral core can be built from these without including DSP, Grid internals, UI driving, or plugin-state reflection.
- **Domain semantics vary widely:** drum-pad handling exists in several projects, but kit-specific pad-name resolution, the DrumsMCP step-grid ASCII grammar, `.bwmcp` audio-warp clips, snapshot/restore state, and CPU DSP are unique to DrumsMCP.
- **Write safety is the main differentiator:** `agent-bridge-for-bitwig` and `bitwig-control-deck` emphasize read-back verification; `bitwig-agent` uses structured outcome states; `beat-twin` uses write policies and snapshot IDs; `MixBridge` uses expected-value/chain guards and a changes journal; `bitwig-api-mcp` uses offline ledgers and quarantine; others are direct dispatch with minimal safety.
- **Transports are fragmented:** stdio MCP + TCP/HTTP/OSC backends, embedded HTTP MCP, MIDI SysEx, and DrivenByMoss OSC all appear. A shared specification should be transport-neutral.
- **Tool-count inflation is real:** several projects expose 100–192 tools. A shared core profile plus workflow extensions is a practical response to tool-selection degradation.
- **Port collisions:** `8417`, `8182`, `61169`, and `8765` are shared by different projects; check before enabling multiple extensions.
- **Project/file path discovery is uneven:** `bitwig-agent` reads the live `.bwproject` path and Bitwig projects root through version-gated private host reflection (`document.filePath`, `app.projectsRoot`) and still requires explicit absolute paths for imported/analyzed audio; most others expose only project names/state, parse saved project files offline, or use configured roots. No reviewed project exposes Arrangement audio source paths or source offsets through the public Controller API.
