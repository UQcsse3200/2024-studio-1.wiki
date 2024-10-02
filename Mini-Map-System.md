# Overview

The Minimap System is an essential component of the game, providing players with a compact, real-time view of their surroundings in a 5 x. 5 grid system. This system utilizes a secondary camera to render a scaled-down version of the game world, enhancing navigation and making it easier for player to find various rooms in the game world.

## Minimap Component

The MinimapComponent class is the core of the minimap system. It extends RenderComponent and is basically responsible for rendering the minimap to the game screen.

### Key Features
* Renders a portion of the game map using a `TiledMapRenderer`
* Draws a player locator on the minimap
 
![image](https://github.com/user-attachments/assets/49ff2fe4-4170-44e7-9b02-37f67c4ccc32)

* Converts between tile coordinates and world positions

### Usage

![image](https://github.com/user-attachments/assets/a1e32d80-cb4a-41a5-91fd-3c5d00de4d31)
