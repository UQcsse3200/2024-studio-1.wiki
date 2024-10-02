# Overview

The Minimap System is an essential component of the game, providing players with a compact, real-time view of their surroundings in a 5 x. 5 grid system. This system utilizes a secondary camera to render a scaled-down version of the game world, enhancing navigation and making it easier for player to find various rooms in the game world.It has various key components such as

* Minimap Component
* Minimap Tile
* Renderer
* Renderer Service

## Minimap Component

The MinimapComponent class is the core of the minimap system. It extends RenderComponent and is basically responsible for rendering the minimap to the game screen.

###  Features
* Renders a portion of the game map using a `TiledMapRenderer`
* Draws a player locator on the minimap ( as shown green is the player coordinates and the room connection keeps changing relatively as th player navigates the game )

    <img src="https://github.com/user-attachments/assets/1096d0d4-18f4-4343-bbd4-1a6ee070ab2a" alt="Minimap Example" width="300" />

* Converts between tile coordinates and world positions

### Main Methods

* `tileToWorldPosition(GridPoint2 tilePos)` - Converts tile coordinates to world positions
* `getMapBounds(int layer)` - Returns the dimensions of the map layer
* `draw(SpriteBatch batch)` -  Renders the minimap and player locator

### Usage

![image](https://github.com/user-attachments/assets/7ab4238a-f08d-442e-96ac-7eb1b706baff)


## Minimap Tile

The MinimapTile class implements `TiledMapTile` and represents individual tiles on the minimap.

### Key Features

* Stores texture region for the tile
* Manages tile properties such as ID and blend mode

### Tilesets 

The minimap uses different tile sets for `Normalroom`,`boss room`,`Gamblingroom` and `NPC shop room` to provide visual distinction to the player 

1. Normal room - 

   <img src="https://github.com/user-attachments/assets/1a642479-6fae-46f1-b9fd-56525b1a2c1e" alt="Normal Room" height="100" width="100" />

2. Boss Room - 

   <img src="https://github.com/user-attachments/assets/1dfd4d7b-52df-41fb-a205-b74960972c8e" alt="Boss Room" height="100" width="100" />

3. Gambling room -

   <img src="https://github.com/user-attachments/assets/30637b5a-e2e2-47da-81d3-a99b458f5175" alt="Gambling Room" height="100" width="100" />

4. NPC Shop room -

   <img src="https://github.com/user-attachments/assets/a2844b40-15fb-44ac-8e83-54cb532ef249" alt="NPC Shop Room" height="100" width="100" />

5. Overall minimap asset -

   <img src="https://github.com/user-attachments/assets/22f1204b-0792-445b-aaa3-b9ba0fbd332a" alt="Overall Minimap"  width="300"/>

## Minimap Factory

Basically its responsible for creating and managing minimap instances for different rooms in the game.

### Key Features

* Creates minimap instances for different room types (Normal, Boss, Gambling, NPC Shop)
* Manages tile sets for each room type
* Handles room connections and layouts

### Usage 

![image](https://github.com/user-attachments/assets/6c4a26f7-77be-4d13-80f6-f65fce877230)

### Connection system

* The minimap uses a connection code system to determine room layouts:
* The code is a 4-digit binary string (e.g., "1101")
* Each digit represents a direction: North, South, West, East
* '1' indicates a connection, '0' indicates no connection - "1101" means the room has connections to the North, South, and West, but not to the East.

## Renderer 

The Renderer class manages the rendering of both the main game scene and the minimap. It utilizes two cameras:
`mainCamera`: For rendering the main game world

`secondaryCamera`: For rendering the minimap

`renderSecondaryScene()`: Renders the minimap using the secondary camera

## Implementing minimap 

1. Create instances of `MinimapComponent` for each area that needs a minimap.
1. Register the MinimapComponent with the RenderService.
1. Ensure the Renderer is set up with both main and secondary cameras.
1. Update the player's position on the minimap in the game loop.

![image](https://github.com/user-attachments/assets/27c97bdc-c84c-42b6-8d8a-f5306c6fa5e3)

## UML of Minimap System

![image](https://github.com/user-attachments/assets/ca8e78a1-5195-41e8-acff-dc1f0278e475)

## Minimap

![image](https://github.com/user-attachments/assets/6432bedf-0ee0-4f91-958a-eaa8b60714bf)



