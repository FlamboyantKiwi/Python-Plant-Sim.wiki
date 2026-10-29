# Tools & Build Automation

The `tools` directory contains the offline build pipeline for the engine. Instead of manually maintaining repetitive boilerplate, type hints, or asset sheets, these scripts parse the project's source of truth (databases, directories, and ASTs) to automatically generate synchronized Python files and documentation.

## Project Environment Management
The `ProjectEnv` class acts as the centralized router for the entire repository. It statically defines all major system paths (`ASSETS_DIR`, `SRC_DIR`, `UML_DIR`, `TOOLS_DIR`), ensuring that the automation scripts can safely read and write files regardless of where the script is executed from. 

## The Script Generation Pipeline
Code generation is standardized through a predictable inheritance tree, preventing duplicated file I/O logic across different tools.

*   **`BaseScriptGenerator`:** The foundational class that manages output paths, writes standardized auto-generated file headers, and includes an intelligent `write_if_changed` method to prevent unnecessary file modification timestamps if the generated output perfectly matches the existing file.
*   **`GhostGenerator`:** Fixes static typing for the dynamic UI Wrappers. It registers base elements and wrappers, outputting a file of empty placeholder classes (Ghosts) so IDE type checkers can correctly interpret complex composite UI assemblies.
*   **`EnumGenerator`:** Scans standard asset directories and SQLite database tables to dynamically build Python `EnumDefinition` objects. It normalizes names (converting camel case or spaces to screaming snake case) and compiles them into a strictly typed Python enum file, guaranteeing that code identifiers perfectly match external asset files.

## Asset Assembly
*   **`SpriteSheetBuilder`:** Automates the construction of complex, multi-part sprite sheets. It calculates dimensions and selectively draws constituent parts (`_draw_container`, `_draw_fruit`, `_draw_world_art`) sourced from `CropVisualData` rules and precise `SpriteRect` coordinates, outputting a finalized, unified graphic.

## Documentation Generator
The custom AST parser translates Python code directly into Markdown UML.

*   **`UMLVisitor`:** Extends Python's native `ast.NodeVisitor` to traverse source code. It cleanly extracts aliases, classes, methods, and variables, sorting relationships into strict compositions or dependencies.
*   **`UMLCreator`:** Manages the overarching parsing lifecycle. It pre-loads background type libraries to resolve external references, feeds target code into the visitor, and compiles the raw AST data into fully formatted Mermaid syntax (`generate_mermaid`).

<!-- BEGIN_MERMAID: tools_uml -->
```mermaid
classDiagram
    BaseScriptGenerator <|-- DiagramGenerator
    BaseScriptGenerator <|-- EnumGenerator
    BaseScriptGenerator <|-- GhostGenerator
    NodeVisitor <|-- UMLVisitor
    BaseScriptGenerator <|-- UMLGenerator
    UMLCreator *-- UMLVisitor : contains
    ProjectEnv *-- Path : contains
    SpriteSheetBuilder *-- SpriteRect : contains
    EnumGenerator *-- Path : contains
    BaseScriptGenerator *-- Path : contains
    UMLGenerator *-- Path : contains
    CropVisualData *-- SpriteRect : contains
    UMLGenerator *-- UMLCreator : contains
    EnumGenerator *-- EnumDefinition : contains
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
        +target_paths
        -__init__()
        +extract_mod_name()
        +generate_subgraphs_and_links()
        +get_directory_tree()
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