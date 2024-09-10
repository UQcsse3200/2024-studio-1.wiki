The `BossRoom` class is designed to provide a flexible way to load and manage the boss room spawning. This classes allow for easy configuration of different features that the boss room is supposed to have (for example: stairs to go to the next level). It spawns one boss per level and also a specific set of items after the boss is defeated. 

## Key Components

- **Boss Room**: This class defines any extra features the boss room itself will have other than what's included in the base room class which it extends, for now it handles spawning the stairs to go to the next level.
 
- **Base Room**: This is the base room which contains all the basic stuff a normal room is supposed to contain such as walls, tiles and textures for the rooms, etc. 

- **MainGameLevelFactory**: Creates the different rooms and adds them into a map of rooms and their room key.

- **MainGameArea**: spawns the specific rooms present in the map in `MainGameLevelFactory`. The boss room is only spawned after the player travels through 8 rooms checked by a counter (int roomTraversals).

## Usage

The boss is created in the `MainGameLevelFactory` in the following way using the createBossRoom Method situated in RoomFactory

```java
        rooms.put("BOSS", roomFactory.createBossRoom(List.of("", "", "", "", ""),
                "0,0,14,10," + levelNumber + "," + levelNumber));
        return new Level(map, levelNumber, rooms);
```
### Extensibility and Flexibility

The Boss Room system and the base room system are extremely flexible and new features can be added very easily


