# Inventory & Shop UI

The inventory and shop systems build directly upon the core UI architecture. By extending the base `UIElement`, these complex menus act as composite containers that manage multiple nested sub-elements (such as layout grids and individual slots) while maintaining seamless bindings to backend data models.

## Inventory UI
The `InventoryUI` class acts as the primary visual wrapper for the player's internal item storage. Instead of manually drawing items, it acts as a manager for a collection of nested elements.

*   **Data Binding:** It maintains a direct reference to the `data` (the external `Inventory` object) to ensure the visual representation always mirrors the backend state.
*   **Slot Management:** It holds a collection of `slots` (individual `Slot` UI components) and delegates the core interaction loop through its `click()`, `is_click()`, and `update()` methods.
*   **Dynamic Tooltips:** It integrates a `tooltip` system that can interpret the underlying item data within a slot and display contextual information when hovered over during the `update()` cycle.

---

## Shop Menu
The `ShopMenu` is a comprehensive, toggleable interface (`is_open`) that facilitates transactions between the player and the game world. It leverages heavy composition to build a complete storefront window.

*   **Visual Assembly:** The menu constructs itself using a `background` element, a `title_box`, and a structured `ui_grid` to neatly organize the items for sale.
*   **Data Driven:** The menu's contents are dictated by injected `ShopData`, a strictly defined type that provides the `store_name` and a list of `items_ids` available at that specific vendor.
*   **Initialization:** The `populate_shop()` method reads the `ShopData` and dynamically instantiates the necessary UI elements within the grid.
*   **Transaction Logic:** To safely process purchases, it tracks the player's `inventory_data` (to ensure they have space) and utilizes a `money_getter` lambda to check real-time funds. When a player interacts with a shop slot, `try_buy_item()` validates the requirements and fires a `buy_callback` to finalize the transaction.


## Diagram
<!-- BEGIN_MERMAID: inventory_uml.md -->
```mermaid
classDiagram
    GameState <|-- BaseUIState
    BaseUIState <|-- CharacterSelectState
    BaseUIState <|-- HUD
    BaseUIState <|-- MenuState
    GameState <|-- PlayingState
    BaseUIState <|-- SettingsState
    BaseUIState <|-- ShopState
    BaseUIState *-- UIElement : contains
    GameState ..> StateID : uses
    class StateID {
        <<EXTERNAL>>
    }
    class UIElement {
        <<EXTERNAL>>
    }
    class BaseUIState {
        +back_button
        +background
        +btn
        +click_exit
        +colour
        +draw_bg
        +mouse_pos
        +panel
        +rect
        +suppress_update
        +transparent
        +ui_group
        -__init__(game, bg_colour, back_button, click_exit)
        +add_back_button(x, y, width, height, text)
        +draw(screen)
        +handle_event(event)
        +on_left_click(pos)
        +update(dt, is_paused)
    }
    class CharacterSelectState {
        +btns
        +char_data
        +state_id
        +title_rect
        -__init__(game)
        +select_character(character_type)
    }
    class GameState {
        <<ABSTRACT>>
        +back_button
        +game
        +key_binds
        +mouse_binds
        +state_id
        +suppress_update
        +transparent
        -__init__(game)
        -__init_subclass__()
        +draw(screen)
        +enter_state()
        +exit_state()
        +handle_event(event)
        +on_left_click(pos)
        +on_middle_click(pos)
        +on_right_click(pos)
        +update(dt, is_paused)
    }
    class HUD {
        +button_data
        +hud_buttons
        +mouse_pos
        +player
        +shop_data
        +state_id
        +suppress_update
        +transparent
        -__init__(game, player)
        +draw(screen)
        +escape()
        +handle_event(event)
        +open_settings()
        +player_open_shop()
        +update(dt, is_paused)
    }
    class MenuState {
        +btns
        +menu_actions
        +state_id
        +suppress_update
        +title_rect
        -__init__(game)
    }
    class PlayingState {
        +all_sprites
        +collidables
        +hud
        +interactables
        +key_binds
        +level
        +plant_group
        +player
        +shop_data
        +state_id
        +suppress_update
        +transparent
        -__init__(game, character_type)
        +draw(screen)
        +handle_event(event)
        +on_left_click(pos)
        +on_right_click(pos)
        +open_shop(shop_id)
        +update(dt, is_paused)
    }
    class SettingsState {
        +panel
        +placeholder_rect
        +state_id
        +suppress_update
        +title_rect
        -__init__(game)
    }
    class ShopState {
        +cost
        +panel
        +player
        +player_item
        +shop_menu
        +state_id
        -__init__(game, player, shop_data)
        -_handle_purchase(item)
        +on_right_click(pos)
    }
```
<!-- END_MERMAID -->