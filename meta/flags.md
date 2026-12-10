# Claude Code 2.1.337 – Flags

<!-- source-unavailable-note -->
> **Note:** Releases after 2.1.337 ship the Claude Code binary without its JavaScript source, so feature flags can no longer be read from it. This file shows 2.1.337, the last release where they could.

1,141 flags: 954 gates, 187 configs. Default is the fallback in the code; the value a user gets is set on the server.

| Flag | Type | Default | Summary | Notes | Confidence |
| --- | --- | --- | --- | --- | --- |
| `bot_protected_tengu_amber_plover` | gate | on |  |  |  |
| `bot_protected_tengu_slate_orchard` | gate | on |  |  |  |
| `cai_proud_planet` | gate | off |  |  |  |
| `ccr_ccs_tool_interface_min_version` | config | 0 | Sets the minimum tool_host_interface version the host advertises/negotiates for tool compatibility. | Only applies when the value comes from the "payload" source and is higher than the built-in min_version. | high |
| `tengu-model-error-overrides` | config |  |  |  |  |
| `tengu-off-switch` | config |  |  |  |  |
| `tengu_abstract_lake` | gate | on |  |  |  |
| `tengu_abstract_lark` | config | "off" | Adds small prompt 'cost' values (0.03/0.02/0.01) for budgeting when set to "all" or "runs". | Only applies when ve() is true and Iu() is false; "runs" applies only when the item name ends with "_trigger". | medium |
| `tengu_abundant_thunder` | gate | on |  |  |  |
| `tengu_abundant_trinket` | gate | on |  |  |  |
| `tengu_agents_md_mod` | config |  |  |  |  |
| `tengu_agentview_inherit_mode_demote` | gate | on |  |  |  |
| `tengu_agile_glade` | config |  |  |  |  |
| `tengu_agile_waffle` | gate | off |  |  |  |
| `tengu_alder_compass` | gate | off |  |  |  |
| `tengu_amber_anchor` | gate | off |  |  |  |
| `tengu_amber_flint` | gate | on |  |  |  |
| `tengu_amber_kestrel` | gate | off |  |  |  |
| `tengu_amber_larch` | gate | on |  |  |  |
| `tengu_amber_lark` | gate | off |  |  |  |
| `tengu_amber_lattice` | config |  |  |  |  |
| `tengu_amber_lynx` | gate | off |  |  |  |
| `tengu_amber_packet` | gate | off |  |  |  |
| `tengu_amber_prism` | gate | off |  |  |  |
| `tengu_amber_redwood2` | config | "" |  |  |  |
| `tengu_amber_redwood3` | config | "" |  |  |  |
| `tengu_amber_relay` | gate | off |  |  |  |
| `tengu_amber_rokovoko` | config |  |  |  |  |
| `tengu_amber_sextant` | gate | on |  |  |  |
| `tengu_amber_sluice` | gate | off |  |  |  |
| `tengu_amber_thistle` | gate | on |  |  |  |
| `tengu_amber_tollgate` | gate | off |  |  |  |
| `tengu_amber_tributary_dotterel` | gate | off |  |  |  |
| `tengu_amber_tributary_sandpiper` | gate | off |  |  |  |
| `tengu_ambling_tortoise` | config | 0 |  |  |  |
| `tengu_ancient_pudding` | gate | off |  |  |  |
| `tengu_ant_yolo_equiv_strip_config` | config |  |  |  |  |
| `tengu_async_goblet` | gate | on |  |  |  |
| `tengu_atomic_whale` | gate | on | Allows attachment handling when CLAUDE_CODE_ATTACHMENTS_BY_PATH is set, instead of forcing "none". | Only applies when CLAUDE_CODE_ATTACHMENTS_BY_PATH is set and uploadsBesidePath is true. | medium |
| `tengu_attempt_decision_shadow` | gate | off |  |  |  |
| `tengu_auto_mode_config` | config |  | Gates “auto mode” availability, with circuit-breaker disable plus model and org allowlist checks. | Also respects user settings (disableAutoMode) and can disable fast mode. | high |
| `tengu_auto_mode_worktree_fast_path` | gate | off |  |  |  |
| `tengu_basalt_meadow` | gate | off |  |  |  |
| `tengu_basalt_scarp` | gate | off |  |  |  |
| `tengu_basalt_spur` | gate | off |  |  |  |
| `tengu_belated_wren` | gate | off |  |  |  |
| `tengu_bg_attach_stall_ms` | config |  |  |  |  |
| `tengu_bg_attach_upgrade` | gate | on |  |  |  |
| `tengu_bg_binary_takeover` | gate | on |  |  |  |
| `tengu_bg_classifier_config` | config |  |  |  |  |
| `tengu_bg_gateway_mark` | gate | on |  |  |  |
| `tengu_bg_leftarrow_inprocess` | gate | on |  |  |  |
| `tengu_bg_low_mem_mb` | config | 1024 |  |  |  |
| `tengu_bg_prewarm_burst_concurrency` | config | 3 |  |  |  |
| `tengu_bg_prewarm_burst_delay_ms` | config | 15000 |  |  |  |
| `tengu_bg_prewarm_per_sweep` | config | 3 |  |  |  |
| `tengu_bg_revival_guard` | gate | on |  |  |  |
| `tengu_bg_settled_crash_restart` | gate | on |  |  |  |
| `tengu_bg_spare_enable` | gate | on |  |  |  |
| `tengu_bg_worker_ctty` | gate | on |  |  |  |
| `tengu_binary_mango` | gate | on | Adds extra ripgrep `--glob` patterns when listing files with `--no-config` + `--no-ignore` + `--hidden`. | Only triggers when `rgArgs` includes `--no-config` and both `noIgnore` and `hidden` are set. | medium |
| `tengu_binary_parasol` | gate | off | Sets a preferred mode (instead of leaving it unset) and enables a helper integration guarded by `isEnabled`. |  | medium |
| `tengu_binary_reef` | gate | on |  |  |  |
| `tengu_birch_kettle` | gate | off |  |  |  |
| `tengu_birch_lantern` | config | "off" |  |  |  |
| `tengu_bracken_sluice` | gate | off |  |  |  |
| `tengu_bramble_lintel` | config |  |  |  |  |
| `tengu_brass_plover` | gate | on |  |  |  |
| `tengu_brass_sled` | gate | off |  |  |  |
| `tengu_breezy_acorn` | gate | on |  |  |  |
| `tengu_breezy_blanket` | gate | on |  |  |  |
| `tengu_breezy_crescent` | gate | on |  |  |  |
| `tengu_breezy_cupcake` | gate | off |  |  |  |
| `tengu_breezy_diffie` | gate | on |  |  |  |
| `tengu_breezy_fairy` | gate | off |  |  |  |
| `tengu_breezy_garden` | gate | on |  |  |  |
| `tengu_breezy_haven` | gate | on |  |  |  |
| `tengu_breezy_wind` | gate | off | Loads the “Admin settings” MCP server entry (fetched from /v1/code/mcp/meta) in the session. | Only applies when remote sessions are allowed, not HIPAA, not in CLAUDE_CODE_REMOTE mode, and org policy allows the server. | high |
| `tengu_breezy_wolf` | config | "" |  |  |  |
| `tengu_brick_follow` | gate | off |  |  |  |
| `tengu_bridge_apply_server_session_config` | gate | on |  |  |  |
| `tengu_bridge_auth_revive` | gate | on |  |  |  |
| `tengu_bridge_child_auto_mode` | gate | on |  |  |  |
| `tengu_bridge_child_auto_over_settings` | gate | on |  |  |  |
| `tengu_bridge_child_file_upload` | gate | on |  |  |  |
| `tengu_bridge_child_machine_settings` | gate | on |  |  |  |
| `tengu_bridge_child_tool_diff` | gate | on |  |  |  |
| `tengu_bridge_host_declined_end` | gate | on |  |  |  |
| `tengu_bridge_host_profile` | config | "off" |  |  |  |
| `tengu_bridge_inbox_pointer_boundary` | gate | on |  |  |  |
| `tengu_bridge_initialize_commands` | gate | off |  |  |  |
| `tengu_bridge_leave_silent_pool_off` | gate | off |  |  |  |
| `tengu_bridge_min_version` | config |  | Blocks Remote Control when Claude Code is below a configured minimum version. |  | high |
| `tengu_bridge_owner_check_attribution` | gate | on |  |  |  |
| `tengu_bridge_owner_pinned_end` | gate | on |  |  |  |
| `tengu_bridge_partial_messages` | gate | off |  |  |  |
| `tengu_bridge_placeholder_sweep` | gate | on |  |  |  |
| `tengu_bridge_poll_interval_config` | config |  | Sets Tengu bridge poll interval (0 disables) plus session reclaim and keepalive timings. | Config is schema-validated; invalid values fall back to defaults. | medium |
| `tengu_bridge_rc_child_artifact` | gate | on |  |  |  |
| `tengu_bridge_rc_child_auto_compact` | gate | on |  |  |  |
| `tengu_bridge_rc_child_idle_exit_ms` | config |  |  |  |  |
| `tengu_bridge_rc_child_restart_resume` | gate | on |  |  |  |
| `tengu_bridge_rc_projects_hint` | gate | on |  |  |  |
| `tengu_bridge_recovery_patience` | gate | on |  |  |  |
| `tengu_bridge_repl_v2_config` | config |  |  |  |  |
| `tengu_bridge_repl_v2_cse_shim_enabled` | gate | on |  |  |  |
| `tengu_bridge_requires_action_details` | gate | on |  |  |  |
| `tengu_bridge_resume_respects_local_owner` | gate | on |  |  |  |
| `tengu_bridge_selfheal_heartbeats` | gate | on |  |  |  |
| `tengu_bridge_signed_out_neutral` | gate | on |  |  |  |
| `tengu_bridge_subagent_frames` | gate | on |  |  |  |
| `tengu_bridge_subagent_text` | gate | off |  |  |  |
| `tengu_bridge_unarchive_on_resume` | gate | on |  |  |  |
| `tengu_bright_kettle` | config |  |  |  |  |
| `tengu_bright_wall` | gate | on |  |  |  |
| `tengu_brindle_otter` | gate | off |  |  |  |
| `tengu_brisk_parcel` | gate | off | Adds an input JSON schema for the file-sending tool and changes its prompt template. |  | medium |
| `tengu_bubbly_gadget` | gate | off |  |  |  |
| `tengu_bubbly_harbor` | gate | on |  |  |  |
| `tengu_bubbly_meteor` | gate | on |  |  |  |
| `tengu_byte_stream_idle_timeout_ms` | config |  |  |  |  |
| `tengu_c4e_slash_upsell` | gate | off |  |  |  |
| `tengu_calm_canyon` | config | 0 | Sets the CCR client's `thinkingRowParkMs` value (milliseconds). | Applied during CCR client initialization and whenever flags are refreshed. | high |
| `tengu_calm_fern` | gate | off | Enables session_owner_* classification; value "no_copy" makes it return *_marked variants. | Only applies when an accountUuid is present. | medium |
| `tengu_calm_jellyfish` | gate | on |  |  |  |
| `tengu_calm_noodle` | gate | on |  |  |  |
| `tengu_calm_osprey` | gate | on |  |  |  |
| `tengu_calm_riddle` | gate | on |  |  |  |
| `tengu_calm_seal` | config |  |  |  |  |
| `tengu_calm_waffle` | gate | off |  |  |  |
| `tengu_calm_whale` | gate | on |  |  |  |
| `tengu_canary` | config |  |  |  |  |
| `tengu_candid_heron` | gate | on |  |  |  |
| `tengu_ccr_bridge` | gate |  | Enables the Tengu CCR bridge for Claude Code, with an optional minimum bridge version check. | Only gate checks and a min-version config are visible; what the bridge does beyond enabling is not shown. | medium |
| `tengu_ccr_bundle_max_bytes` | config |  |  |  |  |
| `tengu_ccr_bundle_seed_enabled` | gate |  | Enables seeding a CCR bundle for remote sessions when repo/env gate is set | Also influenced by CCR_FORCE_BUNDLE and CCR_ENABLE_BUNDLE env vars and various git/GitHub checks. | high |
| `tengu_ccr_classifier_keepalive_enabled` | gate | off |  |  |  |
| `tengu_ccr_drop_unwatched_stream_events` | gate | off |  |  |  |
| `tengu_ccr_exclude_dynamic_restore_killswitch` | gate | off |  |  |  |
| `tengu_ccr_external_event_record` | gate | off |  |  |  |
| `tengu_ccr_handoff_metadata` | gate | off |  |  |  |
| `tengu_ccr_hook_keepalive_enabled` | gate | off |  |  |  |
| `tengu_ccr_idle_heartbeat` | gate | off |  |  |  |
| `tengu_ccr_no_subscriber_flush_ms` | config | 0 |  |  |  |
| `tengu_ccr_no_subscriber_hold_ms` | config | 0 |  |  |  |
| `tengu_ccr_orphan_restore_wake` | gate | on |  |  |  |
| `tengu_ccr_orphan_restore_wake_shells` | gate | on |  |  |  |
| `tengu_ccr_reactivation_beat` | gate | off |  |  |  |
| `tengu_ccr_reconnect_beat` | gate | off |  |  |  |
| `tengu_ccr_restate_open_block` | gate | off |  |  |  |
| `tengu_ccr_skip_redundant_heartbeat` | gate | off |  |  |  |
| `tengu_ccr_sse_keepalive_max_interval_s` | config | 0 |  |  |  |
| `tengu_ccr_sse_long_poll_fallback` | gate | on |  |  |  |
| `tengu_ccr_stream_event_flush_ms` | config |  |  |  |  |
| `tengu_ccr_stream_first_flush_ms` | config | 0 |  |  |  |
| `tengu_ccr_subagent_skip_on_delta` | gate | off |  |  |  |
| `tengu_ccr_upload_hold_marker` | gate | off |  |  |  |
| `tengu_ccr_upload_trim` | config |  |  |  |  |
| `tengu_ccr_v2_bridge_create_cli` | gate | off |  |  |  |
| `tengu_ccr_v2_send_events_cli` | gate | on |  |  |  |
| `tengu_ccr_v2_session_crud_cli` | gate | off |  |  |  |
| `tengu_cedar_lantern` | gate | on |  |  |  |
| `tengu_cedar_lattice` | gate | off |  |  |  |
| `tengu_cedar_plume` | gate | off |  |  |  |
| `tengu_cheeky_gizmo` | gate | on | Filters MCP template completion values to drop entries containing hidden characters. | Only affects MCP template completion results; it logs when values are left out for "hidden characters". | high |
| `tengu_cheerful_crescent` | gate | on |  |  |  |
| `tengu_cheerful_horizon` | gate | off |  |  |  |
| `tengu_cheerful_lighthouse` | config |  |  |  |  |
| `tengu_cheerful_orbit` | gate | off |  |  |  |
| `tengu_cheerful_puzzle` | gate | on | Refuses to enable Computer use if its dialog doesn’t include a “Turn on” control. |  | high |
| `tengu_chomp_inflection` | gate | off |  |  |  |
| `tengu_chomp_sable` | gate | off |  |  |  |
| `tengu_chomp_thaw` | gate | off |  |  |  |
| `tengu_chrome_auto_enable` | gate | off | Auto-enable Claude-in-Chrome native host integration via MCP stdio config. | Based on nearby native-host/MCP strings; exact behavior inferred. | medium |
| `tengu_chrome_install_upsell` | gate | off |  |  |  |
| `tengu_chrome_tab_group_close` | gate | on |  |  |  |
| `tengu_cicada_nap_ms` | config | 0 |  |  |  |
| `tengu_cinder_plover` | config | "" |  |  |  |
| `tengu_classifier_disabled_surfaces` | config | "" |  |  |  |
| `tengu_classifier_summary_kill` | gate | off |  |  |  |
| `tengu_classifier_summary_llm_emit` | gate | off |  |  |  |
| `tengu_clever_fern` | gate | off |  |  |  |
| `tengu_clever_hippo` | gate | off |  |  |  |
| `tengu_clever_nebula` | gate | on |  |  |  |
| `tengu_clever_orbit` | gate | off |  |  |  |
| `tengu_clever_pillow` | gate | on |  |  |  |
| `tengu_cloud_delete_unused` | gate | off |  |  |  |
| `tengu_cloud_session_shell` | gate | off |  |  |  |
| `tengu_cobalt_harbor` | gate | off |  |  |  |
| `tengu_cobalt_harbor_notice` | gate | on |  |  |  |
| `tengu_cobalt_plinth` | config |  |  |  |  |
| `tengu_cobalt_plinth_alder` | gate | off |  |  |  |
| `tengu_cobalt_plinth_campion` | gate | off |  |  |  |
| `tengu_cobalt_plinth_damson` | gate | off |  |  |  |
| `tengu_cobalt_plinth_dataviz` | gate | off |  |  |  |
| `tengu_cobalt_plinth_fennel` | gate | off |  |  |  |
| `tengu_cobalt_plinth_fern` | gate | on |  |  |  |
| `tengu_cobalt_plinth_mallow` | gate | off |  |  |  |
| `tengu_cobalt_plinth_moss` | gate | on |  |  |  |
| `tengu_cobalt_plinth_sainfoin` | gate | off |  |  |  |
| `tengu_cobalt_plinth_samphire` | gate | off |  |  |  |
| `tengu_cobalt_plinth_sedge` | gate | off |  |  |  |
| `tengu_cobalt_plinth_sill` | config |  |  |  |  |
| `tengu_cobalt_plinth_sorb` | gate | off |  |  |  |
| `tengu_cobalt_plinth_sorrel` | gate | on |  |  |  |
| `tengu_cobalt_plinth_tansy` | gate | off |  |  |  |
| `tengu_cobalt_plinth_thrift` | gate | off |  |  |  |
| `tengu_cobalt_plinth_whin` | gate | off |  |  |  |
| `tengu_cobalt_plinth_willow` | gate | off |  |  |  |
| `tengu_cobalt_plinth_yew` | gate | off |  |  |  |
| `tengu_cobalt_ridge` | gate | off |  |  |  |
| `tengu_cobalt_thicket` | gate | on |  |  |  |
| `tengu_cobalt_wren` | gate | off |  |  |  |
| `tengu_compact_cache_prefix` | gate | on | Enable cache-sharing path for conversation compaction summaries using prefixed cache keys | Exact cache prefix behavior not shown; inferred from logs and naming. | high |
| `tengu_compiled_sprout` | gate | on |  |  |  |
| `tengu_composed_quail` | gate | on |  |  |  |
| `tengu_compressed_marshmallow` | gate | off |  |  |  |
| `tengu_compressed_river` | gate | on |  |  |  |
| `tengu_concurrent_lake` | gate | off |  |  |  |
| `tengu_concurrent_moonbeam` | gate | off |  |  |  |
| `tengu_concurrent_shore` | gate | on |  |  |  |
| `tengu_context_usage_bulk_counts` | gate | off |  |  |  |
| `tengu_copper_hinge_wren` | gate | off |  |  |  |
| `tengu_copper_kestrel` | gate | on |  |  |  |
| `tengu_copper_lantern` | gate | off |  |  |  |
| `tengu_copper_thistle` | gate | off |  |  |  |
| `tengu_coral_anchor` | gate | on |  |  |  |
| `tengu_cosmic_cookie` | gate | off |  |  |  |
| `tengu_cosmic_nautilus` | gate | on |  |  |  |
| `tengu_cosmic_shore` | gate | on |  |  |  |
| `tengu_cowork_auto_mode_include_allowed_write_mcp` | config |  |  |  |  |
| `tengu_cowork_chrome_automode_default` | gate | off |  |  |  |
| `tengu_cozy_babbage` | gate | on |  |  |  |
| `tengu_cozy_dusk` | config |  |  |  |  |
| `tengu_cozy_eagle` | gate | on |  |  |  |
| `tengu_cozy_fern` | gate | off |  |  |  |
| `tengu_cozy_glade` | gate | on |  |  |  |
| `tengu_cozy_kite` | gate | off |  |  |  |
| `tengu_cozy_sparkle` | gate | off |  |  |  |
| `tengu_cozy_storm` | gate | off |  |  |  |
| `tengu_crimson_vector` | gate | off |  |  |  |
| `tengu_crispy_flame` | gate | off |  |  |  |
| `tengu_crispy_glade` | config | 0 |  |  |  |
| `tengu_crispy_turtle` | gate | on |  |  |  |
| `tengu_cryptic_sprout` | gate | off |  |  |  |
| `tengu_crystalline_phoenix` | gate | on |  |  |  |
| `tengu_cuddly_cascade` | gate | off | Send bridge results for dropped prompts (aborted_streaming, droppedPrompt:true) and set tellsDropped. | Only runs when a bridge host exists and the engine isn't active or externally loading. | high |
| `tengu_cuddly_reef` | gate | off |  |  |  |
| `tengu_cuddly_swing` | gate | on |  |  |  |
| `tengu_cuddly_willow` | gate | on |  |  |  |
| `tengu_curious_iverson` | gate | on | During "prompt_draft_activity", runs an extra background operation with a 12s timeout. | Skipped when CLAUDE_PROJECT_UUID is set; only runs for request subtype "prompt_draft_activity" and only if other internal checks pass. | medium |
| `tengu_curious_river` | config |  |  |  |  |
| `tengu_curious_rivest` | config |  |  |  |  |
| `tengu_curious_tower` | gate | off |  |  |  |
| `tengu_curious_tower_stateless_models` | config | "" |  |  |  |
| `tengu_curious_valley` | gate | on | Allows the auto-restart eligibility check to run (otherwise it reports the reason "switched_off"). | Restart is also blocked if a prompt/input is present, --add-dir differs, remote session, in a worktree, or already restarted. | medium |
| `tengu_curried_sparrow` | gate | off |  |  |  |
| `tengu_daemon_refuse_stale_upgrade` | gate | on |  |  |  |
| `tengu_daemon_upgrade_defer_busy` | gate | on |  |  |  |
| `tengu_dapper_acorn` | gate | off |  |  |  |
| `tengu_dapper_brooks` | gate | off |  |  |  |
| `tengu_dapper_cupcake` | gate | on |  |  |  |
| `tengu_dapper_dawn` | gate | off |  |  |  |
| `tengu_dapper_fog` | gate | on | In unvouched folders, skip module loading on plugin remove and skip extra handling for non-PreToolUse hooks. | Only applies in unvouched/untrusted folders; module-loading change only when event === "remove". | medium |
| `tengu_dapper_fountain` | gate | on |  |  |  |
| `tengu_dapper_platypus` | gate | off |  |  |  |
| `tengu_dazzling_garden` | gate | on |  |  |  |
| `tengu_dazzling_glacier` | gate | off | Increments denialTracking.sessionDenials when denialTracking.totalDenials increases. | sessionDenials is cleared if totalDenials drops below the previous value (e.g., after a reset). | high |
| `tengu_dazzling_squirrel` | gate | off |  |  |  |
| `tengu_declarative_hippo` | gate | on |  |  |  |
| `tengu_deep_feather` | gate | on |  |  |  |
| `tengu_deep_lemur` | gate | on |  |  |  |
| `tengu_deep_pillow` | gate | off | Includes MCP uiMeta tool structuredContent in tool_use_result (otherwise sets structuredContentOmitted). | Only for MCP tools that provide mcpInfo.uiMeta; structuredContent is only kept when under a JSON size limit. | medium |
| `tengu_deep_plum` | gate | on |  |  |  |
| `tengu_defer_cap_ms` | config |  |  |  |  |
| `tengu_deferred_stub_tool` | gate | on |  |  |  |
| `tengu_delegated_giraffe` | gate | off | In remote_projects sessions, enables idle plugins/skills refresh and cancels early context build. | Only when CLAUDE_CODE_ENTRYPOINT==="remote_projects" and PJ(); plugin sync path is skipped if CLAUDE_CODE_SYNC_PLUGIN_INSTALL is set. | medium |
| `tengu_delightful_hamster` | gate | off |  |  |  |
| `tengu_desktop_card_message_approval` | gate | on |  |  |  |
| `tengu_desktop_upsell` | config |  | Enables a startup dialog upsell for a desktop app on macOS or Windows x64. | Gate appears limited to darwin/win32 x64 and checks an enable_startup_dialog setting. | medium |
| `tengu_destructive_command_warning` | gate | off |  |  |  |
| `tengu_disable_live_host_context` | gate | off |  |  |  |
| `tengu_disable_streaming_to_non_streaming_fallback` | gate | off |  |  |  |
| `tengu_distant_bell` | gate | off |  |  |  |
| `tengu_distributed_adleman` | gate | on |  |  |  |
| `tengu_distributed_hammock` | gate | off | When on, Claude Code enables `promptStartsATry` for its `project_read` folder integration. | Only takes effect when the folder integration is allowed/enabled (the same condition used for `allowed:`). | medium |
| `tengu_dreamy_flute` | gate | off |  |  |  |
| `tengu_dreamy_frost` | gate | off |  |  |  |
| `tengu_dreamy_reef` | gate | on |  |  |  |
| `tengu_dreamy_sunbeam` | gate | on |  |  |  |
| `tengu_dreamy_sundae` | gate | on |  |  |  |
| `tengu_drift_lantern` | gate | off |  |  |  |
| `tengu_drifting_dream` | gate | off |  |  |  |
| `tengu_dynamic_duckling` | gate | off | Allows `staysOpen` to be enabled for eligible loop requests. | Only applies on loop requests (isLoopRequest true), when not under hook and a query_source check passes (plus an internal condition). | medium |
| `tengu_eager_eagle` | gate | on |  |  |  |
| `tengu_eager_fiddle` | gate | off |  |  |  |
| `tengu_eager_hare` | gate | off |  |  |  |
| `tengu_eager_kazoo` | gate | off |  |  |  |
| `tengu_eager_lake` | gate | off | Enables keepCutToolCall so certain tool calls can trigger the "keep_cut_post" handling. | Only applies when running as "firstParty" and the needed internal config entry exists. | medium |
| `tengu_eager_pillow` | gate | on |  |  |  |
| `tengu_eager_quilt` | gate | off |  |  |  |
| `tengu_eager_rain` | gate | on |  |  |  |
| `tengu_eager_reef` | gate | off |  |  |  |
| `tengu_eager_tiger` | gate | on | Enables the code path that triggers a computer-use "relaunch" instead of refusing a "computeruse_restart". | Only applies when there’s no agentId and the session input/stash are empty (plus other restart eligibility checks). | high |
| `tengu_elegant_breeze` | gate | on | When ANTHROPIC_BASE_URL points to a non‑Anthropic host, it turns off Message Threads for this session and warns that each request sends the full conversation. | Only applies when tetherLiveGate is enabled and CLAUDE_CODE_TETHER_LIVE is not true. | high |
| `tengu_elegant_forest` | gate | off |  |  |  |
| `tengu_elegant_meadow` | gate | on |  |  |  |
| `tengu_elegant_mist` | config | "off" |  |  |  |
| `tengu_elegant_pancake` | config |  |  |  |  |
| `tengu_elegant_puppy` | gate | off |  |  |  |
| `tengu_elegant_whale` | gate | off |  |  |  |
| `tengu_ember_latch` | gate | off |  |  |  |
| `tengu_encapsulated_pebble` | gate | on |  |  |  |
| `tengu_encapsulated_sphinx` | gate | off |  |  |  |
| `tengu_enchanted_leaf` | config | 0 |  |  |  |
| `tengu_enumerated_snowflake` | gate | off |  |  |  |
| `tengu_ethereal_curry` | gate | on |  |  |  |
| `tengu_ethereal_mist` | gate | on |  |  |  |
| `tengu_ethereal_snail` | gate | on | When on, Computer Use MCP remembers if the terminal was frontmost and brings it back after the turn. | If Claude can't detect the frontmost app, it logs a warning and won’t restore the terminal. | medium |
| `tengu_event_loop_stall` | gate | off |  |  |  |
| `tengu_eventual_flute` | gate | off | Preconnects to the Anthropic API after ~4 minutes of rest and emits api_reconnect_after_rest. | Only runs for firstParty (not gateway) and when no proxy/ANTHROPIC_UNIX_SOCKET/CLAUDE_CODE_CLIENT_CERT/KEY env vars are set. | high |
| `tengu_eventual_tome` | gate | on | When on, MCP tools marked mcpInfo.hiddenFromModel=true are filtered out of the model’s tool list. | Only affects tools that have mcpInfo; other tools aren’t touched by this flag. | high |
| `tengu_expressive_quail` | gate | off |  |  |  |
| `tengu_expressive_whistle` | gate | off |  |  |  |
| `tengu_fancy_creek` | gate | off | When on, adds an “easel_chart_offer” note telling Claude to call mcp__easel__chart to show metrics charts. |  | medium |
| `tengu_fancy_wand_copy` | config |  |  |  |  |
| `tengu_federated_flask` | gate | off |  |  |  |
| `tengu_federated_petal` | gate | on |  |  |  |
| `tengu_feedback_survey_config` | config |  | Settings for displaying a feedback survey and recording appeared/responded outcomes (good/bad). | Context shows error handling and fallback IDs like "unknown" when config/session data is missing. | medium |
| `tengu_fern_plover` | config |  |  |  |  |
| `tengu_fgts` | config |  |  |  |  |
| `tengu_fizzy_adleman` | gate | off |  |  |  |
| `tengu_fizzy_grove` | gate | off |  |  |  |
| `tengu_fizzy_panda` | gate | off |  |  |  |
| `tengu_fizzy_treasure` | gate | on |  |  |  |
| `tengu_fleet_past_sessions` | gate | off |  |  |  |
| `tengu_flickering_lagoon` | gate | off |  |  |  |
| `tengu_flickering_nest` | gate | off |  |  |  |
| `tengu_flint_harbor_prompt` | config |  |  |  |  |
| `tengu_floating_flame` | gate | on | Looks for review Markdown (findReviewMd) and injects reviewMdSection into the code review prompt. | Only runs when not in isSkillPreload, Re is null, and the detected repo URL matches the current target. | medium |
| `tengu_floating_steele` | config | 0 |  |  |  |
| `tengu_floating_valley` | gate | off |  |  |  |
| `tengu_floating_waffle` | gate | off |  |  |  |
| `tengu_floofy_dragonfly` | gate | off | Enables MCP tool discovery, returning com.anthropic/tool-search (and sometimes com.anthropic/code-mode). | Overridden by the CLAUDE_CODE_MCP_TOOL_DISCOVERY environment variable. | medium |
| `tengu_fluffy_wren` | gate | off |  |  |  |
| `tengu_fluttering_planet` | gate | off | Uses alternate “Claude in Chrome” tool responses during the “switched_off_not_linked”/enable-link flow. | Only affects output from the “Claude in Chrome” enable-stub tool (and its link-waiting helper). | medium |
| `tengu_foamy_newell` | gate | off | Send recent result rows (event_id, seq) in internal metadata as "rows". | Rows metadata is suppressed when the code’s "hipaa" check blocks sending metadata. | high |
| `tengu_foamy_pond` | gate | off |  |  |  |
| `tengu_foamy_treehouse` | gate | off |  |  |  |
| `tengu_framed_osprey` | gate | off |  |  |  |
| `tengu_fresh_heron` | config |  |  |  |  |
| `tengu_functional_island` | gate | off |  |  |  |
| `tengu_fuzzy_oasis` | gate | off |  |  |  |
| `tengu_fuzzy_pond` | gate | off |  |  |  |
| `tengu_fuzzy_teapot` | gate | off |  |  |  |
| `tengu_gb_refresh_interval_minutes` | config |  |  |  |  |
| `tengu_generic_papert` | config |  |  |  |  |
| `tengu_generic_yao` | gate | on |  |  |  |
| `tengu_gentle_brooks` | gate | on |  |  |  |
| `tengu_gentle_hummingbird` | gate | on |  |  |  |
| `tengu_gentle_ocean` | gate | off |  |  |  |
| `tengu_gentle_orchard` | gate | on |  |  |  |
| `tengu_gentle_sphinx` | gate | on |  |  |  |
| `tengu_giggly_dragonfly` | gate | on |  |  |  |
| `tengu_gleaming_fair_reuse` | gate | off |  |  |  |
| `tengu_gleaming_spring` | gate | off |  |  |  |
| `tengu_gleaming_whistle` | gate | off |  |  |  |
| `tengu_glimmering_glade` | gate | on |  |  |  |
| `tengu_glistening_mountain` | gate | off |  |  |  |
| `tengu_glistening_snowglobe` | gate | off |  |  |  |
| `tengu_glittery_mitten` | gate | on |  |  |  |
| `tengu_glowing_lark` | config |  |  |  |  |
| `tengu_glowing_pancake` | gate | off |  |  |  |
| `tengu_glowing_wilkes` | gate | off | On Linux/Windows, enables Watchman-based file watching during bash tool runs ('.watchman-cookie-claude-edit-diff-'). | Only applies on linux or windows. | medium |
| `tengu_golden_bird` | gate | off |  |  |  |
| `tengu_golden_thunder` | gate | off |  |  |  |
| `tengu_golden_wirth` | gate | off |  |  |  |
| `tengu_goofy_moonbeam` | gate | off |  |  |  |
| `tengu_gorse_fathom` | gate | off |  |  |  |
| `tengu_gorse_pylon` | gate | off |  |  |  |
| `tengu_gorse_sill` | gate | off |  |  |  |
| `tengu_graceful_cake` | gate | on |  |  |  |
| `tengu_graceful_pudding` | gate | on |  |  |  |
| `tengu_gravel_chorus` | gate | on |  |  |  |
| `tengu_greedy_crane` | gate | on |  |  |  |
| `tengu_greedy_kitten` | gate | on | When on, Claude Code reads the macOS keyboard layout to translate key presses for [computer-use]. | Only applies on macOS; runs /usr/bin/osascript (2s timeout) and falls back if the layout can't be read. | high |
| `tengu_groovy_dongarra` | config |  |  |  |  |
| `tengu_groovy_eclipse` | gate | off |  |  |  |
| `tengu_gypsum_kite` | gate | off |  |  |  |
| `tengu_happy_ocean` | gate | off |  |  |  |
| `tengu_happy_tarjan` | gate | off | When on, Claude Code includes a `subagentFrameWholeResult` object (minus `gitDiff`) in subagent frames. | Only included when `originalFile` is non-null and under a byte-size limit; otherwise `subagentFrameWholeResult` is omitted. | high |
| `tengu_harbor` | gate | off | Gate controlling onboarding/opt-in flows and channel access including Claude AI OAuth token checks | Also influences UI dialogs (Onboarding, Trust, AutoMode opt-in) and a channel allowlist; not all behavior is fully visible. | medium |
| `tengu_harbor_kite` | gate | on |  |  |  |
| `tengu_harbor_kite_limits` | config |  |  |  |  |
| `tengu_harbor_kite_mode_emit` | gate | on |  |  |  |
| `tengu_harbor_kite_pacing_off` | gate | off |  |  |  |
| `tengu_harbor_kite_win` | gate | on |  |  |  |
| `tengu_harbor_ledger` | config |  |  |  |  |
| `tengu_harbor_moth` | gate | off |  |  |  |
| `tengu_harbor_permissions` | gate | off |  |  |  |
| `tengu_harbor_willow` | gate | on |  |  |  |
| `tengu_harmonic_truffle` | gate | off |  |  |  |
| `tengu_harp_pedal` | gate | on |  |  |  |
| `tengu_hashed_lagoon` | config | 0 |  |  |  |
| `tengu_hawthorn_steeple` | gate | off |  |  |  |
| `tengu_haze_glass` | gate | off |  |  |  |
| `tengu_hazel_lantern` | config | 0 |  |  |  |
| `tengu_hazel_osprey` | gate | off |  |  |  |
| `tengu_hazel_osprey_floor` | config |  |  |  |  |
| `tengu_hazy_boole` | gate | off |  |  |  |
| `tengu_hazy_cosmos` | gate | on |  |  |  |
| `tengu_hazy_horizon` | gate | off |  |  |  |
| `tengu_hazy_noodle` | config | 0 |  |  |  |
| `tengu_hazy_nova` | gate | off |  |  |  |
| `tengu_hazy_origami` | gate | on |  |  |  |
| `tengu_hazy_possum` | gate | on |  |  |  |
| `tengu_hazy_prism` | gate | off |  |  |  |
| `tengu_hazy_treehouse` | gate | on | When on, Claude Code attempts to generate a session title (telemetry: "tengu_session_title_generated"). | If the message is very long and "tengu_lucky_brooks" is on, the input may be capped before requesting a title. | high |
| `tengu_hearth_member_relay_rows_enabled` | gate | off |  |  |  |
| `tengu_hearth_resolved_rows` | config |  |  |  |  |
| `tengu_heron_brook` | config | "" |  |  |  |
| `tengu_hidden_frog` | gate | on |  |  |  |
| `tengu_hidden_rain` | gate | off |  |  |  |
| `tengu_hidden_volcano` | config |  |  |  |  |
| `tengu_hipaa_history_retention_prune` | gate | on |  |  |  |
| `tengu_hover_rest` | gate | off |  |  |  |
| `tengu_humble_emerson` | gate | on |  |  |  |
| `tengu_humble_gosling` | config |  | Sets the web-fetch “silence” period (ms) used by the fetch transport timing/telemetry. | Overridden by CLAUDE_CODE_WEBFETCH_SILENCE_MS; non-positive/non-finite values become 0 and positive values are clamped to internal bounds. | medium |
| `tengu_humble_leaf` | gate | off | Selects all positive-priority items first and may return a nonzero cutTo when packing by cost. | Also enables the 0.02/0.01 “no usage history” score paths that otherwise require tengu_stateless_lagoon or tengu_harmonic_truffle. | medium |
| `tengu_humble_petal` | gate | on |  |  |  |
| `tengu_humble_wand` | gate | on |  |  |  |
| `tengu_humble_zephyr` | gate | off |  |  |  |
| `tengu_humming_locket` | gate | on |  |  |  |
| `tengu_humming_map` | gate | off |  |  |  |
| `tengu_humming_mountain` | gate | off |  |  |  |
| `tengu_humming_star` | gate | on |  |  |  |
| `tengu_humming_tiger` | config |  |  |  |  |
| `tengu_humming_waterfall` | gate | off |  |  |  |
| `tengu_hushed_kestrel` | gate | on |  |  |  |
| `tengu_hushed_lantern` | gate | on |  |  |  |
| `tengu_hushed_lark` | config |  |  |  |  |
| `tengu_hushed_lark_text` | config |  |  |  |  |
| `tengu_hushed_ledger` | gate | on |  |  |  |
| `tengu_hushed_plover` | gate | on |  |  |  |
| `tengu_ide_rc_auto_enable` | gate | off |  |  |  |
| `tengu_idempotent_wolf` | gate | on |  |  |  |
| `tengu_idle_amber_finch` | gate | off |  |  |  |
| `tengu_immutable_tide` | config | 0 |  |  |  |
| `tengu_import` | gate | off |  |  |  |
| `tengu_indexed_corbato` | gate | off |  |  |  |
| `tengu_indexed_nautilus` | gate | off |  |  |  |
| `tengu_indexed_pearl` | config |  |  |  |  |
| `tengu_indexed_salamander` | gate | off |  |  |  |
| `tengu_inked_lantern` | gate | off |  |  |  |
| `tengu_iridescent_boot` | gate | on |  |  |  |
| `tengu_iridescent_quail` | gate | off |  |  |  |
| `tengu_iterative_aurora` | gate | off |  |  |  |
| `tengu_iterative_cosmos` | gate | on |  |  |  |
| `tengu_iterative_dusk` | gate | off | Shows a Sonnet 4.6 Dec 17 removal notice and later auto-writes userSettings.model="sonnet" for Sonnet 4.6 users. | Migration runs only around/after Dec 17, and is skipped if ANTHROPIC_DEFAULT_SONNET_MODEL or policySettings.model is set. | medium |
| `tengu_iterative_falcon` | gate | on |  |  |  |
| `tengu_iterative_haven` | gate | off |  |  |  |
| `tengu_iterative_lightning` | gate | off |  |  |  |
| `tengu_jade_anvil_4` | gate | off |  |  |  |
| `tengu_jade_compass` | gate | on |  |  |  |
| `tengu_jaunty_charm` | config |  |  |  |  |
| `tengu_jaunty_deer` | gate | on |  |  |  |
| `tengu_jaunty_ember` | gate | off |  |  |  |
| `tengu_jazzy_corbato` | gate | on |  |  |  |
| `tengu_jazzy_puddle` | gate | on |  |  |  |
| `tengu_jazzy_wren` | gate | on |  |  |  |
| `tengu_jiggly_flamingo` | gate | off | Allows full @mention file content if it fits remaining token budget (threshold − held − claimed). | Only affects the “full file” path after a token-limit error; otherwise the usual size check applies. | medium |
| `tengu_jiggly_mochi` | gate | off |  |  |  |
| `tengu_jolly_bee` | config | 0 |  |  |  |
| `tengu_jolly_journal` | gate | off | Runs the 'jolly journal' background flow on 'start'/'settled' and tags whether a prompt is near. | Only proceeds when Jte() is "firstParty" and policySettings.env passes the env-variable check. | medium |
| `tengu_jolly_sprout` | gate | off | Attempts to restore/rejoin a "bridge" remote session after "session_not_active" or "superseded_by_worker" errors. | Only applies when the session is "active" with `environment_kind==="bridge"` (and checks `connection_status!=="connected"`). | medium |
| `tengu_joyful_willow` | gate | off |  |  |  |
| `tengu_juniper_bassoon` | gate | off |  |  |  |
| `tengu_juniper_relay` | gate | off |  |  |  |
| `tengu_juniper_relay_config` | config |  |  |  |  |
| `tengu_juniper_sundial` | config |  |  |  |  |
| `tengu_kairos_brief` | gate | off | Enables a “brief” user message/tool (markdown) when entitled or CLAUDE_CODE_BRIEF is set. | Gated by an entitlement check plus another condition (By()\|\|kZ()). | medium |
| `tengu_kairos_brief_config` | config |  |  |  |  |
| `tengu_kairos_brief_stop_hook_text` | config | "" |  |  |  |
| `tengu_kairos_cron` | gate | on | Enables session-only cron tools to schedule prompts to run later or on a recurring schedule. | Disabled when CLAUDE_CODE_DISABLE_CRON is set. | high |
| `tengu_kairos_cron_config` | config |  | Configures cron scheduling jitter/recurrence limits for a background job runner. | Only schema and accessor names are visible; the specific jobs affected aren’t shown. | medium |
| `tengu_kairos_cron_durable` | gate | on | Controls whether scheduled prompts are persisted to .claude/scheduled_tasks.json (durable vs session-only). | Set durable: true to write to disk; otherwise schedules are session-only. | high |
| `tengu_kairos_input_needed_push` | gate | off |  |  |  |
| `tengu_kairos_loop_keepalive` | gate | off |  |  |  |
| `tengu_kairos_loop_persistent` | gate | off |  |  |  |
| `tengu_kairos_push_notifications` | gate | off | Enables the PushNotification tool to notify users in-terminal and, with Remote Control, on mobile. | Also checks an agent setting (agentPushNotifEnabled) before allowing mobile push. | high |
| `tengu_kairos_ready_nudge` | config |  |  |  |  |
| `tengu_keen_garden` | gate | on |  |  |  |
| `tengu_keen_lantern` | gate | on |  |  |  |
| `tengu_keen_sloth` | gate | on |  |  |  |
| `tengu_keen_umbrella` | gate | off |  |  |  |
| `tengu_keen_willow` | gate | off | Makes bashEditDiff remember a “give up” for 1 day, skipping diffs in later sessions for that path. | Does nothing when sandboxing is enabled (Le.isSandboxingEnabled()). | high |
| `tengu_kestrel_moor` | gate | on |  |  |  |
| `tengu_keybinding_customization_release` | gate | on | Controls rollout of keybinding customization functionality | Only a simple boolean gate; behavior beyond name is unclear. | medium |
| `tengu_kind_barto` | gate | on |  |  |  |
| `tengu_kind_lampson` | gate | off |  |  |  |
| `tengu_kind_puzzle` | gate | off |  |  |  |
| `tengu_lantern_hinge` | gate | off |  |  |  |
| `tengu_lantern_prism` | gate | off |  |  |  |
| `tengu_lantern_sconce` | gate | off |  |  |  |
| `tengu_lantern_sconce_copy` | config |  |  |  |  |
| `tengu_lantern_snuffer` | gate | off |  |  |  |
| `tengu_lantern_spool` | gate | off |  |  |  |
| `tengu_lazy_dove` | gate | off |  |  |  |
| `tengu_lazy_ladybug` | gate | on |  |  |  |
| `tengu_lazy_spindle` | gate | off |  |  |  |
| `tengu_left_arrow_carries_queued` | gate | on |  |  |  |
| `tengu_level_dunlin` | gate | on |  |  |  |
| `tengu_level_wren` | gate | on |  |  |  |
| `tengu_lexical_cupcake` | config |  |  |  |  |
| `tengu_lexical_glade` | gate | off |  |  |  |
| `tengu_linear_brook` | gate | on |  |  |  |
| `tengu_linear_catmull` | gate | off | When on, tool output for "modelOfAppTool" is converted and size-capped (1MB), emitting "mcp_app_server_content" events on skip. | Only applies when the tool name is "modelOfAppTool" and the response has an array "content"; skips if structuredContent is present. | medium |
| `tengu_linear_fog` | config | "off" |  |  |  |
| `tengu_linear_owl` | gate | off |  |  |  |
| `tengu_linear_quail` | config | 0 |  |  |  |
| `tengu_linen_orbit` | gate | off |  |  |  |
| `tengu_linked_clover` | gate | on |  |  |  |
| `tengu_linked_shore` | config |  |  |  |  |
| `tengu_lively_crown` | config | "off" |  |  |  |
| `tengu_lively_waffle` | gate | on |  |  |  |
| `tengu_loggia_denkbild` | gate | off |  |  |  |
| `tengu_logical_pillow` | gate | off |  |  |  |
| `tengu_lonely_heron` | gate | on | When input is closed while waiting, Claude Code will probe the host (extra host-check logic runs). | Also requires the background-wait ceiling to be > 0 (from CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS or its default). | medium |
| `tengu_lovely_locket` | gate | off |  |  |  |
| `tengu_lucid_anchor` | config |  |  |  |  |
| `tengu_lucid_bittern` | gate | off |  |  |  |
| `tengu_lucky_brooks` | gate | off |  |  |  |
| `tengu_lucky_dusk` | gate | off |  |  |  |
| `tengu_lucky_forest` | gate | off | Stops the SessionStart hook checker from returning "flag_off" in "short" mode (when tengu_zippy_pine is on). | Only affects the e==="short" path; if tengu_zippy_pine is off it still reports "flag_off". | medium |
| `tengu_lucky_lemur` | gate | off |  |  |  |
| `tengu_lucky_quill` | gate | on |  |  |  |
| `tengu_lucky_tarjan` | gate | on |  |  |  |
| `tengu_luminous_codd` | gate | off |  |  |  |
| `tengu_luminous_locket` | config |  |  |  |  |
| `tengu_luminous_seal` | gate | on |  |  |  |
| `tengu_luminous_truffle` | gate | off |  |  |  |
| `tengu_magical_clock` | config |  |  |  |  |
| `tengu_magical_dewdrop` | gate | on |  |  |  |
| `tengu_magical_pixel` | gate | off |  |  |  |
| `tengu_malort_pedway` | config |  | Enables a “Chicago” UI feature (with coordinateMode) only for max/pro tiers. | Flag name is opaque; behavior inferred from exported getters and hotkey usage nearby. | medium |
| `tengu_maple_pier` | gate | on |  |  |  |
| `tengu_maple_rung` | gate | off |  |  |  |
| `tengu_maple_sundial` | gate | off |  |  |  |
| `tengu_marbled_teal` | gate | off |  |  |  |
| `tengu_max_version_config` | config |  | Minimum-version config used to block applying an update when the target version is too old. | Config also exposes optional `external` and `external_message` fields, likely for update messaging. | medium |
| `tengu_mcp_auto_background` | gate | on |  |  |  |
| `tengu_mcp_claudeai_eligibility_gate` | gate | off |  |  |  |
| `tengu_mcp_connect_suspend_redial` | gate | on |  |  |  |
| `tengu_mcp_connect_timeout_retry` | gate | on |  |  |  |
| `tengu_mcp_directory_visibility` | config |  |  |  |  |
| `tengu_mcp_discover_projection_prior` | config | "off" |  |  |  |
| `tengu_mcp_discovery_cache_enable` | config |  |  |  |  |
| `tengu_mcp_issuer_strict_echo` | gate | off |  |  |  |
| `tengu_mcp_legacy_sse_fallback` | gate | on |  |  |  |
| `tengu_mcp_legacy_url_elicitation` | gate | on |  |  |  |
| `tengu_mcp_listen_reopen_park` | gate | on |  |  |  |
| `tengu_mcp_listen_reopen_park_tuning` | config |  |  |  |  |
| `tengu_mcp_local_oauth_blocked_hosts` | config |  |  |  |  |
| `tengu_mcp_protocol_negotiation_ccr` | gate | on |  |  |  |
| `tengu_mcp_protocol_negotiation_claudeai` | gate | on |  |  |  |
| `tengu_mcp_protocol_negotiation_http` | gate | on |  |  |  |
| `tengu_mcp_protocol_negotiation_stdio` | gate | on |  |  |  |
| `tengu_mcp_proxy_needs_approval_retry` | gate | on |  |  |  |
| `tengu_mcp_server_policy_bypass_exempt` | gate | on |  |  |  |
| `tengu_mcp_signed_out_fallback` | gate | on |  |  |  |
| `tengu_mcp_singleton_unwrap` | gate | on |  |  |  |
| `tengu_mcp_startup_policy_seed` | gate | on |  |  |  |
| `tengu_mcp_stateless_skip_init` | gate | on |  |  |  |
| `tengu_mcp_step_up_auth_dialog` | gate | on |  |  |  |
| `tengu_mcp_strip_trailing_xml_tags` | gate | off |  |  |  |
| `tengu_mcp_subagent_prompt` | gate | off |  |  |  |
| `tengu_mcp_task_worker_wake` | gate | off |  |  |  |
| `tengu_mcp_url_elicitation` | gate | on |  |  |  |
| `tengu_mellow_beacon` | gate | off |  |  |  |
| `tengu_mellow_ember` | gate | off |  |  |  |
| `tengu_mellow_kestrel` | gate | off |  |  |  |
| `tengu_mellow_keyring` | gate | on |  |  |  |
| `tengu_mellow_minsky` | gate | on |  |  |  |
| `tengu_mellow_petal` | gate | on |  |  |  |
| `tengu_mellow_pulse` | gate | on |  |  |  |
| `tengu_mellow_sunset` | gate | on |  |  |  |
| `tengu_mellow_thistle` | gate | off |  |  |  |
| `tengu_melodic_ember` | gate | on |  |  |  |
| `tengu_melodic_flute` | gate | off |  |  |  |
| `tengu_melodic_honey` | gate | on |  |  |  |
| `tengu_melodic_mitten` | gate | on |  |  |  |
| `tengu_melodic_octopus` | gate | on |  |  |  |
| `tengu_melodic_pudding` | gate | off |  |  |  |
| `tengu_melodic_squid` | gate | on |  |  |  |
| `tengu_melodic_wolf` | gate | on |  |  |  |
| `tengu_mem_push_delete_mode` | config | "corroborate" |  |  |  |
| `tengu_memoized_newt` | gate | on |  |  |  |
| `tengu_memoized_owl` | gate | off |  |  |  |
| `tengu_memory_bulk_inflate` | gate | on |  |  |  |
| `tengu_memory_store_resync_interval_minutes` | config |  |  |  |  |
| `tengu_memory_stream_list` | gate | on |  |  |  |
| `tengu_mended_kite` | gate | off |  |  |  |
| `tengu_mermaid_mod` | config |  |  |  |  |
| `tengu_merry_castle` | gate | on |  |  |  |
| `tengu_merry_crescent` | gate | on | Adds a prompt note explaining $HOME/mnt/ and /sessions/<name>/mnt/ paths vs connectedFolders on the computer. | Only included when the linked-computer toolset is present; emits the subagent_linked_computer_note log/event. | high |
| `tengu_merry_kite` | config | 1 |  |  |  |
| `tengu_merry_lake` | gate | off |  |  |  |
| `tengu_merry_sprout` | gate | off | Enables sending internal metadata "made_files" (file list or "whole") to the host via internal-metadata reporting APIs. | Only runs when there are tracked files or "whole" is set, and only if the host exposes notifyInternalMetadataChanged or reportInternalMetadata. | high |
| `tengu_merry_umbrella` | gate | off |  |  |  |
| `tengu_mighty_hippo` | gate | on |  |  |  |
| `tengu_mighty_thimble` | gate | on |  |  |  |
| `tengu_mint_lanes` | gate | off |  |  |  |
| `tengu_misty_anchor` | gate | off |  |  |  |
| `tengu_misty_pumpkin` | gate | off | When on, it saves and restores session rule denial_counts (consecutive/total) via internal metadata. | Only runs when keepsSessionRules is true and onInternalMetadataChanged exists; skipped if countsLeftOnRecord is true. | medium |
| `tengu_misty_sunbeam` | gate | off |  |  |  |
| `tengu_misty_twilight` | gate | on |  |  |  |
| `tengu_modular_cake` | gate | on | When on, adds matching entries from `skillsClosedToRepositories` to the set of skills closed to repositories. | Only entries whose stored predicate returns true are added. | medium |
| `tengu_modular_gizmo` | gate | off |  |  |  |
| `tengu_modular_marble` | gate | off |  |  |  |
| `tengu_modular_mochi` | gate | off |  |  |  |
| `tengu_modular_pearl` | gate | off |  |  |  |
| `tengu_modular_sketch` | gate | off |  |  |  |
| `tengu_moonlit_lagoon` | gate | on |  |  |  |
| `tengu_moonlit_mountain` | gate | off |  |  |  |
| `tengu_moonlit_panda` | gate | off |  |  |  |
| `tengu_moonlit_peacock` | gate | off |  |  |  |
| `tengu_moonlit_toucan` | gate | off |  |  |  |
| `tengu_moss_anchor` | gate | off |  |  |  |
| `tengu_mossy_anvil` | gate | on |  |  |  |
| `tengu_mossy_crown` | gate | on |  |  |  |
| `tengu_mossy_dijkstra` | gate | on |  |  |  |
| `tengu_mossy_ember` | gate | on |  |  |  |
| `tengu_mossy_ferry` | gate | off |  |  |  |
| `tengu_mossy_finch` | gate | on |  |  |  |
| `tengu_mossy_gray` | gate | off |  |  |  |
| `tengu_mossy_lathe` | gate | on |  |  |  |
| `tengu_mossy_sky` | gate | off |  |  |  |
| `tengu_mossy_sundial` | gate | on |  |  |  |
| `tengu_mossy_wirth` | gate | off |  |  |  |
| `tengu_moth_copse` | gate | off |  |  |  |
| `tengu_mutable_flask` | gate | off |  |  |  |
| `tengu_mutable_phoenix_killswitch` | gate | off |  |  |  |
| `tengu_nankeen_kestrel` | gate | off |  |  |  |
| `tengu_native_cursor` | gate | off |  |  |  |
| `tengu_neapolitan` | gate | off |  |  |  |
| `tengu_nested_acorn` | config | 0 |  |  |  |
| `tengu_nifty_canyon` | gate | on |  |  |  |
| `tengu_nifty_fog` | gate | off | Shows a softer warning that “Cloud sessions and other computers may be missing” and suggests listing again before turning on Remote Control. | Only happens when allow_remote_control is enabled and the “Cloud sessions and other computers” listing message path is used. | high |
| `tengu_nifty_harbor` | gate | on |  |  |  |
| `tengu_nifty_lobster` | gate | off |  |  |  |
| `tengu_nifty_quasar` | config |  |  |  |  |
| `tengu_nimble_wren` | gate | on |  |  |  |
| `tengu_noble_mountain` | gate | on |  |  |  |
| `tengu_noble_piglet` | config |  |  |  |  |
| `tengu_noble_snowflake` | config |  |  |  |  |
| `tengu_noble_spring` | gate | off |  |  |  |
| `tengu_noble_turtle` | gate | on | Adds an "auto_mode_unchecked" tag to stored tool-denial records from the auto-mode classifier. | Only when a denial object is present and the classifier decision isn’t "monitorBlocked". | high |
| `tengu_noble_wozniak` | gate | on |  |  |  |
| `tengu_non_deferrable_builtins` | config |  |  |  |  |
| `tengu_observer_agents_enabled` | gate | on |  |  |  |
| `tengu_observer_subagent_fanout` | gate | on |  |  |  |
| `tengu_ochre_bittern` | gate | off |  |  |  |
| `tengu_ochre_dunlin` | gate | off |  |  |  |
| `tengu_ochre_gannet` | gate | on |  |  |  |
| `tengu_ochre_gantry` | config |  |  |  |  |
| `tengu_ochre_plover` | gate | off |  |  |  |
| `tengu_on_branch_default_guard_observe` | gate |  |  |  |  |
| `tengu_onyx_plover` | config |  |  |  |  |
| `tengu_onyx_sluice` | gate | on |  |  |  |
| `tengu_optimized_puzzle` | gate | on |  |  |  |
| `tengu_optimized_tome` | gate | on |  |  |  |
| `tengu_osier_pylon_trace` | gate | off |  |  |  |
| `tengu_pale_kestrel` | gate | on |  |  |  |
| `tengu_paper_halyard` | gate | off |  |  |  |
| `tengu_parallel_llama` | gate | on |  |  |  |
| `tengu_parsed_spindle` | gate | off |  |  |  |
| `tengu_parsed_willow` | gate | on |  |  |  |
| `tengu_partitioned_brook` | gate | off |  |  |  |
| `tengu_partitioned_finch` | gate | on |  |  |  |
| `tengu_passport_quail` | gate | off |  |  |  |
| `tengu_patient_drawbridge` | gate | off |  |  |  |
| `tengu_patient_finch` | gate | on |  |  |  |
| `tengu_patient_tide` | config | 0 |  |  |  |
| `tengu_peaceful_leaf` | gate | off |  |  |  |
| `tengu_peaceful_valiant` | gate | off |  |  |  |
| `tengu_peaceful_wren` | gate | off | When on, Claude Code runs an “original” lookup for image/audio/video file references and logs “tengu_mcp_file_reference_original_search” results. | Only runs if “tengu_deep_plum” is enabled; in some remote cases it skips when no host is available. | medium |
| `tengu_pencil_farmer` | gate | off |  |  |  |
| `tengu_penguins_off` | config |  |  |  |  |
| `tengu_peppy_giraffe` | gate | off |  |  |  |
| `tengu_peppy_gosling` | config | 0 |  |  |  |
| `tengu_peppy_nest` | gate | off |  |  |  |
| `tengu_peppy_pearl` | gate | on | Enables send_task_message for tasks and tracks pending/undelivered task messages. | send_task_message is blocked when prompts are screened ("prompts_screened"). | high |
| `tengu_peppy_starfish` | gate | off |  |  |  |
| `tengu_peppy_starlight` | gate | on |  |  |  |
| `tengu_pewter_avocet` | gate | on |  |  |  |
| `tengu_pewter_brook` | gate | off |  |  |  |
| `tengu_pewter_canteen` | gate | off |  |  |  |
| `tengu_pewter_owl_model` | config | "" |  |  |  |
| `tengu_plain_kestrel` | config |  |  |  |  |
| `tengu_plain_kettle` | gate | on |  |  |  |
| `tengu_plain_locket` | gate | on |  |  |  |
| `tengu_plain_sorrel` | gate | on |  |  |  |
| `tengu_playful_hare` | gate | on |  |  |  |
| `tengu_playful_lobster` | gate | on |  |  |  |
| `tengu_playful_meadow` | gate | on | Enables alternate argument parsing for `claude plugin test` and prints "Testing the mod" during the run. | Only applies on the normal path (not `--help/-h` or `--file ...`). | medium |
| `tengu_playful_panda` | gate | on |  |  |  |
| `tengu_playful_sifakis` | gate | off | For max/pro accounts, saves the cu-desktop MCP server toggle as `computerUseChoices` “on”/“off”. | Only takes effect when toggling the cu-desktop MCP server, and when an account UUID is available to key the saved choice. | high |
| `tengu_playful_valley` | gate | on |  |  |  |
| `tengu_plugin_binary_assets` | gate | off |  |  |  |
| `tengu_plugin_command_source_refresh` | gate | on |  |  |  |
| `tengu_plugin_input_refusal` | gate | on |  |  |  |
| `tengu_plugin_official_mkt_git_fallback` | gate | on |  |  |  |
| `tengu_plum_gannet` | gate | off | When enabled, adds "routine_fire" messages (with firedAt, name, triggerId) to the query message list. | Only happens when shouldQuery is true and there is at least one fired routine (ut?.length). | high |
| `tengu_plum_vx3` | gate | off | Force web search tool call with zero thinking tokens and alternate model selection | Exact behavior outside web_search call path unknown. | high |
| `tengu_polished_mountain` | gate | off | Lets the “increase effort” shortcut reach the max effort level (instead of stopping below max). |  | medium |
| `tengu_polished_tulip` | gate | on |  |  |  |
| `tengu_prancy_pebble` | config |  |  |  |  |
| `tengu_precious_brook` | gate | off |  |  |  |
| `tengu_precious_crab` | gate | off |  |  |  |
| `tengu_precious_ember` | gate | on |  |  |  |
| `tengu_precious_koala` | config | "off" |  |  |  |
| `tengu_print_ceiling_stop_agents` | gate | on |  |  |  |
| `tengu_proactivity_selector` | gate | on |  |  |  |
| `tengu_projects_compact_thread_rule_enabled` | config |  |  |  |  |
| `tengu_projects_instructions_carry_killswitch` | gate | off | When on, Claude Code stops carrying forward existing "projects_instructions" blocks/attachments. | In both carry paths it short-circuits and returns []/null whenever this flag is true. | high |
| `tengu_projects_thread_recap` | gate | off |  |  |  |
| `tengu_projects_thread_recap_prompt` | config | "" |  |  |  |
| `tengu_projects_thread_reply_lead_killswitch` | gate | off |  |  |  |
| `tengu_prompt_cache_1h_config` | config |  |  |  |  |
| `tengu_propose_goal` | gate | off |  |  |  |
| `tengu_proud_clover` | gate | off |  |  |  |
| `tengu_proud_wren` | gate | off | Enables the “report unwanted prompt” action in PermissionPrompt (showing “reported, thanks” after reporting). | Only activates when the prompt has unwantedReportFields and you have a keybinding for action "permissionPrompt:reportUnwanted". | high |
| `tengu_ptc_enabled` | gate | on |  |  |  |
| `tengu_pure_squid` | config |  |  |  |  |
| `tengu_pure_turtle` | gate | off |  |  |  |
| `tengu_purring_aurora` | gate | off |  |  |  |
| `tengu_purring_micali` | gate | on |  |  |  |
| `tengu_quartz_pipit` | gate | on |  |  |  |
| `tengu_quartz_thimble` | gate | on |  |  |  |
| `tengu_quick_otter` | gate | off |  |  |  |
| `tengu_quiet_aurora` | gate | off |  |  |  |
| `tengu_quiet_badger` | gate | off |  |  |  |
| `tengu_quiet_elephant` | gate | on |  |  |  |
| `tengu_quiet_ember` | config |  |  |  |  |
| `tengu_quiet_heron` | config |  |  |  |  |
| `tengu_quiet_kite` | gate | on |  |  |  |
| `tengu_quiet_lantern` | gate | on |  |  |  |
| `tengu_quiet_larch` | gate | off |  |  |  |
| `tengu_quiet_larkspur` | gate | on |  |  |  |
| `tengu_quiet_pike` | gate | off |  |  |  |
| `tengu_quiet_raven` | gate | off | On remote-control failure, try to rejoin/restore the existing bridge session. | Only runs if tengu_jolly_sprout is on, the session is not outboundOnly, and the failure matches hkr(wn). | medium |
| `tengu_quiet_turnstile` | gate | on |  |  |  |
| `tengu_quill_marten` | gate | off |  |  |  |
| `tengu_quirky_goblet` | gate | off |  |  |  |
| `tengu_quirky_seahorse` | gate | off |  |  |  |
| `tengu_quirky_shore` | config | "off" |  |  |  |
| `tengu_quirky_teacup` | gate | on |  |  |  |
| `tengu_quirky_volcano` | config | 0 |  |  |  |
| `tengu_quizzical_giraffe` | gate | off |  |  |  |
| `tengu_quizzical_lampson` | gate | off |  |  |  |
| `tengu_quizzical_mango` | gate | on |  |  |  |
| `tengu_quizzical_thimble` | gate | on |  |  |  |
| `tengu_radiant_fern` | config |  |  |  |  |
| `tengu_radiant_heron` | gate | off |  |  |  |
| `tengu_radiant_lemur` | config |  |  |  |  |
| `tengu_radiant_teapot` | gate | on |  |  |  |
| `tengu_rc_long_turn_nudge` | config |  |  |  |  |
| `tengu_rc_permission_nudge` | config |  |  |  |  |
| `tengu_reactive_compact_remote` | config |  |  |  |  |
| `tengu_reactive_heron` | gate | off |  |  |  |
| `tengu_reactive_quilt` | gate | off |  |  |  |
| `tengu_record_created_pr_to_ccr` | gate | off |  |  |  |
| `tengu_recursive_ember` | gate | off |  |  |  |
| `tengu_reflective_goblet` | gate | off |  |  |  |
| `tengu_reflective_lemon` | gate | on | When enabled, Claude Code notifies the VS Code client with a "file_written" message after writing a file. | Only happens when a VS Code client is present/connected. | high |
| `tengu_reflective_thimble` | gate | on | Keeps compaction from being skipped with reason "failure_breaker_open" after too many failures. | Only affects the path when consecutiveFailures hits the threshold and DISABLE_COMPACT is not set. | medium |
| `tengu_reflective_turtle` | gate | off | Skips compaction during max_output_tokens/truncated_response recovery if the last assistant reply ends with text. | Only applies when g is "max_output_tokens_recovery" or "truncated_response_recovery"; it returns false if QN(y,h) is false or T is true. | medium |
| `tengu_reflective_wren` | gate | on |  |  |  |
| `tengu_remote_auto_mode_include_destructive_mcp` | gate | off |  |  |  |
| `tengu_remote_backend` | gate | off | Permits starting a remote session without an initial description for the CLI remote command. | Only seen gating the missing-description error path. | high |
| `tengu_rename_full_session_fork` | gate | off |  |  |  |
| `tengu_repl_mcp_error_throw` | gate | on |  |  |  |
| `tengu_repl_mcp_undeclared_args_refuse` | gate | on |  |  |  |
| `tengu_repl_unwritable_args_refuse` | gate | on |  |  |  |
| `tengu_replicated_pearl` | gate | off | Adds `opensMcpApp: true` to `mcpMeta` for MCP tool calls when the server says it opens an MCP app. | Only when `mcpInfo.opensMcpApp` is true and `agentId` is unset. | medium |
| `tengu_resilient_reddy` | gate | off | Runs "bash_edit_diff" as a deferred "late_bash_edit_diff" linked to a toolUseId instead of inline. | Only when an outsideResultReader is present and has no "late_bash_edit_diff", and when not sandboxed or in "remote_control_on". | medium |
| `tengu_resilient_waffle` | gate | on |  |  |  |
| `tengu_resume_cache_warm_config` | config |  |  |  |  |
| `tengu_rippling_map` | gate | on |  |  |  |
| `tengu_rippling_orbit` | gate | off |  |  |  |
| `tengu_rippling_sketch` | gate | on |  |  |  |
| `tengu_robust_pine` | gate | off |  |  |  |
| `tengu_rosy_cloud` | gate | off | Sets textEarlyUploadsMs to [150] (instead of []) for the CCR/bridge client config. | Only applies when outboundOnly is false (dt is not set). | high |
| `tengu_rosy_crab` | gate | on |  |  |  |
| `tengu_rosy_donut` | gate | on |  |  |  |
| `tengu_rosy_finch` | gate | off |  |  |  |
| `tengu_rosy_flute` | gate | on |  |  |  |
| `tengu_rosy_llama` | gate | off |  |  |  |
| `tengu_rosy_quail` | gate | off |  |  |  |
| `tengu_rosy_rocket` | gate | on |  |  |  |
| `tengu_rustling_crescent` | gate | on |  |  |  |
| `tengu_rustling_gizmo` | config | 0 |  |  |  |
| `tengu_rustling_orbit` | gate | off |  |  |  |
| `tengu_rustling_rainbow` | gate | off | Enables the "access" command to view the verification programs your account is in. | Only available for "claude-ai". | high |
| `tengu_rustling_star` | gate | off |  |  |  |
| `tengu_rustling_sunset` | gate | on |  |  |  |
| `tengu_sable_orrery` | gate | on |  |  |  |
| `tengu_saffron_ferry` | gate | on |  |  |  |
| `tengu_saffron_ladder` | gate | off |  |  |  |
| `tengu_saffron_lattice` | config |  |  |  |  |
| `tengu_saffron_picker_dim` | gate | off |  |  |  |
| `tengu_saffron_wren` | gate | on |  |  |  |
| `tengu_sage_compass2` | config |  |  |  |  |
| `tengu_satchel_banjo` | gate | off |  |  |  |
| `tengu_scalable_meteor` | gate | off |  |  |  |
| `tengu_scratch` | gate | off | Enables writing a session-memory scratchpad with a summary.md file under a per-user Claude folder. |  | high |
| `tengu_sdk_mcp_manifests` | gate | on |  |  |  |
| `tengu_sedge_lantern_config` | config |  |  |  |  |
| `tengu_send_file` | gate | off |  |  |  |
| `tengu_send_user_file` | gate | on |  |  |  |
| `tengu_sepia_cormorant` | config |  |  |  |  |
| `tengu_sepia_moth` | gate | off |  |  |  |
| `tengu_sequential_puffin` | gate | on |  |  |  |
| `tengu_serene_hammock` | gate | off | Adds {login, sessionId} to model requests using a stored session-owner login. | Only included for model calls when there is no agentId (it passes u8i() as an extra request field). | high |
| `tengu_serene_hare` | gate | on |  |  |  |
| `tengu_serene_rain` | gate | off |  |  |  |
| `tengu_serene_teacup` | gate | on |  |  |  |
| `tengu_serene_teapot` | gate | on |  |  |  |
| `tengu_serialized_wren` | gate | off | When enabled, it forces document_recipe to be treated as off (logs tengu_quiet_tiller: off) even if allowed. | Only matters when a document recipe exists; without one it already returns "off". | high |
| `tengu_session_name_uniqueness` | gate | on |  |  |  |
| `tengu_session_stable_address` | gate | off |  |  |  |
| `tengu_sharded_beacon` | gate | on |  |  |  |
| `tengu_sharded_moonbeam` | gate | on |  |  |  |
| `tengu_sharded_snowflake` | gate | off |  |  |  |
| `tengu_shimmering_avalanche` | gate | off |  |  |  |
| `tengu_shimmering_clock` | gate | on |  |  |  |
| `tengu_shimmering_firefly` | gate | off |  |  |  |
| `tengu_shimmying_stardust` | gate | off |  |  |  |
| `tengu_shining_fractals` | gate | off |  |  |  |
| `tengu_shiny_stardust` | gate | off |  |  |  |
| `tengu_silent_harbor` | gate | off |  |  |  |
| `tengu_silent_heron` | config | 0 |  |  |  |
| `tengu_silk_hinge` | gate | off |  |  |  |
| `tengu_silly_hamster` | gate | on |  |  |  |
| `tengu_silly_waterfall` | gate | off |  |  |  |
| `tengu_skills_dashboard_enabled` | gate | off |  |  |  |
| `tengu_slate_bittern` | gate | on |  |  |  |
| `tengu_slate_finch` | gate | off |  |  |  |
| `tengu_slate_harbor_experiment` | gate | off |  |  |  |
| `tengu_slate_lantern` | gate | on |  |  |  |
| `tengu_slate_lantern_ember` | gate | on |  |  |  |
| `tengu_slate_marten` | gate | off |  |  |  |
| `tengu_slate_thimble` | gate | off |  |  |  |
| `tengu_sleepy_rabbit` | gate | off |  |  |  |
| `tengu_sleepy_ripple` | gate | on |  |  |  |
| `tengu_sleepy_shore` | config |  |  |  |  |
| `tengu_sleepy_snowflake` | config | "all" |  |  |  |
| `tengu_smooth_lark` | gate | on |  |  |  |
| `tengu_smooth_peach` | gate | on |  |  |  |
| `tengu_snappy_hammock` | gate | on | In "ldr" runs, normalizes generated profile pins to use "profile:unnamed:" instead of the real profile name. | Only applies in "ldr" runs, and only for profile pins (e.g. ones starting "profile::" or in ANTHROPIC_BASE_URL mismatch cases). | medium |
| `tengu_snappy_parasol` | gate | off |  |  |  |
| `tengu_snappy_pelican` | gate | off |  |  |  |
| `tengu_snappy_plum` | gate | off |  |  |  |
| `tengu_snappy_ritchie` | gate | off | Enables the “big-bets” command (“Find the big jobs…”) when not running with CLAUDE_CODE_REMOTE. | The command is only enabled if CLAUDE_CODE_REMOTE is not set. | high |
| `tengu_snazzy_graham` | gate | on |  |  |  |
| `tengu_snazzy_hare` | gate | off |  |  |  |
| `tengu_snazzy_hopper` | gate | off |  |  |  |
| `tengu_snug_balloon` | gate | off |  |  |  |
| `tengu_snug_catmull` | gate | on |  |  |  |
| `tengu_snug_cocoa` | gate | off |  |  |  |
| `tengu_snug_crystal` | gate | off |  |  |  |
| `tengu_snug_nautilus` | config |  |  |  |  |
| `tengu_snug_orbit` | config |  |  |  |  |
| `tengu_snug_reef` | config | 0 |  |  |  |
| `tengu_snuggly_crescent` | gate | on | When enabled, directory selection runs an "untrusted" path check that can return `{path, repository}`. | Still returns nothing when `SANDBOXED` is true or `bot_protected_tengu_slate_orchard` is off. | medium |
| `tengu_snuggly_gizmo` | gate | off | Skips emitting a remote_session_change when there’s no prior session and no attribution commit/PR. | Only happens on the code path where there is no existing remote session state and Rt().attribution has no commit/pr. | medium |
| `tengu_snuggly_meadow` | gate | off | Shows a “This session belongs to another account” warning when sessionOwnerHold() is active. | Only shown when sessionOwnerHold() returns true; also enables an "ANTHROPIC_PROFILE" check for whether a session is outside. | high |
| `tengu_snuggly_snail` | gate | off |  |  |  |
| `tengu_sociable_wren` | gate | on |  |  |  |
| `tengu_soft_clock` | gate | off | Allows thread.type="create" to use the threadCreateSecondMarker behavior without also needing tengu_wobbly_orbit. | Still blocked if threadCreateSecondMarkerRefused is true (e.g., after a server rejection). | medium |
| `tengu_soft_spark` | config |  |  |  |  |
| `tengu_soft_spindle` | gate | on |  |  |  |
| `tengu_sorrel_trellis` | gate | on |  |  |  |
| `tengu_sorted_hopper` | gate | off | Splits queued meta transcript-only user messages into ~60KB chunks instead of one batch. | Only affects user messages with isMeta=true and queueTranscriptOnly=true after the last assistant message. | high |
| `tengu_sorted_otter` | gate | off |  |  |  |
| `tengu_sorted_summit` | gate | on |  |  |  |
| `tengu_sorted_zebra` | gate | off |  |  |  |
| `tengu_spare_attic` | config | 0 |  |  |  |
| `tengu_spicy_blossom` | gate | off |  |  |  |
| `tengu_splendid_locket` | config | "off" |  |  |  |
| `tengu_splendid_puzzle` | gate | off | When set to "direct" or "all", adds an extra empty entry to request params `_meta` extensions on some RPC calls. | Only applies if the RPC request has params with `_meta`/extensions; "direct" mode only runs when not behind a gateway/proxy. | medium |
| `tengu_splendid_sutton` | gate | off |  |  |  |
| `tengu_sprightly_orbit` | gate | on |  |  |  |
| `tengu_sprightly_thimble` | gate | off | Sends `bridge_machine_permission_mode` telemetry and makes bridge session spawn collect `rcChild` info. | Machine-permission reporting stops if the worker token lacks a numeric `iat` or `getAccessToken()` yields no token. | medium |
| `tengu_squishy_spring` | gate | on |  |  |  |
| `tengu_staged_ladybug` | gate | on |  |  |  |
| `tengu_starry_beacon` | gate | off |  |  |  |
| `tengu_starry_breeze` | config | 0 |  |  |  |
| `tengu_starry_lark` | gate | on |  |  |  |
| `tengu_starry_squid` | gate | on |  |  |  |
| `tengu_startup_announcements` | config |  |  |  |  |
| `tengu_startup_notice` | config | "" |  |  |  |
| `tengu_stateful_petal` | gate | off |  |  |  |
| `tengu_stateless_lagoon` | gate | off |  |  |  |
| `tengu_stateless_music` | gate | on |  |  |  |
| `tengu_stateless_treasure` | gate | off |  |  |  |
| `tengu_steady_anchor` | gate | on |  |  |  |
| `tengu_steady_heron` | gate | on |  |  |  |
| `tengu_steady_kitten` | gate | on |  |  |  |
| `tengu_steady_panda` | config |  |  |  |  |
| `tengu_steady_plover` | gate | on |  |  |  |
| `tengu_steady_puppy` | gate | off |  |  |  |
| `tengu_steady_thimble` | gate | on |  |  |  |
| `tengu_stellar_drift` | gate | off |  |  |  |
| `tengu_still_heron` | gate | on |  |  |  |
| `tengu_stream_watchdog_default_on` | gate | on |  |  |  |
| `tengu_streamed_pond` | gate | off | Enables a background “local network” rules reload (sets CLAUDE_BG_RELOAD_NETWORK_RULES / logs bg_local_network_reload). | Skipped if CLAUDE_BG_TCC_DISCLAIMED is set; can be forced via CLAUDE_CODE_RELOAD_LOCAL_NETWORK_RULES. | high |
| `tengu_streamed_thimble` | gate | on |  |  |  |
| `tengu_structured_output_strict` | gate | off |  |  |  |
| `tengu_structured_snowglobe` | gate | off | When on, Claude Code tracks the current prompt turn (message UUIDs) with an `open` state that can flip open on the next "requesting" status update. | Only applies for `command.mode === "prompt"`, `command.shouldQuery !== false`, and when no member has `priority === "now"`. | medium |
| `tengu_sturdy_plover` | gate | off |  |  |  |
| `tengu_subagent_cache_evict` | gate | off |  |  |  |
| `tengu_sunny_coral` | gate | off |  |  |  |
| `tengu_sunny_mountain` | gate | off |  |  |  |
| `tengu_sunny_pearl` | gate | on | On --continue/--resume, takes the "git_status_only_resume" path and runs git status with statusOnly enabled. | Only applies when starting with --continue/--resume and the target host isArmed (plus other internal eligibility checks). | medium |
| `tengu_sunny_perlis` | gate | off |  |  |  |
| `tengu_sunny_squid` | gate | on |  |  |  |
| `tengu_sunset_penguin_opus48` | config | "2026-11-30" |  |  |  |
| `tengu_surface_failed_mcp_servers` | gate | on |  |  |  |
| `tengu_swift_bear` | gate | on |  |  |  |
| `tengu_swift_pelican` | config |  |  |  |  |
| `tengu_swift_sloth` | gate | on | When on, workflows outside the launch folder are skipped (not loaded). | Only applies when Claude Code has a “launch folder” path to compare workflow locations against. | high |
| `tengu_swift_whistle` | gate | off |  |  |  |
| `tengu_swirling_meteor` | gate | on |  |  |  |
| `tengu_swirling_pinwheel` | gate | off | When extra usage is disabled, raises the 'contextRoom.threshold' cap to longContextWindowWithoutOptIn. | Only applies when cachedExtraUsageDisabledReason isn't null and longContextWindowWithoutOptIn is larger than the normal cap. | medium |
| `tengu_swirling_squid` | gate | off |  |  |  |
| `tengu_synthetic_graham` | gate | on |  |  |  |
| `tengu_tab_read_sep` | gate | off |  |  |  |
| `tengu_teal_corbel` | gate | on |  |  |  |
| `tengu_teal_corbel_finial` | gate | on |  |  |  |
| `tengu_teal_corbel_newel` | gate | off |  |  |  |
| `tengu_teleport_github_access_precheck` | gate | on |  |  |  |
| `tengu_teleport_send_to_cloud` | gate | off |  |  |  |
| `tengu_temporal_haven` | gate | off |  |  |  |
| `tengu_temporal_kazoo` | config |  |  |  |  |
| `tengu_temporal_pine` | gate | off | Sets the Remote I/O `workerEpoch` value to `currentWorkerEpoch` instead of 0. |  | high |
| `tengu_terminal_sidebar` | gate | off |  |  |  |
| `tengu_tethered_buoy` | gate | on |  |  |  |
| `tengu_thinking_block_resumption` | gate | off |  |  |  |
| `tengu_thrifty_heron` | gate | on |  |  |  |
| `tengu_ticklish_coral` | gate | on | Propagates attachments' content_sha256 field in upload results and cross-process messages. | Only takes effect for attachments where content_sha256 is present. | high |
| `tengu_ticklish_feather` | gate | on | Marks tasks as barred when they depend on a running `monitor:` task not stopped by the user. | This only applies when a helper check passes; the code also gates it behind other (unreadable here) runtime conditions. | medium |
| `tengu_ticklish_pnueli` | gate | off |  |  |  |
| `tengu_ticklish_pretzel` | gate | on | When on, Claude Code sends a `system:session_metadata` message containing `metadata.goal`. | Only runs for non-remote transport sessions (`isRemoteTransport()` must be false). | high |
| `tengu_ticklish_whisper` | gate | off |  |  |  |
| `tengu_tidy_abacus` | gate | on |  |  |  |
| `tengu_tidy_burrow` | config |  |  |  |  |
| `tengu_tidy_cloud` | gate | on |  |  |  |
| `tengu_tidy_eclipse` | gate | on |  |  |  |
| `tengu_tidy_fern` | gate | on |  |  |  |
| `tengu_tidy_lake` | gate | off |  |  |  |
| `tengu_tidy_lantern` | gate | on |  |  |  |
| `tengu_tidy_rocket` | gate | on |  |  |  |
| `tengu_tidy_sloth` | gate | on |  |  |  |
| `tengu_tidy_starfish` | gate | off |  |  |  |
| `tengu_tidy_swing` | gate | off |  |  |  |
| `tengu_tidy_thimble` | gate | off |  |  |  |
| `tengu_tidy_widget` | gate | on |  |  |  |
| `tengu_tingly_flute` | config | "" |  |  |  |
| `tengu_toasty_cupcake` | gate | off | Always include the usual ui.render ui_invalidate payload and compute stale panes via staleBy(instance). | Only applies when the remote UI is running (isRemoteTransport() and z()); the staleBy path is used only when an instance id is provided. | medium |
| `tengu_toasty_giraffe` | gate | off |  |  |  |
| `tengu_toasty_phoenix` | gate | off |  |  |  |
| `tengu_toasty_robin` | gate | on |  |  |  |
| `tengu_toasty_teacup` | config | 0 | Lets non-'outputs' files pass; 1 allows them, >1 also limits by r and uses 'mark'. | Only applies when the path is treated as outside the outputs dirs; some /.../claude-science-work/... paths may bypass via tengu_whimsical_marble. | medium |
| `tengu_tool_detach` | gate | on |  |  |  |
| `tengu_tool_pear` | gate | off | Enables additional tool-definition handling for strict tools, including extra processing for supported models. | Exact effect is obfuscated; observable uses include adding a feature to the tool context list and gating a crypto hash path. | medium |
| `tengu_tool_search_unsupported_models` | config |  | Provides list of model substrings that disable tool search support checks | Used to filter model names by substring match. | high |
| `tengu_trace_lantern` | gate | off |  |  |  |
| `tengu_tranquil_cloud` | gate | on |  |  |  |
| `tengu_tranquil_cocoa` | gate | off |  |  |  |
| `tengu_tranquil_diffie` | gate | on |  |  |  |
| `tengu_tranquil_gadget` | gate | off |  |  |  |
| `tengu_tranquil_locket` | config | 0 |  |  |  |
| `tengu_tranquil_panda` | gate | on | When sdkUrl is set, enables `pausesWhileLoading: true` in the `RXe(...)` session-load options. | Only takes effect when `h.sdkUrl` is present. | high |
| `tengu_tranquil_starlight` | gate | off |  |  |  |
| `tengu_trim_dunnock` | gate | off |  |  |  |
| `tengu_trim_nuthatch` | gate | on |  |  |  |
| `tengu_truncated_response_recovery` | gate | on |  |  |  |
| `tengu_truthful_wren` | gate | on |  |  |  |
| `tengu_turtle_carbon` | gate | on |  |  |  |
| `tengu_twinkling_boole` | gate | off |  |  |  |
| `tengu_twinkling_cosmos` | gate | off |  |  |  |
| `tengu_twinkling_crown` | gate | off |  |  |  |
| `tengu_twinkling_hoare` | gate | off |  |  |  |
| `tengu_twinkling_marble` | gate | off | On claude-sonnet-5/haiku-5-5/sonnet-4-6, prepends a hidden meta prompt message in some non-manual, no-tool runs. | Only applies on those model IDs, and only when there are no tool messages, mode isn’t "manual", and the checked input string is empty/whitespace. | medium |
| `tengu_twinkling_robin` | gate | on |  |  |  |
| `tengu_twinkling_thunder` | gate | off |  |  |  |
| `tengu_twinkly_brook` | gate | off | Keeps the local git verdict on flagSettings changes and enables sideBySide mode for a git check. | Only happens on settings updates where i==="flagSettings" and when CPa() is true. | medium |
| `tengu_twinkly_sundae` | gate | on |  |  |  |
| `tengu_twinkly_sunrise` | gate | on |  |  |  |
| `tengu_typed_koala` | gate | on |  |  |  |
| `tengu_typed_pebble` | config | 0 |  |  |  |
| `tengu_typed_snail` | gate | off |  |  |  |
| `tengu_ultraplan_config` | config |  |  |  |  |
| `tengu_ultraplan_prompt_identifier` | config |  |  |  |  |
| `tengu_ultraplan_timeout_seconds` | config |  |  |  |  |
| `tengu_ultrareview_post_enabled` | gate | on |  |  |  |
| `tengu_umber_petrel` | gate | off |  |  |  |
| `tengu_umber_plover` | gate | on |  |  |  |
| `tengu_umber_sluice` | gate | off |  |  |  |
| `tengu_umber_stile` | gate | off |  |  |  |
| `tengu_unhurried_ferryman` | gate | on | Lets /steward lift a watch’s limits from a message typed in the app (after change checks). | Doesn’t apply if shipping is disabled via CLAUDE_CODE_DISABLE_SHIP or CLAUDE_CODE_DISABLE_DESKTOP_SHIP. | medium |
| `tengu_valiant_crayon` | gate | off |  |  |  |
| `tengu_valiant_pelican` | gate | on | Checks the Git worktree registry to verify ownership when operating under a repo lock (non-Windows). | Only runs when the lock is inForce, not for submodules, and not on Windows. | medium |
| `tengu_valiant_rain` | gate | off |  |  |  |
| `tengu_valiant_scone` | gate | off | When on, the `bash_edit_diff` flow may mark some file history updates as `diffSkipped` (no diff captured). |  | medium |
| `tengu_valiant_teapot` | gate | off |  |  |  |
| `tengu_vast_jellyfish` | gate | off |  |  |  |
| `tengu_vast_sunset` | gate | on |  |  |  |
| `tengu_vast_tulip` | gate | off |  |  |  |
| `tengu_vectorized_lake` | gate | off | Uses previously kept “computer uploads” (non-"paths" kind) when present, instead of ignoring them. | Only applies if the session already has stored upload state and its kind isn’t "paths"; upload reporting also requires an extra .isEnabled() check. | medium |
| `tengu_vectorized_mitten` | gate | off |  |  |  |
| `tengu_vellum_anchor` | gate | off |  |  |  |
| `tengu_velvet_cairn` | gate | on |  |  |  |
| `tengu_velvet_chipmunk` | gate | off |  |  |  |
| `tengu_velvet_crab` | config |  |  |  |  |
| `tengu_velvet_heron` | gate | on |  |  |  |
| `tengu_velvet_ibis` | config |  |  |  |  |
| `tengu_velvet_panda` | gate | on |  |  |  |
| `tengu_velvet_tide` | gate | off |  |  |  |
| `tengu_velvety_aurora` | gate | on |  |  |  |
| `tengu_velvety_duckling` | gate | off |  |  |  |
| `tengu_velvety_kay` | gate | off |  |  |  |
| `tengu_velvety_mango` | gate | on |  |  |  |
| `tengu_velvety_melody` | gate | off | Wait for the "ccr" cowork_memory_context request to answer and report outcome/waitedMs. | Only runs when Vn()==="ccr", on("ccr") is false, no agentId, and there is existing held cowork_memory_context content. | medium |
| `tengu_velvety_robin` | gate | off |  |  |  |
| `tengu_velvety_sprout` | gate | off |  |  |  |
| `tengu_velvety_wren` | config | "" | Adds “on <value>” to the “This run takes about an hour…” message in the Cloud run prompt. | Only appears when the config value is non-empty. | high |
| `tengu_verified_vs_assumed` | gate | off |  |  |  |
| `tengu_version_config` | config |  | Fetches a minimum required Claude Code version and shows an update-required message. | Minimum version appears server-configured via the config fetch. | high |
| `tengu_violin_adjuster` | gate | off |  |  |  |
| `tengu_violin_amati` | gate | off |  |  |  |
| `tengu_violin_arching` | gate | off |  |  |  |
| `tengu_violin_bridge` | config |  | Defines which plugin names are enabled by listing them in `tengu_violin_bridge.plugins`. | Value must be an object with a `plugins` array; each plugin is enabled only if its name is in that list. | medium |
| `tengu_violin_corner` | gate | off |  |  |  |
| `tengu_violin_courier` | config |  | Configures a list of MCP plugin sources treated as using the "copy_to_chat" tool. | Takes effect only if set as {"plugins":["source1", ...]} (array of strings). | medium |
| `tengu_violin_endpin` | gate | off |  |  |  |
| `tengu_violin_eye` | gate | off |  |  |  |
| `tengu_violin_ferrule` | gate | off |  |  |  |
| `tengu_violin_fhole` | gate | off |  |  |  |
| `tengu_violin_finetuner` | gate | off |  |  |  |
| `tengu_violin_frog` | gate | on |  |  |  |
| `tengu_violin_hair` | gate | off |  |  |  |
| `tengu_violin_lapping` | gate | off |  |  |  |
| `tengu_violin_neck` | gate | off |  |  |  |
| `tengu_violin_nut` | gate | off |  |  |  |
| `tengu_violin_overstand` | gate | off |  |  |  |
| `tengu_violin_pernambuco` | gate | off |  |  |  |
| `tengu_violin_pochette` | gate | off |  |  |  |
| `tengu_violin_rib` | gate | off |  |  |  |
| `tengu_violin_rosin` | gate | off |  |  |  |
| `tengu_violin_scroll` | gate | off |  |  |  |
| `tengu_violin_sordino` | config |  |  |  |  |
| `tengu_violin_spruce` | config |  |  |  |  |
| `tengu_violin_strad` | gate | off |  |  |  |
| `tengu_violin_table` | gate | off |  |  |  |
| `tengu_violin_tailgut` | gate | off |  |  |  |
| `tengu_violin_tip` | gate | off |  |  |  |
| `tengu_violin_varnish` | gate | off |  |  |  |
| `tengu_violin_waist` | gate | off |  |  |  |
| `tengu_violin_winding` | gate | off |  |  |  |
| `tengu_violin_wood` | gate | off |  |  |  |
| `tengu_virtual_knuth` | config |  |  |  |  |
| `tengu_virtual_pancake` | config |  |  |  |  |
| `tengu_virtual_parasol` | config |  |  |  |  |
| `tengu_virtual_quiche` | gate | off |  |  |  |
| `tengu_virtual_toast` | gate | off |  |  |  |
| `tengu_virtual_tulip` | gate | off |  |  |  |
| `tengu_vivid_crown` | gate | off |  |  |  |
| `tengu_vivid_treehouse` | config | 0 |  |  |  |
| `tengu_vscode_card_message_approval` | gate | on |  |  |  |
| `tengu_vscode_code_colors` | gate | on |  |  |  |
| `tengu_vscode_inline_pastes` | gate | on |  |  |  |
| `tengu_vscode_math_rendering` | gate | on |  |  |  |
| `tengu_vscode_python_beside_start` | gate | on |  |  |  |
| `tengu_vscode_restore_breaker` | gate | on |  |  |  |
| `tengu_vscode_resume_precheck` | gate | on |  |  |  |
| `tengu_vscode_start_second_try` | gate | on |  |  |  |
| `tengu_vscode_stored_startup_config` | gate | on |  |  |  |
| `tengu_walnut_tiller` | gate | on |  |  |  |
| `tengu_warm_crescent` | gate | off |  |  |  |
| `tengu_warm_kernighan` | gate | on | Warms the "bash_edit_diff_ahead" repo check (SWt) up to ~2s ahead so it can be reused later. | Only runs when a repo root is known and sandboxing is disabled; otherwise it skips the warm-up. | medium |
| `tengu_watchdog_skip_nonstreaming_fallback` | gate | off |  |  |  |
| `tengu_webfetch_deadline_ms` | config |  |  |  |  |
| `tengu_whimsical_marble` | gate | on | Allows paths under claude-science-work or /home/claude/results (excluding .cache) to count as inside outputs. | Only applies if the resolved real path matches the built-in regex for those directories. | high |
| `tengu_wiggly_crystal` | gate | off |  |  |  |
| `tengu_wiggly_fog` | gate | off |  |  |  |
| `tengu_wiggly_gray` | gate | off |  |  |  |
| `tengu_wiggly_lemur` | gate | off |  |  |  |
| `tengu_wiggly_locket` | gate | off |  |  |  |
| `tengu_wiggly_zephyr` | gate | on |  |  |  |
| `tengu_wild_balloon` | gate | off | Adds the `desktop` tool/command as available in the `console` (not just `claude-ai`). | Only when running in `console` and `--desktop` is supported on the platform (macOS/Windows x64). | high |
| `tengu_wild_crayon` | gate | off |  |  |  |
| `tengu_wild_forest` | gate | off |  |  |  |
| `tengu_wild_gosling` | gate | off |  |  |  |
| `tengu_wild_tome` | gate | off |  |  |  |
| `tengu_wise_kite` | gate | off |  |  |  |
| `tengu_wise_newt` | config |  |  |  |  |
| `tengu_wise_salamander` | config | 0 |  |  |  |
| `tengu_witty_hearth` | gate | on |  |  |  |
| `tengu_wobbly_orbit` | gate | off | When enabled (and hh is true), Claude Code may attempt an "api_thread_create_second_marker" on thread create. | Only used if "tengu_soft_clock" is off; also requires Ei(), not wW(), and no prior "server_rejected" for the second marker. | medium |
| `tengu_wobbly_pinwheel` | gate | on |  |  |  |
| `tengu_wobbly_sundae` | gate | off |  |  |  |
| `tengu_wobbly_wall` | gate | off |  |  |  |
| `tengu_wondrous_acorn` | config |  |  |  |  |
| `tengu_wondrous_island` | gate | off |  |  |  |
| `tengu_wondrous_oasis` | gate | off |  |  |  |
| `tengu_woolly_emerson` | gate | on |  |  |  |
| `tengu_woolly_gadget` | gate | on |  |  |  |
| `tengu_woolly_kettle` | gate | off |  |  |  |
| `tengu_woolly_origami` | gate | on | Lets computer-use “save check” allow input when the window can’t be read due to accessibility errors. | Only applies when `windowDocumentReadFailed` is true and the save check’s internal “safe to continue” condition is met. | medium |
| `tengu_woolly_sundial` | gate | on | Shows a warning when part of a session can’t be saved, prompting you to run /compact. | No warning if DISABLE_COMPACT is set. | high |
| `tengu_woolly_toast` | gate | off |  |  |  |
| `tengu_woolly_umbrella` | gate | on |  |  |  |
| `tengu_worker_owner_rows_killswitch` | gate | off |  |  |  |
| `tengu_workflow_schema_lint_enforce` | gate | on |  |  |  |
| `tengu_workflows_enabled` | gate | on |  |  |  |
| `tengu_woven_ladder` | config |  |  |  |  |
| `tengu_xterm_atlas_reset` | gate | on |  |  |  |
| `tengu_zany_flask` | config | 2 |  |  |  |
| `tengu_zazzy_rose` | gate | on | When on, skips writing an extra batch at REPL teardown unless durable batches were dropped. | Even when on, it still writes that extra batch if droppedDurableBatchCount() reports >0. | medium |
| `tengu_zesty_cook` | gate | off |  |  |  |
| `tengu_zesty_horizon_wait` | gate | on |  |  |  |
| `tengu_zesty_pearl` | gate | off |  |  |  |
| `tengu_zesty_pudding` | gate | off |  |  |  |
| `tengu_zinc_harbor` | gate | off |  |  |  |
| `tengu_zippy_gosling` | config | 0 |  |  |  |
| `tengu_zippy_parasol` | gate | off | Adds a thread_routing_hint header to eligible requests, keeping them in a specific region. | Won’t apply in CLAUDE_CODE_REMOTE/CCR_SESSION_PROFILE/IS_SANDBOX, with fetchOptions.proxy, custom TLS cert/key, or when hooks are active. | medium |
| `tengu_zippy_piglet` | gate | off |  |  |  |
| `tengu_zippy_pine` | gate | off | Allows SessionStart hook attribution logic to run instead of returning the reason "flag_off". | If the mode argument is "short", it still returns "flag_off" unless "tengu_lucky_forest" is also enabled. | medium |
| `tengu_zippy_spindle` | gate | off |  |  |  |
