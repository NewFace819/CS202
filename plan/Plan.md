\# Bomberman OOP Architecture: Comprehensive Object List

# Bomberman OOP Architecture: Comprehensive Object List

## 1. Core Engine & Managers (System Controllers)

These classes manage the global state of the game and handle resource allocation.

* **`GameManager` (Dependency Injection):** The central brain of the game. It holds the main SFML window, controls the game loop (Event -> Update -> Render), and manages the State machine (MainMenu, Gameplay, MapEditor, GameOver).

* **`AssetManager` (Dependency Injection):** Responsible for memory management. It loads `sf::Texture`, `sf::Font`, and `sf::SoundBuffer` from your files exactly once, storing them in `std::unordered_map`. Created once and passed to objects that require resources to avoid global state.

* **`InputHandler` (Command Pattern):** Captures keyboard inputs. Instead of hardcoding keys into the player class, it translates physical key presses (like 'W' or 'Up Arrow') into generic Commands (`MoveUpCommand`, `DropBombCommand`) to seamlessly support local multiplayer.

* **`LevelFactory` (Factory Pattern):** Parses the custom `.txt` map files. It reads characters (e.g., `#` for wall, `*` for brick) and instantiates the correct grid objects at the specified `(x, y)` coordinates.

## 2. The Grid & Environment System

These objects make up the physical 2D matrix of the game world.

* **`GameObject` (Abstract Base Class):** The root of all physical things.

    * *Attributes:* `float x`, `float y`, `sf::Sprite sprite`.

    * *Methods:* `virtual void update() = 0;`, `virtual void render(sf::RenderWindow& window);`.

* **`Tile` (Inherits from `GameObject`):** Base class for grid elements.

    * *Attributes:* `int gridCol`, `int gridRow`, `bool isWalkable`.

* **`Floor` (Inherits from `Tile`):** Passable terrain. `isWalkable = true`.

* **`Wall` (Inherits from `Tile`):** Indestructible metal/stone blocks. Blocks player movement and completely stops bomb explosions.

* **`Brick` (Inherits from `Tile`):** Destructible blocks. Blocks movement but can be destroyed by an explosion.

    * *Special Logic:* When its `destroy()` method is called, it triggers the `LootManager` to check if an item should spawn at its `gridCol` and `gridRow`.

## 3. The Loot & Item System

This implements the efficient weighted drop mechanic we discussed.

* **`LootManager` (Centralized Spawner with Loot Table):** Contains a dynamic registry of items (a Loot Table). You register item factories and their drop weights (e.g., 60% Nothing, 20% BombUp) during initialization. It uses an $O(N)$ linear scan to roll a random number against the registered weights to determine the outcome, fulfilling the Open/Closed Principle.

* **`Item` (Abstract Base Class):** Represents a power-up resting on the grid.

    * *Methods:* `virtual void applyEffect(Character* target) = 0;` (Pure virtual function ensuring every item affects the player uniquely).

* **`BombUpItem` (Inherits from `Item`):** Increases the player's `maxBombs` attribute by 1.

* **`FireUpItem` (Inherits from `Item`):** Increases the player's `explosionRadius` attribute by 1.

* **`SpeedUpItem` (Inherits from `Item`):** Increases the player's `movementSpeed` attribute by a fixed percentage.

## 4. Characters & Entities

To keep abstractions clean, a `Player` object does not poll the keyboard directly (that is the `InputHandler`'s job), and an `Enemy` object does not calculate its own pathfinding matrix (that is the AI Strategy's job). They only handle their physical state.

* **`Character` (Abstract Base Class, inherits from `GameObject`):** Contains logic common to all moving entities. Because enemies and players can both use power-ups and place bombs, these shared attributes live here to satisfy the Liskov Substitution Principle.

    * *Attributes:* `float movementSpeed`, `int health`, `Direction currentFacing`, `int maxBombs`, `int explosionRadius`, `int activeBombs`.

    * *Methods:* `virtual void move(Direction d);`, `virtual void takeDamage();`, `virtual void die() = 0;`, `virtual void placeBomb();`, `virtual void applyPowerUp(Item* item);`.

* **`Player` (Inherits from `Character`):** Represents Bomberman.

    * *Specific Logic:* Directly bridges with `PlayerController` for user input, managing only its specific state.

* **`Enemy` (Inherits from `Character`):** Represents the hostile entities.

    * *Attributes:* `AIStrategy* currentStrategy` (Strategy Pattern integration).

    * *Methods:* `void setStrategy(AIStrategy* newStrategy);`, `void performMove();` *(Delegates the actual decision to the strategy).*\*

## 5. AI System (Strategy Pattern)

By extracting the AI logic out of the `Enemy` class, we maintain perfect abstraction. The `Enemy` only knows how to move, while the `AIStrategy` tells it where to move.

