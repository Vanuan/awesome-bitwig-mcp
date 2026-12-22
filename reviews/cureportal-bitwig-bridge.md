# CurePortal/bitwig-bridge

> Review date: 2026-12-22. Source-level review of the repository README and `src/mcp.mjs`; not installed or executed.

- Repository: <https://github.com/CurePortal/bitwig-bridge>
- Language: JavaScript/Node daemon (`bitwigd`) + Bitwig controller script + stdio MCP wrapper (`src/mcp.mjs`)
- License: none detected at review time
- Transport: JSON-RPC over virtual MIDI SysEx (`F0 7D <ascii json> F7`); HTTP/WebSocket API `127.0.0.1:8765`; MCP wrapper talks to daemon over HTTP
- Platform: prototype; Linux requires `snd-virmidi` (Bitwig only opens ALSA rawmidi, not ALSA sequencer)
- Positioning: virtual-MIDI SysEx bridge exposing Bitwig Control Surface API commands; MCP wrapper is a thin client over the daemon
- Signals: prototype; host API version 17 (Bitwig 4.4.10) at review time

## Architecture

`bitwigd` is a Node daemon that owns virtual MIDI ports and exposes an HTTP + WebSocket API on port `8765`. The Bitwig controller script (`bitwig/AgentBridge.control.js`) receives SysEx RPC frames and dispatches them to the Bitwig Control Surface API. `src/mcp.mjs` is a small stdio MCP server that calls `bitwigd`'s `/call` endpoint.

The README documents important Bitwig API gotchas learned by the author: `markInterested()` in `init()`, `loadAPI(N)` gating, asynchronous reads, `restart()` starting playback, and proxied Java method names.

## MCP tools (4 named wrappers)

- `bitwig_ping` — verify bridge reachability and host API version
- `bitwig_call` — raw escape hatch for any bridge command (`cmd`, `args`)
- `bitwig_transport` — transport action wrapper (`get`, `play`, `stop`, `restart`, `record`, `set_tempo`, `set_position`, `toggle_loop`)
- `bitwig_tracks` — track list/select/set wrapper

## Underlying bridge command set (34 documented)

The `bitwig_call` escape hatch exposes the documented command set:

- `ping`, `js`, `eval`
- `transport.get`, `transport.play`, `transport.stop`, `transport.toggle`, `transport.record`, `transport.restart`, `transport.rewind`, `transport.toggle_loop`, `transport.set_tempo`, `transport.set_position`
- `track.list`, `track.select`, `track.set`
- `scene.list`, `scene.launch`
- `cursor.get`
- `device.remotes`, `device.set_param`, `device.next_page`, `device.prev_page`
- `clip.create`, `clip.launch`, `clip.write`, `clip.clear`, `clip.clear_step`
- `drum.pads`
- `app.undo`, `app.redo`, `app.duplicate`, `app.can_undo`, `app.can_redo`

## Safety and verification behavior

- Minimal named-tool safety; `bitwig_call` accepts arbitrary commands from the bridge command set.
- `js`/`eval` evaluate expressions against the bridge scope (dev/probe).
- No documented read-back verification, policy gating, or snapshot/rollback contract.
- Daemon (`bitwigd`) must stay running; MCP wrapper is a thin HTTP client.

## Limits and caveats

- No license detected.
- Prototype; Linux setup requires `snd-virmidi` configuration and a rawmidi port assignment in Bitwig.
- Host API version 17 (Bitwig 4.4.10) at review time; newer Bitwig versions may not match.
- MCP wrapper exposes only 4 named tools; most functionality is behind the raw `bitwig_call` escape hatch.
- Port `8765` collides with `bitwig-claude-connector` OSC request port.
- No `.bwmcp`, snapshots, DSP, browser/preset workflows, or arrangement editing.

## Relevance to a shared Bitwig MCP profile

A useful reference for transport transport-agnostic design (virtual MIDI SysEx as a transport) and for documenting Bitwig Controller API pitfalls. Its thin-wrapper + raw-dispatch pattern is not a good conformance model for a shared core; the command names are a useful lower-level vocabulary for comparison.

## Sources

- Repository and README: <https://github.com/CurePortal/bitwig-bridge>
- MCP wrapper: `src/mcp.mjs`
