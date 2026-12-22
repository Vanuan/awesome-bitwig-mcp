# maestro-bridge

> Review date: 2026-12-22. Source-level review of the repository README and `docs/tools.md` frozen contract; not installed or executed.

- Repository: <https://github.com/Evreke/maestro-bridge>
- Language: Java extension (Gradle) embedding Jetty and the MCP Java SDK
- License: none detected at review time
- Transport: MCP Streamable HTTP at `http://127.0.0.1:61170/mcp`; sessions require POST `initialize`, capture `mcp-session-id`, and send on `tools/list`/`tools/call`; SSE-framed responses
- Positioning: atomic `verb_noun` control surface with a frozen tool contract, event families, and audio-probe verification
- Signals: early project, small; adapted partly from WigAI MIT (`bridge-extension/NOTICE`); `docs/tools.md` describes a frozen contract inherited from an OSC/UDP design, while the README describes the embedded Streamable HTTP endpoint

## Architecture

`maestro-bridge` embeds an MCP server directly in a Java Bitwig extension using Jetty 11 and the MCP Java SDK. The tool list is a flat set of atomic `verb_noun` operations. A separate source document defines event families and error codes; some smoke/roundtrip tools exist outside the MCP catalog.

The reviewed docs report **166 atomic tools**: 158 catalog verbs + bridge-side `subscribe`, `unsubscribe`, `refresh_devices` + five SPIKE-M0 additions (`add_device`, `list_native_devices`, `create_instrument_track`, `create_audio_track`, `create_effect_track`).

## MCP tools (166 documented)

### Transport, project, settings, and actions

- `play`, `stop`, `toggle_play`, `continue_playback`, `restart`, `record`, `return_to_arrangement`, `rewind`, `fast_forward`, `tap_tempo`
- `set_position`, `nudge_position`, `jump_to_play_start`, `launch_from_play_start`, `jump_to_cue`
- `add_cue_marker`, `set_play_start`, `set_tempo`, `set_time_signature`
- `set_loop_enabled`, `set_loop_region`, `set_punch`, `set_punch_region`
- `set_metronome_enabled`, `set_metronome_volume`, `set_pre_roll`, `set_overdub`, `set_launch_quantization`
- `toggle_master_record`, `invoke_action`, `set_setting`, `set_many_settings`
- `get_transport`, `get_position`, `get_tempo`, `get_time_signature`
- `list_actions`, `get_setting`, `list_settings`, `get_master_recorder`, `get_groove`
- `get_value`, `delete_objects`, `duplicate_objects`

### Tracks and mixer

- `select_track`, `set_track_volume`, `set_track_pan`, `set_track_mute`, `set_track_solo`, `set_track_arm`
- `set_track_monitor_mode`, `set_track_crossfade_mode`, `set_track_name`, `set_track_color`
- `set_track_group_expanded`, `set_track_activated`
- `create_group_track`, `move_track`, `duplicate_track`, `delete_track`
- `create_track`, `create_instrument_track`, `create_audio_track`, `create_effect_track`
- `set_send_level`, `set_send_enabled`, `set_send_mode`, `play_note_on_track`, `set_track_note_source`
- `list_tracks`, `get_track`, `get_track_mixer`, `list_sends`, `get_selected_track`, `get_master_mixer`

### Clips, scenes, cue markers, and session

- `launch_clip`, `launch_scene`, `stop_track_clips`, `return_to_arranger`
- `record_clip`, `create_clip`, `delete_clip`, `duplicate_clip`
- `set_clip_name`, `set_clip_color`, `set_clip_loop_enabled`, `set_clip_loop_start`, `set_clip_loop_length`
- `set_clip_launch_options`, `transpose_clip`, `quantize_clip`
- `create_scene`, `create_scene_from_playing`, `delete_scene`, `duplicate_scene`
- `move_clip`, `move_scene`
- `launch_cue_marker`, `set_cue_marker_name`, `set_cue_marker_position`, `delete_cue_marker`
- `zoom_editor`, `show_clip_in_editor`
- `get_clip`, `get_scene`, `list_scenes`, `get_slot_states`, `get_playing_notes`, `get_clip_length`, `list_cue_markers`

### Devices, layers, parameters, and modulation

- `add_device`, `list_native_devices`, `list_devices`, `get_device`
- `list_param_pages`, `list_params`, `get_param`, `list_direct_params`, `get_direct_param`
- `list_layers`, `get_selected_device`, `list_mod_sources`, `select_device`
- `set_device_enabled`, `set_param`, `inc_param`, `set_many_params`, `reset_param`
- `select_param_page`, `set_direct_param`, `inc_direct_param`, `set_many_direct_params`
- `select_layer`, `set_layer_volume`, `set_layer_pan`, `toggle_mod_mapping`
- `set_user_param`, `toggle_param_lock`

### Notes, step input, drum pads, and MIDI

- `set_notes`, `move_notes`, `clear_notes`
- `toggle_step`, `set_step`, `set_step_size`
- `play_note`, `stop_note`, `set_latch`, `release_latch`, `set_note_input`
- `set_drum_pad`, `clear_muted_pads`, `clear_soloed_pads`
- `send_midi`, `send_sysex`
- `get_notes`, `get_step`, `get_playing_step`, `list_drum_pads`, `get_note_input`, `get_latch`

### Bridge management

- `bridge_info`, `bridge_ping`, `bridge_log_set`, `subscribe`, `unsubscribe`, `refresh_devices`

## Safety and verification behavior

- Error codes documented: `E_BAD_ARG`, `E_INTERNAL`, `E_NO_TRACK`, `E_NO_CLIP`, `E_NO_DEVICE`, `E_OUT_OF_RANGE`, `E_NOT_FOUND`, `E_NOT_EXPOSED`, `E_BUSY`, `E_CONFLICT`.
- Event families documented: `state`, `value`, `int`, `enum`, `name`, `color`, `clip_state`, `step`, `parameter`, `note_played`, `signal`, `structure`, `device`.
- Includes `tools/smoke_test.py` (read-only all reads), `roundtrip_test.py` (write-read mutates), and `audio_probe.py` (captures/measures master signal-side).
- A native device catalog is documented (86 devices at review time).

## Limits and caveats

- No license detected; do not reuse code without resolving licensing.
- Early-stage; the README and frozen docs describe different interface assumptions (embedded Streamable HTTP vs inherited OSC/UDP `verb_noun` addresses). Verify the live transport before client integration.
- `docs/tools.md` is a frozen contract; implementation coverage may trail it.
- No `.bwmcp`, kit-name resolution, snapshot/restore, or DSP analysis.
- MCP session handling is stateful and manual (`initialize`, session id), unlike simple stdio servers.

## Relevance to a shared Bitwig MCP profile

`maestro-bridge` is a useful reference for a fine-grained, atomic tool vocabulary, explicit error-code taxonomy, event families, and audio-probe verification. Its `verb_noun` naming is more granular than DrumsMCP's session-oriented tools and would need grouping for a small core profile. The error and event taxonomies are worth mining for a transport-neutral schema.

## Sources

- Repository and README: <https://github.com/Evreke/maestro-bridge>
- Frozen tool contract: `docs/tools.md`