* **`AIStrategy` (Interface):** The blueprint for all enemy intelligence.

    * *Methods:* `virtual Direction calculateNextMove(Grid& grid, Character* self) = 0;`.

* **`RandomMovementStrategy` (Inherits from `AIStrategy`):** A concrete implementation that checks valid adjacent tiles and picks one at random.

* **`AStarHeuristicStrategy` (Inherits from `AIStrategy`):** A complex implementation that accesses the `Grid`, calculates the Manhattan distance to the Player's coordinates, and returns the optimal next step.

## 6. Bomb & Explosion Logic (Observer Pattern)

A bomb's only job is to tick down and explode. It should not directly delete players or walls; instead, it notifies the grid that an explosion happened.


\## 7. Multiplayer \& Input Management

\* \*\*`PlayerController`:\*\* Acts as the bridge between the `InputHandler` and the `Player`. In local multiplayer, you instantiate two of these:

&#x20;   \* Controller 1 listens for WASD/Space and calls methods on Player 1.

&#x20;   \* Controller 2 listens for Arrows/Enter and calls methods on Player 2.

\* This ensures the `Player` class never cares about which keyboard keys are pressed, keeping its abstraction purely on game logic.

## 8. Accelerated 9-Week Development Timeline

Based on the architecture, the core development is compressed into 6 weeks, with a robust 3-week buffer dedicated entirely to testing, iteration, and polish.

### Week 1: Core Setup, Assets, & Input
* Set up the C++ project, build system, and link the SFML libraries.
* Implement `GameManager` (Game loop & State Machine basics) and `AssetManager` (Dependency Injection for textures/audio).
* Implement the `InputHandler` using the Command Pattern to translate physical keys into actions.

### Week 2: Grid & Environment System
* Implement physical objects: `GameObject`, `Tile`, `Floor`, `Wall`, and `Brick`.
* Implement the `LevelFactory` to read custom `.txt` files and instantiate the grid.
* Render the parsed map to the SFML window using loaded textures.

### Week 3: Character Movement & Collisions
* Implement the `Character` base class and the `Player` derived class.
* Implement `PlayerController` to bridge inputs to player actions.
* Implement grid-based movement and solid collision detection against `Wall` and `Brick` tiles.

### Week 4: Bombs, Explosions, & Loot
* Implement the `Bomb` class and `ExplosionManager` (Observer Pattern).
* Add `Flame` collision logic to destroy `Brick` tiles.
* Implement `LootManager` (Open/Closed Principle Loot Table) and `Item` power-ups.
* Link brick destruction to loot spawning and character pickups.

### Week 5: Enemies & AI (Strategy Pattern)
* Implement the `Enemy` class inheriting from `Character`.
* Build the `AIStrategy` interface.
* Implement the `RandomMovementStrategy` for basic enemies.
* Implement the `AStarHeuristicStrategy` for advanced enemies to pathfind toward players.

### Week 6: UI, Audio, and Polish
* Create the User Interface (Score, Lives remaining, Timer) using SFML.
* Integrate sound effects and background music.
* Add final sprite animations (walking frames, pulsing bombs).

### Week 7 - 9: Playtesting, Iteration, and Final Delivery
* **Week 7:** Initial alpha testing. Hunt down critical edge-case bugs.
* **Week 8:** Balance tuning (enemy speeds, AI intelligence, and power-up drop rates).
* **Week 9:** Final code cleanup, comment complex algorithms, and prepare final documentation.

## 9. Advanced "10/10" Features & Best Practices
# Bomberman OOP Architecture: Comprehensive Object List

## 1. Core Engine & Managers (System Controllers)

These classes manage the global state of the game and handle resource allocation.

* **`GameManager` (Dependency Injection):** The central brain of the game. It holds the main SFML window, controls the game loop (Event -> Update -> Render), and manages the State machine (MainMenu, Gameplay, MapEditor, GameOver).

* **`AssetManager` (Dependency Injection):** Responsible for memory management. It loads `sf::Texture`, `sf::Font`, and `sf::SoundBuffer` from your files exactly once, storing them in `std::unordered_map`. Created once and passed to objects that require resources to avoid global state.

* **`InputHandler` (Command Pattern):** Captures keyboard inputs. Instead of hardcoding keys into the player class, it translates physical key presses (like 'W' or 'Up Arrow') into generic Commands (`MoveUpCommand`, `DropBombCommand`) to seamlessly support local multiplayer.

* **`LevelFactory` (Factory Pattern):** Parses the custom `.txt` map files. It reads characters (e.g., `#` for wall, `*` for brick) and instantiates the correct grid objects at the specified `(x, y)` coordinates.

