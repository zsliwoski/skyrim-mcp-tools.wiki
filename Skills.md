# Skills

The project includes 20 **skills** in [`.github/skills/`](https://github.com/zsliwoski/skyrim-mcp-tools/tree/main/.github/skills). A skill is a Markdown guide that tells an AI assistant how to use the MCP tools for one kind of Skyrim task. Skills contain no code and do not run anything. They supply the procedure, the rules learned from earlier builds, and the traps to avoid.

## How skills work

Each skill is a folder containing a `SKILL.md` file with two parts:

1. **YAML frontmatter** with a `name` and a `description`. The description lists the situations where the skill applies, written as trigger phrases such as "make X a follower", "fetch quest", or "decompile pex". An assistant matches the user's request against these descriptions to decide which skill to load.
2. **A Markdown body** with the guidance: the tools to call, in what order, the recipe or checklist, and the rules and caveats.

Skills sit between the user and the [tools](Tool-Reference). For example, a request to "add a fetch quest to Nevs" leads the assistant to `skyrim-quest-authoring`, which calls `add_fetch_quest`, then `validate_plugin`, `package_plugin`, and `install_plugin`. If the in-game result is wrong, the assistant moves to `skyrim-quest-debugging`.

Several skills refer to each other. For example, `skyrim-quest-investigation` links to `skyrim-quest-structure` and `skyrim-papyrus-structure`, and the writing skills share `skyrim-lore-writing` for oaths, dates and units.

## Skill groups

### Reading existing content

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-quest-structure` | Explaining a quest's stages, objectives, aliases, scenes and dialogue topics. | `search_quests`, `get_quest_structure`, `get_quest` |
| `skyrim-papyrus-structure` | Interpreting a compiled script: its kind, properties, events and cross-script calls. | `get_script` |
| `skyrim-quest-investigation` | Writing an end-to-end summary of a quest, including its scripts and related quests. Builds on the two skills above. | `search_quests`, `get_quest_structure`, `get_script`, `get_npc_dialogue` |
| `skyrim-lore-research` | Before writing books, dialogue, or quest text that depends on Elder Scrolls facts such as people, places, factions, history, or religion. | `lore_search`, `lore_get`, `build_lore_db` |

### Authoring quests

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-quest-authoring` | Creating a fetch, kill or plant quest, placing its item, or editing a quest in place. This is the main quest skill and its rules come from real builds. | `add_fetch_quest`, `add_quest`, `add_kill_quest`, `add_plant_quest`, `create_record`, `search_references`, `edit_*` |
| `skyrim-radiant-quests` | Building a repeatable collection job that pays out per item, optionally with faction rank-ups or a story-manager mode. | `add_radiant_quest`, `create_cell` |
| `skyrim-quest-debugging` | A quest or its dialogue does not work in game. Gives an ordered checklist from validation to console checks. | `validate_plugin`, `quest_console_commands`, `restore_snapshot` |

### NPCs and dialogue

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-dialogue` | Adding or checking dialogue: DIAL/INFO/QUST anatomy, `TIF__` fragments, and the `dialogue` entry format. Includes a checklist for "no dialogue in game". | `create_npc`, `edit_npc`, `add_npc_dialogue`, `get_npc_dialogue` |
| `skyrim-followers` | Making an NPC hireable: hire for gold, follow, wait and dismiss, using the vanilla `DialogueFollower` quest. | `edit_npc` (`follower`), `get_npc` |
| `skyrim-group-banter` | Giving a group of NPCs opinions about each other, plus rumors with several possible answers. Covers how many topics to write and how to keep them consistent. | `edit_npc` (`dialogue` with `answers`), `add_npc_dialogue` |
| `skyrim-facegen` | Changing an NPC's face. The baked FaceGen mesh must be regenerated after a change. | `get_npc_face`, `edit_npc_face`, `package_plugin` |

### Items, books and flavour

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-record-cloning` | Creating an item from a vanilla record: a unique circlet, a custom book, or a weapon with an enchantment. | `clone_record`, `clone_records`, `edit_record`, `search_forms` |
| `skyrim-item-placement` | Putting items into a vanilla cell, such as a shop, house, or shelf: finding free spots, placing one or several items, and checking what is already there. | `place_item`, `place_items`, `find_free_spots`, `get_cell_contents` |
| `skyrim-enchantments` | Enchanted weapons, armor, and staffs; constant effects; spells, tomes, and scrolls; and Papyrus-driven effects. | `create_enchantment`, `enchant_item`, `create_script_effect`, `create_spell`, `create_spell_set`, `get_record` |
| `skyrim-npc-loot-and-flavor` | Giving each NPC of a group a book and a unique item, then dressing the cell with books and items. | `clone_records`, `edit_npc` (`add_inventory`), `get_cell_contents`, `place_item` |
| `skyrim-book-writing` | Writing a book, note, letter or journal, and choosing its model and length. | `list_book_models`, `read_book`, `edit_book`, `edit_texts` |
| `skyrim-lore-writing` | Checking any player-facing text: calendar, oaths, currency, distance. | `lint_text`, `list_texts`, `edit_text` |

### Scripts

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-script-patterns` | Writing or fixing Papyrus for quests: comparing references, `OnContainerChanged`, `ForceRefTo` aliases and property names. | `edit_script`, `audit_plugin` |
| `skyrim-skse-scripting` | Before writing any new Papyrus, and when judging what the engine can do: checks whether the Skyrim Script Extender (SKSE) is present and whether its hooks are worth asking the user about. | `detect_skse`, `api_search`, `api_get`, `check_script` |

### Refactoring plugins

| Skill | Use it when | Main tools |
|---|---|---|
| `skyrim-plugin-refactoring` | Splitting a plugin into two, merging one into another, renaming scripts, or finding what depends on records before removing them. | `list_records`, `find_dependents`, `move_records`, `rename_script` |

## Key rules shared across skills

Several rules recur in many skills. Knowing them makes the skills easier to follow.

- **Edit in place first.** Rebuilding a quest is slow, re-rolls form IDs, and cannot delete records. Use the `edit_*` tools first, and rebuild only when a record's structure must change. Restore from a snapshot before rebuilding.
- **Persistent references.** Quest aliases and compass markers fill only from persistent references. Use `make_reference_persistent` or `marker: true`.
- **Compare IDs, not properties.** A property that points at a non-persistent reference can resolve to `None`. Papyrus should compare `GetFormID()` values.
- **Package and install together.** Run `package_plugin` and `install_plugin` in that order so the zip and the Data copy match. Restart the MCP server after code changes.
- **Lore-friendly text.** Use Tamrielic days and months, "By the Eight!" or "By the Nine!" rather than real-world oaths, and no dollars or miles. Use oaths sparingly.
- **Plain text, not localized.** Plugins store quest, dialogue and book text inline, not as string-table IDs.
- **Test in game.** Several features are marked as untested in game. Use a fresh save and check with the console commands listed in [Workflows](Workflows) and `skyrim-quest-debugging`.

## Using a skill

A skill is most useful when you ask for the outcome and let the assistant load the matching guide. Example requests:

- "Add a fetch quest where Nevs asks for a ruby. Place the ruby by the mill."
- "Make Bera hireable for 25 gold."
- "Summarize the DA15 quest and explain how it advances."
- "Write three books for the guild's ledger and a letter from its owner."
- "The quest stage never starts in game. Help me debug it."

When a skill does not match what you want, name it directly, for example "use the `skyrim-radiant-quests` approach".

## Adding or changing a skill

1. Create a folder under `.github/skills/` with a `SKILL.md` file.
2. Start with frontmatter: `name` (the folder name) and `description` (the situations it covers, with trigger phrases).
3. Write the body as procedure: tools to call, order of steps, rules and caveats. Link to related skills with relative paths such as `../skyrim-dialogue/SKILL.md`.
4. Keep tool names and parameters current. When a tool changes, update every skill that names it. Check with `grep` in `.github/skills/`.

## Continuous integration

The GitHub Actions workflow in [`.github/workflows/tests.yml`](https://github.com/zsliwoski/skyrim-mcp-tools/blob/main/.github/workflows/tests.yml) runs on pushes and pull requests to a Windows runner with Python 3.13. It is a matrix of three groups, and each group runs its own test files with `python -m pytest <paths> -m "not game and not compiler"`:

- `core`: unit, book, edit, maintenance, and radiant quest tests.
- `spells`: enchantment, spell, and spell-set tests.
- `authoring`: NPC, record, quest, package, enchantment-tool, spell-set-tool, and read tool tests.

Tests that need a Skyrim install or the Creation Kit are excluded, so CI does not exercise the in-game or compile steps that the skills depend on. The groups run with `fail-fast: false`, so one failing group does not hide the results of the others.
