# Character Animations

## Objectives

<p> The objective of this task is to display the character and provide visual feedback in the form of animations to create a realistic game environment.
Upon receiving events that affect the character, the corresponding animation should start. Four characters have been implemented, a default and three 'homeless' human characters. An option to choose a bear has been added (see Animals). Each character has multiple animations, such as stationary, walking, damage, attacks and death that play during relevant event triggers. The base character (default) has animations in the four directions (Up, Down, Left and Right), whereas the three human characters has two directions (Left, Right). These have been utilized so that the following animations play in a continuous manner. To provide auditory feedback to players, sounds have been added when a character takes damage. </p>

## Implementation Details

### PlayerAnimationController class
The <code>PlayerAnimationController</code> class has been implemented for handling every player and their animations. This helps organise and manage every animation relevant to the player. The class is used to listen and respond to the triggered events, by starting or stopping the relevant animations. This also manages directional animations, ensuring any following animations are triggered in the direction of the previous animation. <br>

### KeyboardPlayerInput class
This class is an existing input handler for keyboard and touch input. <br>
Primarily for the player animation, this class has been updated to include the necessary event triggers for the <code>PlayerAnimationController</code> class to handle. The function <code>getDirection(Vector2 vector)</code> was implemented to convert the <code>Vector2</code> direction to a simplified <code>String</code> for easy referral. This is then used in the <code>triggerWalkEvent()</code> function, which has been updated to trigger "walkLeft", "walkUp", "walkRight" and "walkDown" events upon receiving the walkDirection.

### LoadPlayer class
This is an existing class that loads the player entity. <br> Regarding the player animation, a <code>AnimationRenderComponent</code> object has been added, which is used to add all the player animations from the relevant player atlas file. This provides the player entity with all the animations, which the <code>PlayerAnimationController</code> class then controls. This class also has a method to load the sounds that are played upon an attack to the character.

### PlayerActions class
This is an existing class that handles Player actions. PlayerActions class has been updated to include the death event triggers for the PlayerAnimationController class to handle. The following logic was implemented to trigger the death and stop animation, in which a boolean value is set to ensure the death is only triggered once.

```
if (entity.getComponent(CombatStatsComponent.class).isDead()) {
  entity.getEvents().trigger("stopAnimation");
    if (!dead) {
      entity.getEvents().trigger("death");
      dead = true;
    }
}
```

The PlayerAnimationController class handles these triggers by starting the death animation, and upon completion of the death animation, removes the character from the screen to allow the corpse to be rendered.

### CombatStatsComponent class
CombatStatsComponent class has been updated to include the damage event triggers for the PlayerAnimationController class to handle. Upon receiving a hit within the hit function, the "playerHit" trigger is called.

## Example Animations on GUI

<img src="https://github.com/user-attachments/assets/09eced16-43db-4132-aab6-9712e72dfdbb" width="450"/>
<img src="https://github.com/user-attachments/assets/3dad4a39-f361-4bca-b80f-d316dd35867f" width="450"/> <br>
<img src="https://github.com/user-attachments/assets/a75bd088-c1bc-45ed-8022-4b1dd62a77e4" width="450"/>
<img src="https://github.com/user-attachments/assets/fa5500fc-f9ea-422a-8cb8-22de44021d39" width="450"/>


## UML Diagram
The UML diagram for the updated PlayerAnimationController 

<img width="316" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/75ada001-6d43-41cf-bc4e-9a69793a521b">

An overview of how the PlayerAnimationController interacts with the other classes is summarised in the UML diagram below.

<img width="590" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/03d3bc13-40f4-4701-b747-c061bed740b4">

## Sequence Diagram
The sequence diagram for the "walk left" character animation is summarised below. This includes the create() and walkLeft() function in PlayerAnimationController.

<img width="516" alt="PlayerAnimationController_create" src="https://github.com/user-attachments/assets/8510169a-b2a4-41bb-9d16-2fac52be3060"> <br>
<img width="316" alt="PlayerAnimationController_walkLeft" src="https://github.com/user-attachments/assets/df49c62f-9f1d-4591-96ea-e3f7cc92073a"> 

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

Linked below is two different sample testing of all the player animations in-game. <br>

https://github.com/user-attachments/assets/3ef1bed3-b954-4473-b2aa-8060625789e7

https://github.com/user-attachments/assets/b40dd9c7-402f-4641-add6-93ef1a4f576c

### Test Plan
Manual UI Testing Plan

Objective: To verify the animation is working for each character during in-game scenarios.

Scenario 1: Walk-direction triggers play the correct animation
- Task: Start the game and use the keys to move the player in different directions.
- Expected Outcome: The player animation associated with the correct walk direction should start.

Scenario 2: Damage triggers play the correct animation
- Task: Start the game and move towards the enemies, letting them attack you.
- Expected Outcome: The player animation associated with the damage trigger should start.

Scenario 3: Idle triggers play the correct animation
- Task: Start the game and use the keys to move the player in different directions, then stop.
- Expected Outcome: When no triggers are received, the idle animations should be playing.

Scenario 4: Death triggers play the correct animation
- Task: Start the game and move towards the enemies, letting them attack you until health reaches 0.
- Expected Outcome: The death animation should play, and the corpse then displayed.

Scenario 5: Animation works throughout each level
- Task: Start the game and progress through levels.
- Expected Outcome: The desired animations should play throughout the game.

Scenario 6: Animation works when multiple triggers are sent
- Task: Start the game and walk towards an enemy, letting them attack.
- Expected Outcome: The walk animation and damage animation should play.

Scenario 7: Directional animations
- Task: Start the game and walk in a different direction and stop walking.
- Expected Outcome: The idle animation should start playing in the same direction
- Additional Task: Get damage, attack and die in-game
- Expected Outcome: The damage and death animations should be in the same direction as previous movement.

## References
Below is the citation for the use of the assets. <br>

Bagong Games: Hana Caraka - base character by Bagong Games, itch.io. (5 March 2024) <br>
Available at: https://bagong-games.itch.io/hana-caraka-base-character (Accessed: 20 August 2024).

Free Homeless Pixel Sprite Sheets, itch.io. <br>
Available at: https://free-game-assets.itch.io/free-homeless-character-sprite-sheets-pixel-art (Accessed: 20 September 2024).

20110302_ouch.ogg, freesound. <br>
Available at: https://freesound.org/people/DanielCraig909/sounds/496904/

bell.ogg, freesound. <br>
Available at: https://freesound.org/people/passllooll/sounds/557282/

Hit Impact, freesound. <br>
Available at: https://freesound.org/people/MadPanCake/sounds/660770/

Tossing a thing at someone. <br>
Available at: https://freesound.org/people/pfranzen/sounds/321505/
