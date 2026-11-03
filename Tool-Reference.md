# Tool Reference

The MCP server exposes the tools below. Tool inputs are described in each tool’s MCP schema; identifiers generally accept an editor ID, display name, or hexadecimal form ID where applicable. Many tools that inspect or resolve game data accept `plugins`, a plugin list in load order.

## Search and inspect

| Tool | What it does |
|---|---|
| `search_npcs` | Find NPC records by editor ID, name, or form ID. |
| `get_npc` | Inspect an NPC’s stats, flags, references, inventory, scripts, and related quests, dialogue, and template users. |
| `get_npc_dialogue` | Find an NPC’s dialogue, including direct, alias- and scene-associated lines; optional generic voice/race/faction matches are approximate. |
| `search_quests` | Find quests by editor ID, name, or form ID. |
| `get_quest` | Inspect quest scripts, aliases, stages, objectives, scenes, topics, speakers, and related NPCs and locations. Dialogue response text can be included optionally. |
| `get_quest_structure` | Analyze a quest’s stages and transitions together with compiled Papyrus fragments, scripts, aliases, and scene logic. |
| `get_script` | Analyze a compiled `.pex` script’s inheritance, variables, properties, functions, events, calls, and dependencies; optionally include decompiled pseudo-source. |
| `search_forms` | Find forms of a requested record type, such as races, voice types, factions, spells, outfits, or quest records. |
| `search_cells` | Find interior or exterior cells by ID or name. |
| `search_references` | Find placed references of a base form, optionally narrowed by worldspace, cell, or distance. |
| `get_cell_contents` | List placed objects in a cell with their base forms and positions. |
| `get_record` | Show a record’s subrecords, with raw bytes and light decoding, to help plan an edit. |
| `read_book` | Read a book’s text and inspect its model, kind, and word count. |
| `list_book_models` | List vanilla book models and representative book metadata. |
| `list_texts` | Find inline names, dialogue, book text, and other text in a plugin’s own records. |
| `list_conditions` | Inspect a record’s condition entries, including function, operator, and parameters. |

## NPC authoring and face data

| Tool | What it does |
|---|---|
| `describe_npc_fields` | Return the fields accepted by NPC creation and draft tools. |
| `create_npc_draft` | Start an in-memory NPC draft from an existing NPC or from supplied fields. |
| `update_npc_draft` | Change or remove fields in a draft. |
| `add_npc_dialogue` | Add topic, greeting, or goodbye dialogue to a draft, including alternative response sets. |
| `get_npc_draft` | Read a draft or list the open draft IDs. |
| `validate_npc_draft` | Resolve draft references and report validation errors and warnings. |
| `write_npc_plugin` | Write a validated draft to a new plugin or add it to an existing target plugin. |
| `create_npc` | Validate and write an NPC immediately without using the multi-step draft workflow. |
| `edit_npc` | Change selected fields on an existing NPC, creating or updating a target-plugin override as needed. |
| `get_npc_face` | Read face sliders, presets, weight, race, and head parts. |
| `edit_npc_face` | Change supported face sliders or presets and regenerate FaceGen mesh data when available. |
| `paint_npc_face` | Blend a tint-mask design and color into an NPC’s FaceTint texture. |

NPC drafts are held in memory until written; they are not persisted across server restarts. See [Workflows](Workflows#creating-an-npc) for a typical sequence.

## Quests and dialogue

| Tool | What it does |
|---|---|
| `add_fetch_quest` | Add a fetch quest, including a quest item, placement, objectives, and NPC dialogue. |
| `add_kill_quest` | Add a prerequisite-gated kill quest with a target actor and optional during-quest dialogue. |
| `add_plant_quest` | Add a prerequisite-gated delivery/plant quest using a book, container, reward weapon, and dialogue. |
| `add_radiant_quest` | Add a repeatable collection quest that selects an item and amount from a configured list. |
| `add_quest` | Convenience entry point for the fetch, kill, plant, and radiant quest builders. |
| `add_quest_alias` | Add an alias to a quest and optionally assign it as an objective target. |
| `add_quest_stage_script` | Add or replace compiled Papyrus code that runs when specified quest stages are set. |
| `quest_console_commands` | Generate in-game console commands for inspecting and driving a quest. |

Quest-builder tools target an NPC in the plugin being authored. Quest creation tools take a snapshot when a target plugin already exists; run `package_plugin` after building to include generated assets and current quest files.

## Cells, references, and records

| Tool | What it does |
|---|---|
| `create_cell` | Create an interior cell from scratch or clone an existing interior, optionally copying eligible placed objects. |
| `place_item` | Place a base object in an existing cell at specified coordinates. |
| `make_reference_persistent` | Add a persistent override for a placed reference, enabling quest alias or script access where required. |
| `create_record` | Create a record of a specified type from ordered subrecords. |
| `clone_record` | Clone one vanilla record into a target plugin with a new editor ID. |
| `clone_records` | Clone multiple records in one call; reports per-item errors without stopping other items. |
| `edit_record` | Edit a record in place or add an override to a target plugin; supports typed subrecord edits and removals. |

Use `get_cell_contents` or `search_references` to find useful placement locations and coordinates. For low-level record edits, inspect with `get_record` first.

## Text, books, conditions, and scripts

| Tool | What it does |
|---|---|
| `edit_text` | Replace a text subrecord or patch part of its text. |
| `edit_texts` | Validate and apply multiple text changes in one operation. |
| `edit_book` | Set a book’s model and related presentation metadata and optionally format or reformat its text. |
| `lint_text` | Check text for real-world terms and other lore mismatches, either for a string or a plugin. |
| `edit_condition` | Change a condition’s comparison operator or value. |
| `edit_script` | Read, replace, or patch a generated Papyrus source file, then compile it. |

Most editing tools operate on a plugin’s own records. Text and book edits write inline text; the plugin should not be localized.

## Plugin maintenance and delivery

| Tool | What it does |
|---|---|
| `snapshot_plugin` | Save a timestamped copy of an output plugin. |
| `list_snapshots` | List snapshots for a plugin. |
| `restore_snapshot` | Restore a snapshot; the current version is snapshotted first. |
| `diff_plugin` | Compare the current plugin with a snapshot, including changed subrecords. |
| `validate_plugin` | Check structural and packaging details such as masters, IDs, references, scripts, objectives, SEQ, and the installed copy. |
| `audit_plugin` | Flag fragile quest design patterns, including missing objective targets and questionable script references/comparisons. |
| `install_plugin` | Copy a plugin, scripts, FaceGen assets, and regenerated SEQ file into the configured Skyrim `Data` folder; supports dry run. |
| `package_plugin` | Create a zip containing the plugin, its generated Papyrus scripts, related loose FaceGen files, and a regenerated SEQ file for mod-manager installation. |

`install_plugin` and `package_plugin` gather the plugin’s associated files but serve different needs: direct installation copies them into the game’s `Data` folder, while packaging creates an archive for a mod manager.

## Placeholder

| Tool | Status |
|---|---|
| `get_weather` | Returns fixed placeholder weather text; it does not query Skyrim or current weather. |
