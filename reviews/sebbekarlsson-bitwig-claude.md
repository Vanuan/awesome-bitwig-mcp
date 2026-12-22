# sebbekarlsson/bitwig-claude

> Review date: 2026-12-22. Source-level review of the repository README and `server/src/bitwig_claude/server.py`; not installed or executed.

- Repository: <https://github.com/sebbekarlsson/bitwig-claude>
- Language: Python MCP server (`uv`) + Java Bitwig controller extension
- License: MIT
- Transport: MCP over stdio; Python server → Java extension TCP `127.0.0.1:43117`
- Platform: tested with Bitwig 6.1.4 (Controller API 25) on Linux at review time
- Positioning: minimal "write MIDI clips onto the arrangement" toolset
- Signals: very small/early project; 3 MCP tools

## Architecture

A Python MCP server talks over localhost TCP `43117` to a Java controller extension. There is no DrivenByMoss/OSC or virtual MIDI dependency. The extension uses Bitwig's Controller API directly.

Because Bitwig's Controller API cannot insert clips directly on the arranger timeline, `create_arranger_clip` uses a workaround: create the clip in an empty launcher slot, write notes, record the clip into the arrangement at the requested bar in real time, delete the temporary launcher clip, and restore the track arm state and pre-roll setting.

## MCP tools (3)

- `get_project` — tempo, time signature, playhead position, all tracks (index, name, type, armed/muted state, launcher clips); arranger timeline clips are not included because the API cannot list them.
- `get_selected_clip` — reads every note of the clip currently selected in Bitwig's arranger; requires user to click the clip; clip timeline position is unavailable.
- `create_arranger_clip` — creates a MIDI clip with given notes on a track at a given bar; starts snap to 1/16; note lengths are not snapped; clip up to 64 bars; requires stopped transport and at least one empty launcher slot.

## Safety and verification behavior

- Minimal; no read-back-verification contract or snapshot/rollback.
- `create_arranger_clip` is explicitly destructive: it plays the track audibly, takes as long as the clip plays, overwrites whatever is already on that track in the target bars, and requires stopped transport.
- The tool restores track arm state and pre-roll setting after the recording workaround.

## Limits and caveats

- Only 3 tools; not a general DAW controller.
- Arranger timeline clips cannot be listed; only the currently selected clip can be read, and its position cannot be retrieved.
- Clip creation is real-time, audible, and overwrites existing content in the target range.
- Starts snap to 1/16 grid; triplets not supported; clip length up to 64 bars.
- Requires at least one empty launcher slot on the target track.
- No `.bwmcp`, drum-kit semantics, snapshots, or DSP.
- Port `43117`; not in the main known collision list, but should be checked.

## Relevance to a shared Bitwig MCP profile

An instructive minimal example of the arranger-creation limitation and the launcher-record workaround. Its `get_project` shape (transport + tracks + launcher clips) is a useful minimal read model. It is not a broad conformance reference.

## Sources

- Repository and README: <https://github.com/sebbekarlsson/bitwig-claude>
- MCP server: `server/src/bitwig_claude/server.py`
