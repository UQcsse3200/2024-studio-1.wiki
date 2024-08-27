# Character Animations

## Objectives

<p> The objective of this task is to display the character and provide visual feedback in the form of animations to create a realistic game environment.
Upon receiving events that affect the character, the corresponding animation should start. The end goal is to have multiple animations for the main character that play during relevant events, such as walking, running, jumping, attacks and death. For sprint 1, the animation for the character walking in the four directions (Up, Down, Left and Right) has been implemented as well as the idle/stationary animation. </p>

## Implementation Details

### PlayerAnimationController class
The <code>PlayerAnimationController</code> class has been implemented for handling all the player animations. This helps organise and manage every animation relevant to the player. The class is used to listen and respond to the triggered events, by starting or stopping the relevant animations.<br>

### KeyboardPlayerInput class
This class is an existing input handler for keyboard and touch input. <br>
Primarily for the player animation, this class has been updated to include the necessary event triggers for the <code>PlayerAnimationController</code> class to handle. The function <code>getDirection(Vector2 vector)</code> was implemented to convert the <code>Vector2</code> direction to a simplified <code>String</code> for easy referral. This is then used in the <code>triggerWalkEvent()</code> function, which has been updated to trigger "walkLeft", "walkUp", "walkRight" and "walkDown" events upon receiving the walkDirection.

### PlayerFactory class
This is an existing class that creates the player entity. <br> In regard to the player animation, a <code>AnimationRenderComponent</code> object has been added, which is used to add all the player animations from the <code>player.atlas</code> file. This provides the player entity with all the animations, which the <code>PlayerAnimationController</code> class then controls.

## Example of this on GUI
#### The following is the character's animation in the idle state: <br>

<img width="315" alt="idle" src="https://github.com/user-attachments/assets/fdf9733e-06e2-4c3e-afa1-75e5c0ad3ba9">
<br>

#### The following is the character walk animations upon receiving the different walkDirection event triggers: <br>

<img width="316" alt="up" src="https://github.com/user-attachments/assets/a6cc42ae-7398-440a-b3eb-937bf0e03dfb">
<img width="320" alt="down" src="https://github.com/user-attachments/assets/0d42b687-b707-4a43-8493-b6aa5acd59f5"> <br>
<img width="315" alt="left" src="https://github.com/user-attachments/assets/30d43797-0791-4ebc-a651-4cf2e8c7dc05">
<img width="316" alt="right" src="https://github.com/user-attachments/assets/bad920ed-9adf-48ad-823a-19968ff47823">

## UML Diagram
An overview of how the PlayerAnimationController interacts with the other classes is summarised in the UML diagram below.

![image](https://github.com/user-attachments/assets/03d3bc13-40f4-4701-b747-c061bed740b4)

## Usage
The player animation should be contained within a png file, and the associated atlas file needs to be generated.
*Note: To set up the animations, refer to* [Animations](https://github.com/UQcsse3200/2024-studio-1/wiki/Animations).<br>

The following is an example of how the walk left animation is set up.<br>
#### ***Within the PlayerFactory:***
The "walk-left" animation needs to be added to the player factory. Since walking is a repeated animation, the PlayMode is set to LOOP.
```
animator.addAnimation("walk-left", 0.2f, Animation.PlayMode.LOOP);
```
#### ***Within the KeyboardPlayerInputComponent:***
To prompt a change in animation, an event needs to be triggered. In this case, the walk left animation is triggered upon receiving the <code>walkDirection</code> in the <code>triggerWalkEvent()</code> function. <br>
```
event.getEvents().trigger("walkLeft");
```
#### ***Within the PlayerAnimationController:***
Listen for the walk left event and start the animation.<br>
```
entity.getEvents().addListener("walkLeft", this::walkLeft);
void walkLeft() { animationController.startAnimation("walk-left"); }
```
## Sample Testing
Linked below is the sample of the working of the player animations in-game. <br>

https://github.com/user-attachments/assets/e197c4a9-3c67-4000-96b3-c7be301103d2