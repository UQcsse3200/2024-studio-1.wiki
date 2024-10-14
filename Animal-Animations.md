## Animation Render System 
For detailed information on triggering animations, refer to the [Animation System](https://github.com/UQcsse3200/2024-studio-1/wiki/Animations) page.

## Sprite Sheets and Atlas Files 
Sprite sheets contain all animation frames. These are split into individual frames and named according to their action (`attack_1`, `idle_1`) in ATLAS files. The `NPCFactory` loads these assets and assigns them to NPCs.

### Sprite example
#### Spritesheet found online 
![Attack](https://github.com/user-attachments/assets/26d5d44f-41f6-4ba6-addf-d627865bd816)
#### Split with correct naming convention
![attack_1](https://github.com/user-attachments/assets/296dd53f-3b4a-4683-b2af-e7ddf063cf1d)
![attack_2](https://github.com/user-attachments/assets/3be3c43b-07f3-410f-afb8-0a346beef2c8)
![attack_3](https://github.com/user-attachments/assets/8a9d89bf-77af-48b4-8173-8b4a5b10c0a0)
![attack_4](https://github.com/user-attachments/assets/5c12ef5e-8b01-44cf-89b2-96402d19f342)
#### Atlas and SpriteSheet 
![dog](https://github.com/user-attachments/assets/6468d959-df0f-4890-8c95-dc758a8231d6)\
dog.png\
size:1024,64\
repeat:none\
attack\
index:4\
bounds:52,2,48,48\
attack\
index:3\
bounds:352,2,48,48\
attack\
index:2\
bounds:552,2,48,48\
...

## Animation Configuration and Directions
NPCs' animations are defined in the `NPCs.json` file and along with whether an animal 'isDirectable', which sets up `DirectionalComponent` to give the current direction an animal is facing. The `NPCAnimationController` is responsible for synchronising their movements from entity event triggers. Here's how directional animations are handled in code:

```java
void animateIdle() {
    if (!dead) {
        if (animator.hasAnimation("idle_right") && animator.hasAnimation("idle_left")) {
            triggerDirectionalAnimation("idle");
        } else if (animator.hasAnimation("idle")) {
            animator.startAnimation("idle");
        } else {
            throw new IllegalStateException("No idle animation found");
        }
    }
}

private void triggerDirectionalAnimation(String baseAnimation) {
    String direction = directionalComponent.getDirection();
   if (direction.equals("right")) {
        animator.startAnimation(baseAnimation + "_right");
    } else {
        animator.startAnimation(baseAnimation + "_left");
    }
}
```
The tasks then trigger the actions (idle, walk etc) and those depending on if the sprite accepts directions or not. The overall structure of the animations process is visible in the sequence diagram as below. 

## Sequence Diagram 
![image](https://github.com/user-attachments/assets/40960090-cff7-41af-95c4-ca743ceae6a3)

## UML Diagram
![UML_Animation](https://github.com/user-attachments/assets/a2d25e62-7f2e-4414-a6ae-596656c0144d)

---

[⬅ Back to Animal Overview](Animal-Overview)