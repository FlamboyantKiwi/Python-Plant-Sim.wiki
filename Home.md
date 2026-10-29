# Python Plant Sim: Architecture & Documentation
Welcome to the official documentation for Python Plant Sim.

This project is a robust, data-driven 2D farming and exploration game built entirely from scratch in Python using the Pygame library. Rather than relying on hard-coded game loops, this project was developed as a technical sandbox to implement advanced software engineering concepts.

Because of the project's scale and the focus on clean software architecture, this Wiki serves as the primary documentation for the repository. It is designed to provide a deep dive into the systems, design patterns, and technical decisions that power the simulation.

## Architectural Highlights
Before diving into the specific modules, here are a few core technical pillars of the project:

* **Data-Driven Architecture & Tooling:** Game data is entirely decoupled from the codebase, with items, plants, and shops stored in a relational SQLite database. To ensure complete type safety and prevent missing-key crashes, a custom Python build script automatically generates strict Enums from the database and asset directories. 

* **Object-Oriented UI Framework:** The custom UI generation system strictly favors composition over inheritance. Dynamic wrappers (like borders, shadows, and tooltips) inject visual behaviors into standard buttons using intelligent attribute routing without creating messy, deep inheritance trees.  

* **Core Engine & State Management:** The main game loop calculates delta time (dt) for smooth, frame-independent updates. The application flow is governed by a StateStack pattern, allowing the engine to seamlessly push, pop, pause, or overlay menus, gameplay, and shop interfaces without hardcoded transitions.  

* **Algorithmic Terrain Generation:** The environment relies on procedural generation rather than static maps. It uses a dynamic Node Map and a 9-node Marching Squares algorithm to perfectly calculate terrain borders and blend textures on the fly.  

* **Production-Ready Resiliency:** The application is wrapped in a global exception handler that catches fatal crashes to output formatted tracebacks instead of silently failing. Furthermore, a globally accessible debug logger provides immediate, scannable terminal feedback using custom ANSI escape codes.

## System Architecture Directory
Use the sidebar or the links below to explore the specific systems that make up the simulation:

*   **[Asset Loading Pipeline](Asset-Loading-Pipeline)** - How the centralized `AssetLoader` ingests, parses, and smartly caches raw data and spritesheets to optimize memory.
*   **[Game States](Game-States)** - The underlying `StateStack` that dictates the flow of the application and allows states to pause, suppress, or draw over one another.
*   **[Tile Generation (ProcGen)](Tiles)** - A deep dive into the math and logic behind the Marching Squares algorithm and dynamic tile rendering.
*   **[Tile System Framework](Tile-System)** - An overview of the object-oriented factory pattern used to manage physical boundaries, interactive farming surfaces, and live environmental updates.
*   **[UI Architecture](UI-Architecture)** - How user interfaces are constructed dynamically using the UI Factory pattern and decoupled wrapper controllers.
* **[Inventory & Shop UI](Inventory-&-Shop-UI)** - Comprehensive overview of inventory grids, item tooltips, and interactive merchant shop menus.
*   **[Database Integration](Database-Intergration)** - Schema and integration details for the SQLite database managing game data, views, and assets.
*   **[Tools & Scripts](Tools-&-Scripts)** - Custom Python utility scripts built to automate development tasks, including auto-generating enums and UI scaffolding.
* **[Types and Data Models](Types-&-Data-Models)** - The type-safety backbone centralizing immutable enums, data schemas, geometry helpers, and state stack control.
* **[Player and Inventory](Player-&-Inventory)** - Combines core physics inheritance with modular controllers, input mapping, and a decoupled data-to-UI inventory pipeline
* **[Items](Items-&-Tools)** - Lightweight, data-driven item containers decoupled from Sprite classes and instantiated via the ItemFactory.
* **[Flora & Fauna](Flora-&-Fauna)** - Architecture governing state-driven plants, crops, trees, and animal frameworks managed through centralized factories.
* **[Custom Sprite Group](Custom-Sprite-Groups)** - Specialized Pygame sprite groups (CameraGroup, PlantGroup, UIGroup) handling custom Y-sorting, spatial lookups, and batch processing.
*   **[Future Roadmap](Future-Roadmap)** - Planned features, architectural upgrades, and upcoming gameplay mechanics.

# Getting Started
To run the project locally, you only need Python 3 installed. The only external dependency is Pygame.  

```Bash
pip install pygame
git clone https://github.com/FlamboyantKiwi/Python-Plant-Sim.git
cd Python-Plant-Sim
python main.py
```

## Controls
* W, A, S, D or Arrow Keys: Move character
* Left Shift: Sprint
* Spacebar: Interact / Use Item (Tills soil, plants seeds, etc.)
* 1 - 8: Select Inventory Hotbar Slot
* P: Open Shop Menu
* ESC: Close Menus / Back
* Left Click: Drag and drop inventory items, click UI buttons.
* Right Click: Print a full asset loader debug report to the terminal.
