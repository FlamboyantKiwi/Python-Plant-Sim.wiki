# Database Integration Architecture

The database integration system provides a robust, strictly typed mechanism for loading static game data (such as item stats, plant growth stages, and shop inventories) into the engine. Powered by SQLite, it is split into two distinct layers: a low-level connection manager and a high-level asset group that seamlessly interfaces with the rest of the game's asset pipeline.

## Architectural Benefits
Transitioning from hardcoded Python dictionaries to a relational database provides several massive advantages for the engine's scalability:

*   **Decoupled Data Management:** Game designers can tweak balancing (like the 500 `buy_price` of a Wood Axe) directly in the `.db` file without ever touching the core Python logic.
*   **Relational Integrity:** By using structured tables and `FOREIGN KEY` constraints (such as `shop_items` requiring a valid `shop_id` from the `shops` table), the database prevents orphaned data or broken vendor inventories.
*   **Optimized Querying:** The database utilizes pre-compiled SQL `VIEW` structures (like `view_produce`, `view_tools`, and `view_seeds`) to instantly filter and return specific item categories. This means the Python engine doesn't have to waste CPU cycles looping through unrelated items.
*   **Tooling Synergy:** Because the database acts as the single source of truth, offline automation tools (like the `EnumGenerator`) can scan it to automatically generate Python type hints and Enums, guaranteeing that the codebase perfectly matches the stored assets.
## DatabaseManager (The Core Connection)
The `DatabaseManager` handles all direct database I/O and SQL execution. It operates independently of the game loop to manage the raw data connections.

*   **Connection Handling:** It securely manages the database `conn` (connection) and `cursor`, providing methods to `close()` the connection when the game shuts down.
*   **Initialization & Writing:** It is capable of initializing the database structure via `setup_tables()` and inserting new data rows using `insert_record()`.
*   **Data Structure:** The SQLite database utilizes dedicated tables for `items`, `plants`, `shops`, and `shop_items` to organize configuration data. Furthermore, to streamline queries for specific groups, it dynamically creates SQL `VIEW` structures, such as `view_produce` (for crops/fruits), `view_tools` (for tools), and `view_seeds`.
*   **Data Parsing (ORM-style):** Instead of returning raw database rows to the game, it utilizes internal helpers like `_row_to_item()` and `_row_to_plant()` to instantly convert database queries into the strictly typed data structures (e.g., `ItemData`, `PlantData`) required by the engine.
*   **Targeted Retrieval:** It exposes specific public methods like `get_item_data()`, `get_plant_data()`, and `get_items_by_category()` to efficiently query exactly what the engine needs.

## DatabaseGroup (The Asset Interface)
The `DatabaseGroup` acts as a specialized wrapper that integrates the low-level database manager into the larger `AssetLoader` architecture. By inheriting from `AssetGroup`, it conforms to the standard asset loading lifecycle.

*   **Component Composition:** It contains the `DatabaseManager` as a core component (`db`), meaning it handles the database lifecycle on behalf of the engine.
*   **Game-Ready Retrieval:** It exposes simplified getter methods (`get_item()`, `get_plant()`, `get_shop()`) for the game objects to call when they need to look up stats. For example, `get_item('wood_axe')` will correctly retrieve a "Wood Axe" with a `buy_price` of 500.
*   **Safety & Logging:** To prevent hard crashes if the game requests a nonexistent asset, it tracks missing database entries using `missing_ids` and gracefully logs these errors via `_log_missing()`.


## Database Diagram
<!-- BEGIN_MERMAID: database_database_group_uml -->
```mermaid
classDiagram
    AssetGroup <|-- DatabaseGroup
    DatabaseGroup *-- DatabaseManager : component
    class AssetGroup {
        <<EXTERNAL>>
    }
    class DatabaseManager {
        +conn
        +cursor
        -__init__()
        -_row_to_item()
        -_row_to_plant()
        +close()
        +get_item_data()
        +get_items_by_category()
        +get_plant_data()
        +get_shop_data()
        +insert_record()
        +setup_tables()
    }
    class DatabaseGroup {
        +db
        +missing_ids
        -__init__()
        -_log_missing()
        +clean_up()
        +debug_print()
        +get_item()
        +get_plant()
        +get_shop()
        +load()
    }
```
<!-- END_MERMAID -->