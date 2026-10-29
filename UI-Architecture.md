# UI Architecture & Wrappers

The UI system in Python Plant Sim is built around a highly modular, composition-based architecture. Instead of deep, rigid inheritance trees, it relies on simple base elements decorated dynamically by "Wrappers." 

*(Note: Specific inventory grids and shop menus are covered in [[Inventory & Shop UI]]).*

## Core Elements
Elements are the "dumb" visual building blocks of the interface. They occupy screen space and handle basic drawing, but rely on the active `GameState` to feed them mouse coordinates and events.

*   **`UIElement`:** The absolute root of all UI components. It holds a physical `pygame.Rect`, an optional `pygame.Surface`, and standard `draw()`, `update()`, and `is_click()` methods.
*   **`StateElement`:** Extends the base element by tracking interaction states (`is_hovered`, `is_active`).
*   **`Button`:** A specialized `StateElement` that executes a callable `function` when clicked and can hold nested `content` (like a `TextBox`).
*   **`TextBox`:** Renders text to a surface. It supports dynamic data injection via a `text_getter` lambda, meaning the text can automatically update itself every frame if the underlying variable changes.
*   **`ProgressBar`:** A reusable, alignment-aware slider that dynamically scales a "fill" element over a "background" element based on a percentage or `value_getter`.

<!-- BEGIN_MERMAID: elements_uml -->
```mermaid
classDiagram
    Sprite <|-- UIElement
    StateElement <|-- Button
    UIElement <|-- ProgressBar
    Button <|-- Slot
    UIElement <|-- StateElement
    UIElement <|-- TextBox
    Slot *-- TextBox : contains
    Slot *-- Item : contains
    class Item {
        <<EXTERNAL>>
    }
    class Sprite {
        <<EXTERNAL>>
    }
    class UIElement {
        +image
        +is_visible
        +rect
        -__init__()
        +copy_image()
        +draw()
        +handle_click()
        +is_click()
        +update()
    }
    class Button {
        +content
        +function
        -__getattr__()
        -__init__()
        +draw()
        +handle_click()
        +is_click()
        +update()
    }
    class ProgressBar {
        -_cached_size
        -_fill_surface_base
        +alignment
        +bg_element
        +fill_element
        +is_horizontal
        +percentage
        +value_getter
        -__init__()
        -_update_fill_rect()
        +draw()
        +update()
    }
    class Slot {
        +index
        +info_text
        +item
        +last_count
        +price
        -__init__()
        -_update_text()
        +draw()
        +set_item()
        +set_price()
        +update()
    }
    class StateElement {
        +image
        +is_active
        +is_hovered
        -__init__()
        +update()
    }
    class TextBox {
        -_text
        +align
        +config
        +is_visible
        +text_getter
        +text_rect
        +text_surf
        -__init__()
        -_render_text()
        +draw()
        +set_text()
        +update()
    }
```
<!-- END_MERMAID -->

## The Wrapper Pattern
Instead of creating rigid subclasses like `BorderedFlashingButton`, the engine uses the **Decorator Pattern** via Wrappers. Wrappers encapsulate a target `UIElement` and alter its drawing or update logic without changing the underlying class.

*   **`BaseWrapper`:** The magic engine of the UI. It uses Python's `__getattr__` and `__setattr__` dunder methods to intercept calls. If a wrapper doesn't own an attribute, it intelligently routes it down to the `target` element.
*   **`BorderWrapper`:** Dynamically draws colored borders around an element, changing colors based on hover or active states.
*   **`ShadowWrapper`:** Automatically generates and offsets a cached drop-shadow surface behind a `TextBox`.
*   **`FlashWrapper`:** Utilizes the custom `Timer` utility class to blink its target's visibility on and off at set intervals.
*   **`ImageSwapWrapper`:** Swaps the underlying image surface of a `StateElement` based on mouse interaction.

<!-- BEGIN_MERMAID: wrappers_uml -->
```mermaid
classDiagram
    BaseWrapper <|-- BorderWrapper
    BaseWrapper <|-- FlashWrapper
    BaseWrapper <|-- ImageSwapWrapper
    BaseWrapper <|-- ShadowWrapper
    BaseWrapper <|-- TooltipWrapper
    FlashWrapper *-- Timer : contains
    class Timer {
        <<EXTERNAL>>
    }
    class BaseWrapper {
        +target
        -__getattr__()
        -__init__()
        -__setattr__()
        +draw()
        +update()
    }
    class BorderWrapper {
        +surf_active
        +surf_hover
        +surf_normal
        -__init__()
        -_create_border_surf()
        +draw()
    }
    class FlashWrapper {
        +flash_timer
        +interval
        +is_blank
        +is_flashing
        -__init__()
        +draw()
        +start_flash()
        +stop_flash()
        +update()
    }
    class ImageSwapWrapper {
        +surf_active
        +surf_hover
        +surf_normal
        -__init__()
        +update()
    }
    class ShadowWrapper {
        -_last_getter_text
        +cached_shadow_surf
        +offset
        +shadow_config_data
        -__init__()
        -_render_shadow()
        +draw()
        +set_text()
        +update()
    }
    class TooltipWrapper {
        +offset
        +tooltip
        -__init__()
        +draw()
        +update()
    }
```
<!-- END_MERMAID -->

## Assembly & Tooling

### UI Ghosts
Because Wrappers dynamically hijack attributes via `__getattr__`, static type checkers (like Pylance/MyPy) struggle to understand them. The `ui_ghosts.py` file is an auto-generated matrix of empty placeholder classes (e.g., `class BorderButton(BorderWrapper, Button): pass`). The Factory uses `typing.cast()` to label its outputs with these ghosts, tricking IDEs into providing flawless autocomplete for dynamic assemblies.

### `UIFactory`
Because assembling nested elements and wrappers can require extensive boilerplate, the `UIFactory` provides clean, static builder methods. 
*   **Complex Assemblies:** Methods like `UIFactory.bordered_text_button()` instantly assemble a `Button`, nest a `TextBox` inside it, and wrap the entire package in a `BorderWrapper`.
*   **Layout Generators:** Utilities like `create_grid` and `create_vertical_stack` calculate complex alignments (using math from `ui_utils.py`) to spawn perfectly spaced lists of UI elements.

<!-- BEGIN_MERMAID: ui_factory_uml.md -->
```mermaid
classDiagram
    UIFactory *-- InventoryUI : contains
    UIFactory *-- Button : contains
    UIFactory *-- TextBox : contains
    UIFactory *-- FlashWrapper : contains
    class Button {
        <<EXTERNAL>>
    }
    class FlashWrapper {
        <<EXTERNAL>>
    }
    class InventoryUI {
        <<EXTERNAL>>
    }
    class TextBox {
        <<EXTERNAL>>
    }
    class UIFactory {
        -_create_solid_surf()
        +bordered_slot()
        +bordered_text_button()
        +bubble_text()
        +bubble_text_button()
        +button()
        +color_swap_text_button()
        +create_grid()
        +create_vertical_stack()
        +flashing_text()
        +image_element()
        +inventory_ui()
        +inventory_with_tooltip()
        +progress_bar()
        +slot()
        +solid_element()
        +static_border_element()
        +text()
    }
```
<!-- END_MERMAID -->