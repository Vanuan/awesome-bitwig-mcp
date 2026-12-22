# WeModulate/bitwig-mcp-server

> Review date: 2026-12-22. Source-level review of the repository README and tool list; not installed or executed.

- Repository: <https://github.com/WeModulate/bitwig-mcp-server>
- Language: Python 3.10+
- License: MIT
- Transport: DrivenByMoss OSC — `8000` send, `9000` receive
- Positioning: small early MCP server for transport, mixer, device parameters, and project information
- Signals: ~83 stars at review time (historical attention); README is labeled work in progress; last push around 2025-04-10 per API; badges point to the older `jxstanford/bitwig-mcp-server`

## Architecture

A Python MCP server maps tool calls to DrivenByMoss OSC messages on ports `8000`/`9000`. It also exposes MCP resources and prompts. There is no clip/note authoring surface in the reviewed tool list.

## MCP tools (11)

- `play`
- `stop`
- `set_tempo`
- `set_track_volume`
- `set_track_pan`
- `set_track_mute`
- `set_device_parameter`
- `get_project_info`
- `get_tracks_info`
- `get_track_info`
- `get_device_parameters`

### Resources

- `bitwig://project/info`
- `bitwig://transport`
- `bitwig://tracks`
- `bitwig://track/{index}`
- `bitwig://devices`
- `bitwig://device/parameters`

### Prompts

- `setup_mixing_session`
- `create_track_template`
- `optimize_track_settings`

## Safety and verification behavior

- Minimal: direct OSC calls with no documented read-back verification contract.
- No snapshot/undo or dry-run layer.

## Limits and caveats

- No clip, scene, note, browser, plugin, or arrangement editing tools.
- OSC only; requires Driven by Moss 5.2+.
- Work in progress; documentation and implementation may be out of sync.
- Needs a running DrivenByMoss extension; driven-by-Moss OSC configuration is an extra setup requirement.

## Relevance to a shared Bitwig MCP profile

A minimal reference for transport/mixer/device-parameter semantics over OSC. It illustrates the smallest useful core surface, but it lacks clips and notes and is not suitable as a conformance reference beyond basic transport/mixer reads and writes.

## Sources

- Repository and README: <https://github.com/WeModulate/bitwig-mcp-server>
