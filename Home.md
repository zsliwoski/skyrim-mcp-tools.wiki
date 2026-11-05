# Skyrim MCP Tools

Skyrim MCP Tools is a Model Context Protocol (MCP) server for exploring, authoring, editing, validating, and packaging **Skyrim Special Edition** plugins. An MCP client can use its tools to inspect game records and Papyrus scripts, create new content, or maintain a mod plugin without manually editing binary records.

The server uses the bundled [`esplib`](https://github.com/zsliwoski/skyrim-mcp-tools/tree/main/esplib) library to read and write Bethesda plugin files. It can load multiple plugins in order, resolve records and references across them, and read Skyrim masters from the game’s `Data` directory.

## Documentation

- [Getting Started](Getting-Started) — requirements, installation, server startup, and configuration.
- [Tool Reference](Tool-Reference) — tools grouped by the tasks they support.
- [Workflows](Workflows) — practical authoring, editing, validation, and delivery sequences.
- [Local Databases](Local-Databases) — the optional lore and Papyrus API databases: sources, build commands, and setup.
- [Skills](Skills) — the 20 guides in `.github/skills/` that tell an AI assistant how to use the tools for each kind of task.

## Capabilities at a glance

- **Explore game content:** search NPCs, quests, forms, cells, and placed references; list a plugin’s own records; inspect NPCs, dialogue, quest structure, records, books, and compiled Papyrus scripts.
- **Look up facts before writing:** search an optional local lore database (UESP and in-game books) and an optional Papyrus API database. Check SKSE availability with `detect_skse`, and resolve editor IDs to exact form IDs.
- **Author NPCs and quests:** build NPCs from drafts or in one call, add dialogue, create fetch/kill/plant/radiant quests, and add quest aliases or stage scripts.
- **Create magic:** build enchantments, enchant weapons and armor, create Papyrus-driven magic effects (singly or in batches, or as a complete enchanted item with a test plan), and make spells, tomes, scrolls, and complete spell families.
- **Build and edit plugins:** create or clone records, place objects, create cells, change NPC faces, edit text and conditions, modify Papyrus scripts, and rename scripts.
- **Refactor plugins:** find what depends on a record, move records into another plugin (split or merge a mod) with their form IDs kept, and remove records safely.
- **Maintain and deliver plugins:** create and restore snapshots, compare plugin revisions, validate and audit a plugin, deploy it to the game’s `Data` folder, as a zip, or both, or generate in-game console commands to test it.

## Important behavior

- The default loaded plugin is `Skyrim.esm`. Pass a `plugins` list to tools that support it when you need other plugins or a specific load order.
- Relative plugin names resolve from the configured output folder first, then Skyrim’s `Data` folder. This makes an authored plugin take precedence over a same-named installed copy.
- NPC drafts exist only in server memory and are not written until `write_npc_plugin` is called. Save or finish a draft before restarting the server.
- Tools that write plugins are serialized to prevent concurrent edits from overwriting one another. Several quest, clone, and edit operations also create automatic snapshots.
- Papyrus compilation requires the Creation Kit. Lore and Papyrus API lookups need their local databases built first; see [Getting Started](Getting-Started#optional-lore-and-api-databases).

For detailed requirements and setup, see [Getting Started](Getting-Started). For the complete tool list and supported operations, see the [Tool Reference](Tool-Reference).
