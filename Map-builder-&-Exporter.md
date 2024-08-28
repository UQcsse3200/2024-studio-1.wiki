The `MapGenerator` class is responsible for dynamically creating and managing game maps. It provides functionality to generate rooms, connect them, and manipulate the map structure, and store item and animal information.

the `RandomNumberGenerator` is a utility class, that acts for the intent of creating repeatable seeds in actions. 

- **MapGenerator Class**: the Map generation class handler the creation of room to room connections and some difficulty system via these the a amount of rooms and connections. for this, the class takes a map size argument that when generating the rooms is used as a variable in a log function, this log function is to prevent linear and exponential behaviour with rooms. Thus allowing for difficulty to be artificially create by adding more rooms. To generate the rooms, it uses the RandomNumberGenerator child class, that is used with the second argument `seed` which is used to allow for repeatable behaviours between different maps based off the room. The Map generator would then be able to either export to be imported by `mapFactory` to allow for easy importation and saves later on, or would use the getter function to programmatically get the map and connection data. 
  
- **RandomNumberGenerator Class**: the `RandomNumberGenerator` was built with the intent to 

```java 
 public MapGenerator Map = MapGenerator(int mapSize, String seed)
 public RandomNumberGenerator rng = RandomNumberGenerator("testseed")
```

## Usage

Using the `MapGenerator` class is straightforward and pure. After creating the class, create the map with MapGenerator.create_map(), this will then generate all the map connections, animalIndexes, and ItemIndexes access room connections, player start location, and other map-specific data. Here’s an example:

```java
    MapFactory.getRoomConnections("0_0");
```

This would return the list of rooms that the input room (0_0) is connected to from the data inside the json file. 

## UML Diagram
<img width="917" alt="image" src="https://github.com/user-attachments/assets/e3fd471e-dfc7-44f8-86a7-372a4366f193">


## Behind The Scenes 

### Why JSON Configuration?

Using JSON files for map configuration allows for greater flexibility and ease of use. Team Members can quickly tweak map properties, add or remove rooms, and adjust connections without needing to recompile the game. This approach also supports rapid iteration and testing, making it ideal for game development.

### Extensibility and Flexibility

The MapConfig and MapFactory classes are designed to be extensible. As the game grows and new features are added, these classes can be expanded to support additional map features 

## References
https://blog.hubspot.com/website/json-files#:~:text=A%20JSON%20file%20stores%20data,the%20values%20containing%20related%20data.


