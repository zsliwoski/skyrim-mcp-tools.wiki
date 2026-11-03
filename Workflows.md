# Workflows

## Exploring existing content

1. Use `search_npcs` or `search_quests` to find candidate records.
2. Inspect a match with `get_npc` or `get_quest`. If a quest’s logic is unclear, use `get_quest_structure` to inspect stage transitions and compiled scripts.
3. Use `get_npc_dialogue` to find lines associated with an NPC. Generic lines are approximate and may be spoken by many NPCs.
4. Use `search_forms`, `search_cells`, `search_references`, and `get_cell_contents` to find forms and world locations to reuse.

When inspecting a mod that is not in the default load list, pass it in `plugins` in the required load order. Include both Skyrim masters and the plugin being authored when inspecting that plugin’s own references and records.

## Creating an NPC

For an NPC that needs iteration:

1. Call `describe_npc_fields` to see the accepted fields and `search_forms` to find forms such as races, classes, outfits, or factions.
2. Start a draft with `create_npc_draft`.
3. Change fields with `update_npc_draft` and optionally add dialogue with `add_npc_dialogue`.
4. Review the draft with `get_npc_draft` and resolve references with `validate_npc_draft`.
5. Write the finished NPC with `write_npc_plugin`.

For a complete specification that is ready to write, use `create_npc` instead. Draft state is in memory only. Face shape and tint can be adjusted later with `get_npc_face`, `edit_npc_face`, and `paint_npc_face`; run `package_plugin` after generating FaceGen files.

## Adding a quest

1. Make sure the NPC already exists in the target plugin. Search for relevant items, targets, containers, and cells first.
2. Choose `add_fetch_quest`, `add_kill_quest`, `add_plant_quest`, or `add_radiant_quest`, or use `add_quest` with the corresponding kind. Each builder takes a quest specification containing its stages, objectives, dialogue, and quest-specific data.
3. Use `add_quest_alias` when an existing quest needs an alias or an objective marker target. Marker references generally need to be persistent; `make_reference_persistent` can create the needed override.
4. Use `add_quest_stage_script` for stage-bound Papyrus behavior. The referenced stages must exist, and the tool compiles the generated quest fragment.
5. Inspect with `get_quest`, `get_quest_structure`, `validate_plugin`, and, for fragile quest logic, `audit_plugin`.
6. Use `quest_console_commands` to get commands for in-game testing, then `package_plugin` or `install_plugin` to test the updated files.

Quest builders snapshot an existing target plugin before changing it. `restore_snapshot` can restore an earlier file state, and `diff_plugin` can show what changed. A restored or modified plugin should be packaged or installed again before testing.

## Editing records and text

1. Inspect a record with `get_record`, or locate text with `list_texts`.
2. Use `edit_record` for typed subrecord changes, `edit_text` for a single text change, or `edit_texts` for a batch. Batch text edits validate all requested edits before writing; if an item is invalid, the batch is not written.
3. Use `list_conditions` before `edit_condition` so you can target the correct condition index.
4. For books, use `list_book_models` and `read_book` as references, then `edit_book` to set a vanilla-style model and layout.
5. Run `validate_plugin` and compare against a snapshot with `diff_plugin` if you need to review the resulting changes.

Several edit tools create a `.bak` backup or timestamped snapshot before saving. Record editing and text editing are not a substitute for validating the resulting plugin.

## Building, testing, and delivering a plugin

- **Validate:** `validate_plugin` checks plugin dependencies and record consistency, attached compiled scripts, objective alias targets, the start-game quest SEQ file, and whether a `Data` folder copy matches the output plugin.
- **Audit:** `audit_plugin` focuses on fragile quest designs, such as objective markers without targets or script properties tied to non-persistent references.
- **Package:** `package_plugin` creates a zip with the plugin, generated Papyrus scripts, related loose FaceGen files, and a regenerated SEQ file for mod-manager installation.
- **Install directly:** `install_plugin` copies the plugin, scripts, FaceGen data, and regenerated SEQ file to the configured Skyrim `Data` folder. Use `dry_run` to preview file changes.
- **Test quests:** `quest_console_commands` provides useful in-game commands; `get_quest_structure` helps trace stage and script behavior.

Re-run packaging or installation after edits so the game or mod manager receives the latest plugin and generated files.
