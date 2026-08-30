# Types & Data Models Architecture

The `types` directory functions as the type-safety backbone of the simulation, centralizing immutable enums, data schemas, geometry helpers, and state stack flow control. Because this module is extensive, it is cleanly partitioned into logical subsystems to prevent circular imports and keep definitions decoupled.

## Enums & Identifiers
Enumerations provide strict typing across assets, databases, and gameplay states, eliminating magic strings throughout the engine.
<!-- BEGIN_MERMAID: enums_uml -->
```mermaid
classDiagram
    class StateID {
        +CHAR_SELECT
        +HUD
        +MENU
        +PLAYING
        +SETTINGS
        +SHOP
    }
    class EntityState {
        +IDLE
        +RUN
        +WALK
    }
    class Direction {
        +DOWN
        +LEFT
        +RIGHT
        +UP
    }
    class EntityCategory {
        +FARM_ANIMALS
        +NPC
        +PLAYER
    }
    class ItemType {
        +AXE
        +BOW
        +COPPER
        +CROP
        +DAGGER
        +FRUIT
        +GENERIC
        +GOLD
        +HAMMER
        +HOE
        +IRON
        +PICKAXE
        +ROD
        +SCYTHE
        +SEED
        +SHOVEL
        +STAFF
        +STONE
        +SWORD
        +TOOL
        +WATERING_CAN
        +WOOD
        +category
        +use_id
        -__init__()
    }
    class ItemCategory {
        +CROP
        +FRUIT
        +MISC
        +SEED
        +TOOL
    }
    class ToolType {
        +AXE
        +BOW
        +DAGGER
        +GENERIC
        +HAMMER
        +HOE
        +PICKAXE
        +ROD
        +SCYTHE
        +SHOVEL
        +STAFF
        +SWORD
        +WATER
    }
    class Material {
        +COPPER
        +GOLD
        +IRON
        +WOOD
    }
    class Quality {
        +BRONZE
        +GOLD
        +SILVER
    }
    class FontType {
        +HUD
        +SLOT
    }
```
<!-- END_MERMAID -->
*   **Static Categories & States:** `ItemCategory`, `ItemType`, and `ToolType` dictate item logic behaviors, while `Material` and `Quality` handle resource tiers. `StateID` and `EntityState` manage application and animation states, paired with `Direction` and `EntityCategory` for spatial orientation.
<!-- BEGIN_MERMAID: generated_enums_uml -->
```mermaid
classDiagram
    class ItemID {
        +APPLE
        +APPLE_SEEDS
        +BANANA
        +BANANA_SEEDS
        +BEET
        +BEET_SEEDS
        +CABBAGE
        +CABBAGE_SEEDS
        +CAULIFLOWER
        +CAULIFLOWER_SEEDS
        +CHESTNUT_MUSHROOM
        +CHESTNUT_MUSHROOM_SEEDS
        +COCONUT
        +COCONUT_SEEDS
        +COPPER
        +COPPER_ARROW
        +COPPER_AXE
        +COPPER_BOW
        +COPPER_DAGGER
        +COPPER_FISHING_ROD
        +COPPER_HAMMER
        +COPPER_HOE
        +COPPER_PICKAXE
        +COPPER_SCYTHE
        +COPPER_SHOVEL
        +COPPER_STAFF
        +COPPER_SWORD
        +COPPER_WATERING_CAN
        +CORN
        +CORN_SEEDS
        +CUCUMBER
        +CUCUMBER_SEEDS
        +GOLD
        +GOLD_ARROW
        +GOLD_AXE
        +GOLD_BOW
        +GOLD_DAGGER
        +GOLD_FISHING_ROD
        +GOLD_HAMMER
        +GOLD_HOE
        +GOLD_PICKAXE
        +GOLD_SCYTHE
        +GOLD_SHOVEL
        +GOLD_STAFF
        +GOLD_SWORD
        +GOLD_WATERING_CAN
        +GRAPE
        +GRAPE_SEEDS
        +GREEN_BEAN
        +GREEN_BEAN_SEEDS
        +IRON
        +IRON_ARROW
        +IRON_AXE
        +IRON_BOW
        +IRON_DAGGER
        +IRON_FISHING_ROD
        +IRON_HAMMER
        +IRON_HOE
        +IRON_PICKAXE
        +IRON_SCYTHE
        +IRON_SHOVEL
        +IRON_STAFF
        +IRON_SWORD
        +IRON_WATERING_CAN
        +LEMON
        +LEMON_SEEDS
        +MELON
        +MELON_SEEDS
        +MUSHROOM
        +MUSHROOM_SEEDS
        +ONION
        +ONION_SEEDS
        +PINEAPPLE
        +PINEAPPLE_SEEDS
        +PLUM
        +PLUM_SEEDS
        +RED_PEPPER
        +RED_PEPPER_SEEDS
        +SQUASH
        +SQUASH_SEEDS
        +SUNFLOWER
        +SUNFLOWER_SEEDS
        +TOMATO
        +TOMATO_SEEDS
        +WHEAT
        +WHEAT_SEEDS
        +WOOD
        +WOOD_ARROW
        +WOOD_AXE
        +WOOD_BOW
        +WOOD_DAGGER
        +WOOD_FISHING_ROD
        +WOOD_HAMMER
        +WOOD_HOE
        +WOOD_PICKAXE
        +WOOD_SCYTHE
        +WOOD_SHOVEL
        +WOOD_STAFF
        +WOOD_SWORD
        +WOOD_WATERING_CAN
    }
    class ShopID {
        +GENERAL_STORE
    }
    class PlayerType {
        +BLUE_BIRD
        +FOX
        +GREY_CAT
        +ORANGE_CAT
        +RACOON
        +WHITE_BIRD
    }
    class FarmAnimalType {
        +BULL
        +CALF
        +CHICK
        +LAMB
        +PIGLET
        +ROOSTER
        +SHEEP
        +TURKEY
    }
```
<!-- END_MERMAID -->
*   **Automated Code Generation:** Core identification enums (such as `ItemID`, `ShopID`, `PlayerType`, and `FarmAnimalType`) are dynamically created and updated using the `generate_enums.py` tool (`tools/generate_enums.py`).
*   **Schema Synchronization:** Programmatic generation maps directly to database tables and asset folders, removing manual overhead and eliminating string mismatch bugs between the SQLite backend and Python code.

