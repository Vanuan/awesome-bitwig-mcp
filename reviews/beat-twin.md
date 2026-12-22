# beat-twin

> Review date: 2026-12-22. Source-level review of the repository README, `index.ts`, and documented safety model; not installed or executed.

- Repository: <https://github.com/junek-pikovy/beat-twin>
- Language: Node.js 26+ / pnpm 11.10.0 MCP server + Bitwig controller script + browser workspace
- License: MIT
- Transport: MCP client → Node stdio MCP server (`index.js` generated from `index.ts`) → TCP JSON-RPC `127.0.0.1:8888` → controller script (`BeatTwin.control.js`) → Bitwig
- Positioning: policy-gated orchestration workspace with a Bitwig bridge, NanoDAW browser app, React remote, and a human-confirmation gateway
- Signals: experimental; small project; README historically describes a 187-tool bridge; the reviewed `index.ts` defines the original 57 tools plus additional ported/construction/transport/mix/parity/musical/persistence groups (about 190 visible specs at review time)

## Architecture

A controller script connects out to a fixed loopback relay on port `8888`. The Node MCP server exposes generated tool specs and dispatches over JSON-RPC. An optional gateway adds pairing, quotas, immutable plans, and human confirmation. A browser app (`NanoDAW`) and React Bitwig Remote are part of the workspace. The project is read-only by default; write tools are hidden/blocked unless explicitly enabled.

The original tool surface is documented in a snapshot fixture (`tests/fixtures/tool-specs.snapshot.json`); the reviewed source now adds many more tools.

## MCP tools

### Original 57 tools

#### Session, arrangement plan, and transport

- `bitwig_session_inspect`
- `bitwig_arrangement_plan`
- `transport_play`
- `transport_stop`
- `transport_restart`
- `transport_record`
- `transport_get_tempo`
- `transport_set_tempo`
- `transport_get_position`
- `transport_set_position`
- `transport_playing_status`

#### Track bank and selected track

- `track_bank_get_status`
- `track_bank_set_volume`
- `track_bank_set_pan`
- `track_bank_set_mute`
- `track_bank_set_solo`
- `track_bank_select`
- `track_selected_get_status`
- `track_selected_set_volume`
- `track_selected_set_pan`
- `track_selected_set_mute`
- `track_selected_set_solo`
- `track_selected_set_arm`

#### Clips and scenes

- `clip_launch`
- `clip_record`
- `clip_stop`
- `scene_launch`
- `scene_list`
- `scene_create`
- `clip_create`
- `clip_get_info`
- `clip_select_slot`
- `clip_show_in_editor`
- `clip_set_note`
- `clip_clear_note`
- `clip_toggle_note`

#### Application and devices

- `application_create_instrument_track`
- `application_create_audio_track`
- `device_get_status`
- `device_toggle_window`
- `device_toggle_expanded`
- `device_get_remote_controls`
- `device_list`
- `device_set_remote_control`
- `device_page_next`
- `device_page_previous`
- `device_browse_insert`
- `device_browse_start`
- `device_browse_end`

#### Browser

- `browser_get_status`
- `browser_list_results`
- `browser_select_result`
- `browser_select_first_file`
- `browser_select_next_file`
- `browser_select_previous_file`
- `browser_commit`
- `browser_cancel`

### Additional groups in current `index.ts`

#### Ported project/track/clip/scene tools

- `project_get_summary`
- `track_list`
- `track_get_info`
- `clip_get_grid`
- `clip_get_status`
- `clip_get_notes`
- `track_bank_scroll_forward`
- `track_bank_scroll_backward`
- `track_bank_scroll_to_position`
- `track_scroll_into_view`
- `track_rename`
- `track_set_color`
- `scene_rename`

#### Construction tools

- `clip_rename`
- `clip_get_color`
- `clip_set_color`
- `clip_delete`
- `clip_duplicate`
- `clip_browse_insert`
- `scene_select`
- `scene_delete`
- `scene_create_from_playing`
- `clip_set_notes`
- `clip_clear_notes`
- `clip_set_loop_length`
- `transport_get_recording_status`

#### Additional transport/arranger tools

- `transport_toggle_metronome`
- `transport_set_time_signature`
- `transport_tap_tempo`
- `transport_toggle_punch_in`
- `transport_toggle_punch_out`
- `transport_set_punch_in`
- `transport_set_punch_out`
- `transport_get_punch_status`
- `transport_toggle_arranger_overdub`
- `transport_toggle_launcher_overdub`
- `transport_get_overdub_status`
- `transport_continue_playback`
- `transport_return_to_zero`
- `transport_fast_forward`
- `transport_rewind`
- `transport_nudge_forward`
- `transport_nudge_backward`
- `arranger_get_status`
- `arranger_set_panel_visibility`
- `arranger_cues_list`
- `arranger_cues_jump`

