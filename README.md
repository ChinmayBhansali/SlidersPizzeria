# Team04

## Proposal
Link to proposal: https://github.students.cs.ubc.ca/CPSC427-2025W-T2/Team04/blob/main/doc/proposal.pdf

# Game

## Pizza Connoissuers present Sliders Pizeria 
### By : - Jake (Won't be part of the team in later milestones), Siddhant, Matthew, Leah, Chinmay & Ganidhu

## How to Play

* **W, A, S, D or Arrow Keys**: Move the chef in the four directions.
* **Left-click and drag**: Throw ingredients/pizza.
* **Tab**: Toggle realtime performance display.
* **Esc**: Toggle pause/resume and UI pop-ups.
* **Left-click**: Interact with UI menus and level selection.
* **R**: Restart the level.

## Gameplay
*Sliders Pizeria* requires you to navigate grid-based kitchen levels by sliding wall-to-wall. You must carefully manage your stamina, pick up ingredients before the competing rat taints them, and evade the watchdog. Once all ingredients are gathered, you must slide over and deliver or accurately aim and power your final throw to plate the pizza!
![Screenshot 2026-04-04 231755](https://github.students.cs.ubc.ca/user-attachments/assets/d867b2e9-26f7-49ee-8736-90fcb4c1978c)
![Screenshot 2026-04-04 232431](https://github.students.cs.ubc.ca/user-attachments/assets/59da7ab5-b44a-414e-8f6e-e23dce272a48)
![Screenshot 2026-04-04 231841](https://github.students.cs.ubc.ca/user-attachments/assets/04decdb6-11eb-45be-93d6-cd73966d40ae)
![Screenshot 2026-04-04 232335](https://github.students.cs.ubc.ca/user-attachments/assets/c85d1e37-325d-47ae-af0d-0bb47cc5cd53)


## Milestone 1
## Goals
- Implemented wall-to-wall sliding mechanic that consumes stamina with each slide
- Implemented basic collision with walls and ingredients to collect them
- Implemented throwing mechanic, which includes sufficient visual and UI queues to carry out visually
- Basic game loop implemented with Win and Loss Screens

## Required Elements
- **Textured Geometry** : - Applied Sprites to Wall, Tile, Chef, Ingredient and Pizza Entities
- **2D Transformations** : - Chef's world position slides around the level with user input and final pizza slides to plating counter with forces applied to it
- **State Interpolation** : - Chef's world position is visually interpolated as a "slide" with a velocity applied to him




## Creative Elements
- **Basic Physics** : - Chef travels and slides around with assigned velocity controling the slide mechanic, and pizza sliding's power, friction and assigned direction determines final position - Matthew and Siddhant 
- **Audio Feedback** : - Player gestures trigger audio effects - Chinmay
- **Basic Integrated Assets** : - Integrated Wall, Tile, Chef, Ingredient and Pizza assets as well as Win and Loss screen assets - Leah and Jake
- **External Integration**  : - Utilized Github Repo. Tileson and Tiled for tilemap creation. Tileson was used to parse and produce the tiles from Tiled - Chinmay

## Screenshots

**Player and Level Design** - Player in the level with ingredients and walls
![image](https://github.students.cs.ubc.ca/user-attachments/assets/798f91e8-2063-4db4-9657-5babf73ea1f7)
**Throwing Mechanic** - Throwing Mechanic with visual arrow
![image](https://github.students.cs.ubc.ca/user-attachments/assets/9777fee8-96e6-4124-b338-4e74634d0d4d)
**Lose Screen** 
![image](https://github.students.cs.ubc.ca/user-attachments/assets/03901a91-9ef1-468a-b267-de281b664593)
**Throwing Pizza** - The pizza being thrown with the players desire inputs from the throw mechanic
![image](https://github.students.cs.ubc.ca/user-attachments/assets/8ae9b42b-667a-447e-b82a-98de031acafa)
**Player and Level Design with more ingredients**
![image](https://github.students.cs.ubc.ca/user-attachments/assets/a772e3f8-312d-40b6-a79a-34106f68009e)
**Win Screen** 
![image](https://github.students.cs.ubc.ca/user-attachments/assets/6d95b0df-c7db-45fd-a2bc-1866660124e1)



## Milestone 2
## Engagement Criteria
**Problem/Puzzle solving** - Engage with challenging and non-trivial puzzles that make players have to replay levels to improve their decision making skills and how they approach each level. This is currently done by making players manage their stamina when making mvoements, getting to ingredients before the rat does, and being aware of the dog's view radar (Currently being met)

**Resource Management** - Players must be aware off their resources when they make decisions, leading to not only each decision needing to quick, but also meaningful. This is done by having a stamina bar for the chef that constantly decreases per move and can replensihed when met with an ingredient (Currently being met)

**Hand-Eye Coordination** - Players must utilize their hand eye coordination and reflexes to trigger mechanics within the game with perfect timing. This is done with out throwing mechanic that needs the right direction and trhow power to land the pizza at the plating counter and complete the level. Each level will have the player end, and hence throw from a different spot on the map making the throwing mechanic a skill based one, not one that can be muscle memoried

**Grind** - Players can replay and grind out levels to earn a perfect record on each. This is done by a star system that asses player performances based on various factors, while unlocking the next level is simply on finishing the prior one, the star system adds replayability for people who like to grind games

## Required Elements
**Game AI** - Created a node decision tree data structure system for the rat ai and the dog ai. When the player enters the radius of the dog ai, the dog will wait 1 seconds before starting to chase the player. When the dog collides with the player then the game is over. The rat ai is spawned at a location in the map. If there are ingredients available and aren't tainted then the rat will use A* path finding to navigate to the closest ingredient. Upon contact, that ingredient becomes tainted. Once all the ingredients are picked up or all the available ingredients are tainted, the rat will continue to move around the level to random tiles.
**Mesh - Based Collision** - Created a convex chevlon mesh for the chef so that it can collide with the rat's box shape (mesh - to - box collision). Utilized mesh based collision here as tile based collisions is not possible due to the fact that the rat is not using tile based movement and moves incrementally through the world, hence forth precise collision is required here as the rat may not be between tiles when the collision happens and when the player collides with the rat, an ingredeint the chef has collected drops in the nearest unoccupied tile to collision, opposite to the direction of the chef's motion, and figuring out which tile to put this ingredient on needs a precise collision detection check first. Mesh collisions is carried out using a popular technique used for 2D engines called Seperating Axis Theorem (SAT) which basically checks to see if there is an axis between the mesh and the object, which they can be projected onto, that can seperate them without touching either the mesh or the object, if no such axis exists, then they are colliding.

**Tutorial** - For the tutorial we've created 2 variations of our initial level. One with the AI disabled and one without. additionally, we've created a `TutorialSystem` that when added alongside a level will offer the player guiding instructions in the form of a pop-up window.

Additionally, to satisfy the requirement of incoporating feedback. The tutorial windows will ask players to complete certain actions to verify their understanding of the game mechanics (e.g. picking up ingredients). If the player fails to complete this action, then the tutorial will reset the player and ask them to perform the action again. In this way the player is forced to learn and apply the different mechanics of the game before they can proceed with the tutorial.

**Sprite Sheets and Additonal Assets** - Utilized premade sprite sheets that include a chef sprite with multiple frames, ingredient sprite, dust sprite and tile set sprites. Apart from that utilized sound effects on all major interactions in game

**FPS Counter** - A basic FPS counter on screen 

**Tutorial** - A text based tutorial gesturing players on basic movment mechanics and how interactions with AI systems work 


## Creative Elements
**AI (advanced) [15]**  - Implemented an advanced graph search algorithm (A*) to equip rat character with pathfinding abilities - Matthew

**AI (basic) [14]** - Basic decision, node based trees for dog and rat characters enabling them to move and detet the player on their own - Matthew

**Basic Asset Integration [24]** - Integrated more up to date sprites that match in terms of art style and look visually coherent - Leah

**External Integration (basic) [20]** - Integrated Tileson and Tiled extensions for level creation and tiling systems - Chinmay


## Screenshots
![image](https://github.students.cs.ubc.ca/user-attachments/assets/20c292c6-65b9-418f-b08a-0707e2760a88)
Tutorial in-game 

![image](https://github.students.cs.ubc.ca/user-attachments/assets/34ea0631-1ae0-4a94-8862-65f4b5ce7f4e)
Collected all ingredients, and the player is in the throwing stage

## Milestone 3

## Engagement Criteria
**Core Engagement Criteria:**
- Replayability/Grinding: a main menu that lets players replay any level they have once cleared.
- Puzzle under stress: Levels that are highly complex and star system that needs the player to collect all the ingredients before the rat can reach any.

## Required Elements

### Memory Management

We tested memory behavior using Valgrind on Ubuntu during level restarts and transitions.

**Tools used**
- `registry.list_all_components()` debug output for ECS entity tracking
- Valgrind memcheck (`--leak-check=full --show-leak-kinds=all`)

**ECS leaks found**
- `Sound` entities: Not cleared on `restart_game()` - fixed
- `Tutorial` entities: Persisted across level transitions - fixed
- `RenderRequest` entities: Not removed on shutdown - fixed
- `ScreenState`: Intentionally persistent (by design for renderer continuity)
- 
**Valgrind**
```bash
cd game/build-linux
valgrind --tool=memcheck --leak-check=full --show-leak-kinds=all --track-origins=yes --log-file=valgrind_out.txt ./pizza_slideria
```
```
LEAK SUMMARY:
   definitely lost: 0 bytes in 0 blocks
   indirectly lost: 0 bytes in 0 blocks
     possibly lost: 20,880 bytes in 51 blocks
   still reachable: 1,452,013 bytes in 5,798 blocks
        suppressed: 0 bytes in 0 blocks
```
- Zero true memory leaks (no "definitely lost" or "indirectly lost" bytes)
- All reachable memory is from third-party libraries (GLFW, SDL, OpenGL, etc.)
- No unbounded memory growth from game code during restarts and level transitions

### Realtime Performance
**Profiling Strategy**
We implemented an in-game performance profiler/overlay to monitor real-time framerate stability.
- **Tools Used**: Custom FPS and Frame Time (ms) counter using `GLFW` timing functions and `FreeType` for text rendering.
- **Access**: Toggled by pressing `Tab` during gameplay.

**Findings & Optimizations**
- **Bottleneck Identification**: While profiling text rendering for value display (like the FPS counter itself), we identified potential overhead in texture switching and buffer updates.
- **Resolution**:
  - Integrated `FreeType` to efficiently generate glyph textures at startup rather than runtime.
  - Implemented a dynamic VBO system for text rendering that updates sub-buffer data for glyph quads, minimizing memory allocation during the render loop.
  - Resolved an OpenGL state conflict (`GL_INVALID_OPERATION`) where the font initialization was unbinding the global VAO, causing crash/stutter on subsequent draw calls. Preserving and restoring the `GL_VERTEX_ARRAY_BINDING` fixed this.
- **Result**: The game runs consistently at the VSync cap (e.g., 60 FPS / ~16.67ms) with no noticeable stuttering during standard gameplay loops.

### User Input
We reworked the inputs to be more intuitive:
* WASD or arrow keys on the playing screen: move the chef in the four directions
* Left-click and drag on the playing screen: throw ingredients
* Tab on the playing screen: toggle realtime performance display
* Esc on the playing screen: toggle pause/resume and pop-up exit to the menu button
* Left-click on the pop-up on the playing screen: exit to the main menu
* Left-click on the main menu screen: choose a level to begin gameplay
* Esc on the main menu screen: toggle exit confirmation pop-up
* Left-click on the exit confirmation pop-up: save and exit the game

## Creative Elements
- **Particle System [5]** - Created a particle effects on ingredient pick-ups and rat-ingredient collisions, and idle animations - Leah
- **2.5D Lighting [6]** - Created dim 2.5D lighting to give a restaurant ambience to the levels - Ganidhu
- **Reloadability [19]** - Implemented a level save and reload system that allows the player to save their progress and resume from where they left off - Siddhant

## Milestone 4

### Engagement Criteria
**Polish & Replayability**: In our final milestone, we focused on refining the assets, the core gameplay loop, and puzzle complexity under stress. We ensured difficulty scales fairly across final levels, tuning stamina usage and AI pathfinding. We finalized our progression and save/load system, allowing players to replay stages perfectly and overcome complex kitchen layouts without frustration.

### Required Elements
**Memory Management**: 
We used profiling tools (Valgrind) through the final milestone to guarantee stable memory usage over extended play sessions. Our ECS now strictly handles component lifecycles, and any dynamic resources instantiated (e.g., textures, audio nodes, particle entities, map grids) are properly managed or pooled. All entities are cleanly destroyed and memory is freed upon quitting levels or fully exiting the application, eliminating memory leaks previously seen on level restarts.

**Realtime Performance**: 
We verified optimizations on our critical pathways to guarantee a stable 60 FPS. We minimized object instantiations during our main loop by properly pooling entities directly tied to high performance requirements. Specifically, particle handling and rendering iterations have been optimized to avoid excessive overhead, ensuring stutter-free play even on hardware without high-performance GPUs.

### Creative Features
- **[23] Audio feedback (basic)** - Added audio feedback for all the interactions and background music for all the screens. - Leah
- **[26] Numerous sophisticated integrated assets** - Integrated more up to date sprites that match in terms of art style and look visually coherent, used AI prompt engineering to create cut scene backgrounds, and audio asset creation tools for better and more fitted audio feedback. - Siddhant, Matthew, Leah 
- **[27] Story elements (basic)** - Created 3 cutscenes for the intro to the game's story. - Matthew

### Screenshots
![Screenshot 2026-04-04 231755](https://github.students.cs.ubc.ca/user-attachments/assets/09a00dd5-a5c3-4f4a-b0a6-02a92a40337c)
![Screenshot 2026-04-04 232431](https://github.students.cs.ubc.ca/user-attachments/assets/0c8f4eea-412f-41e7-bda2-2c8d3f0f4aaf)
![Screenshot 2026-04-04 232335](https://github.students.cs.ubc.ca/user-attachments/assets/5be8f269-54e8-40c0-bd6a-165c9f3941c1)
