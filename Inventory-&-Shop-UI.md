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
    UIElement <|-- InventoryUI
    UIElement <|-- ShopMenu
    ShopMenu *-- UIElement : contains
    ShopMenu *-- ShopData : contains
    ShopMenu *-- Inventory : contains
    InventoryUI *-- Inventory : contains
    InventoryUI *-- Slot : contains
    class Inventory {
        <<EXTERNAL>>
    }
    class ShopData {
        <<TYPE>>
        +items_ids
        +store_name
    }
    class Slot {
        <<EXTERNAL>>
    }
    class UIElement {
        <<EXTERNAL>>
    }
    class InventoryUI {
        +data
        +slots
        +tooltip
        -__init__()
        +click()
        +draw()
        +is_click()
        +update()
    }
    class ShopMenu {
        +background
        +buy_callback
        +inventory_data
        +is_open
        +money_getter
        +shop_data
        +title_box
        +ui_grid
        -__init__()
        +draw()
        +handle_click()
        +is_click()
        +populate_shop()
        +try_buy_item()
        +update()
    }
```
<!-- END_MERMAID -->