# WigAI

> Review date: 2026-12-22. Source-level review of the repository README and Java tool-spec classes; not installed or executed.

- Repository: <https://github.com/fabb/WigAI>
- Language: Java 21 Gradle Kotlin extension; MCP Java SDK + Jetty
- License: MIT
- Transport: embedded MCP Streamable HTTP at `http://localhost:61169/mcp` (HTTP Host/Port configurable in extension network settings)
- Platform: Bitwig 5.2.7+ / Controller API 18+
- Signals: ~62 stars at review time; **archived**; 28 forks; port `61169` collides with `March7-code/Bitwig-mcp`

## Architecture

WigAI is a Bitwig controller extension that embeds an MCP server directly in the Bitwig process. There is no separate MCP server process. It uses the MCP Java SDK with Jetty and exposes tools for status, transport, scene/clip launching, selected-device parameters, and track/scene/device inspection. Its unified error handling wraps tool calls in `BitwigApiException` and structured responses.

The repository is archived, but the author lists community forks with expanded surfaces (unreviewed by this list): `glassdimly/wigai-full`, `jmeachum/WigAI`, `liqtranq/WigAI`, `0reo/WigAI`, and `csabacsaba/WigAI`.

## MCP tools (15 registered in `McpServerManager`)

### Status and transport

- `status`
- `transport_start`
- `transport_stop`

### Clip and scene launching

- `launch_clip`
- `session_launchSceneByIndex`
- `session_launchSceneByName`

### Selected-device parameters

- `get_selected_device_parameters`
- `set_selected_device_parameter`
- `set_selected_device_parameters`

### Inspection

- `get_device_details`
- `list_tracks`
- `list_devices_on_track`
- `get_track_details`
- `list_scenes`
- `get_clips_in_scene`

## Safety and verification behavior

- Parameter validation is explicit: ranges, integer types, required fields, and mutually exclusive target selectors (for example `track_index` vs `track_name` vs `get_selected`) are validated before dispatch.
- `get_device_details` validates that exactly one of `track_index`/`track_name` and exactly one of `device_index`/`device_name` is provided, unless `get_for_selected_device=true`.
- Unified error handling returns structured errors; no snapshot/rollback layer.
- No read-back verification contract beyond response construction.

## Limits and caveats

- Archived; no upstream maintenance expected.
- Embedded in Bitwig, so losing the extension or Bitwig process loses the MCP server.
- Small tool surface; no note authoring, track creation, device insertion, browser, mixing, automation, or arrangement editing.
- Port `61169` collides with `March7-code/Bitwig-mcp`.
- Requires Bitwig 5.2.7+ / Controller API 18+.

## Relevance to a shared Bitwig MCP profile

WigAI is a compact reference for the embedded-server deployment model and for strict argument validation on selected-device/track/device targeting. Its 15 tools are a reasonable minimal inspection/launch surface; the strict “exactly one selector” validation is worth reusing in a shared schema. It is not a candidate reference implementation for full project editing.

## Sources

- Repository and README: <https://github.com/fabb/WigAI>
- Tool registration: `src/main/java/io/github/fabb/wigai/mcp/McpServerManager.java`
- Tool specs: `src/main/java/io/github/fabb/wigai/mcp/tool/*.java`
