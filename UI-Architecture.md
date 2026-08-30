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
    UIElement <|-- TextBox
    Sprite <|-- UIElement
    UIElement <|-- StateElement
    Button <|-- Slot
    UIElement <|-- ProgressBar
    StateElement <|-- Button
    Slot *-- Item : contains
    class Item {
        <<EXTERNAL>>
    }
    class Sprite {
        <<EXTERNAL>>
    }
    class TextBox {
        -_text
        +align
        +anchor_point
        +config
        +current_val
        +is_visible
        +new_text
        +text_getter
        +text_rect
        +text_surf
        -__init__(rect, text, text_getter, config, align, surface)
        -_render_text()
        +draw(screen)
        +set_text(new_text)
        +update(mouse_pos)
    }
    class UIElement {
        +image
        +is_visible
        +rect
        -__init__(rect, surface)
        +copy_image()
        +draw(screen)
        +handle_click()
        +is_click(mouse_pos)
        +update(mouse_pos)
    }
    class StateElement {
        +image
        +is_active
        +is_hovered
        -__init__(rect, base_visual)
        +update(mouse_pos)
    }
    class Slot {
        +current_count
        +index
        +info_text
        +item
        +item_rect
        +last_count
        +price
        -__init__(rect, index, base_visual)
        -_update_text()
        +draw(screen)
        +set_item(item)
        +set_price(price)
        +update(mouse_pos)
    }
    class ProgressBar {
        -_cached_size
        -_fill_surface_base
        +alignment
        +anchor_point
        +bg_element
        +dynamic_size
        +fill_element
        +is_horizontal
        +new_h
        +new_w
        +percentage
        +ratio
        +val
        +value_getter
        -__init__(rect, bg_element, fill_element, percentage, value_getter, alignment, is_horizontal)
        -_update_fill_rect()
        +draw(screen)
        +update(mouse_pos)
    }
    class Button {
        +content
        +function
        -__getattr__(attr)
        -__init__(rect, function, base_visual, content)
        +draw(screen)
        +handle_click()
        +is_click(mouse_pos)
        +update(mouse_pos)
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
    BaseWrapper <|-- TooltipWrapper
    BaseWrapper <|-- FlashWrapper
    BaseWrapper <|-- ShadowWrapper
    BaseWrapper <|-- ImageSwapWrapper
    class BorderWrapper {
        +col
        +surf
        +surf_active
        +surf_hover
        +surf_normal
        -__init__(target, normal_colour, hover_colour, active_colour, thickness)
        -_create_border_surf(colour_name, thickness)
        +draw(screen)
    }
    class TooltipWrapper {
        +hovered_item_name
        +offset
        +tooltip
        -__init__(target, tooltip_box, offset)
        +draw(screen)
        +update(mouse_pos)
    }
    class FlashWrapper {
        +flash_timer
        +interval
        +is_blank
        +is_flashing
        -__init__(target, interval)
        +draw(screen)
        +start_flash()
        +stop_flash()
        +update()
    }
    class ShadowWrapper {
        -_last_getter_text
        +cached_shadow_surf
        +current_text
        +new_text_str
        +offset
        +shadow_config_data
        +shadow_rect
        -__init__(target, offset, shadow_config)
        -_render_shadow(text)
        +draw(screen)
        +set_text(new_text)
        +update(mouse_pos)
    }
    class BaseWrapper {
        +target
        -__getattr__(attr)
        -__init__(target)
        -__setattr__(attr, value)
        +draw(screen)
        +update()
    }
    class ImageSwapWrapper {
        +surf_active
        +surf_hover
        +surf_normal
        -__init__(target, surf_normal, surf_hover, surf_active)
        +update(mouse_pos)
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
    UIFactory ..> ShadowTextBox : creates
    UIFactory ..> UIElement : creates
    UIFactory ..> BorderSlot : creates
    UIFactory ..> ProgressBar : creates
    UIFactory ..> BorderButton : creates
    UIFactory ..> InventoryUI : creates
    UIFactory ..> Slot : creates
    UIFactory ..> TooltipWrapper : creates
    UIFactory ..> Button : creates
    UIFactory ..> FlashTextBox : creates
    UIFactory ..> TextBox : creates
    class BorderButton {
        <<EXTERNAL>>
    }
    class BorderSlot {
        <<EXTERNAL>>
    }
    class Button {
        <<EXTERNAL>>
    }
    class FlashTextBox {
        <<EXTERNAL>>
    }
    class InventoryUI {
        <<EXTERNAL>>
    }
    class ProgressBar {
        <<EXTERNAL>>
    }
    class ShadowTextBox {
        <<EXTERNAL>>
    }
    class Slot {
        <<EXTERNAL>>
    }
    class TextBox {
        <<EXTERNAL>>
    }
    class TooltipWrapper {
        <<EXTERNAL>>
    }
    class UIElement {
        <<EXTERNAL>>
    }
    class UIFactory {
        +base_button
        +base_inventory_ui
        +base_slot
        +base_text
        +bg_element
        +elements
        +fill_element
        +flashing_text
        +items_kwargs
        +merged_kwargs
        +rect
        +shadow_text
        +start_x
        +start_y
        +surf
        +surf_active
        +surf_hover
        +surf_normal
        +text_element
        +tooltip_box
        +total_height
        +total_items
        +v_base
        +v_normal
        -_create_solid_surf(size, colour_name)
        +bordered_slot(rect, index)
        +bordered_text_button(rect, text, function, config, bg_colour, border_colour, hover_colour, active_colour, thickness)
        +bubble_text(rect, text, text_getter, config, shadow_config, shadow_offset, align, bg_surface)
        +bubble_text_button(rect, text, function, config, shadow_config, shadow_offset, bg_colour, border_colour, hover_colour, active_colour, thickness)
        +button(rect, text, function, config)
        +color_swap_text_button(rect, text, function, config, bg_normal, bg_hover, bg_active)
        +create_grid(factory, start_pos, columns, item_size, gap, data)
        +create_vertical_stack(factory, center_pos, item_size, gap, data)
        +flashing_text(rect, text, text_getter, interval, config, align, auto_start)
        +image_element(rect, image_file)
        +inventory_ui(rect, inventory_data, columns, slot_size, padding)
        +inventory_with_tooltip(rect, inventory_data, columns, slot_size, padding, tooltip_config, tooltip_offset)
        +progress_bar(rect, percentage, value_getter, fill_colour, bg_colour, alignment, is_horizontal)
        +slot(rect, index, bg_colour, image_file)
        +solid_element(rect, colour)
        +static_border_element(rect, colour, border_colour, thickness)
        +text(rect, text, text_getter, config, align)
    }
```
<!-- END_MERMAID -->