# bitwig-api-mcp

> Review date: 2026-12-22. Source-level review of the repository README, `MCP_TOOL_INVENTORY.md`, and server source; not installed or executed.

- Repository: <https://github.com/JeXTCy/bitwig-api-mcp>
- Language: Node.js MCP server (`src/server.mjs`) + Java Controller API 25 extension
- License: none detected at review time
- Transport: MCP over HTTP `:8875`; native extension bridge `:8876`
- Platform: Windows/PowerShell-centric at review time
- Positioning: very broad 192-tool inventory with an extensive offline test/ledger, quarantine, and safety apparatus
- Signals: experimental; the README is an engineering checkpoint log; native acceptance is mostly `NOT_TESTED`; historical installed builds reported 190 `NOT_TESTED`, 1 `PASS_PARTIAL` (`bitwig_list_tracks`), 1 `BLOCKED` (`bitwig_create_track`), and 0 `NATIVE_PASS`

## Architecture

The Node MCP server exposes a large tool catalog over Streamable HTTP on port `8875`, with a Java Controller API 25 extension bridging to Bitwig on `8876`. The project has an unusually elaborate offline evidence system: source-identity hashes, build ledgers, Java proxy tests, offline MCP-SDK dispatch tests, quarantine on unknown execution state, and a historical per-tool coverage matrix.

The tool inventory reached 192 unique definitions at the reviewed checkpoint, including `bitwig_set_absolute_midi_note`. Earlier checkpoints documented 191 tools. The historical table in `MCP_TOOL_INVENTORY.md` is not the current candidate’s native acceptance status.

## MCP tools (192 definitions)

The following inventory is reconstructed from the reviewed tool catalog and historical inventory. Grouping is editorial; names are the exact `bitwig_*` tool names.

### Tool registry, actions, batch, and inspection

- `bitwig_search_tools`
- `bitwig_list_actions`
- `bitwig_invoke_action`
- `bitwig_get_capabilities`
- `bitwig_get_session_snapshot`
- `bitwig_transaction`
- `bitwig_batch`
- `bitwig_batch_status`
- `bitwig_build_production`
- `bitwig_api_list_handles`
- `bitwig_api_inspect`
- `bitwig_api_read`
- `bitwig_api_query`
- `bitwig_api_set_value`
- `bitwig_api_invoke`

### Transport, project configuration, and workspace

- `bitwig_transport`
- `bitwig_continue_transport`
- `bitwig_restart_transport`
- `bitwig_nudge_transport`
- `bitwig_tap_tempo`
- `bitwig_get_time_signature`
- `bitwig_set_time_signature`
- `bitwig_get_performance_mix`
- `bitwig_configure_performance_mix`
- `bitwig_get_track_crossfade`
- `bitwig_set_track_crossfade`
- `bitwig_get_metronome_settings`
- `bitwig_configure_metronome`
- `bitwig_get_recording_settings`
- `bitwig_configure_recording`
- `bitwig_get_arranger_loop`
- `bitwig_set_arranger_loop`
- `bitwig_get_master_recording_state`
- `bitwig_set_master_recording_active`
- `bitwig_get_project_mix_state`
- `bitwig_unsolo_project`
- `bitwig_unmute_project`
- `bitwig_unarm_project`
- `bitwig_get_punch_recording_region`
- `bitwig_configure_punch_recording_region`
- `bitwig_transport_automation`
- `bitwig_get_groove_profile`
- `bitwig_apply_groove_profile`
- `bitwig_get_launcher_defaults`
- `bitwig_set_launcher_default`
- `bitwig_get_workspace_state`
- `bitwig_set_workspace_view`
- `bitwig_get_mixer_state`
- `bitwig_get_send_bank`
- `bitwig_set_send_value`
- `bitwig_configure_send`
- `bitwig_get_ranged_value`
- `bitwig_sample_parameter_modulation`
- `bitwig_get_launcher_activity`

### Tracks and track selection

