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
* **Wiki Injection (`update_wiki.py`):** Scans the external `Python-Plant-Sim.wiki` repository and seamlessly injects the latest generated Mermaid diagrams directly between HTML comment markers (e.g., `<!--- BEGIN_MERMAID: world_uml --->), ensuring the live documentation perfectly reflects the current codebase.


<!-- BEGIN_MERMAID: tools_uml -->
```mermaid
classDiagram
    BaseScriptGenerator <|-- DiagramGenerator
    BaseScriptGenerator <|-- EnumGenerator
    BaseScriptGenerator <|-- GhostGenerator
    NodeVisitor <|-- UMLVisitor
    BaseScriptGenerator <|-- UMLGenerator
    DiagramGenerator *-- DiagramBuilder : contains
    ProjectEnv *-- Path : contains
    UMLGenerator *-- Path : contains
    UMLGenerator *-- UMLCreator : contains
    UMLCreator *-- UMLVisitor : contains
    EnumGenerator *-- EnumDefinition : contains
    EnumGenerator *-- Path : contains
    SpriteSheetBuilder *-- SpriteRect : contains
    CropVisualData *-- SpriteRect : contains
    BaseScriptGenerator *-- Path : contains
    class NodeVisitor {
        <<EXTERNAL>>
    }
    class Path {
        <<EXTERNAL>>
    }
    class BaseScriptGenerator {
        +output_path
        -__init__()
        -_get_autogen_header()
        -_get_display_path()
        -_get_timestamp()
        -_prepare_directory()
        +generate_all()
        +inject_between_markers()
        +run_with_cli()
        +sync_init_files()
        +write_if_changed()
        +write_timestamp_log()
    }
    class DiagramBuilder {
        +target_paths
        -__init__()
        -_get_directory_tree()
        -_wrap_mermaid()
        +build_focus_diagram()
        +build_overview_diagram()
        +extract_mod_name()
        +generate_subgraphs_and_links()
        +parse_relations()
    }
    class SpriteRect {
        +h
        +w
        +x
        +y
        +extract_from()
    }
    class CropVisualData {
        +container
        +fruit
        +is_tree
        +world_art
    }
    class SpriteSheetBuilder {
        +alt_sheet
        +assets_dir
        +main_sheet
        -__init__()
        -_calculate_dimensions()
        -_draw_container()
        -_draw_fruit()
        -_draw_world_art()
        -_load_source()
        +build_group_sheet()
        +save_sheet()
    }
    class DiagramGenerator {
        +output_path
        +target_paths
        -__init__()
        +run()
        +run_pyreverse()
    }
    class EnumDefinition {
        +class_name
        +docstring
        +keys
    }
    class EnumGenerator {
        -_definitions
        +db_path
        -__init__()
        -_camel_to_screaming_snake()
        -_compile_enum_string()
        -_normalize_class_name()
        +add_asset_directories()
        +add_database_tables()
        +run()
    }
    class GhostGenerator {
        +elements
        +wrappers
        -__init__()
        +register_elements()
        +register_wrappers()
        +run()
    }
    class UMLVisitor {
        +aliases
        +classes
        +compositions
        +dependencies
        +relationships
        -__init__()
        -_extract_from_assignment()
        +is_custom_class()
        +visit_ClassDef()
    }
    class UMLCreator {
        +alias_library
        +type_library
        +visitor
        -__init__()
        -_get_vis()
        -_preload_types()
        +generate_mermaid()
        +parse_code()
    }
    class UMLGenerator {
        +uml_creator
        +user_inputs
        -__init__()
        +run()
    }
    class ProjectEnv {
        +ASSETS_DIR
        +DIAGRAMS_DIR
        +ROOT_DIR
        +SRC_DIR
        +TOOLS_DIR
        +TYPES_DIR
        +UI_DIR
        +UML_DIR
        +get_python_files()
    }
```
<!-- END_MERMAID -->