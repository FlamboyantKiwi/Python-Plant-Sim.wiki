# Asset Loading Pipeline

The asset pipeline ensures memory efficiency and crash prevention by strictly decoupling resource fetching from gameplay logic. Rather than objects loading their own images from the disk, the engine relies on a unified caching architecture.

## Asset Loader Diagram
<!-- BEGIN_MERMAID: asset_loaders_uml -->
```mermaid
classDiagram
    AssetGroup <|-- SpriteGroup
    SpriteGroup <|-- FruitGroup
    ConfigGroup <|-- TextGroup
    ConfigGroup <|-- ColourGroup
    AssetGroup <|-- ConfigGroup
    SpriteGroup <|-- EntityGroup
    AssetGroup <|-- DatabaseGroup
    SpriteGroup <|-- TileGroup
    SpriteGroup <|-- ToolGroup
    AssetGroup <|-- FontGroup
    AssetGroup <|-- ImageGroup
    SpriteGroup <|-- PlantGroup
    AssetLoader *-- ItemCategory : contains
    EntityGroup *-- SpriteSheet : contains
    AssetLoader *-- TextGroup : contains
    AssetLoader *-- ToolGroup : contains
    AssetLoader *-- PlantGroup : contains
    DatabaseGroup *-- DatabaseManager : component
    AssetLoader *-- DatabaseGroup : contains
    AssetLoader *-- AssetGroup : contains
    AssetLoader *-- FruitGroup : contains
    AssetLoader *-- EntityGroup : contains
    AssetLoader *-- TileGroup : contains
    AssetLoader *-- ColourGroup : contains
    AssetLoader *-- ImageGroup : contains
    AssetLoader *-- FontGroup : contains
    SpriteGroup *-- SpriteSheet : contains
    class DatabaseManager {
        <<EXTERNAL>>
    }
    class ItemCategory {
        <<TYPE>>
        +CROP
        +FRUIT
        +MISC
        +SEED
        +TOOL
    }
    class SpriteGroup {
        +SCALE_FACTOR
        +TILE_SIZE
        +loaded_sheets
        +sheet_files
        -__init__()
        -_get_tight_strip()
        -_iter_rows()
        +debug_print()
        +get_sheet()
    }
    class AssetGroup {
        <<ABSTRACT>>
        +manager
        +raw_data
        +storage
        -__init__()
        +clean_up()
        +debug_print()
        +load()
        +print_line_break()
    }
    class FruitGroup {
        +cache
        +containers
        +seed_bags
        -__init__()
        -_create_strip()
        -_extract_supplies()
        +get()
        +get_seed()
        +load()
    }
    class TextGroup {
        +default
        +get_config()
        +load()
    }
    class ColourGroup {
        +default
        -__init__()
        +get_colour()
        +load()
    }
    class ConfigGroup {
        +default
        +missing
        -__init__()
        +debug_print()
        +get_val()
    }
    class EntityGroup {
        +get_sprite()
        +load()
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
    class TileGroup {
        +build_marching_tile()
        +load()
    }
    class ToolGroup {
        +ITEM_SIZE
        +get()
        +load()
    }
    class FontGroup {
        -__init__()
        +debug_print()
        +get_font()
        +load()
    }
    class SpriteSheet {
        +name
        +path
        +sheet
        -__init__()
        +extract_tiles_by_dimensions()
        +get_image()
    }
    class AssetLoader {
        -_image_routers
        +colours
        +database
        +entities
        +fonts
        +fruits
        +groups
        +images
        +plants
        +text
        +tiles
        +tools
        -__init__()
        -_get_fallback_image()
        +autotile()
        +clean_up()
        +colour()
        +config()
        +debug_assets()
        +font()
        +get_image()
        +get_image_path()
        +item()
        +item_image()
        +load_all()
        +load_image()
        +load_raw_image()
        +plant()
        +shop()
        +sprite()
    }
    class ImageGroup {
        +failures
        -__init__()
        +debug_print()
        +generate_fallback()
        +get_image()
        +load()
    }
    class PlantGroup {
        -_extract_plants()
        +load()
    }
```
<!-- END_MERMAID -->

## The Central Hub: AssetLoader
The `AssetLoader` serves as the global resource manager. Gameplay entities never touch the file system; instead, they query this centralized loader, which uses an internal routing dictionary to direct requests to the appropriate specialized sub-group.

## Modular Sub-Groups
Resource processing is divided into highly focused classes that inherit from the universal `AssetGroup` base class. Every subclass automatically receives its own unique `storage` dictionary to cache processed data:

*   **DatabaseGroup:** Maintains the active SQLite connection, serving proxy `ItemData`, `PlantData`, and `ShopData` objects. This group bridges the asset loader to the [Database Integration](Database-Intergration) architecture, executing efficient relational queries to decouple static balancing and configuration data from core Python execution logic.
*   **EntityGroup:** Automatically slices raw character spritesheets into multi-dimensional dictionaries, mapping them securely by `EntityState` and `Direction` enums. This specialized group supplies multi-directional frame data directly to the `Animal` class within the [Flora & Fauna](Flora-&-Fauna) subsystem, as well as the `Player` class via the AnimationController component detailed in the [Player & Inventory](Player-&-Inventory) subsystem.
*   **TileGroup:** Extracts regional textures from environmental spritesheets and dynamically stitches them together to support the marching squares algorithm, outlined in [World & Tiles](World-&-Tiles).
*   **FruitGroup:** Contains specialized logic for combining and caching composite sprites, such as layering crops inside containers or rendering quality-ranked seed bags. It provides the visual textures for consumable and seed items tied to the FoodItem and SeedItem behaviors outlined in [Items & Tools](Items-&-Tools).

* **PlantGroup:** Manages the targeted asset loading, slicing, and visual frame mapping specifically dedicated to `Plant` entity assets in [Flora & Fauna](Flora-&-Fauna), allowing agricultural crops to independently update their growth stages.

* **ToolGroup:** Focuses on the isolated asset parsing and caching required for tool item images. It delivers the runtime graphics supporting non-consumable equipment driven by the Strategy Pattern as described in [Items & Tools](Items-&-Tools).

## Caching, Resilience, and Telemetry
A major focus of this architecture is production readiness and developer experience:

*   **Smart Caching:** Textures, fonts, and data configurations are loaded into memory exactly once. Subsequent requests instantly return the cached object, preventing disk-read bottlenecks.
*   **Dynamic Fallbacks:** If an image is missing, the engine intercepts the `FileNotFoundError`. Instead of triggering a hard crash, it paints a dynamic fallback texture (such as a generic colored block) so gameplay and testing can continue uninterrupted.
*   **Terminal Telemetry:** The pipeline provides transparent diagnostic feedback during the boot sequence. Missing assets immediately trigger a brightly formatted error log (utilizing `\u001b[91m` terminal formatting), while successful subsystem loads register as a clean `\u001b[92m` success block.
*   **Executable Support:** Path resolution dynamically leverages `sys._MEIPASS` so assets are reliably located even when the game is packaged into a standalone PyInstaller executable.