- `bitwig_list_tracks`
- `bitwig_get_track`
- `bitwig_create_track`
- `bitwig_delete_track`
- `bitwig_move_track`
- `bitwig_duplicate_track`
- `bitwig_group_tracks`
- `bitwig_select_track`
- `bitwig_list_track_tree`
- `bitwig_get_track_selection`
- `bitwig_set_track_property`
- `bitwig_get_track_meters`
- `bitwig_get_track_bank_window`
- `bitwig_scroll_track_bank_window`
- `bitwig_get_track_monitoring`
- `bitwig_configure_track_monitoring`

### Devices, parameters, and remote controls

- `bitwig_list_devices`
- `bitwig_list_device_tree`
- `bitwig_get_device`
- `bitwig_insert_device`
- `bitwig_delete_device`
- `bitwig_move_device`
- `bitwig_duplicate_device`
- `bitwig_bind_device`
- `bitwig_list_bound_parameters`
- `bitwig_increment_bound_parameter`
- `bitwig_set_bound_parameter`
- `bitwig_list_device_parameters`
- `bitwig_get_parameter`
- `bitwig_set_parameter`
- `bitwig_get_parameter_automation`
- `bitwig_delete_parameter_automation`
- `bitwig_increment_value`
- `bitwig_parameter_reset`
- `bitwig_select_device_route`
- `bitwig_get_remote_control_pages`
- `bitwig_select_remote_control_page`
- `bitwig_select_active_device_chain`
- `bitwig_device_container_window`
- `bitwig_get_device_container_state`
- `bitwig_enter_device_chain`
- `bitwig_navigate_parent_device`
- `bitwig_get_device_sibling_chain`
- `bitwig_get_cursor_device_state`
- `bitwig_set_cursor_device_enabled`
- `bitwig_set_cursor_device_view`
- `bitwig_navigate_device_cursor`
- `bitwig_open_cursor_device_browser`
- `bitwig_get_browser_device_commit_state`
- `bitwig_commit_browser_device`

### Browser, presets, and local file inspection

- `bitwig_device_presets`
- `bitwig_browser_control`
- `bitwig_browser_open`
- `bitwig_browser_search`
- `bitwig_browser_load`
- `bitwig_select_browser_filter_wildcard`
- `bitwig_scroll_browser_filter_window`
- `bitwig_get_browser_result_window`
- `bitwig_select_browser_result`
- `bitwig_navigate_browser_results`
- `bitwig_scroll_browser_result_window`
- `bitwig_cancel_browser`
- `bitwig_find_preset_files`
- `bitwig_find_audio_files`
- `bitwig_inspect_audio_file`
- `bitwig_find_plugin_files`
- `bitwig_inspect_plugin_file`
- `bitwig_inspect_midi_file`
- `bitwig_find_device_files`
- `bitwig_analyze_audio_file`

### Scenes, clips, launcher, and arrangement state

- `bitwig_list_clips`
- `bitwig_list_scenes`
- `bitwig_get_scene_playback`
- `bitwig_launch_scene`
- `bitwig_stop_launcher`
- `bitwig_stop_scene`
- `bitwig_get_scene_selection`
- `bitwig_select_scene`
- `bitwig_create_scene`
- `bitwig_control_scene`
- `bitwig_duplicate_scene`
- `bitwig_move_scene_to_end`
- `bitwig_duplicate_clip_content`
- `bitwig_get_clip_playhead`
- `bitwig_clip_play_range`
- `bitwig_import_launcher_file`
- `bitwig_copy_clip`
- `bitwig_move_clip`
- `bitwig_create_note_clip`
- `bitwig_bind_note_clip`
- `bitwig_launch_clip`
- `bitwig_control_clip`
- `bitwig_get_clip_playback_settings`
- `bitwig_set_clip_playback_setting`
- `bitwig_capture_launcher_scene`
- `bitwig_launcher_clip_browser`
- `bitwig_track_device_browser`
- `bitwig_get_arranger_state`
- `bitwig_cue_markers`
- `bitwig_create_cue_marker`
- `bitwig_delete_cue_marker`
- `bitwig_launch_cue_marker`

