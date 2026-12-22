# bitwig-agent

> Review date: 2026-12-22. Source-level review of the repository README, `docs/capabilities.md`, and documented protocol; not installed or executed.

- Repository: <https://github.com/BANANASJIM/bitwig-agent>
- Language: Python CLI/MCP server + Java controller extension
- License: MIT
- Transport: CLI; MCP server `bitwig-agent-mcp`; local controller extension TCP `127.0.0.1:61172`
- Positioning: project editing, arrangement, mixing, rendering, audio analysis, The Grid patch authoring, modulators, Sampler, and deep device access
- Signals: experimental, actively maintained against Bitwig 6.1.x; Linux is the best-maintained platform; private Grid/modulator/routing/native-note access is gated behind exact loaded host JAR SHA-256 checks and per-version name tables

## Architecture

`bitwig-agent` ships both a Python CLI and an MCP server (`bitwig-agent-mcp`) plus a Java controller extension listening on loopback port `61172`. The Python layer exposes a large method surface, while the Java extension provides native readback and, for some deep features, version-gated access to Bitwig internals.

MCP tool names replace dots in method names with underscores: `tracks.list` becomes `tracks_list`, `notes.set` becomes `notes_set`, and so on. The server also exposes generic `call` and `help` tools.

Profiles control the exposed tool surface. The reviewed material documents `all` (reported as 135 tools), `compact` (25), `core` (87), `mix` (58), and `grid` (50), selected with `--profile` or `BITWIG_AGENT_MCP_PROFILE`. Tool counts are profile-dependent and may change; the generated capability page at review time listed 123 common user-guide tasks, with 77 verified on Bitwig 6.1.10 Linux, 17 available-but-unverified, 29 partial, and 0 unsupported.

## Documented tools and methods

The generated capability document links user-guide tasks to protocol methods; MCP tools use the underscore form. Representative and captured method names include:

### Session, transport, and project

- `context.get`
- `status`
- `transport.get`
- `transport.set`
- `meters.get`
- `markers.list`
- `markers.insert`
- `markers.set`
- `markers.delete`
- `project.read`
- `project.save`
- `project.saveAs`
- `project.open`
- `project.activateEngine`
- `project.analyze`
- `project.analyzeTree`
- `project.key.get`
- `project.key.set`
- `song.view`
- `song.diff`
- `jobs.get`
- `batch`
- `ack`
- `diagnostics.get`
- `actions.list`
- `actions.invoke`

### Tracks, groups, routing, and mixer

- `tracks.list`
- `tracks.get`
- `tracks.set`
- `tracks.insert`
- `tracks.duplicate`
- `tracks.delete`
- `tracks.group`
- `tracks.ungroup`
- `tracks.convert`
- `tracks.select`
- `tracks.sends.set`
- `tracks.routing.get`
- `tracks.routing.set`
- `tracks.bounce`

### Arranger and clips

- `arranger.list`
- `arranger.selection.get`
- `arranger.selection.set`
- `arranger.time`
- `clips.insert`
- `clips.import`
- `clips.move`
- `clips.copy`
- `clips.set`
- `clips.delete`
- `clips.split`
- `clips.consolidate`
- `clips.quantize`
- `clips.transpose`
- `clips.launch`
- `clips.record`
- `clips.transform`
- `clips.gain`
- `clips.pitch`
- `clips.slice`
- `clips.stretch`
- `clips.fades.set`
- `clips.duplicate`
- `clips.record`
- `clips.import`

### Launcher and scenes

- `launcher.list`
- `launcher.stop`
- `launcher.returnToArrangement`
- `scenes.list`
- `scenes.insert`
- `scenes.set`
- `scenes.duplicate`
- `scenes.delete`
- `scenes.launch`

### Notes, automation, and note operators

- `notes.get`
- `notes.set`
- `automation.lanes.list`
- `automation.points.get`
- `automation.points.set`
- `automation.clips.insert`

### Browser, devices, chains, and presets

- `devices.catalog`
- `devices.list`
- `devices.get`
- `devices.insert`
- `devices.replace`
- `devices.delete`
- `devices.move`
- `devices.duplicate`
- `devices.select`
- `devices.set`
- `devices.remote.get`
- `devices.remote.define`
- `devices.remote.delete`
- `devices.sidechain.get`
- `devices.sidechain.set`
- `chains.list`
- `chains.insert`
- `chains.set`
- `presets.search`
- `presets.save`
- `presets.audition`
- `parameters.list`
- `parameters.set`

### Sampler

- `devices.sampler.get`
- `devices.sampler.set`
- `devices.sampler.load`
- `devices.sampler.slicing.set`
- `devices.sampler.slices.insert`
- `devices.sampler.slices.move`
- `devices.sampler.slices.delete`
- `devices.sampler.zones.set`

### Modulators

- `modulators.list`
- `modulators.describe`
- `modulators.get`
- `modulators.insert`
- `modulators.delete`
- `modulators.map`
- `modulators.unmap`
- `modulators.steps.set`

### The Grid

- `grid.describe`
- `grid.export`
- `grid.apply`
- `grid.render`
- `grid.probe`

### Audio and export

- `audio.analyze`
- `audio.compare`
- `audio.capture`
- `audio.route`
- `playback.check`
- `export.audio`
- `export.midi`

## Safety and verification behavior

The project documents a structured outcome model rather than simple success/failure:

- Outcomes include `applied`, `already_matched`, `sent`, `not_applied`, and `unknown`.
- Verification modes include `native_readback`, `api_readback`, `file_readback`, and `system_readback`.
- Errors are intended to mean nothing changed; an unknown outcome stops subsequent writes instead of retrying.
- `--read-only` hides write tools and makes write attempts fail.
- Private Grid, modulator, routing, and native-note access requires an exact host JAR SHA-256 match and per-version tables; a version mismatch prevents unsafe writes.

## Limits and caveats

- Experimental project; supported Bitwig versions and verification results vary by platform and feature.
- Private deep access is version-sensitive and Linux-first; Windows/macOS support for those paths is best-effort.
- The generated capability page is the authoritative current status; do not assume every advertised method is verified on every Bitwig version.
- The full 135-tool `all` profile is large; use `compact`, `core`, `mix`, or `grid` for lower tool-selection noise.
- No `.bwmcp` import or snapshot/restore contract comparable to DrumsMCP was found.

## Relevance to a shared Bitwig MCP profile

`bitwig-agent` is the strongest reference for Grid/modulator semantics, structured verification outcomes, and the distinction between available, partial, and verified operations. Its `applied`/`already_matched`/`not_applied`/`unknown` outcome vocabulary and readback modes are good candidates for a transport-neutral result schema. Its Grid and modulator tools are workflow extensions rather than core-profile candidates.

## Sources

- Repository README and documentation: <https://github.com/BANANASJIM/bitwig-agent>
- Capability matrix: `docs/capabilities.md` in the repository
- Protocol reference: `PROTOCOL.md` in the repository
