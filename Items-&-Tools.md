# Items & Tools

Items in the simulation are lightweight, strictly data-driven containers. They are explicitly decoupled from Pygame's `Sprite` class to prevent memory bloat when inventories are full.

## Base Item & Subclasses
*   **`Item`:** The base class proxies data directly from the SQLite database (handling `name`, `count`, `stack_size`, `buy_price`, etc.). It manages its own stack logic (`add_to_stack`, `remove_from_stack`).
*   **`FoodItem`:** Extends `Item` to add stamina/energy regeneration upon use.
*   **`SeedItem`:** Extends `Item` to communicate with the environment and spawn `Plant` entities on tilled soil.
*   **`ToolItem`:** Non-consumable items that utilize a Strategy Pattern to execute actions (like tilling with a Hoe or watering with a Can).

## The Factory Pattern
Items are never instantiated directly in the game logic. Instead, the game calls `ItemFactory.create(item_id, count)`. The factory reads the SQLite database, checks the category (Tool, Seed, Crop), and dynamically instantiates the correct subclass.

<!-- BEGIN_MERMAID: items_uml -->
```mermaid
classDiagram
    Item <|-- FoodItem
    Item <|-- SeedItem
    Item <|-- ToolItem
    ItemFactory ..> Item : creates
    class Item {
        +count
        +data
        +image
        +item_id
        +max_water
        +taken
        +to_add
        +water_level
        -__getattr__(attr_name)
        -__init__(item_id, count, preloaded_data)
        +add_to_stack(amount)
        +copy_one()
        +max_stack()
        +remove_from_stack(amount)
        +use(player, target, interactables, group)
    }
    class FoodItem {
        +use(player, target, interactables, group)
    }
    class ItemFactory {
        +data
        +target_class
        +create(item_id, count)
    }
    class SeedItem {
        +plant_id
        +use(player, target, interactables, group)
    }
    class ToolItem {
        +max_water
        +strategy_func
        +t_type
        +water_level
        -__init__(item_id, count, preloaded_data)
        +consume_water()
        +has_water()
        +refill()
        +use(player, target, interactables, group)
    }
```
<!-- END_MERMAID -->