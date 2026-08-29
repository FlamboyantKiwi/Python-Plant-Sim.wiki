# Asset Loading Pipeline

The asset pipeline ensures memory efficiency and crash prevention by strictly decoupling resource fetching from gameplay logic. Rather than objects loading their own images from the disk, the engine relies on a unified caching architecture.

## Asset Loader Diagram
<!-- BEGIN_MERMAID: asset_loaders_uml -->
<!-- END_MERMAID -->

## The Central Hub: AssetLoader
The `AssetLoader` serves as the global resource manager. Gameplay entities never touch the file system; instead, they query this centralized loader, which uses an internal routing dictionary to direct requests to the appropriate specialized sub-group.

## Modular Sub-Groups
Resource processing is divided into highly focused classes that inherit from the universal `AssetGroup` base class. Every subclass automatically receives its own unique `storage` dictionary to cache processed data:

*   **DatabaseGroup:** Maintains the active SQLite connection, serving proxy `ItemData`, `PlantData`, and `ShopData` objects.
*   **EntityGroup:** Automatically slices raw character spritesheets into multi-dimensional dictionaries, mapping them securely by `EntityState` and `Direction` enums.
*   **TileGroup:** Extracts regional textures from environmental spritesheets and dynamically stitches them together to support the marching squares algorithm.
*   **FruitGroup:** Contains specialized logic for combining and caching composite sprites, such as layering crops inside containers or rendering quality-ranked seed bags.

## Caching, Resilience, and Telemetry
A major focus of this architecture is production readiness and developer experience:

*   **Smart Caching:** Textures, fonts, and data configurations are loaded into memory exactly once. Subsequent requests instantly return the cached object, preventing disk-read bottlenecks.
*   **Dynamic Fallbacks:** If an image is missing, the engine intercepts the `FileNotFoundError`. Instead of triggering a hard crash, it paints a dynamic fallback texture (such as a generic colored block) so gameplay and testing can continue uninterrupted.
*   **Terminal Telemetry:** The pipeline provides transparent diagnostic feedback during the boot sequence. Missing assets immediately trigger a brightly formatted error log (utilizing `\u001b[91m` terminal formatting), while successful subsystem loads register as a clean `\u001b[92m` success block.
*   **Executable Support:** Path resolution dynamically leverages `sys._MEIPASS` so assets are reliably located even when the game is packaged into a standalone PyInstaller executable.