## 2. The Grid & Environment System

These objects make up the physical 2D matrix of the game world.

* **`GameObject` (Abstract Base Class):** The root of all physical things.

    * *Attributes:* `float x`, `float y`, `sf::Sprite sprite`.

    * *Methods:* `virtual void update() = 0;`, `virtual void render(sf::RenderWindow& window);`.

* **`Tile` (Inherits from `GameObject`):** Base class for grid elements.

    * *Attributes:* `int gridCol`, `int gridRow`, `bool isWalkable`.

* **`Floor` (Inherits from `Tile`):** Passable terrain. `isWalkable = true`.

* **`Wall` (Inherits from `Tile`):** Indestructible metal/stone blocks. Blocks player movement and completely stops bomb explosions.

* **`Brick` (Inherits from `Tile`):** Destructible blocks. Blocks movement but can be destroyed by an explosion.

    * *Special Logic:* When its `destroy()` method is called, it triggers the `LootManager` to check if an item should spawn at its `gridCol` and `gridRow`.

## 3. The Loot & Item System

This implements the efficient weighted drop mechanic we discussed.

* **`LootManager` (Centralized Spawner with Loot Table):** Contains a dynamic registry of items (a Loot Table). You register item factories and their drop weights (e.g., 60% Nothing, 20% BombUp) during initialization. It uses an $O(N)$ linear scan to roll a random number against the registered weights to determine the outcome, fulfilling the Open/Closed Principle.

* **`Item` (Abstract Base Class):** Represents a power-up resting on the grid.

    * *Methods:* `virtual void applyEffect(Character* target) = 0;` (Pure virtual function ensuring every item affects the player uniquely).

* **`BombUpItem` (Inherits from `Item`):** Increases the player's `maxBombs` attribute by 1.

* **`FireUpItem` (Inherits from `Item`):** Increases the player's `explosionRadius` attribute by 1.

* **`SpeedUpItem` (Inherits from `Item`):** Increases the player's `movementSpeed` attribute by a fixed percentage.

## 4. Characters & Entities

To keep abstractions clean, a `Player` object does not poll the keyboard directly (that is the `InputHandler`'s job), and an `Enemy` object does not calculate its own pathfinding matrix (that is the AI Strategy's job). They only handle their physical state.

* **`Character` (Abstract Base Class, inherits from `GameObject`):** Contains logic common to all moving entities. Because enemies and players can both use power-ups and place bombs, these shared attributes live here to satisfy the Liskov Substitution Principle.

    * *Attributes:* `float movementSpeed`, `int health`, `Direction currentFacing`, `int maxBombs`, `int explosionRadius`, `int activeBombs`.

    * *Methods:* `virtual void move(Direction d);`, `virtual void takeDamage();`, `virtual void die() = 0;`, `virtual void placeBomb();`, `virtual void applyPowerUp(Item* item);`.

* **`Player` (Inherits from `Character`):** Represents Bomberman.

    * *Specific Logic:* Directly bridges with `PlayerController` for user input, managing only its specific state.

* **`Enemy` (Inherits from `Character`):** Represents the hostile entities.

    * *Attributes:* `AIStrategy* currentStrategy` (Strategy Pattern integration).

    * *Methods:* `void setStrategy(AIStrategy* newStrategy);`, `void performMove();` *(Delegates the actual decision to the strategy).*\*

## 5. AI System (Strategy Pattern)

By extracting the AI logic out of the `Enemy` class, we maintain perfect abstraction. The `Enemy` only knows how to move, while the `AIStrategy` tells it where to move.

* **`AIStrategy` (Interface):** The blueprint for all enemy intelligence.

    * *Methods:* `virtual Direction calculateNextMove(Grid& grid, Character* self) = 0;`.

* **`RandomMovementStrategy` (Inherits from `AIStrategy`):** A concrete implementation that checks valid adjacent tiles and picks one at random.

* **`AStarHeuristicStrategy` (Inherits from `AIStrategy`):** A complex implementation that accesses the `Grid`, calculates the Manhattan distance to the Player's coordinates, and returns the optimal next step.

## 6. Bomb & Explosion Logic (Observer Pattern)

A bomb's only job is to tick down and explode. It should not directly delete players or walls; instead, it notifies the grid that an explosion happened.

## 7. Multiplayer & Input Management

* **`PlayerController`:** Acts as the bridge between the `InputHandler` and the `Player`. In local multiplayer, you instantiate two of these:

    * Controller 1 listens for WASD/Space and calls methods on Player 1.

    * Controller 2 listens for Arrows/Enter and calls methods on Player 2.

* This ensures the `Player` class never cares about which keyboard keys are pressed, keeping its abstraction purely on game logic.

## 8. Accelerated 9-Week Development Timeline

