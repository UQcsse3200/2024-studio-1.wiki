# Overview

The Room System is a crucial component of our game's level design, responsible for creating, managing, and populating different types of rooms within the game. It leverages a factory-based approach to instantiate and configure rooms, ensuring flexibility and reusability in room creation. 

## RoomFactory

**Purpose**: The `RoomFactory` class serves as a central factory for creating different types of room entities. It simplifies the instantiation process by providing methods to create standard and boss rooms with the required dependencies.

**Key Responsibilities**:
- **Create Main Room**: Initializes a `MainRoom` with the specified NPC, collectible, and terrain factories, along with room connections and specifications.
- **Create Boss Room**: Initializes a `BossRoom`, incorporating additional features such as special terrain and unique entities.

**Dependencies**:
- `NPCFactory`: Creates NPCs for rooms.
- `CollectibleFactory`: Produces collectible items.
- `TerrainFactory`: Provides terrain components.

## MainRoom

**Purpose**: The `MainRoom` class represents a standard room in the game. It is configured with various specifications for animals and items that populate the room, and handles room initialization and item spawning.

**Key Responsibilities**:
- **Initialize Specifications**: Sets up the lists of animals and items based on predefined configurations. These specifications are used to populate the room with appropriate entities.
- **Create Room Entities**: Utilizes the provided factories to create NPCs, items, and terrain elements within the room.

**Dependencies**:
- Inherits from `BaseRoom`.
- Uses `NPCFactory`, `CollectibleFactory`, and `TerrainFactory` for entity creation.

## BossRoom

**Purpose**: The `BossRoom` class extends `BaseRoom` to create special boss rooms. These rooms feature unique animals, items, and additional functionalities, such as spawning stairs to the next level.

**Key Responsibilities**:
- **Initialize Specifications**: Configures unique animal and item specifications tailored for boss encounters.
- **Spawn Stairs**: Adds a staircase entity in the room, facilitating progression to the next area.

**Dependencies**:
- Inherits from `BaseRoom`.
- Uses `NPCFactory`, `CollectibleFactory`, and `TerrainFactory`.
- `StairFactory` is used to create staircase entities.

## BaseRoom

**Purpose**: The `BaseRoom` class provides a foundational implementation for all room types. It manages room layout, spawns entities, and handles room connections and completion status.

**Key Responsibilities**:
- **Initialize Specifications**: Abstract method to be implemented by subclasses for setting up animal and item specifications.
- **Spawn Terrain and Walls**: Configures the room's terrain and surrounding walls based on the room type.
- **Manage Entities**: Handles spawning and removal of NPCs, collectibles, and items.
- **Room Completion**: Tracks the completion status of the room based on the state of enemies and other criteria.

**Dependencies**:
- `NPCFactory`: Creates NPC entities.
- `CollectibleFactory`: Provides collectible items.
- `TerrainFactory`: Supplies terrain components.
- `ObstacleFactory`: Used to create wall entities.

**Attributes**:
- `minGridPoint` and `maxGridPoint`: Define the room's grid boundaries.
- `animalSpecifications` and `itemSpecifications`: Lists detailing the types of animals and items present in the room.
- `isRoomFresh`, `isBossRoom`, and `isRoomCompleted`: Flags that manage room state.

## Usage

To utilize the Room System in your game, follow these steps:
1. **Instantiate Factories**: Create instances of `NPCFactory`, `CollectibleFactory`, and `TerrainFactory`.
2. **Create Rooms**: Use `RoomFactory` to create `MainRoom` or `BossRoom` instances as needed.
3. **Configure Rooms**: Set up room specifications, connections, and additional attributes.
4. **Spawn Entities**: Invoke methods in `BaseRoom` and its subclasses to spawn terrain, walls, and entities within the room.

## UML Diagram 

The diagram below depicts how each class is related to the other in the room system.

```mermaid 
classDiagram
direction BT
class BaseRoom {
  + getIsRoomComplete() boolean
  + removeRoom() void
  - createWalls(GameArea, float, GridPoint2, Vector2) void
  + spawnItems() void
  + spawn(Entity, MainGameArea) void
  # spawnItem(MainGameArea, String, GridPoint2) void
  # spawnAnimals(MainGameArea, Entity, GridPoint2, GridPoint2) void
  # initializeSpecifications() void
  - createAndSpawnWall(GameArea, float, float, GridPoint2) Entity
  + isAllAnimalDead() boolean
  # makeAllAnimalDead() void
  - adjustWallPosition(Entity, float, float) void
  # spawnDoors(GameArea, Entity) void
  # spawnTerrain(GameArea, float, boolean) void
  # createEnemyEntities(List~String~, Entity) void
}
class BossRoom {
  + spawn(Entity, MainGameArea) void
  # initializeSpecifications() void
  - spawnStairs(Entity, MainGameArea) void
}
class Level {
  + getStartingRoomKey() String
  + getLevelNumber() int
  + getRoom(String) Room
  + getRoomTraversals() int
}
class MainGameArea {
  + isRoomFresh(Room) boolean
  + dispose() void
  + changeRooms(String) void
  # getTextureAtlasFilepaths() String[]
  # getTextureFilepaths() String[]
  # getSoundFilepaths() String[]
  + getCurrentRoom() Room
  + spawnCurrentRoom() void
  - spawnBoss() void
  - displayUI() void
  + getCurrentLevel() Level
  + getPlayer() Entity
  + changeLevel(int) void
  - playMusic() void
  # getMusicFilepaths() String[]
  + create() void
  - selectRoom(String) void
}
class MainRoom {
  # initializeSpecifications() void
}
class Room {
<<Interface>>
  + isAllAnimalDead() boolean
  + removeRoom() void
  + getIsRoomComplete() boolean
  + spawn(Entity, MainGameArea) void
}
class RoomFactory {
  + createRoom(List~String~, String) Room
  + createBossRoom(List~String~, String) Room
}

BaseRoom  ..>  Room 
BossRoom  -->  BaseRoom 
Level "1" *--> "rooms *" Room 
MainGameArea "1" *--> "currentLevel 1" Level 
MainGameArea "1" *--> "roomsVisited *" Room 
MainRoom  -->  BaseRoom 
RoomFactory  ..>  BossRoom : «create»
RoomFactory  ..>  MainRoom : «create»
```
This structured approach allows for consistent and flexible room creation and management, essential for dynamic level design and gameplay experiences.
