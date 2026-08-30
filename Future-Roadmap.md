## Systems & Architecture
* **Save-State Functionality:** Introduce robust save-state functionality utilizing SQLite serialization.  
* **Settings & Customization Menu:** Implement a fully interactive settings UI to manage master volume, audio sliders, and custom keybinding/rebind options.
* **Crafting Architecture:** Build a data-driven crafting and recipe system utilizing the existing SQLite database structure.
* **Audio Engine:** Integrate a centralized audio manager for background music fading and spatial sound effects.
* **Gamepad Support:** Expand the `controls.py` module to dynamically map and support controllers alongside keyboard inputs. 

## Gameplay & Entities
* **Resource Generation & Harvesting:** Spawn interactable trees, boulders, and ore veins (copper, iron, gold) that players can break down for raw materials.
* **Shipping & Monetization:** Introduce a shipping bin or direct-sell merchant mechanic to convert harvested crops and crafted goods into currency.
* **Livestock Integration:** Activate the existing farm animal framework and assets (Bull, Calf, Chick, Lamb, Piglet, Rooster, Sheep, Turkey) with dedicated AI state machines.
* **Advanced AI:** Implement A\* Pathfinding for NPC and Farm Animal behavior.
* **Expanded Tool Interactions:** Implement distinct mechanics and targeted hitboxes for gathering and combat tools (Sword, Bow & Arrow, Dagger, Fishing Rod, Hammer, Pickaxe, Scythe, Shovel, Staff, Watering Can).
* **Dynamic Economy:** Update the general store to feature all seed types and implement a rotating daily stock system.
* **Skill Progression:** Implement an RPG-style leveling system for activities like Farming, Mining, and Combat to unlock new crafting recipes and increase efficiency.
* **Farm Automation:** Allow players to craft mid-to-late game items like sprinklers and auto-feeders to scale up their agricultural output.

## World & Environment
* **Day/Night Cycle:** Introduce an ambient lighting system and time-based environmental states.
* **Seasonal Cycles:** Create dynamic seasons that alter the visual palette, change weather patterns, and dictate which crops can be successfully grown.
* **Advanced Terrain:** Add new procedural tile types, expanded biomes, and unique map generation noise.

## Exploration & Survival
* **Procedural Dungeons:** Generate endless, randomized cave systems and dungeon levels for deeper exploration.
* **Survival Mechanics:** Implement comprehensive Health and Stamina systems to manage player energy and gate continuous actions.
* **Hostile Mobs:** Introduce monster encounters and combat states specifically within the cave and dungeon environments.
* **Death & Respawn:** Create penalty mechanics and a respawn system tied to the new health and combat loops.




* create entity factory