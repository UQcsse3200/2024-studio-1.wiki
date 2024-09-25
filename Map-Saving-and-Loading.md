# **Map Saving and Loading - Overview**

The **Map Saving and Loading** feature enables the game to maintain the state of the game world between sessions. This includes preserving the map layout, room configurations, player locations, and other critical game data. The system ensures that players can seamlessly resume gameplay without losing progress, no matter where they left off.

The following components play a crucial role in this feature:

## **Core Components**:
- **`MapLoadConfig`**: Used to facilitate loading of Map structure data that would've been previously saved by player using `FileLoader`         readClass method.
- **`PlayerLocLoadConfig`**: Responsible for saving the player's current location and restoring it during map loading using the readClass method.
- **`MainGameLevelFactory`**: Creates and manages rooms during gameplay and exports the rooms that have been completed by the player as a list of strings as well as the seed number of the map to be saved in a JSON.
- **`MainGameArea`**: Implements exportation of LevelNumber and room number of the player's current location in the game using `FileLoader` writeClass function

---
# Usage

## Saving the Player's location:
1.  To save the player's current location use the following present in Main Game Area
```java
   /**
     * Exports the current Level number and Room number of the player
     * as well as the complete map details of the current map generated into a JSON file
     * which can then be loaded and set as the starting position of the player when player
     * loads the game.
     */
    public void saveMapLocation() {
        String levelNum = "" + currentLevelNumber;
        currentPosition.put("LevelNum", levelNum);
        currentPosition.put("RoomNum", currentRoomName);
        //exports the current player location (room and level details into a json).
        FileLoader.writeClass(currentPosition, PLAYER_SAVE_PATH, FileLoader.Location.EXTERNAL);
    }
```

2. To save the whole map layout
```java
  /**
     * Uses MainGameLevelFactory to save all the completed room numbers and the seed of the map as JSON file
     * which can be loaded when load button is pressed.
     */
    public void saveMapData() {
        //exports the rooms and map data into the filePath below after Save button is pressed
        levelFactory.exportToJson(MAP_SAVE_PATH);
    }
```
- Makes use of the export to JSON function present in `MainGameLevelFactory` to produce a json of the list of rooms that have been completed (animals killed) and the seed of the map to be loaded later.

Furthermore these are called in mainGameExit display using triggers mapped to the saveGame method which adds functionality for the save button in the game. The saveGame method was done by the menus team:

```java
    //exports the rooms and map data into the filePath below after Save button is pressed
    player.getEvents().trigger("savePlayerPos");
    player.getEvents().trigger("saveMapData");
```
---
# Behind the Scenes

### Design Considerations

**1. Use of JSON for Serialization**

JSON is chosen as the serialization format due to its readability, ease of use, and widespread support. It allows for straightforward mapping between Java objects and a text-based format, facilitating easy debugging and potential manual editing if necessary.