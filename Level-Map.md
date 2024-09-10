The `LevelMap` class is designed to provide a flexible and dynamic way to load and manage game maps. This class allows for easy configuration and retrieval of map data from JSON files, making it simpler to manage complex maps with multiple rooms, connections, items, and animals.

## Key Components
  
- **LevelMap Class**: The `LevelMap` class handles the loading of map data from the `MapGenerator` and provides methods to retrieve specific map details such as room connections, item locations, and animal indices. It ensures that the map is correctly initialised and accessible throughout the game. The `FileLoader` class with the writeClass method provided in the game engine helps in exporting the data from map generator into a json file as highlighted below.

```java
public void exportMapGenerator(String path) {
        FileLoader.writeClass(mapData.getClass(), path);
    }
```

## Usage

Using the `LevelMap` class is straightforward. After loading the map data, you can easily access room connections, player start location, and other map-specific data. Here’s an example:

```java
    LevelMap.getRoomConnections("0_0");
```

This would return the list of rooms that the input room (0_0) is connected to from the data created by the `MapGenerator`

### Extensibility and Flexibility

The `LevelMap` class is designed to be extensible. As the game grows and new features are added, these classes can be expanded to support additional map features 



