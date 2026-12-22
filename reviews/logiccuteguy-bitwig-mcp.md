# LogicCuteGuy/bitwig-mcp

> Review date: 2026-12-22. Source-level review of the repository README and documented tool surface; not installed or executed.

- Repository: <https://github.com/LogicCuteGuy/bitwig-mcp>
- Language: Python stdlib MCP server + Java extension
- License: MIT
- Transport: MCP server launched via `uvx --from git+... bitwig-mcp`; Java extension TCP `:8417`
- Platform: Windows-tested (Bitwig 6.1); macOS/Linux untested at review time
- Positioning: deep access to Bitwig's internal document model and raw reflection, with an expression escape hatch; offline render, plugin state editing, Serum 2 presets, crash recovery
- Signals: small project; JDK 21+ required to build the extension; port `8417` collides with `bitwig-mcp-rs`

## Architecture

The Python MCP server communicates with a Java Bitwig extension over TCP `:8417`. The extension evaluates expression chains against the Controller API and Bitwig's internal document model, with raw reflection as a fallback. Writes are asynchronous and undoable. The project also exposes an internal `Sink` render path for offline renders and a `bitwig_eval` escape hatch for arbitrary expression evaluation.

This is the most "internal-model-aware" project in the survey. It is also consequently the most version-sensitive: broad reflection and document-model writes can break when Bitwig internals change.

## MCP tools

The reviewed material documents roughly 28 tools:

### Escape hatch and introspection

- `bitwig_eval`
- `bitwig_describe`
- `bitwig_actions`

### Snapshots, files, and import/placement

- `bitwig_snapshot`
- `bitwig_files`
- `bitwig_place_audio`
- `bitwig_place_clip`
- `bitwig_import_midi`
- `bitwig_collect`
- `bitwig_read_project`
- `bitwig_projects`

### Render, capture, and audio analysis

- `bitwig_render`
- `bitwig_analyze_audio`
- `bitwig_capture`

### Devices, plugins, and presets

- `bitwig_load_preset`
- `bitwig_insert_plugin`
- `bitwig_plugin_params`
- `bitwig_plugin_state`
- `bitwig_plugin_health`
- `bitwig_delete_device`

### Grid, Sampler, and note input

- `bitwig_note_receiver`
- `bitwig_grid`
- `bitwig_sampler`

### Tracks, mixer, routing, automation, and groove

- `bitwig_delete_track`
- `bitwig_mix`
- `bitwig_group`
- `bitwig_automation`
- `bitwig_groove`

## Safety and verification behavior

- Writes are described as asynchronous and undoable.
- Snapshot support is listed among the tools; the reviewed README does not specify the snapshot file format or retention policy.
- The `bitwig_eval` escape hatch and broad internal-model/reflection writes are powerful but version-sensitive; use with care.

## Limits and caveats

- Windows-tested only at review time; macOS/Linux untested.
- Broad internal-model and reflection access is inherently fragile across Bitwig versions.
- No documented read-back-verification contract equal to `agent-bridge-for-bitwig`.
- The tool count and semantics are documentation-derived; verify `tools/list` against a running instance.
- No drum-machine-specific kit resolution or step-grid ASCII grammar.

## Relevance to a shared Bitwig MCP profile

`LogicCuteGuy/bitwig-mcp` is valuable as a reference for offline rendering, plugin state inspection/editing, project-file reading, and crash recovery. Its deep reflection and eval tools are inherently implementation-specific extensions and should not be part of a portable core profile. Its snapshot and project-read semantics are useful to compare with DrumsMCP's snapshot contract.

## Sources

- Repository and README: <https://github.com/LogicCuteGuy/bitwig-mcp>
