# Tools & Build Automation

The `tools` directory contains the offline build pipeline for the engine. Instead of manually maintaining repetitive boilerplate, type hints, or asset sheets, these scripts parse the project's source of truth (databases, directories, and ASTs) to automatically generate synchronized Python files and documentation.

## Execution & Developer Workflow
The automation suite is designed to be highly accessible, offering both targeted interactive CLIs for rapid iteration and a master pipeline for full project synchronization.

* **The Master Build Pipeline:** To execute all code generation scripts (`generate_*.py`) in a predictable, alphabetical sequence, run the base generator. This is ideal for full-project syncing before a commit to ensure no ghosts, enums, or diagrams are out of date.

```bash
python tools/base_generator.py
```

* **Interactive CLI (Targeted Execution):** Individual tools feature an interactive CLI wrapper (BaseScriptGenerator.run_with_cli). Running a script directly will prompt you to target specific files or directories (e.g., entities/player.py, ui/inventory), preventing the need to re-parse the entire codebase during localized feature development.

```bash
python tools/generate_uml.py
```

### Batch Automation Shortcuts
To eliminate friction during rapid iteration, the pipeline includes several Windows batch scripts that act as one-click shortcuts for complex terminal commands and maintenance tasks:
  
*   **`sync_all.bat` (The Master Sync):** The primary pre-commit utility. It sequentially triggers the base code generators, rebuilds the Pyreverse architecture diagrams, and pushes the live updates directly to the Wiki, ensuring the entire project is perfectly synchronized before pushing to version control. 
*   **`clean_cache.bat` (The Repo Scrubber):** Recursively hunts down and deletes Python `__pycache__` folders and removes compiled PyInstaller artifacts (`build`, `dist`, `.spec`), ensuring a completely clean workspace.
*   **`update_diagrams.bat`:** Automatically navigates directory scopes and triggers the structural Pyreverse generation pipeline (`generate_diagrams.py`), pausing at the end to display telemetry and error logs. 
*   **`update_wiki.bat`:** Resolves the relative path to the external `Python-Plant-Sim.wiki` repository and executes the injection script to push live documentation updates without requiring manual path typing.
*   **`build.bat`:** Executes the PyInstaller production build and automatically purges the messy `build` cache and `.spec` files left behind by the compiler.

## Project Environment Management
The `ProjectEnv` class acts as the centralized router for the entire repository. It statically defines all major system paths (`ASSETS_DIR`, `SRC_DIR`, `UML_DIR`, `TOOLS_DIR`), ensuring that the automation scripts can safely read and write files regardless of where the script is executed from. 

## The Script Generation Pipeline
Code generation is standardized through a predictable inheritance tree, preventing duplicated file I/O logic across different tools.

*   **`BaseScriptGenerator`:** The foundational class that manages output paths and writes standardized auto-generated file headers. It includes an intelligent `write_if_changed` method to prevent unnecessary file modification timestamps (and Git history thrashing) by checking if the compiled output perfectly matches the existing disk file. It also handles universal marker injection (`# BEGIN ...`) to seamlessly synchronize `__init__.py` export blocks.
*   **`GhostGenerator`:** Fixes static typing for the dynamic UI Wrappers. It registers base elements and wrappers, outputting a file of empty placeholder classes (Ghosts) so IDE type checkers can correctly interpret complex composite UI assemblies.
*   **`EnumGenerator`:** Scans standard asset directories and SQLite database tables to dynamically build Python `EnumDefinition` objects. It normalizes names (converting camel case or spaces to screaming snake case) and compiles them into a strictly typed Python enum file, guaranteeing that code identifiers perfectly match external asset files.

## Asset Assembly
*   **`SpriteSheetBuilder`:** Developed during a major architectural overhaul, this tool automates the conversion of legacy art assets into a highly efficient, database-friendly format. It calculates dimensions and selectively draws constituent parts (`_draw_container`, `_draw_fruit`, `_draw_world_art`) sourced from `CropVisualData` rules and precise `SpriteRect` coordinates, outputting a finalized, unified graphic. This was used to help convert images and data into a better format.

## Documentation Generator
The custom AST parser translates Python code directly into Markdown UML.

* **`UMLVisitor` & `UMLCreator`:** Extends Python's native `ast.NodeVisitor` to traverse source code. It cleanly extracts aliases, classes, methods, and variables, sorting relationships into strict compositions or dependencies before compiling the raw AST data into fully formatted Mermaid syntax (`generate_mermaid`).  
* **`DiagramGenerator`:** Wraps Pyreverse to generate high-level architectural maps (packages_clean.md) alongside focused structural sub-package diagrams.  
* **Wiki Injection (`update_wiki.py`):** Scans the external `Python-Plant-Sim.wiki` repository and seamlessly injects the latest generated Mermaid diagrams directly between HTML comment markers (e.g., `<!-- BEGIN_MERMAID: world_uml -->
```mermaid
classDiagram
    Sprite <|-- Tile
    Tile <|-- GroundTile
    Tile <|-- WaterTile
    Level *-- MapTileGroup : contains
    Tile *-- Entity : contains
    Tile *-- Level : contains
    Level *-- Tile : contains
    GroundTile *-- Plant : contains
    class Entity {
        <<EXTERNAL>>
    }
    class MapTileGroup {
        <<EXTERNAL>>
    }
    class Plant {
        <<EXTERNAL>>
    }
    class Sprite {
        <<EXTERNAL>>
    }
    class Level {
        +MAP_HEIGHT
        +MAP_WIDTH
        +all_tiles
        +node_map
        +plant_group
        +player_sprite
        +tile_grid
        -__init__()
        -_get_node_status()
        -_get_tile_assets()
        +draw()
        +generate_level()
        +get_tile()
        +spawn_plant()
        +tile_list()
        +till_map_node()
        +update()
    }
    class MapGenerator {
        +DIRT_NODE
        +GRASS_NODE
        +WATER_NODE
        +draw_blob()
        +generate()
    }
    class Tile {
        -_base_obstructed
        +detail_image
        +grid_x
        +grid_y
        +image
        +is_tilled
        +level
        +occupant
        +position
        +rect
        +tile_type_key
        +tillable
        +watered
        -__init__()
        +add_occupant()
        +plant()
        +refresh_terrain()
        +till()
        +water()
    }
    class GroundTile {
        +base_image
        +image
        +is_tilled
        +tillable
        +watered
        -__init__()
        +plant()
        +refresh_terrain()
        +till()
        +water()
    }
    class WaterTile {
        -_base_obstructed
        +base_image
        +image
        -__init__()
        +refresh_terrain()
        +water()
    }
```
<!-- END_MERMAID -->