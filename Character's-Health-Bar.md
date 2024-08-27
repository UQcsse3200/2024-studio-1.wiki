# Objective 
The objective of this task is to provide users with a real-time visual representation of player's health during gameplay. The health is displayed as a health bar above the player's head, offering an intuitive and immediate way to monitor health status. The health bar dynamically updates in response to changes in the player's health, ensuring that player are always aware of their current condition.

# Implementation Details
## Health Bar Design 
The player Health Display component implements a straightforward health bar of width 1.5 and 0.1 height that represents the player's health as a coloured bar:
* **Red Bar**: Indicates the total health capacity.
* **Green Bar**: Fills over the red bar, it's width is proportional to the player's current health proportionally.

## Positioning and Dimensions
* **Position**: The health bar is positioned above the player's heads using a constant offset which enables the x coordinate of health bar match the x coordinate of player and y coordinate just slightly above the player.
* **Dimensions**: The width and height of the health bar are fixed, but the green portion dynamically adjusts based on the player's health percentage.

## Drawing the Health Bar
The `PlayerHealthBar` class uses the `shapeRendere` class to draw the health bar:
* **Sprite Batch Handling**: The sprite batch is ended before drawing with shapeRenderer and restarted afterward to ensure compatibility between the rendering methods.
* **Matrix Handling**: The current projection matrix is copied to maintain the correct positioning of the shapes in the game world.
* **Drawing **