# Overview

The Minimap System is an essential component of the game, providing players with a compact, real-time view of their surroundings in a 5 x. 5 grid system. This system utilizes a secondary camera to render a scaled-down version of the game world, enhancing navigation and making it easier for player to find various rooms in the game world.

## Minimap Component

The MinimapComponent class is the core of the minimap system. It extends RenderComponent and is basically responsible for rendering the minimap to the game screen.

### Key Features
* Renders a portion of the game map using a `TiledMapRenderer`
* Draws a player locator on the minimap ( as shown green is the player coordinates and the room connection keeps changing relatively as th player navigates the game )
 <img src="https://github.com/user-attachments/assets/1096d0d4-18f4-4343-bbd4-1a6ee070ab2a" alt="Minimap Example" width="300" />

* Converts between tile coordinates and world positions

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
![image](https://github.com/user-attachments/assets/1a642479-6fae-46f1-b9fd-56525b1a2c1e)

1. Boss Room - 

![image](https://github.com/user-attachments/assets/1dfd4d7b-52df-41fb-a205-b74960972c8e)

1. Gambling room -

![image](https://github.com/user-attachments/assets/30637b5a-e2e2-47da-81d3-a99b458f5175)

1. NPC Shop room -

![image](https://github.com/user-attachments/assets/a2844b40-15fb-44ac-8e83-54cb532ef249)


1. overall minimap.png asset:
![image](https://github.com/user-attachments/assets/22f1204b-0792-445b-aaa3-b9ba0fbd332a)


