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
| `get_cell_contents` | List placed objects in a cell with their base forms and positions. `x`, `y`, and `radius` keep only nearby references, nearest first. |
| `find_free_spots` | Find free floor points near a position in a cell, on a grid, avoiding nearby objects. |
| `get_record` | Show a record’s subrecords, with raw bytes and light decoding, to help plan an edit. `plugin` reads from a specific plugin file, and `full` returns the complete hex of long subrecords. Magic effects, spells, enchantments, books and charge fields also return a decoded `fields` dictionary. |
| `diff_records` | Compare two records field by field, for example a custom magic effect against the vanilla effect it imitates. |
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
| `place_item` | Place one reference to any base object (book, armor, misc item, static) in an existing cell. Enchanted weapons spawn with full charge unless `charge` is given. |
| `place_items` | Place several items on free floor spots nearest a position; fails if the radius does not hold enough spots. |
| `make_reference_persistent` | Add a persistent override for a placed reference, enabling quest alias or script access where required. |
| `create_record` | Create a record of a specified type from ordered subrecords. |
| `clone_record` | Clone one vanilla record into a target plugin with a new editor ID. |
| `clone_records` | Clone multiple records in one call; reports per-item errors without stopping other items. |
| `create_unique_item` | Clone a vanilla item, rename it, optionally enchant it, and place it in a cell, in one call. |
| `create_shader` | Create an effect shader (EFSH) by cloning a vanilla one and recolouring it, such as a gold skin tint. |
| `edit_record` | Edit a record in place or add an override to a target plugin. Supports raw subrecord edits, removals, and named fields such as `{"field": "cost", "value": 250}` for magic records and charge. |
| `copy_subrecords` | Replace subrecords of your record with those of a vanilla record of the same type, to make a custom record behave like a vanilla one. |
| `drop_conditions` | Remove conditions from your record by index, for example a random-chance condition copied from vanilla. |
| `remove_records` | Delete your own records and every placed reference to them. Reports other records that still point at them. |

Use `get_cell_contents`, `find_free_spots`, or `search_references` to find useful placement locations and coordinates. For low-level record edits, inspect with `get_record` first.

## Magic: enchantments, spells, and scrolls

| Tool | What it does |
|---|---|
| `create_enchantment` | Create an enchantment (ENCH) from existing magic effects, for weapons, armor, or staffs. |
| `enchant_item` | Attach an enchantment to a weapon, armor, or jewelry. Sets the charge for weapons; refuses to replace an existing enchantment unless asked. |
| `create_script_effect` | Create a magic effect driven by a Papyrus script, plus an enchantment that uses it, in one call. Supports armor, weapon, and staff kinds, and touch, aimed, ray, or self delivery for spells and scrolls. |
| `create_script_effects` | Batch version of `create_script_effect` for several script enchantments in one call. Takes one snapshot first; a failing item is reported and does not stop the rest. Each item can set `item` and `replace`. |
| `create_enchanted_item` | Compile-check a script, clone an item, create the script effect and enchantment, enchant the clone, and optionally place it. Returns the steps taken and a `next` hint pointing to `enchantment_test_plan`. |
| `enchantment_test_plan` | Build an in-game test checklist for an enchanted item: console commands to add and equip it, each effect with its magnitude and script, ability spells the script uses, whether SKSE is needed, and where the Papyrus log is. |
| `create_script` | Compile a Papyrus script into the Scripts folder beside a plugin. The script is not attached to any record. |
| `create_spell` | Create a spell from existing magic effects. Kind is ability, spell, power, or lesser power. |
| `create_spell_tome` | Create a book that teaches a spell in the plugin when read. |
| `create_scroll` | Create a scroll that casts its effects once. |
| `create_spell_set` | Build a spell family from one script in one call: a script effect and spell per variant, a tome per spell, a scroll, and an enchanted staff. Can place the tomes, scroll, and staff in a cell. |

Magic records have rules about delivery, cast type and what each effect supports. The `skyrim-enchantments` skill in [Skills](Skills) covers them.

## Text, books, conditions, and scripts

| Tool | What it does |
|---|---|
| `edit_text` | Replace a text subrecord or patch part of its text. |
| `edit_texts` | Validate and apply multiple text changes in one operation. |
| `edit_book` | Set a book’s model and related presentation metadata and optionally format or reformat its text. |
| `lint_text` | Check text for real-world terms and other lore mismatches, either for a string or a plugin. |
| `edit_condition` | Change a condition’s comparison operator or value. |
| `edit_script` | Read, replace, or patch a generated Papyrus source file, then compile it. |
| `check_script` | Dry-run compile of Papyrus source. Writes nothing; use it to test a script before `create_enchanted_item` or `create_script`. |
| `rename_script` | Rename a script in attached VMAD data, the `.pex`, and the `.psc`. Quest fragment scripts (`QF_`, `TIF_`, `PF_`, `SF_`) cannot be renamed. |
| `detect_skse` | Report the SKSE loader and runtime, installed SKSE plugins, the SKSE script sources, and whether the compiler can see them. Takes no arguments. Check it before writing SKSE Papyrus. |

