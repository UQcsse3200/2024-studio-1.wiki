# **Map Saving and Loading - Overview**

The **Map Saving and Loading** feature enables the game to maintain the state of the game world between sessions. This includes preserving the map layout, room configurations, player locations, and other critical game data. The system ensures that players can seamlessly resume gameplay without losing progress, no matter where they left off.

The following components play a crucial role in this feature:

## **Core Components**:
- **`MapLoadConfig`**: Used to facilitate loading of Map structure data that would've been previously saved by player using `FileLoader`         readClass method.
- **`PlayerLocLoadConfig`**: Responsible for saving the player's current location and restoring it during map loading using the readClass method.
- **`MainGameLevelFactory`**: Creates and manages rooms during gameplay and exports the map layout as using the rooms HashMap which       contains the complete map structure as well as information regarding whether a room has been completed.  
- **`MainGameArea`**: Implements exportation of LevelNumber and room number of the player's current location in the game using `FileLoader` writeClass function
- **`MainGameLevelFactory`**:

---
# Usage

## Saving the Player's location:
1.  To save the player's current location use 
```java
MainGameArea area = new MainGameArea(levelFactory, player);
area.exportPosition();
```
- This makes use of the exportPosition method found in `MainGameArea` to export the room number and level number details into a json file

2. To save the whole map layout
```java
MainGameLevelFactory levelFactory = new MainGameLevelFactory();
//exports the rooms and map data into the filePath below after Save button is pressed
levelFactory.exportToJson("./MapSave.json");
```
- Makes use of the export to JSON function present in `MainGameLevelFactory` to produce a json of the Hashmap of all rooms and room connections along with room metadata like animals and whether the room has been completed by killing all animals 
---
# Behind the Scenes

### Design Considerations

**1. Use of JSON for Serialization**

JSON is chosen as the serialization format due to its readability, ease of use, and widespread support. It allows for straightforward mapping between Java objects and a text-based format, facilitating easy debugging and potential manual editing if necessary.