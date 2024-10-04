# Character Animations

## Objectives

<p> The objective of this task is to display the character and provide visual feedback in the form of animations to create a realistic game environment.
Upon receiving events that affect the character, the corresponding animation should start. The end goal is to have multiple animations for the main character that play during relevant events, such as walking, running, jumping, attacks and death. For sprint 1, the animation for the character walking in the four directions (Up, Down, Left and Right) has been implemented as well as the idle/stationary animation. For sprint 2, this has been updated to play the damage animation and the death animation. For sprint 3, this has been updated to accommodate new characters and their animations, also adding sounds to alert players when they take damage. </p>

## Implementation Details

### PlayerAnimationController class
The <code>PlayerAnimationController</code> class has been implemented for handling every player and their animations. This helps organise and manage every animation relevant to the player. The class is used to listen and respond to the triggered events, by starting or stopping the relevant animations. <br>

### KeyboardPlayerInput class
This class is an existing input handler for keyboard and touch input. <br>
Primarily for the player animation, this class has been updated to include the necessary event triggers for the <code>PlayerAnimationController</code> class to handle. The function <code>getDirection(Vector2 vector)</code> was implemented to convert the <code>Vector2</code> direction to a simplified <code>String</code> for easy referral. This is then used in the <code>triggerWalkEvent()</code> function, which has been updated to trigger "walkLeft", "walkUp", "walkRight" and "walkDown" events upon receiving the walkDirection.

### LoadPlayer class
This is an existing class that loads the player entity. <br> Regarding the player animation, a <code>AnimationRenderComponent</code> object has been added, which is used to add all the player animations from the relevant player atlas file. This provides the player entity with all the animations, which the <code>PlayerAnimationController</code> class then controls. In Sprint 3, this class added a method to load the sounds that required for alerting when players attacked.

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

## Example of this on GUI

### **Sprint 1**
#### Base character idle state and walk animations: <br>
<img width="215" alt="idle" src="https://github.com/user-attachments/assets/fdf9733e-06e2-4c3e-afa1-75e5c0ad3ba9">
<img width="216" alt="up" src="https://github.com/user-attachments/assets/a6cc42ae-7398-440a-b3eb-937bf0e03dfb">
<img width="220" alt="down" src="https://github.com/user-attachments/assets/0d42b687-b707-4a43-8493-b6aa5acd59f5"> <br>
<img width="215" alt="left" src="https://github.com/user-attachments/assets/30d43797-0791-4ebc-a651-4cf2e8c7dc05">
<img width="216" alt="right" src="https://github.com/user-attachments/assets/bad920ed-9adf-48ad-823a-19968ff47823">

### **Sprint 2**

#### Base character damage and death animations: <br>

<img width="416" alt="damage-1" src="https://github.com/user-attachments/assets/8c029f3e-9786-4d7f-8377-fd841175aac0">
<img width="416" alt="damage-2" src="https://github.com/user-attachments/assets/ddbaebc2-8494-4c1a-b3bf-afe991d3437f">
<img width="416" alt="death-1" src="https://github.com/user-attachments/assets/c1d210e0-700b-4d94-a439-644173ec313a">
<img width="416" alt="death-2" src="https://github.com/user-attachments/assets/727612a4-b211-4460-829b-f8bcfba72b08">

### **Sprint 3**

<img src="https://github.com/user-attachments/assets/0534ad68-ae3a-4562-acfc-e66aeb395029" width="450"/>
<img src="https://github.com/user-attachments/assets/5a0f7a79-71c0-4d4d-ade9-e545249b2299" width="450"/> <br>
<img src="https://github.com/user-attachments/assets/cd9fe4e2-8789-47fd-9320-746ba62dd495" width="450"/>
<img src="https://github.com/user-attachments/assets/b5f351b0-9a71-4db3-b56c-5fa5bf14b9f6" width="450"/>

## UML Diagram
The UML diagram for the updated PlayerAnimationController 

<img width="416" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/75ada001-6d43-41cf-bc4e-9a69793a521b">

An overview of how the PlayerAnimationController interacts with the other classes is summarised in the UML diagram below.

<img width="590" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/03d3bc13-40f4-4701-b747-c061bed740b4">

## Sequence Diagram
The sequence diagram for the walkLeft() and the create() function in PlayerAnimationController are summarised below.

<img width="316" alt="PlayerAnimationController_walkLeft" src="https://github.com/user-attachments/assets/df49c62f-9f1d-4591-96ea-e3f7cc92073a"> <br>
<img width="516" alt="PlayerAnimationController_create" src="https://github.com/user-attachments/assets/a3dba4d5-33a4-4b8d-8014-536999e02983">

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
### **Sprint 1 and 2**
Linked below is the sample testing of the working of the player walking in-game. <br>

https://github.com/user-attachments/assets/e197c4a9-3c67-4000-96b3-c7be301103d2

Linked below is the sample testing of the working of the player damage and death in-game. <br>

https://github.com/user-attachments/assets/e98e9ad2-41ed-4d87-96da-e5d25b4b1a6c

### **Sprint 3**
Linked below is the sample testing of the working of the player and new player animations in-game. <br>

https://github.com/user-attachments/assets/3ef1bed3-b954-4473-b2aa-8060625789e7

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


