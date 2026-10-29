# Tile System Framework
The physical terrain is built using a programming concept called a "factory pattern." Simply put, instead of manually coding the rules for every single square on the map, the game uses a smart master blueprint. When the game builds the world, it looks at a spot, reads what belongs there, and automatically assigns the correct physical rules and behaviors.

## The `Tile` (Master Blueprint)
This is the foundation for all terrain. It holds basic information like where the tile is located on the grid and what graphic it should display. It contains a smart `create` factory method that reads a keyword/type (like `WATER` or `DIRT`) and automatically builds the correct, specialized tile for that exact location.

## The `GroundTile` (Farming Surface)
This specialized tile handles all the crop and farming mechanics. It keeps track of whether a space can be plowed (`tillable`), if it has already been hoed (`is_tilled`), and whether it has been watered (`watered`). It handles visual updates for grass and dirt.

## The `WaterTile` (Barrier & Water Source)
A specialized tile for ponds and rivers. Instead of farming logic, its primary job is to act as a solid physical boundary, actively blocking the player and animals from walking through it. It also acts as an interactive water source where players can refill their watering can (to water their crops), and it will eventually support fishing mechanics.

## Dynamic Updating (Live Changes)
The world is fully interactive. If a player uses their hoe on a `GroundTile`, the game instantly changes that spot from grass to dirt. It then automatically triggers a targeted visual refresh, telling the immediate neighboring tiles (and only those neighbors) to recalculate their bitmasking scores. This efficient update ensures the newly formed dirt edges perfectly blend into the surrounding terrain without needing to reload the entire map.

## UML Diagram
<!-- BEGIN_MERMAID: world_uml -->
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