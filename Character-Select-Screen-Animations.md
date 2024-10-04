# Player Select Screen Animation

## Objectives

<p> The objective of this task is to animate the players on the select screen to enhance the game and give the players a personality. Upon navigating to the Player Select screen, the PlayerSelectAnimation class is called to load and draw the animations for each character. </p>

## Implementation Details
The current rendition involves:

### PlayerSelectDisplay class
The <code>PlayerSelectDisplay</code> class has been implemented for handling the UI for the Player Select screen. Within this class, the PlayerSelectAnimation is called to add the player animations to the table. In addition, a new AnimationRenderComponent was added within the addActors function to enable animations. <br>

### PlayerSelectAnimation class
This class has been implemented to extend from Actor and draw each frame of the animation. This class receives both the <code>AnimationRenderComponent</code> and the Player config files. From the config file, the player atlas file is mapped to the PlayerNum enum to simplify the code and easily distinguish between the players. The <code>AnimationRenderComponent</code> is then used to add the required animations, render them and start the animation. 

### AnimationRenderComponent class
To be able to render the animation in the <code>PlayerSelectAnimation</code>, the addition of the update(float Delta) and getCurrentFrame() function were added to the <code>AnimationRenderComponent</code>. The getCurrentFrame() returns the current Texture Region being animated. The update(float Delta) is used to keep track of the time passed since the last drawn frame.

## Example of this on GUI
#### The following is all the player animation's on the Select Screen: <br>

<img src="https://github.com/user-attachments/assets/a3e076f9-a588-46f9-8946-69577e19ac09">

## UML Diagram
The UML diagram for the PlayerSelectAnimation class

<img width="416" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/44b2848b-a3a4-42b8-856b-0c80169ce81a">

## Sequence Diagrams
The sequence diagram for the startAnimation function:<br>
<img width="416" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/b631f310-7419-4f64-8293-5cab89ff75ae">

The sequence diagram for the draw function:<br>
<img width="416" alt="PlayerAnimationController" src="https://github.com/user-attachments/assets/7ba775c2-9436-449a-8619-02072b9d6e57">

## Usage
The player animation should be contained within a png file, and the associated atlas file needs to be generated.
*Note: To set up the animations, refer to* [Animations](https://github.com/UQcsse3200/2024-studio-1/wiki/Animations).<br>

The following is an example of how the "special" animation is set up for a Player.<br>
#### ***Within the PlayerSelectAnimation class***

_Add player as Player1_
```
public enum PlayerNum {
        Player1,
}

private PlayerNum mapTextureAtlasToPlayerNum(String textureAtlas) {
        return switch (textureAtlas) {
            case "images/player/player.atlas" -> PlayerNum.Player1;
}
```

_The "special" animation needs to be added. Since it should be constantly playing, the PlayMode is set to LOOP._
```
initializeAnimations() {
        animator.addAnimation("special", 0.2f, Animation.PlayMode.LOOP);
}
```

_Start the animation with the added animation_
```
public void startAnimation() {
        String animationName = switch (player) {
            case Player1 -> "special";
        };
        animator.startAnimation(animationName);
    }
}
```

## Sample Testing
Linked below is the sample testing of the working of the player select animations. <br>
(As of 25 Sep. 2024)

[!Player Select Screen](https://github.com/user-attachments/assets/af077269-88f2-4752-b0b3-6cdf4128f7de)


Test Plan
Manual UI Testing Plan

Objective: To verify the animation is working for each character on the Select Screen.

Scenario 1: Walk-direction triggers play the correct animation
Task: Stay on the select screen.
Expected Outcome: The animations for every character should start.

Scenario 2: Damage triggers play the correct animation
Task: Start the game and play, before exiting and moving back to the select screen.
Expected Outcome: The animations for every character should start.

## References
Below is the citation for the use of the assets. <br>

Bagong Games: Hana Caraka - base character by Bagong Games, itch.io. (5 March 2024) <br>
Available at: https://bagong-games.itch.io/hana-caraka-base-character (Accessed: 20 August 2024).

Free Homeless Pixel Sprite Sheets, itch.io. <br>
Available at: https://free-game-assets.itch.io/free-homeless-character-sprite-sheets-pixel-art (Accessed: 20 September 2024).