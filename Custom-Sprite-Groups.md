# Custom Sprite Groups

Instead of relying solely on Pygame's default `pygame.sprite.Group`, the engine extends these classes to provide strict type hinting, specialized rendering loops, and batch processing for specific entity ecosystems.

## CameraGroup (World Rendering)
The `CameraGroup` manages the active game world's dynamic entities.
*   Calculates a dynamic camera offset to ensure the player remains centered on the screen.
*   Implements Y-Sorting by sorting entities based on the bottom of their hitboxes, ensuring that objects lower on the screen are drawn last so they visually overlap objects behind them.
*   Provides an `entities` property that strictly casts the internal sprite list to `Entity` objects to satisfy static type checkers like Pylance.

## PlantGroup (Agriculture Management)
The `PlantGroup` isolates procedural crops and trees from the standard physics updates.
*   Overrides the standard Pygame `add()` method to strictly ensure only `Plant` instances can be added to the group.
*   Features a `grow_all(amount)` method that efficiently ticks the growth logic for every plant simultaneously.
*   Includes a spatial lookup helper, `get_plant_at_grid(grid_x, grid_y)`, to quickly find specific plants by their exact map coordinates.

## UIGroup (Interface Handler)
The `UIGroup` is specifically designed to handle dynamic UI elements and their wrappers.
*   The overridden `update(mouse_pos)` method broadcasts the current mouse position to all contained elements to drive hover and active state logic.
*   The `handle_event(event)` method intercepts Pygame events, specifically looking for left mouse clicks, and passes them down to the interactable UI elements.
*   Overrides the default `draw()` loop to safely render complex, nested `UIElement` objects.

<!-- BEGIN_MERMAID: groups_uml -->
```mermaid
classDiagram
    Group <|-- CameraGroup
    Group <|-- PlantGroup
    Group <|-- UIGroup
    
    PlantGroup ..> Plant : uses
    UIGroup ..> UIElement : uses
    CameraGroup ..> Entity : uses
    
    class Entity {
        <<EXTERNAL>>
    }
    class Group {
        <<EXTERNAL>>
    }
    class Plant {
        <<EXTERNAL>>
    }
    class UIElement {
        <<EXTERNAL>>
    }
    class CameraGroup {
        +display_surface
        +offset
        +offset_x
        +offset_y
        -__init__()
        +custom_draw(player)
        +entities()
    }
    class PlantGroup {
        -__init__()
        +add()
        +get_plant_at_grid(grid_x, grid_y)
        +grow_all(amount)
        +plants()
    }
    class UIGroup {
        +draw(surface, bgsurf, special_flags)
        +elements()
        +handle_event(event)
        +update(mouse_pos)
    }