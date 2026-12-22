# daw-mcp

> Review date: 2026-12-22. Source-level review of the repository README and `mcp-server/src/tools/definitions.ts`; not installed or executed.

- Repository: <https://github.com/ptaczek/daw-mcp>
- Language: TypeScript/Node.js 18+ MCP server + Bitwig Java extension + Ableton Remote Script
- License: MIT
- Transport: MCP over stdio; Bitwig extension `:8181`; Ableton Remote Script `:8182`
- Positioning: cross-DAW (Bitwig + Ableton) Clip Launcher/Session MIDI clip editing and batch operations
- Signals: ~25 stars at review time; explicitly Clip Launcher only; Arrangement intentionally out of scope

## Architecture

`daw-mcp` exposes a unified tool API across Bitwig and Ableton. Every tool accepts an optional `daw: "bitwig" | "ableton"` parameter, defaulting to `defaultDaw: bitwig`; `gridResolution: 16` is configurable. The server is MIDI-only for clip editing: there are no audio clips, automation, or mixing tools in the reviewed list. Operations are not real-time; they edit clip state through the DAW extensions.

## MCP tools (19)

### DAW selection and project/track info

- `get_daws`
- `get_project_info`
- `list_tracks`

### Clip notes and properties (batch-oriented)

- `transpose_clip`
- `set_clip_length`
- `batch_set_notes`
- `batch_move_notes`
- `batch_clear_notes`
- `batch_set_note_properties`
- `transpose_range`
- `batch_get_notes`
- `get_clip_stats`

### Batch clips and scenes

- `batch_list_clips`
- `batch_create_clips`
- `batch_delete_clips`
- `batch_create_euclid_pattern`

### Batch tracks

- `batch_create_tracks`
- `batch_set_track_properties`
- `batch_delete_tracks`

## Safety and verification behavior

- Batch operations are the primary interface; validates arguments per tool schema.
- No documented read-back-verification layer or snapshot/rollback contract.
- Cross-DAW `daw` parameter means callers must be explicit when both integrations are configured.

## Limits and caveats

- Clip Launcher/Session only; Arrangement intentionally out of scope.
- MIDI only; no audio clips, automation, or mixing.
- Not a real-time controller; operations mutate clip/track state.
- Bitwig extension uses port `8181`; Ableton uses `8182`, which collides with DrumsMCP's Bitwig extension default.
- No drum-machine kit semantics, `.bwmcp`, snapshots, or DSP.

## Relevance to a shared Bitwig MCP profile

`daw-mcp` is relevant for its batch-oriented clip/note API shape and cross-DAW `daw` selector. Its clip/note tools overlap with a portable core, while its multi-DAW abstraction is an extension layer. The batch semantics (list/create/delete clips, set/move notes, Euclid generator) are useful vocabulary for a shared spec’s clip-editing profile.

## Sources

- Repository and README: <https://github.com/ptaczek/daw-mcp>
- Tool definitions: `mcp-server/src/tools/definitions.ts`