### Notes, transforms, and generators

- `bitwig_get_notes`
- `bitwig_set_notes`
- `bitwig_edit_notes`
- `bitwig_delete_notes`
- `bitwig_transform_notes`
- `bitwig_select_note`
- `bitwig_humanize_notes`
- `bitwig_legato_notes`
- `bitwig_accent_notes`
- `bitwig_humanize_note_starts`
- `bitwig_quantize_note_starts`
- `bitwig_quantize_note_durations`
- `bitwig_apply_note_swing`
- `bitwig_apply_note_velocity_curve`
- `bitwig_constrain_notes_to_rooted_scale`
- `bitwig_invert_note_pitches`
- `bitwig_generate_euclidean_notes`
- `bitwig_generate_chord_progression`
- `bitwig_generate_arpeggio`
- `bitwig_export_note_window`
- `bitwig_import_midi_notes`
- `bitwig_set_absolute_midi_note`

### Drum pads

- `bitwig_get_drum_pad_bank`
- `bitwig_set_drum_pad_value`
- `bitwig_select_drum_pad`
- `bitwig_scroll_drum_pad_bank`
- `bitwig_get_drum_pad_mix_state`
- `bitwig_unmute_all_drum_pads`
- `bitwig_unsolo_all_drum_pads`

### MIDI and note input

- `bitwig_midi`
- `bitwig_play_timed_note`
- `bitwig_note_input_panic`
- `bitwig_set_note_input_key_translation`
- `bitwig_set_note_input_velocity_translation`
- `bitwig_configure_note_input_mpe`
- `bitwig_map_note_input_aftertouch`

## Safety and verification behavior

The project’s safety apparatus is more extensive than its native validation status:

- Offline build verifies 192 unique tool definitions and pins 93 names in the historical release.
- `bitwig_transaction`, `bitwig_batch`, and context/CAS-style guards are used to bound multi-step operations.
- Unknown execution outcomes are quarantined; historical notes describe a permanent `GLOBAL_UNKNOWN` at ledger sequence 52 that blocked a `bitwig_create_track` retry.
- The README documents fail-closed behavior for stale track/device IDs, ambiguous parameters, and unverified readbacks.
- Many tests are synthetic/offline SDK or API-25 proxy tests; they do not establish native Bitwig behavior.

## Limits and caveats

- No license detected; do not reuse code without resolving licensing.
- Native acceptance is overwhelmingly pending: the reviewed current candidate had all 192 native statuses `NOT_TESTED`, while historical partial results belong to older builds.
- Windows/PowerShell-centric tooling and build scripts.
- The README and inventory are checkpoint logs with stale/current state mixed across builds; treat counts and statuses as build-specific.
- Some tools are read-only marked only for discovery; `bitwig_get_notes` has navigable cursor effects in some versions.
- No `.bwmcp` support, no kit-specific pad-name resolution, and no snapshot/restore file contract comparable to DrumsMCP.
- Port `8875`/`8876` are not in the main collision list but should be checked if another service uses them.

## Relevance to a shared Bitwig MCP profile

`bitwig-api-mcp` is a broad inventory reference and a strong example of offline tool-catalog testing, fail-closed ledger engineering, and drum-pad/mix/note transform coverage. Its 192-tool monolith is the kind of surface a shared core should avoid copying wholesale; most of its tools are workflow extensions. `bitwig_get_drum_pad_bank`, `bitwig_set_drum_pad_value`, and the pad mix tools are worth comparing with DrumsMCP's kit-aware pad resolution, but they lack DrumsMCP's kit-name mapping and `.bwmcp` semantics.

## Sources

- Repository and README: <https://github.com/JeXTCy/bitwig-api-mcp>
- Tool inventory: `MCP_TOOL_INVENTORY.md` in the repository
- Server source: `src/server.mjs`
