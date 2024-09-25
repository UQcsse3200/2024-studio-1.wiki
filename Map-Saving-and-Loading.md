# **Map Saving and Loading - Overview**

The **Map Saving and Loading** feature enables the game to maintain the state of the game world between sessions. This includes preserving the map layout, room configurations, player locations, and other critical game data. The system ensures that players can seamlessly resume gameplay without losing progress, no matter where they left off.

The following components play a crucial role in this feature:

## **Core Components**:
- **`MapLoadConfig`**: Used to facilitate loading of Map structure data that would've been previously saved by player using `FileLoader`         readClass method.
- **`PlayerLocLoadConfig`**: Responsible for saving the player's current location and restoring it during map loading using the readClass method.
- **`MainGameLevelFactory`**: Creates and manages rooms during gameplay and exports the rooms that have been completed by the player as a list of strings as well as the seed number of the map to be saved in a JSON.
- **`MainGameArea`**: Implements exportation of LevelNumber and room number of the player's current location in the game using `FileLoader` writeClass function. Also uses the trigger listeners to call the functions which save the player location as well as the map data in `MainGameLevelFactory`.
---
# Implementation Highlights:
 
## `MapLoadConfig` Class:
-  public List<String> savedMap : Contains a list of strings the first of which is the seed of the map that was saved and the rest are a  list of completed room keys as a list.

## `PlayerLocLoadConfig` Class:
- public Map<String, String> savedLoc: Contains a Map containing the current room number and the current level number of the player.

---
# Usage

## Saving:

The map data and player data are saved in 2 different JSON files using the below triggers present in `MainGameExitDisplay`. This is mapped to the save button created by the Menu's team. 
```java
    //exports the rooms and map data into the filePath below after Save button is pressed
    player.getEvents().trigger("savePlayerPos");
    player.getEvents().trigger("saveMapData");
```

## Loading:

---

# Example Output 

After pressing the save button after going through 7 rooms and killing the animals in the rooms the MapSave.json file will look like this:

```json
[
{
	class: java.lang.String
	value: seed
}
{
	class: java.lang.String
	value: -2_0
}
{
	class: java.lang.String
	value: 0_-2
}
{
	class: java.lang.String
	value: 0_-1
}
{
	class: java.lang.String
	value: -1_0
}
{
	class: java.lang.String
	value: -3_0
}
{
	class: java.lang.String
	value: -1_1
}
{
	class: java.lang.String
	value: 0_0
}
]
```
And the PlayerLocationSave.JSON would look like this: 

```json
{
RoomNum: {
	class: java.lang.String
	value: 0_-2
}
LevelNum: {
	class: java.lang.String
	value: 0
}
}
```

---
# Behind the Scenes

### Design Considerations

**1. Use of JSON for Serialization**

JSON is chosen as the serialization format due to its readability, ease of use, and widespread support. It allows for straightforward mapping between Java objects and a text-based format, facilitating easy debugging and potential manual editing if necessary.