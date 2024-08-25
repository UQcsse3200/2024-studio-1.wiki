The `MapConfig` and `MapFactory` classes are designed to provide a flexible and dynamic way to load and manage game maps. These classes allow for easy configuration and retrieval of map data from JSON files, making it simpler to manage complex maps with multiple rooms, connections, items, and animals.

## Key Components

- **MapConfig Class**: This class defines the structure of the map configuration, including room connections, player start location, seed, and map size. The `MapConfig` class acts as a blueprint for the map, storing essential data that the game engine uses to render the map and manage gameplay.
  
- **MapFactory Class**: The `MapFactory` class handles the loading of map data from a JSON configuration file and provides methods to retrieve specific map details such as room connections, item locations, and animal indices. It ensures that the map is correctly initialised and accessible throughout the game. The `FileLoader` class with the readClass method provided in the game engine help in loading the data from the json file into the `MapConfig` class as highlighted below. 

```java 
 public static final MapConfigs mapData = FileLoader.readClass(MapConfigs.class, "configs/map.json");
```

## Usage

Using the `MapFactory` class is straightforward. After loading the map data, you can easily access room connections, player start location, and other map-specific data. Here’s an example:

```java
public class MapFactory {
    public static List<int[]> getRoomConnections(String room) {
        List<String> connections = mapData.room_connections.get(room);
        if (connections == null) {
            throw new IllegalArgumentException("Room"+ room +"doesn't exist or has no connections");
        }
        List<int[]> roomConnections = new ArrayList<>();
        for (String connection : connections) {
            //Splitting the room connection coordinates into a list of [x,y]
            //coordinates
            String[] parts = connection.split("_");
            int[] coordinates = new int[]{Integer.parseInt(parts[0]), Integer.parseInt(parts[1])};
            roomConnections.add(coordinates);
        }
        return roomConnections;
    }
}
```

## Map Seed

The map seed is a key component of procedural generation, allowing the game to generate maps based on a specific seed value. This ensures that the same seed will always produce the same map, providing consistency in map generation. This will be done by @CameronBadman's Random Number Generator.

## Behind The Scenes 

### Why JSON Configuration?

Using JSON files for map configuration allows for greater flexibility and ease of use. Team Members can quickly tweak map properties, add or remove rooms, and adjust connections without needing to recompile the game. This approach also supports rapid iteration and testing, making it ideal for game development.

### Extensibility and Flexibility

The MapConfig and MapFactory classes are designed to be extensible. As the game grows and new features are added, these classes can be expanded to support additional map features 

## References
https://blog.hubspot.com/website/json-files#:~:text=A%20JSON%20file%20stores%20data,the%20values%20containing%20related%20data.