## Data Schemas (Dataclasses & NamedTuples)
Data classes act as strongly-typed proxies translating raw database records or configuration dictionaries into runtime objects.

<!-- BEGIN_MERMAID: data_models_uml -->
```mermaid
classDiagram
    NamedTuple <|-- EntityConfig
    EntityConfig *-- EntityState : contains
    ItemData *-- ItemCategory : contains
    EntityConfig *-- AnimationGrid : contains
    PlantData *-- SpriteRect : contains
    TextConfig *-- Colour : contains
    StateStack *-- T : contains
    ItemData *-- ToolType : contains
    class AnimationGrid {
        <<TYPE>>
        -__init__()
        +non_directional()
    }
    class Colour {
        <<EXTERNAL>>
    }
    class EntityState {
        <<TYPE>>
        +IDLE
        +RUN
        +WALK
    }
    class ItemCategory {
        <<TYPE>>
        +CROP
        +FRUIT
        +MISC
        +SEED
        +TOOL
    }
    class NamedTuple {
        <<EXTERNAL>>
    }
    class SpriteRect {
        <<TYPE>>
        +h
        +w
        +x
        +y
    }
    class T {
        <<EXTERNAL>>
    }
    class ToolType {
        <<TYPE>>
        +AXE
        +BOW
        +DAGGER
        +GENERIC
        +HAMMER
        +HOE
        +PICKAXE
        +ROD
        +SCYTHE
        +SHOVEL
        +STAFF
        +SWORD
        +WATER
    }
    class EntityConfig {
        +animations
        +frame_size
        +sheets
        +get_animation()
    }
    class ItemData {
        +buy_price
        +category
        +description
        +energy_gain
        +grow_time
        +image_key
        +max_stack
        +name
        +sell_price
        +stackable
        +tool_type
        +calculate_sell_price()
    }
    class PlantData {
        +grow_time
        +harvest_item
        +image_rect
        +image_stages
        +is_tree
        +name
        +regrows
        +get_stage_index()
    }
    class ShopData {
        +items_ids
        +store_name
    }
    class TextConfig {
        +antialias
        +bold
        +colour
        +italic
        +name
        +size
        +render()
    }
    class StateStack {
        -_stack
        -__init__()
        -__len__()
        +change()
        +draw()
        +peek()
        +pop()
        +push()
        +update()
    }
```
<!-- END_MERMAID -->
*   **`ItemData` & `PlantData`:** Map SQLite database schemas into structured economic, growth, and yield rules.
*   **`EntityConfig`:** Bundles spritesheet file lists and `AnimationGrid` definitions for rendering.
*   **`ShopData` & `TextConfig`:** Manage merchant storefront stock lists and font styling rules, with built-in text-rendering utilities.
*   **`StateStack`:** A generic stack implementation managing active game states (`GameState`), handling clean lifecycle hooks (`enter_state`, `exit_state`), update cascades, and transparent overlay rendering.

## Geometry & Layout Helpers
Mathematical structures handle pixel mapping, sprite slicing, and procedural terrain blending.
<!-- BEGIN_MERMAID: geometry_uml -->
```mermaid
classDiagram
    SpriteRect <|-- ScaleRect
    AnimationGrid *-- SpriteRect : contains
    RectPair *-- SpriteRect : contains
    class SpriteRect {
        +h
        +w
        +x
        +y
    }
    class ScaleRect {
        +tile_h
        +tile_w
    }
    class RectPair {
        +a
        +b
    }
    class AnimationGrid {
        -__init__()
        +non_directional()
    }
    class MarchingLayout {
        +mapping
        +raw_mapping
        -__post_init__()
        +get_variant()
    }
```
<!-- END_MERMAID -->
*   **`SpriteRect` & `ScaleRect`:** Define sub-regions on texture atlases, with `ScaleRect` managing multi-tile bounds.
*   **`AnimationGrid`:** Automatically slices rectangular sheet blocks into multi-directional frame dictionaries.
*   **`MarchingLayout`:** Maps bitmask integers to specific tileset coordinates for seamless procedural terrain auto-tiling.

