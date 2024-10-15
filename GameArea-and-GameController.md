# GameController Class

The `GameController` class manages complex operations related to game areas, rooms, and level transitions. It handles player movement, room changes, and overall game state management.

## Key Components

### Key Variables
* `player`: The main player entity.
* `levelFactory`: A factory responsible for creating game levels.
* `currentLevel`: The current level the player is in.
* `currentRoom`: The current room the player is in.
* `currentLevelNumber`: The index of the current level.
* `spawnRoom`: A flag indicating if a new room should be spawned.
* `minimapFactory`: Factory for creating and updating the minimap.

### Public Functions
* `create()`: Initializes the game area, loading assets and setting up the initial level and room.
* `getPlayer()`: Returns the player entity.
* `getCurrentRoom()`: Returns the current room the player is in.
* `getCurrentLevel()`: Returns the current level object.
* `changeRooms(String roomKey)`: Changes the room based on the specified room key.
* `spawnCurrentRoom()`: Spawns the current room if it hasn't been spawned yet.
* `changeLevel(int levelNumber)`: Updates the game to a new level based on the provided level number.

## Usage
```java
LevelFactory levelFactory = new LevelFactory();
Entity player = new Entity();
GameController gameController = new GameController(new GameArea(), levelFactory, player, false, new MapLoadConfig());
