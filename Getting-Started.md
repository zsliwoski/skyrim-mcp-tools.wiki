# Getting Started

## Requirements

- Python 3.13
- Skyrim Special Edition and access to its `Data` folder
- The project dependencies from `requirements.txt`
- The Creation Kit for tools that compile Papyrus scripts

## Install and run

From the project directory:

```powershell
pip install -r requirements.txt
python server.py
```

The server communicates over standard input/output (stdio). Configure your MCP client to launch `python server.py` with the project directory as its working directory. Keep the server process running while using its tools.

The bundled `esplib` package is installed by the project requirements. To install it separately in editable mode:

```powershell
pip install -e .\esplib
```

## Configuration

Set these environment variables before starting the server when your installation paths differ from the defaults.

| Variable | Default | Purpose |
|---|---|---|
| `SKYRIM_DATA_DIR` | `C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition\Data` | Skyrim `Data` folder; used to load masters, scripts, and game assets. |
| `SKYRIM_PLUGINS` | `Skyrim.esm` | Default plugin load list. Separate multiple entries with `;` on Windows. |
| `SKYRIM_OUTPUT_DIR` | `.\output` beside `server.py` | Destination for authored plugins, scripts, snapshots, and packages. |
| `SKYRIM_CK_DIR` | `C:\Program Files (x86)\Steam\steamapps\common\Skyrim` | Creation Kit directory, including the Papyrus compiler and `Data\Scripts.rar`. |
| `SKYRIM_PAPYRUS_SOURCES` | `.\papyrus_src` | Local cache for vanilla Papyrus source files used during compilation. |
| `SKYRIM_SKSE_SOURCES` | (none) | Extra folders of SKSE `.psc` sources. `Data\Scripts\Source` is checked automatically. |
| `SKYRIM_LORE_DB` | `.\lore_db\lore.db` | Path to the optional local lore database. |
| `SKYRIM_API_DB` | `.\api_db\api.db` | Path to the optional local Papyrus API database. |

Plugin names can be supplied as file names or absolute paths. For a relative name, the server checks the output folder first and then the game `Data` folder. Tools that accept a `plugins` argument use that list in load order; masters found alongside a plugin are loaded automatically.

## Papyrus sources and compilation

Quest stage scripts, dialogue fragments, and script edits that compile require the Creation Kit compiler. On first use, the server extracts vanilla `.psc` sources from the Creation Kit’s `Data\Scripts.rar` into the configured source cache. Install the Creation Kit and set `SKYRIM_CK_DIR` if it is not in the default location.

To prepare the source cache before using a compile-related tool:

```powershell
python -c "from tools.papyrus.papyrus_build import ensure_sources; print(ensure_sources())"
```

After adding or changing scripts, use `package_plugin` or `install_plugin` to include the generated files in the mod.

If SKSE is installed, its `.psc` sources in `Data\Scripts\Source` (or the folders in `SKYRIM_SKSE_SOURCES`) are placed ahead of the vanilla sources when compiling. Scripts can then call SKSE functions. Run `detect_skse` to see what the server found.

## Optional lore and API databases

Two local SQLite databases support fact lookups. They are optional, the repository ships no text for them, and both files are git-ignored. The full setup, with every source and command, is on [Local Databases](Local-Databases).

- **Lore database** (`SKYRIM_LORE_DB`): Elder Scrolls facts for books and dialogue, used by `lore_search`, `lore_get`, `lore_status`, and `build_lore_db`.
- **Papyrus API database** (`SKYRIM_API_DB`): script functions, events, properties, and actor values, used by `api_search`, `api_get`, `api_status`, and `build_api_db`. Keep it separate from lore so that each lookup returns only relevant results.

Install the optional semantic search package first if you want vector search:

```powershell
pip install -r requirements-lore.txt
```

Build the lore database from your installed plugins and, optionally, a UESP export you download yourself:

```powershell
python -m tools.lore build game-books
python -m tools.lore build uesp-dump <file.xml.bz2>
python -m tools.lore status
python -m tools.lore search "Dwemer"
```

Build the Papyrus API database. Run `build scripts` after installing or updating SKSE:

```powershell
python -m tools.papyrus_api build scripts
python -m tools.papyrus_api build actor-values
python -m tools.papyrus_api status
python -m tools.papyrus_api get Actor DamageActorValue
```

Both databases can add vector embeddings with `build vectors`. The model (`BAAI/bge-small-en-v1.5`, about 130 MB) downloads on first use and runs locally. A full UESP import takes a long time, so run it from the command line rather than through a tool.

Licences: UESP content is CC BY-SA 2.5, and the Creation Kit wiki is CC BY-SA 3.0. Attribute them when you use their text. The lore tools return the licence and page URL with each result.

## Tests

```powershell
python -m pytest
```

The GitHub Actions workflow runs tests that do not require game files. It is split into three matrix groups (`core`, `spells`, and `authoring`), and each group runs with:

```powershell
python -m pytest <test files for that group> -m "not game and not compiler"
```

A group with no matching tests is treated as a pass. New test files must be added to one of the CI groups in `tests.yml` to run in CI. The lore, Papyrus API, SKSE, record migration, and enchantment helper tests (`test_lore.py`, `test_papyrus_api.py`, `test_skse.py`, `test_migrate.py`, and `test_enchant_helpers.py`) are not yet in any group, so CI does not run them. Run them locally with `python -m pytest tests/test_lore.py tests/test_papyrus_api.py tests/test_skse.py tests/test_migrate.py tests/test_enchant_helpers.py`.

Tests marked `game` require Skyrim SE data files; tests marked `compiler` also require the Creation Kit compiler. If Skyrim is installed outside the default location, set `SKYRIM_DATA_DIR` and `SKYRIM_CK_DIR` before running the relevant tests.