Most editing tools operate on a plugin’s own records. Text and book edits write inline text; the plugin should not be localized.

## Records, dependencies, and moves

| Tool | What it does |
|---|---|
| `list_records` | List the records a plugin defines, filtered by query, signature, or form ID range, with a limit. |
| `find_dependents` | For records you plan to move or remove, return what refers to them (`referenced_by`), where they are placed, what they refer to (`refers_to`), and which scripts use them. Run before `move_records` or `remove_records`. |
| `move_records` | Move your records (spells, items, effects) from one plugin to another and keep their form IDs. Pick them by `records` or an editor-ID `query`. The target is created if missing, and both plugins need the same masters. `rename_prefix` and `script_renames` change editor IDs and recompile attached scripts. It snapshots both plugins first. It fails if a moved record depends on something left behind, unless `allow_dangling` is set. Placed references, cells, and dialogue cannot be moved; place moved items again with `place_item`. |
| `resolve_form` | Map an editor ID to its exact form ID and plugin, given a signature and a load list. |

Run `find_dependents` before moving or removing anything, so references are not left dangling.

## Lore and Papyrus API lookup

These tools need the optional local databases described in [Getting Started](Getting-Started#optional-lore-and-api-databases). They return an error with build instructions if the database is missing.

| Tool | What it does |
|---|---|
| `lore_search` | Search the lore database for facts about people, places, factions, history, and books. `source` is `uesp` or `game`. `mode` is `auto` (the default; hybrid when vectors were built, otherwise keyword), `keyword`, `semantic`, or `hybrid`. Results cite the page, section, URL, and licence. |
| `lore_get` | Return the full text of one lore page, or one section, following redirects. |
| `lore_status` | Show which lore sources are indexed, with licence, attribution, build date, and size. |
| `build_lore_db` | Build or refresh one lore source. `game-books` indexes book text from loaded plugins, `uesp-dump` imports a UESP XML export given as `file`, and `vectors` builds embeddings for semantic search. |
| `api_search` | Search the Papyrus API database for functions, events, properties, actor values, and Creation Kit wiki notes. `source` is `psc`, `actor-values`, or `ckwiki`. `mode` works as in `lore_search`. Members marked `[SKSE]` need the Script Extender. |
| `api_get` | Exact lookup of a script or member, with its signature and extends chain. Returns `skse: true` where SKSE is needed. |
| `api_status` | Show which Papyrus API sources are indexed (scripts, actor values, CK wiki), with licence and size. |
| `build_api_db` | Build or refresh one Papyrus API source. `scripts` indexes the `.psc` sources, `actor-values` indexes ActorValueInfo records, `ckwiki-dump` imports a wiki XML export given as `file`, and `vectors` builds embeddings. |

Lore and API data come from the UESP and the Creation Kit wiki under CC BY-SA licences. The databases are git-ignored.

## Plugin maintenance and delivery

| Tool | What it does |
|---|---|
| `snapshot_plugin` | Save a timestamped copy of an output plugin. |
| `list_snapshots` | List snapshots for a plugin. |
| `restore_snapshot` | Restore a snapshot; the current version is snapshotted first. |
| `diff_plugin` | Compare the current plugin with a snapshot, including changed subrecords. |
| `validate_plugin` | Check structural and packaging details such as masters, IDs, references, scripts, objectives, SEQ, and the installed copy. Also warns about zero-cost enchantments and old plugin header versions. |
| `audit_plugin` | Flag fragile quest design patterns, including missing objective targets and questionable script references/comparisons. |
| `install_plugin` | Copy a plugin, scripts, FaceGen assets, and regenerated SEQ file into the configured Skyrim `Data` folder; reports each file as new, changed, or unchanged, and supports dry run. |
| `deploy_plugin` | Validate a plugin, then ship it: a Vortex zip (`mode="package"`), loose files in `Data` (`mode="install"`), or both (`mode="both"`). Validation errors stop the deploy. When packaging, it lists loose copies in `Data` that would override the Vortex files; `remove_loose` deletes them. |
| `package_plugin` | Create a zip containing the plugin, its generated Papyrus scripts, related loose FaceGen files, and a regenerated SEQ file for mod-manager installation. |
| `item_console_commands` | Generate in-game console commands for a plugin’s items, spells, cells, and NPCs (`additem`, `addspell`, `coc`, and so on). |

`install_plugin` and `package_plugin` gather the plugin’s associated files but serve different needs: direct installation copies them into the game’s `Data` folder, while packaging creates an archive for a mod manager. `deploy_plugin` runs validation before either.
