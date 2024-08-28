# Room Class
Room extends Entity and represents a single room in the game.
## Key Features
1. Manages connections to other rooms
1. Stores items within the room
1. Tracks whether the player is inside the room
1. Stores the room's position on the grid
## Important Methods
`connectRoom(RoomDirection direction, Room connectedRoom)`: Establishes a two-way connection between rooms
`getConnectedRoom(RoomDirection roomDirection)`: Retrieves the connected room in a specific direction
`addItem(Entity item)`: Adds an item to the room
`enter() and exit()`: Manages the player's presence in the room
`setRoomPosition(GridPoint2 roomPos)`: Sets the room's position on the grid
## Potential Extensions
_Room Types_: Implement different room types by extending the Room class
_Enhancement  Effects_: Add methods to apply room-specific effects (e.g., darkness, hazards)
_Capacity Limit_: Implement a maximum capacity for items and entities in a room

# RoomDirection Enum
RoomDirection defines the possible directions for room connections.
## Key Method
`getOppositeDirection()`: Returns the opposite direction
Values - 'NORTH, SOUTH, EAST, WEST

## Potential Extensions
_Diagonal Directions_: Add NORTHEAST, NORTHWEST, SOUTHEAST, SOUTHWEST for more complex layouts
_3D Support_: Extend to include UP and DOWN for multi-level structures

# RoomFactory 
RoomFactory is responsible for creating and configuring Room entities.

## Key Methods
`createRoom(boolean isInside)`: Creates a basic room entity
`createConnections(Room mainRoom, Room north, Room south, Room east, Room west)`: Establishes connections between rooms
Utilizes the physics system through `PhysicsComponent` and `ColliderComponent`
Can be easily integrated with the map generation system and entity management

## Usage

![image](https://github.com/user-attachments/assets/529bbc1c-5b79-4aac-8675-5eec47aaf124)


## UML 

The UML diagram shows:
The `Entity class` as the base class for Room.
The `Room class` with its properties and methods, including its relationships with Entity (for items) and other Room instances (for connections).
The `RoomDirection enum` with its values and method.
The `RoomFactory class` with its static methods for creating rooms and connections.

![image](https://github.com/user-attachments/assets/d08fdd1a-a0ec-422a-8210-a109f2a2de23)

## TEST PLAN

[ROOM CLASS TEST PLAN](https://github.com/UQcsse3200/2024-studio-1/wiki/Testing-plan-for-ROOM-class/_edit)


REFRENCES - AI FOR LANGAUGE AND ENHANCEMENT PURPOSES