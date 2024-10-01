# **Map Saving and Loading - Overview**

The **Map Saving and Loading** feature enables the game to maintain the state of the game world between sessions. This includes preserving the map layout, room configurations, player locations, and other critical game data. The system ensures that players can seamlessly resume gameplay without losing progress, no matter where they left off.

The following components play a crucial role in this feature:

## **Core Components**:
- **`MapLoadConfig`**: Used to facilitate loading of Map structure data that would've been previously saved by player using `FileLoader`         readClass method.

- **`PlayerLocLoadConfig`**: Responsible for saving the player's current location and restoring it during map loading using the readClass method.

- **`MainGameLevelFactory`**: Creates and manages rooms during gameplay and exports the rooms that have been completed by the player as a list of strings as well as the seed number of the map to be saved in a JSON. Further more it also manages the loading of map data by bypassing the normal map creation method through setting of the seed and rooms completed before hand using the should load boolean overloaded into the class through `MainGameScreen`.

- **`MainGameArea`**: Implements exportation of LevelNumber and room number of the player's current location in the game using `FileLoader` writeClass function. Also uses the trigger listeners to call the functions which save the player location as well as the map data in `MainGameLevelFactory`. Furthermore it also handles loading the players location data. 

- **`MainGameExitDisplay`**: Contains implementation for the save game button as a method, which contains the triggers for saving the current state of the game (map data and player locations).

- **`MainGameScreen`**: The class that contains the starting of the game play once the play button is hit and therefore also houses the implementation for loading map data and player location data by overloading the constructors of `MainGameArea` and `MainGameLevelFactory` with the shouldLoad boolean.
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

Once the map data and the player location data is saved, The load button from the main menu triggers the loading process. For this the shouldLoad boolean is passed in through `MainGameScreen` into `MainGameLevelFactory` and `MainGameArea`. To implement Player location loading the following can be used in `MainGameArea`

```java
  @Override
    public void create() {
        load(logger);
        logger.error("loaded all assets");

        displayUI();
        if (shouldLoad) {
            loadMapLocation();

        } else {
            changeLevel(0);
        }
        playMusic();
    }
```

depending on whether the load button is pressed the player location is either loaded from the saved json or is made to start at level 0 and room number 0_0.

For loading map Data in `MainGameLevelFactory`:
```java 
 @Override
    public Level create(int levelNumber) {

        if (!shouldLoad) {
            map = new LevelMap("seed", DEFAULT_MAP_SIZE);
        } else {
            loadFromJson(MAP_SAVE_PATH);
            map = new LevelMap(loadedSeed, DEFAULT_MAP_SIZE);
        } ...
   
        
        ...   
        if (shouldLoad) {
            setRoomsComplete(loadedRooms);
            shouldLoad = false;
        }
```
Again based on whether load button is pressed the data is either loaded from the save file or makes a new game altogether. 

---

# Manual Testing and Example Output

## Steps to test Saving:

1. Start the game by pressing Easy:
![image](https://github.com/user-attachments/assets/93b2b694-f065-47d8-994d-dce96f697a4f)
2. Play the Game and travel kill animals in each room and go through 7 rooms and then press ESC to pause menu and press the save button like so: 
![image](https://github.com/user-attachments/assets/0d933dc6-a623-480c-a8eb-718264c36ba2)
3. After pressing the save button after going through 7 rooms and killing the animals in the rooms the MapSave.json file will look like this:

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

## Steps to check Loading 
1) Start up the game and check the load button:
![image](https://github.com/user-attachments/assets/4f67016e-b8ff-4b0e-a7fc-45c7028a95ef)

2) This should load up both the MapSave.json and PlayerLocationSave.json and the player will be inside the completed room that was saved as the current room number when saved (0_-2), like so:

![image](https://github.com/user-attachments/assets/01ce8270-564b-4aca-98dd-fa19ca4a51d0)


---
# Behind the Scenes

### Design Considerations

**1. Use of JSON for Serialization**

JSON is chosen as the serialization format due to its readability, ease of use, and widespread support. It allows for straightforward mapping between Java objects and a text-based format, facilitating easy debugging and potential manual editing if necessary.