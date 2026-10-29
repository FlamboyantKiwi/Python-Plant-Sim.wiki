# Flora & Fauna

The environment is populated by interactive plants and autonomous animals, managed by their own centralized factories.

## Agriculture (`Plant`)
Plants are state-driven entities rooted to specific grid coordinates.
*   **Data-Driven Growth:** They rely on a `PlantData` proxy to determine their growth times, harvest yields, and whether they regrow (like berries) or act as solid obstacles (like trees).
*   **Visual Updates:** Plants independently manage their own spritesheet slicing, updating their visual stage as their `age` progresses.

## Livestock (`Animal`)
**Note:** While the structure has been created, animals haven't been implemented yet

Animals will operate via autonomous state machines. They will track their own grid position and type, eventually transitioning between wandering, eating, and sleeping based on time of day.

## Generation
Both systems utilize the Factory pattern (`PlantFactory`, `AnimalFactory`) to cleanly abstract the instantiation and database querying logic away from the active game loops.

<!-- BEGIN_MERMAID: nature_base_uml.md -->
```mermaid
classDiagram
    Entity <|-- Plant
    Sprite <|-- Entity
    Entity <|-- MovingEntity
    MovingEntity *-- Num : contains
    MovingEntity *-- EntityState : contains
    Entity *-- Tile : contains
    MovingEntity *-- Direction : contains
    Plant *-- PlantData : contains
    class Direction {
        <<TYPE>>
        +DOWN
        +LEFT
        +RIGHT
        +UP
    }
    class EntityState {
        <<TYPE>>
        +IDLE
        +RUN
        +WALK
    }
    class Num {
        <<EXTERNAL>>
    }
    class PlantData {
        <<TYPE>>
        +grow_time
        +harvest_item
        +image_rect
        +image_stages
        +is_tree
        +name
        +regrows
        +get_stage_index()
    }
    class Sprite {
        <<EXTERNAL>>
    }
    class Tile {
        <<EXTERNAL>>
    }
    class Animal {
        +pos
        +type
        -__init__()
    }
    class Plant {
        +age
        +data
        +days_old
        +hitbox
        +hitbox_scale
        +image
        +is_harvested
        +obstructed
        +plant_id
        +rect
        -__init__()
        -_get_current_image()
        +grow()
        +harvest()
        +is_dead()
        +on_interact()
        +till()
        +update_visuals()
    }
    class PlantFactory {
        +create()
    }
    class Entity {
        +hitbox
        +hitbox_offset
        +image
        +rect
        +tile
        -__init__()
        -_calculate_hitbox()
        +draw()
        +on_interact()
        +sync_rect_to_hitbox()
        +till()
    }
    class MovingEntity {
        +base_speed
        +current_speed
        +direction
        +facing
        +pos
        +state
        -__init__()
        -_hitbox_collide()
        +check_horizontal()
        +check_vertical()
        +finalize_movement()
        +move()
    }
```
<!-- END_MERMAID -->