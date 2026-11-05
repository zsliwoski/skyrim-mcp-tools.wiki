# Local Databases

The server can answer two kinds of question from local SQLite databases:

- **Lore database:** Elder Scrolls facts about people, places, factions, history, and in-game books. Use it when writing text that must match the game's lore. The tools are `lore_search`, `lore_get`, `lore_status`, and `build_lore_db`.
- **Papyrus API database:** script functions, events, properties, and actor values, plus Creation Kit wiki notes. Use it to confirm that a Papyrus call exists and what its signature is before writing a script. The tools are `api_search`, `api_get`, `api_status`, and `build_api_db`.

Both databases are optional. The repository ships no game text, and the database files are git-ignored. You build them on your own machine, from your own installed game and any wiki exports you download.

The two databases are separate files. Lore queries never return script text, and script lookups never return flavour. Both use the same storage and embedding code in [`tools/knowledge/`](https://github.com/zsliwoski/skyrim-mcp-tools/tree/main/tools/knowledge).

## Where the files live

| Database | Default path | Override |
|---|---|---|
| Lore | `lore_db\lore.db` in the project folder | `SKYRIM_LORE_DB` |
| Papyrus API | `api_db\api.db` in the project folder | `SKYRIM_API_DB` |

Default paths are relative to the project folder, not the current directory. The database file and its folder are created on first build. If a tool runs and the file is missing, it returns an error with the build command to run.

## Requirements

- Python packages from `requirements.txt`.
- Skyrim Special Edition installed, for the `game-books`, `actor-values`, and `scripts` sources.
- The Creation Kit installed, for the Papyrus sources used by `build scripts` (see [Getting Started](Getting-Started#papyrus-sources-and-compilation)).
- Optional: `pip install -r requirements-lore.txt` (installs `fastembed`) for semantic search. It runs on the CPU and does not need PyTorch.

## Lore database

### Sources

| Source | Command | Text licence |
|---|---|---|
| `game-books` | `python -m tools.lore build game-books [--plugins Skyrim.esm ...]` | Your own game data, for local use only |
| `uesp-dump` | `python -m tools.lore build uesp-dump <file.xml.bz2>` | CC BY-SA 2.5 (UESP) |
| `uesp-crawl` | `python -m tools.lore build uesp-crawl [--limit 500] [--delay 1.0]` | CC BY-SA 2.5 (UESP) |
| `vectors` | `python -m tools.lore build vectors [--model ...] [--batch 64]` | Derived from the sources above |

`game-books` reads book text from the loaded plugins. It defaults to `Skyrim.esm`, and `--plugins` changes that.

For `uesp-dump`, download a MediaWiki XML export of the UESP wiki yourself. The import keeps the Lore and Skyrim namespaces by default. For `uesp-crawl`, the server fetches pages through the UESP API with a delay between requests. It is slow, so prefer a dump for a full import. Use `--limit` to try a small crawl first.

Building a source replaces that source's rows. Rebuilding a source also drops its vectors, so run `build vectors` again afterwards.

### Check it

```powershell
python -m tools.lore status
python -m tools.lore search "Dwemer"
python -m tools.lore search "who opposes the Thalmor" --mode semantic
```

`search` accepts `--limit`, `--source`, and `--mode`. The modes are `auto` (the default), `keyword`, `semantic`, and `hybrid`. `auto` uses hybrid search once vectors exist and keyword search otherwise. Use `keyword` for exact names, and `semantic` for concepts and paraphrase.

## Papyrus API database

### Sources

| Source | Command | Notes |
|---|---|---|
| `scripts` | `python -m tools.papyrus_api build scripts [--source-dir ORIGIN=FOLDER ...] [--all-scripts]` | Functions, events, and properties from `.psc` sources. Required for `api_get` and `api_search` on script members. |
| `actor-values` | `python -m tools.papyrus_api build actor-values [--plugins ...]` | ActorValueInfo records from your plugins. The `AV` prefix is dropped (`AVHealth` becomes `Health`). |
| `ckwiki-dump` | `python -m tools.papyrus_api build ckwiki-dump <file.xml.bz2>` | Creation Kit wiki export. CC BY-SA 3.0. |
| `ckwiki-crawl` | `python -m tools.papyrus_api build ckwiki-crawl [--limit 500] [--delay 1.0]` | Same wiki through the API. Slow. |
| `vectors` | `python -m tools.papyrus_api build vectors [--model ...] [--batch 64]` | Embeddings kept separately from the lore vectors. |

`scripts` reads the Creation Kit sources that the server extracts into `papyrus_src\`. It also reads SKSE sources from `SKYRIM_SKSE_SOURCES` and from `Data\Scripts\Source`. A member found only in the SKSE copy is flagged `[SKSE]` in results. By default, only scripts that declare `native` members are indexed, because those describe the engine API. Pass `--all-scripts` to index every script.

Rerun `build scripts` after you install, remove, or update SKSE. Otherwise SKSE-only members are not flagged.

### Check it

```powershell
python -m tools.papyrus_api status
python -m tools.papyrus_api get Actor DamageActorValue
python -m tools.papyrus_api search "restore health"
```

`get` with a script name returns its header, its extends chain, and its own members. With a member name, it finds that member on the script or the nearest parent that declares it.

An empty result for a member usually means the call does not exist. The exception is non-native engine events such as `OnInit`. Those are declared in the base script type, not natively, so they are not indexed. Confirm them with `check_script`.

## Quick setup

1. Install the Creation Kit and set `SKYRIM_CK_DIR` if it is not in the default location. Run any compile-related tool, or the `ensure_sources` command in [Getting Started](Getting-Started#papyrus-sources-and-compilation), so that `papyrus_src\` is populated.
2. If you use SKSE, install it. Its sources in `Data\Scripts\Source` are picked up automatically, or add folders to `SKYRIM_SKSE_SOURCES`.
3. Build the Papyrus API database:
   ```powershell
   python -m tools.papyrus_api build scripts
   python -m tools.papyrus_api build actor-values
   ```
4. Build the lore database:
   ```powershell
   python -m tools.lore build game-books
   python -m tools.lore build uesp-dump <file.xml.bz2>
   ```
5. Optional: install `requirements-lore.txt`, then run `build vectors` for each database.
6. Check both databases with `status`, or with the `lore_status` and `api_status` tools.

## Keeping them current

- Rerun `build scripts` after changing or installing SKSE.
- Rerun `build game-books` after adding a mod whose books you want indexed.
- Rebuild a source to refresh it. Rebuilding replaces that source's rows and drops its vectors, so rerun `build vectors` afterwards.
- Vector builds are incremental. An interrupted run resumes, and only chunks without a vector are embedded.

## Using the results

Treat results as reference. Cite lore results and their source, and write original text rather than copying wiki text. Do not paste wiki or game text into a published plugin, and do not redistribute the databases. Each lore result includes its licence and page URL. The `skyrim-lore-research` and `skyrim-skse-scripting` skills describe how the assistant should use these results.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| A tool reports that no database exists | Build that database. The error includes the build command. |
| `api_search` finds nothing for an SKSE function | Run `build scripts` after installing SKSE. |
| Semantic search fails or is missing | Install `requirements-lore.txt`, then run `build vectors`. |
| `build scripts` finds no sources | Check `SKYRIM_CK_DIR`, then run the source-extraction step in [Getting Started](Getting-Started#papyrus-sources-and-compilation). |
| Results look stale after an update | Rebuild that source, then rerun `build vectors`. |

For the tool list, see [Tool Reference](Tool-Reference#lore-and-papyrus-api-lookup).
