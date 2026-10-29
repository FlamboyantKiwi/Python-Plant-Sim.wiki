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
    PlayingState *-- Level : contains
    BaseUIState *-- UIGroup : contains
    BaseUIState *-- UIElement : contains
    PlayingState *-- PlantGroup : contains
    PlayingState *-- HUD : contains
    PlayingState *-- Player : contains
    ShopState *-- ShopMenu : contains
    PlayingState *-- CameraGroup : contains
    GameState ..> StateID : uses
    class CameraGroup {
        <<EXTERNAL>>
    }
    class Level {
        <<EXTERNAL>>
    }
    class PlantGroup {
        <<EXTERNAL>>
    }
    class Player {
        <<EXTERNAL>>
    }
    class ShopMenu {
        <<EXTERNAL>>
    }
    class StateID {
        <<TYPE>>
        +CHAR_SELECT
        +HUD
        +MENU
        +PLAYING
        +SETTINGS
        +SHOP
    }
    class UIElement {
        <<EXTERNAL>>
    }
    class UIGroup {
        <<EXTERNAL>>
    }
    class BaseUIState {
        +back_button
        +background
        +click_exit
        +colour
        +draw_bg
        +panel
        +suppress_update
        +transparent
        +ui_group
        -__init__()
        +add_back_button()
        +draw()
        +handle_event()
        +on_left_click()
        +update()
    }
    class CharacterSelectState {
        +state_id
        -__init__()
        +select_character()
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
        -__init__()
        -__init_subclass__()
        +draw()
        +enter_state()
        +exit_state()
        +handle_event()
        +on_left_click()
        +on_middle_click()
        +on_right_click()
        +update()
    }
    class HUD {
        +player
        +state_id
        +suppress_update
        +transparent
        -__init__()
        +draw()
        +escape()
        +handle_event()
        +open_settings()
        +player_open_shop()
        +update()
    }
    class MenuState {
        +menu_actions
        +state_id
        +suppress_update
        -__init__()
    }
    class PlayingState {
        +all_sprites
        +hud
        +key_binds
        +level
        +plant_group
        +player
        +state_id
        +suppress_update
        +transparent
        -__init__()
        +draw()
        +handle_event()
        +on_left_click()
        +on_right_click()
        +open_shop()
        +update()
    }
    class SettingsState {
        +panel
        +state_id
        +suppress_update
        -__init__()
    }
    class ShopState {
        +panel
        +player
        +shop_menu
        +state_id
        -__init__()
        -_handle_purchase()
        +on_right_click()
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
