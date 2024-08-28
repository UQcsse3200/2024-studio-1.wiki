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
### Room Connection
### Blackout Component
The BlackoutComponent is a rendering component that creates a blackout effect in the game, useful for transitions between rooms
**_**Key Features**_**
1. Extends RenderComponent for integration with the game's rendering system
2. Uses ShapeRenderer to draw the blackout effect
3. Implements a smooth fade-in and fade-out transition
4. Configurable duration for the blackout effect
_Class Structure_


