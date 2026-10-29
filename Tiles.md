# World & Terrain Architecture
The `world` module is the backbone of the game's environment. It handles map generation, grid-based positioning and how players and (in future) animals interact with the map and different farming surfaces.

An Overview of how a single terrain tile is generated:
``` mermaid
graph TD
    A[Scan 9 Invisible Nodes] --> B[Divide into Four Quarters]
    B --> C[Calculate 0-15 ID Number]

    %% Database / Lookup
    C --> D[(Check MarchingLayout config)]
    
    %% Data Retrieval (Input/Output)
    D --> E[/Fetch Graphic Piece from Tileset/]
    
    %% Data Manipulation / Preparation
    E --> F{{Transform: Spin or Flip Graphic}}
    
    %% Pill shape for End Point
    F --> G([Stamp to Blank Tile Surface])

    %% Clickable Links to Markdown Headers
    click A "#building-the-physical-world" "Jump to Building the Physical World"
    click B "#the-four-quarters" "Jump to The Four Quarters"
    click C "#neighbor-bitmasking" "Jump to Neighbor Bitmasking"
    click D "#the-marchinglayout-mapping" "Jump to MarchingLayout Mapping"
    click E "#dynamic-assembly-building-the-final-tile" "Jump to Dynamic Assembly"
    click F "#dynamic-assembly-building-the-final-tile" "Jump to Dynamic Assembly"
    click G "#dynamic-assembly-building-the-final-tile" "Jump to Dynamic Assembly"
```

## Level & Map Generation
The `Level` class is the main manager for the environment. Before the player ever sees the world, the engine goes through a multi-step process to build it naturally.

### The Grid System
Behind the scenes, the game uses an efficient structural grid to manage where things are. It tracks the world using three core lists: `node_map`, `tile_grid`, and a strictly typed `all_tiles` list. This layout ensures that things like collision detection and game updates remain incredibly fast.

### Nodes vs. Tiles
Think of the map not as a grid of physical squares, but as a web of invisible data points called nodes.

* **The Oversized Grid:** To build a playable map that is 20x20 tiles in size, the engine first generates a 22x22 grid of underlying nodes. It makes the node map slightly larger because tiles on the very edge still need invisible neighbors to tell them how to draw their borders.

* **Layering the Noise:** To populate the world, the engine places a diverse mix of biomes (grass, dirt patches, and ponds). It then applies mathematical "noise" (controlled randomness) to the boundaries. This breaks apart perfect geometric circles or squares so that shorelines and dirt patches look rough, jagged, and organically formed.

## Building the Physical World
Once the invisible nodes are laid out, the `generate_level` method turns them into the physical map.

The engine acts like a scanner, moving across the node map one step at a time. To build a single tile, it looks at a center node and its surrounding neighbors (a 3x3 grid). It calculates the status of these 9 nodes to figure out exactly which terrain graphic and physical tile type to spawn. Once that spot is built, it slides one space over to build the next one.

**The 9-Node Index Grid:**
| 0 | 1 | 2 |
| :--: | :--: | :--: |
| **3** | **4** | **5** |
| **6** | **7** | **8** |

## Procedural Terrain Blending (Marching Tiles)
To make the borders between different terrain types (like grass, dirt, and water) look smooth and natural, the game uses a clever puzzle-solving technique called "Marching Squares" (or bitmasking). Instead of requiring a massive spritesheet for every possible terrain shape (curve, edge, and corner) the game dynamically assembles these tiles on the fly.

### The Four Quarters
When the game needs to draw a new terrain tile, the `build_marching_tile` method starts with an empty, transparent square. It divides this block into four equal quarters: Top-Left, Top-Right, Bottom-Left, and Bottom-Right. Each quarter focuses on its own small 2x2 area of the 9-node invisible grid for this tile:
<p align="center">
<img src="images/Four_Quadrants.svg" width="60%">
</p>

### Neighbor Bitmasking
To figure out what shape to draw, the engine looks at the 9 invisible nodes surrounding the tile. However, each quarter only focuses on its own four specific corners.

Each of these four corners is assigned a unique point value: `1, 2, 4, 8`. If a corner touches the terrain (meaning it is active), it adds its points to the total score. If it is empty, it adds 0. By adding these numbers together, the game generates a unique ID number (between 0 and 15) that perfectly describes the exact shape of the terrain in that spot:

  > `Mask = (Node[A] * 1) + (Node[B] * 2) + (Node[C] * 4) + (Node[D] * 8)`

  **Calculation Examples:**

  * **Single Corner (Mask = 8):**
    <p align="center">
        <img src="images/Node_Mask_8.svg" width="50%" alt="Node Mask 8 Diagram">
    </p>

    * Only the bottom-right corner (D) intersects the terrain, making it active.
    * Mapping this to the power-of-two weights isolates node 8.
    * Calculation: $(0 \times 1) + (0 \times 2) + (0 \times 4) + (1 \times 8) = \mathbf{8}$.

  * **Adjacent Edge (Mask = 10):**
    <p align="center">
        <img src="images/Node_Mask_10.svg" width="50%" alt="Node Mask 10 Diagram">
    </p>

    * Both right-side corners (B and D) intersect the terrain, creating a vertical edge slice.
    * Mapping these to their weights activates nodes 2 and 8.
    * Calculation: $(0 \times 1) + (1 \times 2) + (0 \times 4) + (1 \times 8) = 2 + 8 = \mathbf{10}$.

## The `MarchingLayout` Mapping:
Once a quarter calculates its ID number (like our 8 or 10 from the examples), it needs to know what that shape actually looks like. To do this, it checks a configuration file called the MarchingLayout.
This layout if the config index that bridges the gap between the math and the artwork. It takes that 0–15 score and uses it to find the exact coordinates of the correct graphic on that tile's spritesheet. It neatly categorizes every possible terrain shape into five simple groups:

* Corners: 1-sided curves and points.
* Edges: 2-sided flat borders.
* Negative Corners: The inner curves.
* Diagonals: Split or diagonal angles.
* Solids: Completely filled spaces.

Instead of pointing to just one single image coordinate `(row, col)` for each possible terrain type, it can hold an array of multiple variations `[(row, col, rotation)]`. The engine can randomly pick a variation and mathematically flip/rotate it as needed. This means the exact same math score can produce dozens of slightly different visual results, making the world look incredibly natural and hand-drawn.

<p align="center">
<img src="images/Node_Variations.svg" width="60%">
</p>

## Dynamic Assembly (Building the Final Tile)
This is the final step where the visual puzzle is actually put together. Armed with the ID number and the instructions from the `MarchingLayout`, the game executes a lightning-fast assembly line process:

* **Fetching the Art:** The engine dives into the main image file (stored in code as a 1D tileset array) and grabs the exact required graphic piece.

* **Transforming:** It mathematically spins or flips the graphic to the correct angle (if required).

* **Stamping (Blitting):** It stamps this piece perfectly into its assigned quarter on the blank tile surface.

The game repeats this sequence for the Top-Left, Top-Right, Bottom-Left, and Bottom-Right quarters. After processing all four, those separate pieces form a single, seamlessly blended terrain tile that is finalized, returned, and drawn to the screen.
