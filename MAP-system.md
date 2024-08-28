The **map system** in Beast Breakout is designed to create dynamic, replayable levels while maintaining a consistent atmosphere and gameplay experience. It utilizes a seed-based randomization system to generate unique layouts for each playthrough.


# Key Components
## Map Configuration
Describes the structure of map configurations, including:
* Room connections 
* Room Directions 
* Seed
* Map size 

## MapFactory Class

## Seed-Based Randomization
The map system uses a random seed  to determine:
*  Number and location of doors in each room
*  Animal sets for each room
*  Item drops
*  Ending room location

## Map Structure
Maps consist of various rooms and each of those rooms are connected via doors, with locations determined by the seed
The system reuses similar room layouts with different enemy configurations to extend gameplay.
### Grid Rendering 
GridRenderer extends OrthogonalTiledMapRenderer to provide additional grid overlay functionality.

![image](https://github.com/user-attachments/assets/d27f139f-78e4-47c6-913b-901ad0ad4deb)

**_**Key Features**_**
1.  Renders the base tiled map
2. Draws a grid overlay on top of the map
3. Adjusts to the camera and map scale

**Class Structure**
`render()`: Overrides the base render method to include grid drawing
`drawGrid()`: Draws the grid lines over the map
`ShapeRenderer` for efficient line drawing

`**Usage**`

![image](https://github.com/user-attachments/assets/cb3ce692-20cf-415f-a266-7b382958d127)


### Blackout Component
The BlackoutComponent is a rendering component that creates a blackout effect in the game, useful for transitions between rooms
**_**Key Features**_**
1. Extends RenderComponent for integration with the game's rendering system
2. Uses ShapeRenderer to draw the blackout effect
3. Implements a smooth fade-in and fade-out transition
4. Configurable duration for the blackout effect
_**Class Structure**_
It uses `ShapeRenderer` to access the render service and stage

![image](https://github.com/user-attachments/assets/9108e9f5-5d3f-4357-9c11-f94ef67c593d)

It has `Fields`, `constructors` and `methods` respectively in order

![image](https://github.com/user-attachments/assets/b4cd37f1-0e4f-4ca5-80a2-a37a80d3c84b)

`**Usage**`
Add it to an entity in your game -> Call `triggerBlackout(duration)` when you want to activate the effect ->The component will automatically handle the rendering and fading

### UML DIAGRAM

![image](https://github.com/user-attachments/assets/9665127c-2962-45d1-b8d9-eb10f65da01c)



