# bitwig-claude-connector

> Review date: 2026-12-22. Source-level review of the repository README and generated `docs/TOOLS.md`; not installed or executed.

- Repository: <https://github.com/stuart170180/bitwig-claude-connector>
- Language: Python MCP stdio server + Bitwig controller script over OSC/UDP; native Qt desktop companion (`bwapp`) and a VST3 `BW Remote` measurement card
- License: AGPL-3.0
- Transport: OSC requests `8765`, replies `8766–8771` (one per client)
- Platform: Windows-focused at review time (WASAPI loopback capture)
- Positioning: very broad music-production workflow: song sketching, mixing, mastering measurement, live capture, window driving, MIDI/reference handling, and Grid templates
- Signals: small project; tool-count documentation is inconsistent upstream (**142** in the README intro, **155** in the project layout, **156** in `docs/TOOLS.md` at review time)

## Architecture

A Python MCP stdio server communicates with a Bitwig controller script over OSC/UDP. Replies use a range of ports (`8766–8771`) to support multiple clients. A native Qt application ("Bitwig Remote") and a VST3 measurement card provide live capture and metering support. Some tools drive Bitwig's UI/window or rely on “look at Bitwig” behavior; others use the Controller API directly.

## MCP tools (156 listed in `docs/TOOLS.md`)

### Session, transport, project, and health

- `get_session`, `get_track`, `health_check`, `transport`, `set_tempo`, `set_position`, `set_metronome`
- `get_transport`, `set_transport`, `set_groove`, `cue_markers`, `save_project`
- `project_state`, `undo_redo`, `ui_layout`, `project_notes`, `last_clicked`, `transport_extras`
- `look_at_bitwig`, `project_file_report`, `record_master`, `edit_action`, `engine_recover`

### Tracks, mixing, and analysis

- `create_track`, `delete_track`, `set_track`, `set_send`, `select_track`, `snapshot`, `reset_track_states`, `auto_name_tracks`
- `sidechain_setup`, `sidechain_genres`, `compressor_read`, `compressor_set`, `compressor_mode`, `mix`
- `get_levels`, `gain_stage`, `master_meters`, `mastering_chain`, `master_control`
- `analyze_master`, `auto_master`, `compare_reference`, `live_monitor`, `masking_live`, `check_tuning`
- `masking_report`, `masking_fix`, `mix_audit`, `ab_test`

### Clips, writing, and notes

- `launch`, `stop_clips`, `set_scene_name`, `delete_clip`, `clip_settings`, `scene_from_playing_clips`
- `write_notes`, `write_drums`, `write_bass`, `write_chords`, `write_melody`, `write_euclidean`
- `sketch_song`, `make_variation`
- `get_clip_notes`, `edit_clip`, `note_expressions`, `transform_notes`
- `detect_chords`, `transpose_project`, `project_report`
- `chord_library`, `suggest_voicing`, `chord_voicings`, `write_voiced_chords`

### Sounds, samples, presets, bookmarks

- `search_presets`, `load_preset`, `refresh_preset_index`
- `search_samples`, `load_sample`, `preview_sample`, `sample_folders`, `suggest_samples`, `bookmark`
- `preset_inspect`, `preset_patch_and_load`
- `spire_presets`, `spire_load`, `device_presets`, `apply_device_preset`, `save_device_preset`
- `device_catalog`

### Devices, deep access, and recipes

- `list_devices`, `get_device`, `set_param`, `set_device_enabled`
- `open_device_browser`, `insert_plugin`, `insert_plugin_by_id`
- `device_tree`, `deep_params`, `deep_set`, `eq_set`, `device_insert`, `device_delete`
- `mid_side_eq`, `recipe`, `layer_chain`, `parallel_compression`
- `device_units`, `device_manual`

### Arrangement, performance, and MIDI/reference

- `record_arrangement`, `perform_plan`, `perform_ramp`, `perform_status`, `perform_abort`, `return_to_arrangement`
- `get_arranger_clip_notes`, `edit_arranger_clip`
- `inspect_midi_file`, `import_midi_file`, `export_clip_midi`
- `add_reference`, `list_references`, `remove_reference`, `reference_target`, `compare_to_library`

### Actions, groups, and window driving

- `list_bitwig_actions`, `run_bitwig_action`
- `group_tracks`, `ungroup_track`, `get_groups`, `select_tracks`, `run_action_on_tracks`
- `read_window_text`, `sidechain_source`, `rename_fx_track`, `delete_fx_track`, `add_layer`
- `select_arranger_clip`, `insert_on_fx_track`, `true_peak_limiter`

### Manuals, VST link, audio pitch/color, and Grid

- `manual_search`, `manual_section`
- `vst_status`
- `pitch_shift`, `fix_tuning`, `colour_schemes`, `color_tracks`, `color_clips`
- `grid_templates`, `grid_inspect`, `grid_add_module`, `grid_add_modulator`

## Safety and verification behavior

- Uses OSC/UDP with explicit request and per-client reply ports.
- Includes a `snapshot` tool and track-state reset, but the reviewed README does not define snapshot file format or retention.
- Some tools require Bitwig to be visible and drive UI focus; they are not safe background operations.
- Measurement tools rely on live capture/VST3 metering and can produce audible changes (for example masking soloing tracks).

## Limits and caveats

- Tool-count discrepancy is upstream and unresolved: 142/155/156.
- AGPL-3.0 license.
- Windows-focused capture; cross-platform support is not established by the reviewed docs.
- Controller API cannot read/add/route modulators or Grid modules live; some Grid tools are templates/inspection only.
- Arranger clip edits follow the selected clip; `record_arrangement` is real-time and overwrites existing content.
- No `.bwmcp`, kit-specific pad resolution, or step-grid ASCII contract.
- Port `8765` collides with `CurePortal/bitwig-bridge` HTTP/WS API.
- Some tools drive UI or rely on visual/window state; not all are headless-safe.

## Relevance to a shared Bitwig MCP profile

`bitwig-claude-connector` is a workflow-rich extension reference: mastering measurement, gain staging, compare-to-reference, live monitoring, window driving, and QoL utilities. Its core session/transport/track/clip tools overlap with a portable core, but the large surface is a clear example of why a core profile plus extensions is preferable to a single monolith. The AGPL-3.0 license makes code reuse a deliberate choice.

## Sources

- Repository and README: <https://github.com/stuart170180/bitwig-claude-connector>
- Generated tool list: `docs/TOOLS.md`