#### Mix, device, and application tools

- `track_delete`
- `track_duplicate`
- `cursor_track_get_status`
- `cursor_device_get_status`
- `cursor_clip_get_status`
- `application_create_effect_track`
- `device_bypass`
- `device_delete`
- `device_select_next`
- `device_select_previous`
- `device_select_first`
- `device_select_last`
- `device_browse_insert_before`
- `device_browse_insert_after`
- `device_browse_replace`
- `mixer_get_master_volume`
- `mixer_set_master_volume`
- `mixer_get_send_level`
- `mixer_set_send_level`
- `mixer_return_list`
- `mixer_return_set_volume`
- `mixer_return_set_pan`

#### Parity/global-editor and drum-pad tools

- `application_undo`
- `application_redo`
- `application_cut`
- `application_copy`
- `application_paste`
- `application_delete`
- `application_duplicate`
- `application_select_all`
- `application_select_none`
- `application_arrow_key`
- `application_enter`
- `application_escape`
- `application_zoom_in`
- `application_zoom_out`
- `application_get_status`
- `arranger_zoom`
- `transport_add_cue_marker`
- `arranger_cues_create`
- `arranger_cues_rename`
- `arranger_get_cue_markers`
- `arranger_jump_to_cue_marker`
- `drumpad_get_status`
- `drumpad_select`
- `drumpad_scroll_forward`
- `drumpad_scroll_backward`
- `drumpad_set_volume`
- `drumpad_set_mute`
- `drumpad_set_solo`
- `groove_get_status`
- `groove_set_enabled`
- `groove_set_shuffle_amount`
- `project_unsolo_all`
- `project_unmute_all`
- `project_unarm_all`
- `project_get_status`

#### Musical/MIDI/expression/browser/remote-control/loop/ear tools

- `midi_send_raw`
- `note_on`
- `note_off`
- `note_play`
- `note_input_assign_expression`
- `note_input_set_mpe`
- `note_input_set_key_translation`
- `note_input_set_velocity_translation`
- `midi_get_status`
- `midi_all_notes_off`
- `clip_get_note_expressions`
- `clip_set_note_expressions`
- `browser_get_filter_items`
- `browser_set_filter`
- `browser_scroll_filter_items`
- `device_remote_pages_get`
- `device_remote_page_select`
- `transport_get_arranger_loop`
- `transport_set_arranger_loop`
- `ear_status`
- `ear_get_levels`
- `ear_list_devices`
- `ear_set_device`
- `ear_listen`
- `ear_analyze`
- `clip_slot_select`

#### Persistence

- `application_list_actions`
- `project_save`
- `project_save_as`

### Optional discovery tools

When `BITWIG_MCP_TOOL_DISCOVERY=1`:

- `search_tools`
- `call_tool`
- `mcp_search_tools`
- `mcp_execute_advanced_tool`

## Safety and verification behavior

- Read-only by default; writes require `BITWIG_MCP_WRITE_POLICY=...` or `BITWIG_MCP_ENABLE_WRITES=1`.
- Write classes are documented in the snapshot/README: `read`, `transport`, `mixer_write`, `clip_write`, `scene_write`, `application_write`, `device_write`, plus newer `midi_write` and `audio_capture`.
- Write tools are hidden from `tools/list` unless their policy is enabled.
- Tool descriptions explicitly say dispatch acknowledgement is not verified state; callers must inspect after writes.
- Some operations use snapshot IDs / expected-current guards (for example expression edits, browser filters, arranger loop).
- Ear/audio tools require `audio_capture` and a configured literal-loopback service.
- Optional discovery dispatchers recheck policy and forbid recursive generic calls.

## Limits and caveats

- Experimental; live dual-target proof/recovery/packaging are gated/partial per the README.
- Tool count is inconsistent between README (187) and current source (about 190 visible specs); some tools are policy-hidden by default.
- Bank windows are bounded (for example 8 tracks/scenes in the original tools); some tools operate on cursor/current selection.
- No `.bwmcp`, kit-name resolution, snapshot/restore contract, or DSP analysis.
- `ear_*` tools depend on an external service; they are not self-contained.
- Port `8888` should be checked for collisions; the bridge is loopback-only.

## Relevance to a shared Bitwig MCP profile

`beat-twin` is a strong reference for policy-gated writes, tool discovery, explicit “acknowledgement is not verified state” language, snapshot-ID/CAS-style guards, and a structured split between core bridge tools and higher-level orchestration. Its original 57 tools are a good candidate set to compare against a portable core; the extensive application/editor/parity/expression/ear layers are workflow extensions.

## Sources

- Repository and README: <https://github.com/junek-pikovy/beat-twin>
- Server source: `index.ts`
- Tool-spec snapshot: `tests/fixtures/tool-specs.snapshot.json`
- Discovery docs: `docs/MCP_TOOL_DISCOVERY.md`