Based on the architecture, the core development is compressed into 6 weeks, with a robust 3-week buffer dedicated entirely to testing, iteration, and polish.

### Week 1: Core Setup, Assets, & Input
* Set up the C++ project, build system, and link the SFML libraries.
* Implement `GameManager` (Game loop & State Machine basics) and `AssetManager` (Dependency Injection for textures/audio).
* Implement the `InputHandler` using the Command Pattern to translate physical keys into actions.

### Week 2: Grid & Environment System
* Implement physical objects: `GameObject`, `Tile`, `Floor`, `Wall`, and `Brick`.
* Implement the `LevelFactory` to read custom `.txt` files and instantiate the grid.
* Render the parsed map to the SFML window using loaded textures.

### Week 3: Character Movement & Collisions
* Implement the `Character` base class and the `Player` derived class.
* Implement `PlayerController` to bridge inputs to player actions.
* Implement grid-based movement and solid collision detection against `Wall` and `Brick` tiles.

### Week 4: Bombs, Explosions, & Loot
* Implement the `Bomb` class and `ExplosionManager` (Observer Pattern).
* Add `Flame` collision logic to destroy `Brick` tiles.
* Implement `LootManager` (Open/Closed Principle Loot Table) and `Item` power-ups.
* Link brick destruction to loot spawning and character pickups.

### Week 5: Enemies & AI (Strategy Pattern)
* Implement the `Enemy` class inheriting from `Character`.
* Build the `AIStrategy` interface.
* Implement the `RandomMovementStrategy` for basic enemies.
* Implement the `AStarHeuristicStrategy` for advanced enemies to pathfind toward players.

### Week 6: UI, Audio, and Polish
* Create the User Interface (Score, Lives remaining, Timer) using SFML.
* Integrate sound effects and background music.
* Add final sprite animations (walking frames, pulsing bombs).

### Week 7 - 9: Playtesting, Iteration, and Final Delivery
* **Week 7:** Initial alpha testing. Hunt down critical edge-case bugs.
* **Week 8:** Balance tuning (enemy speeds, AI intelligence, and power-up drop rates).
* **Week 9:** Final code cleanup, comment complex algorithms, and prepare final documentation.

## 9. Advanced "10/10" Features & Best Practices

To elevate this project to a flawless technical standard, the following advanced software engineering practices will be implemented:

1. **Modern C++ Memory Management:** Use Smart Pointers (`std::unique_ptr` and `std::shared_ptr`) for all dynamic objects (e.g., `LevelFactory` returning `std::unique_ptr<Tile>`). Raw `new` and `delete` calls will be avoided to guarantee zero memory leaks.
2. **Data-Driven Design (JSON Configuration):** Use a lightweight library (like `nlohmann/json`) to load game balance data (player movement speed, bomb blast radius, loot drop rates) from a `.json` file at runtime, separating engine code from game data.
3. **Automated Unit Testing:** Integrate a testing framework (e.g., Google Test) to automatically verify the backend logic, such as confirming `applyPowerUp()` behaves correctly or `AStarHeuristicStrategy` calculates the correct path on a mock grid.
4. **Professional Build System (CMake FetchContent):** Write a professional `CMakeLists.txt` file utilizing `FetchContent` to automatically download, compile, and link SFML. This ensures the project builds instantly on any grader's machine with zero manual library setup.
5. **Interactive Map Editor:** Fully implement the `MapEditor` state, allowing users to click on the grid with their mouse to place walls, bricks, and enemies, then save the customized level back to a `.txt` file using `std::ofstream`.

## 10. Performance Optimizations

To ensure the engine maintains a flawless frame rate and predictable physics, we incorporate the following optimizations:

1. **Object Pool & Dynamic Grid Architecture:** Instead of allocating/deallocating memory during gameplay when bombs explode or powerups drop, the `Grid` will use the Object Pool pattern. It will be represented as a dynamic 1D vector mapped to 2D coordinates (e.g., `std::vector<Cell> grid` where size = width * height). The grid is dynamically sized and pre-allocated exactly *once* when a level loads or the Map Editor creates a new map. Each `Cell` tracks its terrain type (Floor, Wall, Brick) and acts as a mini-pool for temporary entities (hasBomb, hasFlame, pointer to Item). This supports custom map sizes, guarantees O(1) collision lookups via math (`y * width + x`), and completely eliminates CPU overhead from memory fragmentation during gameplay.
2. **Fixed Timestep Game Loop (60 TPS):** The `GameManager` will decouple the visual rendering frame rate from the game logic tick rate. The game logic (movement, physics, AI) will update at a strict, fixed 60 Ticks Per Second (TPS). This guarantees predictable, identical physics on any computer hardware, regardless of how fast or slow the monitor renders the frames.
