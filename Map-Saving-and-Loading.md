Here's a version of the **Overview** formatted for your GitHub wiki page:

---

## **Map Saving and Loading - Overview**

The **Map Saving and Loading** feature enables the game to maintain the state of the game world between sessions. This includes preserving the map layout, room configurations, player locations, and other critical game data. The system ensures that players can seamlessly resume gameplay without losing progress, no matter where they left off.

The following components play a crucial role in this feature:

### **Core Components**:
- **`MapLoadConfig`**: Used to facilitate loading of Map structure data that would've been previously saved by player using `FileLoader`         readClass method.
- **`PlayerLocLoadConfig`**: Responsible for saving the player's current location and restoring it during map loading using the readClass method.
- **`MainGameLevelFactory`**: Creates and manages rooms during gameplay and exports the map layout as using the rooms HashMap which       contains the complete map structure as well as information regarding whether a room has been completed.  
- **`MainGameArea`**: Implments exportation of LevelNumber and room number of the player's current location in the game using `FileLoader` writeClass function

## Behind the Scenes

### Design Considerations

**2. Use of JSON for Serialization**

JSON is chosen as the serialization format due to its readability, ease of use, and widespread support. It allows for straightforward mapping between Java objects and a text-based format, facilitating easy debugging and potential manual editing if necessary.