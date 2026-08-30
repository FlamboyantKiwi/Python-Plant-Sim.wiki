# Types & Data Models Architecture

The `types` directory functions as the type-safety backbone of the simulation, centralizing immutable enums, data schemas, geometry helpers, and state stack flow control. Because this module is extensive, it is cleanly partitioned into logical subsystems to prevent circular imports and keep definitions decoupled.

## Enums & Identifiers
Enumerations provide strict typing across assets, databases, and gameplay states, eliminating magic strings throughout the engine.
<!-- BEGIN_MERMAID: enums_uml -->
<!-- END_MERMAID -->
*   **Static Categories & States:** `ItemCategory`, `ItemType`, and `ToolType` dictate item logic behaviors, while `Material` and `Quality` handle resource tiers. `StateID` and `EntityState` manage application and animation states, paired with `Direction` and `EntityCategory` for spatial orientation.
<!-- BEGIN_MERMAID: generated_enums_uml -->
<!-- END_MERMAID -->
*   **Automated Code Generation:** Core identification enums (such as `ItemID`, `ShopID`, `PlayerType`, and `FarmAnimalType`) are dynamically created and updated using the `generate_enums.py` tool (`tools/generate_enums.py`).
*   **Schema Synchronization:** Programmatic generation maps directly to database tables and asset folders, removing manual overhead and eliminating string mismatch bugs between the SQLite backend and Python code.

## Data Schemas (Dataclasses & NamedTuples)
Data classes act as strongly-typed proxies translating raw database records or configuration dictionaries into runtime objects.

<!-- BEGIN_MERMAID: data_models_uml -->
<!-- END_MERMAID -->
*   **`ItemData` & `PlantData`:** Map SQLite database schemas into structured economic, growth, and yield rules.
*   **`EntityConfig`:** Bundles spritesheet file lists and `AnimationGrid` definitions for rendering.
*   **`ShopData` & `TextConfig`:** Manage merchant storefront stock lists and font styling rules, with built-in text-rendering utilities.
*   **`StateStack`:** A generic stack implementation managing active game states (`GameState`), handling clean lifecycle hooks (`enter_state`, `exit_state`), update cascades, and transparent overlay rendering.

## Geometry & Layout Helpers
Mathematical structures handle pixel mapping, sprite slicing, and procedural terrain blending.
<!-- BEGIN_MERMAID: geometry_uml -->
<!-- END_MERMAID -->
*   **`SpriteRect` & `ScaleRect`:** Define sub-regions on texture atlases, with `ScaleRect` managing multi-tile bounds.
*   **`AnimationGrid`:** Automatically slices rectangular sheet blocks into multi-directional frame dictionaries.
*   **`MarchingLayout`:** Maps bitmask integers to specific tileset coordinates for seamless procedural terrain auto-tiling.

