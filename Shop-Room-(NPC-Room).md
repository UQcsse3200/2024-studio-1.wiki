## Overview
The Shop Room is a room that is generated in `MapGenerator` to be randomly placed on the map. This room, when the user walks into it will spawn a max of 6 buyable items randomly around the room for the player to purchase.

# Key Features
1. Spawn Room from Seeded Randomly Assigned Position
2. Spawn Room Without Enemies
3. Spawn Items That Are Buyable Under Funds System

# Usage
To spawn room, method can be located in the `RoomFactory`
```java
roomFactory.createShopRoom(map.mapData.getPositions().get(roomKey),"0,0,14,10," + 0 + "," + levelNumber, roomKey)
```

# Connected Classes | UML
![image](https://github.com/user-attachments/assets/22398b02-6281-42dd-8e4e-9c449ccbbf39)

