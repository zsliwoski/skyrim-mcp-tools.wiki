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

Plugin names can be supplied as file names or absolute paths. For a relative name, the server checks the output folder first and then the game `Data` folder. Tools that accept a `plugins` argument use that list in load order; masters found alongside a plugin are loaded automatically.

## Papyrus sources and compilation

Quest stage scripts, dialogue fragments, and script edits that compile require the Creation Kit compiler. On first use, the server extracts vanilla `.psc` sources from the Creation Kit’s `Data\Scripts.rar` into the configured source cache. Install the Creation Kit and set `SKYRIM_CK_DIR` if it is not in the default location.

To prepare the source cache before using a compile-related tool:

```powershell
python -c "from tools.papyrus.papyrus_build import ensure_sources; print(ensure_sources())"
```

After adding or changing scripts, use `package_plugin` or `install_plugin` to include the generated files in the mod.

## Tests

```powershell
python -m pytest
```

The GitHub Actions workflow runs tests that do not require game files. It is split into three matrix groups (`core`, `spells`, and `authoring`), and each group runs with:

```powershell
python -m pytest <test files for that group> -m "not game and not compiler"
```

A group with no matching tests is treated as a pass. New test files must be added to one of the CI groups in `tests.yml` to run in CI.

Tests marked `game` require Skyrim SE data files; tests marked `compiler` also require the Creation Kit compiler. If Skyrim is installed outside the default location, set `SKYRIM_DATA_DIR` and `SKYRIM_CK_DIR` before running the relevant tests.
