# Game States & State Management

The core application flow of Python Plant Sim is governed by a **StateStack** pattern. Rather than relying on a rigid `if/else` game loop to dictate what is currently happening on screen, the engine manages a dynamic stack of states. 

This architecture allows the game to seamlessly push, pop, pause, or overlay menus, gameplay, and shop interfaces without hardcoded transitions.

## The StateStack Architecture

At the heart of the engine is the `StateStack` manager. It maintains a Last-In, First-Out (LIFO) list of active states. Every frame, the main game loop delegates the `update(dt)` and `draw(surface)` calls to the stack, which routes them to the active states.

## Game States Diagram
<!-- BEGIN_MERMAID: states_uml -->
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
        <<External>>
    }
    class UIElement {
        <<External>>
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
        <<abstract>>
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

### Core Mechanics
* **Push:** Adds a new state to the top of the stack (e.g., opening a menu).
* **Pop:** Removes the current top state, resuming the state beneath it (e.g., closing a menu).
* **Update & Draw Routing:** By default, only the top state receives input and update ticks. However, states can be configured to allow rendering to "bleed through" to the states below them. This allows a `BaseUIState` (like an inventory or shop menu) to be drawn on top of the active `GameState` without freezing the visual background.

## Input & Event Handling

Instead of every object querying the keyboard independently, input is processed centrally and routed through the stack to ensure only the relevant state reacts to player commands.

* **Event Routing (`handle_event`):** The main loop pulls all raw Pygame events (mouse motion, clicks, key presses) and feeds them to the top-most state. 
* **UI Interception:** If a `BaseUIState` is active, it consumes mouse clicks to drive buttons and drag-and-drop managers. It prevents these events from passing down to the `GameState`, ensuring the player doesn't accidentally swing a tool while clicking a menu button.
* **Action Mapping (Key Binds):** To support key rebinding, the engine decouples physical hardware inputs from logical game actions. Rather than hardcoding a check for `pygame.K_SPACE`, states check for bound actions (e.g., `Action.INTERACT`). 
* **State-Specific Execution:** The `GameState` polls these logical actions during its `update(dt)` tick to apply velocity to the player, trigger animations, or activate the equipped tool based on the current mapping.

## Key Components

### `StateID` Enum
To maintain type safety and avoid raw strings, all states are referenced using the `StateID` enum. The `StateStack` uses these IDs to instantiate and cache states dynamically.

### Base Classes
* **`BaseState`**: The foundational class that all states inherit from. It provides the standard `enter()`, `exit()`, `update(dt)`, and `draw(surface)` interface.
* **`BaseUIState`**: A specialized sub-state used for overlays. It intercepts UI events and stops the game logic underneath from updating (effectively pausing time) while keeping the environment visible.
* **`GameState`**: The primary simulation state where entities, physics, camera movement, and farming mechanics are actively processed.

## Example Flow: Opening a Shop
1. The player interacts with a merchant in the `GameState`.
2. The `GameState` triggers a push request to the `StateStack` with `StateID.SHOP_MENU`.
3. The `StateStack` instantiates the `ShopMenu` (a child of `BaseUIState`) and pushes it to the top.
4. **Update:** Only the `ShopMenu` receives input and delta time updates. The farm pauses.
5. **Draw:** The `StateStack` draws the `GameState` first, then draws the `ShopMenu` over it, creating a seamless overlay.
6. The player presses ESC, the `ShopMenu` pops itself, and the `GameState` instantly resumes.
