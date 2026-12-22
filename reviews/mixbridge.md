# MixBridge

> Review date: 2026-12-22. Source-level review of the repository README and `assets/tools.json`; not installed or executed.

- Repository: <https://github.com/rkkmkkfx/MixBridge>
- Language: JUCE/libebur128 VST3 measurement plugin + Bitwig controller extension (API 19+) + Ableton Max-for-Live adapter
- License: AGPL-3.0
- Platform: macOS 11+ only at review time
- Transport: MCP over local HTTP URL with credential copied from the VST3
- Positioning: measurement-first mixing assistant with LUFS/true-peak/stereo/band analysis and guarded `daw_*` inspection/edit tools

## Architecture

MixBridge combines a VST3 measurement plugin with a Bitwig controller extension and an Ableton Max-for-Live adapter. The VST3 publishes real-time audio measurements; the MCP server exposes them together with guarded `daw_*` project/device/parameter tools. A per-project context store and a changes journal support rollback/backup/verification.

Measurements documented include LUFS-I/M/S/LRA, true peak, RMS/crest, DC, mono loss/correlation, realtime seven-band Hann FFT analysis, and 10 ms RMS/peak envelope history. Capture supports 0.5–30 s from one track or master; local CLAP classification returns three hypotheses plus cosine similarity (not probabilities); file analysis supports WAV/AIFF up to 2 hours.

## MCP tools (27)

### Context, workflow, and measurement

- `mixbridge_context`
- `mixbridge_workflow`
- `mixbridge_snapshot`
- `mixbridge_reset_meters`
- `mixbridge_capture_audio`
- `mixbridge_classify_audio`
- `mixbridge_analyze_master`
- `mixbridge_teardown`

### DAW inspection and control

- `daw_transport`
- `daw_snapshot`
- `daw_devices`
- `daw_parameters`
- `daw_set_parameter`
- `daw_initialize_project`
- `daw_remote_controls`
- `daw_automation`

### Analysis and comparison

- `mixbridge_analyze_file`
- `mixbridge_compare`
- `mixbridge_changes`
- `mixbridge_audio`
- `mixbridge_read_pcm`
- `mixbridge_measure`

### Project, routing, and plugin management

- `daw_fx`
- `daw_profile`
- `daw_project`
- `daw_routing`
- `daw_vst3`

## Safety and verification behavior

- `daw_set_parameter` accepts `expected_value` for guard checks.
- Remote-control edits include full path and sibling-page audit.
- Automation is written as linear real-time curves with verification.
- FX inspect/select/insert/move/remove/bypass/reconcile/rollback tools include backup and `expected_chain` guards.
- Changes journal supports list/rollback/backup/verify/recover.
- “Unknown outcomes require inspection”; no automatic retry.
- `mixbridge_measure` requires `verified_buffer_size=2048`.
- No subjective quality claims and no automatic retry.

## Limits and caveats

- macOS 11+ only; AGPL-3.0.
- Requires the VST3 measurement plugin and credential setup; not a standalone MCP-only install.
- Measurement and classification are signal measurements, not musical judgments.
- No clip/note authoring, `.bwmcp`, drum-kit semantics, or snapshot file contract comparable to DrumsMCP.
- Local CLAP classification gives hypotheses + similarity, not probabilities.

## Relevance to a shared Bitwig MCP profile

`MixBridge` is a reference for measurement, guard patterns (`expected_value`, `expected_chain`, `verified_buffer_size`), and rollback journals. Its `daw_*` tools are a mixing/mastering extension rather than core transport/clip semantics. The guard and journal patterns are worth borrowing for write safety in a shared spec.

## Sources

- Repository and README: <https://github.com/rkkmkkfx/MixBridge>
- Tool list: `assets/tools.json`
