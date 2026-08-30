# Future Roadmap: Phased Implementation

## Phase 1: Engine Foundations & Core Architecture
*Establishes the foundational engine frameworks required for subsequent gameplay features.*

* **Animal & NPC Factory:** Build the architectural pattern for instantiating dynamic characters and livestock.
* **Survival Mechanics:** Implement comprehensive Health and Stamina systems to manage player energy and gate continuous actions.
* **Gamepad Support:** Expand the `controls.py` module to dynamically map and support controllers alongside keyboard inputs.
* **Settings & Customization Menu:** Implement a fully interactive settings UI to manage master volume, audio sliders, and custom keybinding/rebind options.
* **Audio Engine:** Integrate a centralized audio manager for background music fading and spatial sound effects.

* **Procedural Resource Generation:** Procedurally spawn trees, boulders, ore and plants (and later animals) into the world. 

## Phase 2: Environment & Core Gameplay Loops
*Populates the world with interactable elements and establishes the primary gameplay loop.*
* **Continued Resource Harvesting:** Make trees, boulders, and ore veins (copper, iron, gold) interact-able, so that players can break down for raw materials. *(Requires Procedural Resource Generation)*
* **Advanced Terrain:** Add new procedural tile types, expanded biomes, and unique map generation noise.
* **Expanded Tool Interactions:** Implement distinct mechanics and better targeted hitboxes for gathering and combat tools (Sword, Bow & Arrow, Dagger, Fishing Rod, Hammer, Pickaxe, Scythe, Shovel, Staff, Watering Can). *(Requires: Survival Mechanics, Resource Generation)*
* **Day/Night Cycle:** Introduce an ambient lighting system and time-based environmental states.

## Phase 3: Advanced Systems & Economy
*Expands the game's depth by introducing crafting, commerce, and complex entity behaviors.*

* **Crafting Architecture:** Build a data-driven crafting and recipe system utilizing the existing SQLite database structure. *(Requires: Resource Harvesting)*
* **Shipping & Monetization:** Introduce a shipping bin or direct-sell merchant mechanic to convert harvested crops and crafted goods into currency.
* **Dynamic Economy:** Update the general store to feature all seed types and implement a rotating daily stock system. *(Requires: Shipping & Monetization)*
* **Advanced AI:** Implement A\* Pathfinding for NPC and Farm Animal behavior.
* **Livestock Integration:** Activate the existing farm animal framework and assets (Bull, Calf, Chick, Lamb, Piglet, Rooster, Sheep, Turkey) with dedicated AI state machines. *(Requires: Entity Factory, Advanced AI)*
* **Seasonal Cycles:** Create dynamic seasons that alter the visual palette, change weather patterns, and dictate which crops can be successfully grown. *(Requires: Day/Night Cycle)*

## Phase 4: Deep Content & Meta-Progression
*Leverages foundational systems to provide late-game depth, meta-progression, and challenge.*

* **Procedural Dungeons:** Generate endless, randomized cave systems and dungeon levels for deeper exploration. *(Requires: Advanced Terrain)*
* **Hostile Mobs:** Introduce monster encounters and combat states specifically within the cave and dungeon environments. *(Requires: Entity Factory, Advanced AI, Procedural Dungeons)*
* **Death & Respawn:** Create penalty mechanics and a respawn system tied to the new health and combat loops. *(Requires: Survival Mechanics, Hostile Mobs)*
* **Skill Progression:** Implement an RPG-style leveling system for activities like Farming, Mining, and Combat to unlock new crafting recipes and increase efficiency. *(Requires: Crafting, Core Gameplay Loops)*
* **Farm Automation:** Allow players to craft mid-to-late game items like sprinklers and auto-feeders to scale up their agricultural output. *(Requires: Crafting, Skill Progression)*
* **Save-State Functionality:** Introduce robust save-state functionality utilizing SQLite serialization. *(Requires: All core data structures finalized)*