# Character Corpse

## Objectives

<p> The objective of this task is to display the corpse image upon the character death in order to align with the game design brief and create a consistent game story. Upon receiving the event of character death, the corpse image should be rendered in place of the character. </p>

## Implementation Details

### DeathPlayerAnimation class
The <code>DeathPlayerAnimation</code> class has been implemented for drawing the corpse, which extends from the UIComponent. This utilises the draw function to size the image appropriately and obtains the current position of the character on the game screen, to render it in the same location. In order to start the draw two conditions must be achieved, which is the <code>entity.getComponent(CombatStatsComponent.class).isDead()</code> and the <code>entity.getComponent(PlayerAnimationController.class).stopAnimation()</code>. This ensures the player health has reached zero and the death animation has finished before the corpse gets displayed.<br>

### PlayerActions and PlayerAnimationController class
Primarily for the player corpse, the <code>PlayerActions</code> class has been updated to include the necessary event triggers for the <code>PlayerAnimationController</code> class to handle. The following logic was implemented to trigger the death and stop animation, in which a boolean value is set to ensure the death is only triggered once.
```
if (entity.getComponent(CombatStatsComponent.class).isDead()) {
  entity.getEvents().trigger("stopAnimation");
    if (!dead) {
      entity.getEvents().trigger("death");
      dead = true;
    }
}
```
The <code>PlayerAnimationController</code> class then handles these triggers by starting the death animation, and upon completion of the animation, removes the character from the screen to allow the corpse to be rendered.

### PlayerFactory class
This is an existing class that creates the player entity. In regard to the player corpse, a <code>DeathPlayerAnimation</code> object has been added, which is used to control the rendering of the player corpse.

## Example of this on GUI
#### The following is the character's animation in the idle state: <br>

<img width="740" alt="image" src="https://github.com/user-attachments/assets/84d9b796-f5dd-4765-aa23-4f82a76dc98e">

<br>

## UML Diagram
An overview of the DeathPlayerAnimation is summarised in the UML diagram below.

<img width="715" alt="DeathPlayerAnimation" src="https://github.com/user-attachments/assets/f0829c38-9b97-463c-8d7c-7e402729e2cb">

## Sequence Diagram
An overview of the DeathPlayerAnimation draw function is summarised in the Sequence diagram below.

<img width="715" alt="DeathPlayerAnimationSEQUENCE" src="https://github.com/user-attachments/assets/6679d75c-39f0-4366-b81d-ffe828a30997">

## Usage
The necessary image should be contained within a png file in the assets directory for easy referral within the DeathPlayerAnimation class. The following is an example of how to set up the DeathPlayerAnimation.<br>

```
Entity entity = new Entity();
entity.addComponent(new DeathPlayerAnimation());
```
## Sample Testing
Linked below is the sample of the corpse animation working. <br>

https://github.com/user-attachments/assets/798b34ec-2aef-49c6-a4a7-ee7303e3ba8f

## References
Below is the citation for the use of the corpse asset.

Premium vector: Pixel art of corpse bag murder (no date) Freepik.
Available at: https://www.freepik.com/premium-vector/pixel-art-corpse-bag-murder_62566011.htm
(Accessed: 11 August 2024).