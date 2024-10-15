# Animal Animations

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
![dog](https://github.com/user-attachments/assets/6468d959-df0f-4890-8c95-dc758a8231d6)

dog.png
size:1024,64
repeat:none
attack
index:4
bounds:52,2,48,48
attack
index:3
bounds:352,2,48,48
attack
index:2
bounds:552,2,48,48
...

## Animation Configuration and Directions
NPCs' animations are defined in the `NPCs.json` file, including whether an animal 'isDirectable', which sets up `DirectionalComponent` to give the current direction an animal is facing. The `NPCAnimationController` is responsible for synchronizing their movements from entity event triggers.

Here's how directional animations are handled in code:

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

The tasks then trigger the actions (idle, walk, etc.) based on whether the sprite accepts directions or not.

## Simplified Class Diagram

```mermaid
classDiagram
    class Entity {
        +addComponent(Component)
        +getComponent(Class)
    }
    class AnimationRenderComponent {
        -Map animations
        +addAnimation(String, float)
        +startAnimation(String)
    }
    class NPCAnimationController {
        +animateIdle()
        +animateWalk()
        +animateAttack()
    }
    class DirectionalNPCComponent {
        -String direction
        +setDirection(String)
        +getDirection()
    }
    class AITaskComponent {
        -List priorityTasks
        +addTask(PriorityTask)
        +update()
    }

    Entity "1" *-- "1" AnimationRenderComponent
    Entity "1" *-- "1" NPCAnimationController
    Entity "1" *-- "1" DirectionalNPCComponent
    Entity "1" *-- "1" AITaskComponent
    NPCAnimationController --> AnimationRenderComponent : uses
    NPCAnimationController --> DirectionalNPCComponent : uses
    AITaskComponent --> NPCAnimationController : triggers animations
```


## Sequence Diagram

### Initialization

```mermaid
sequenceDiagram
    participant NPCFactory
    participant Entity
    participant AnimationRenderComponent
    participant NPCAnimationController
    
    NPCFactory->>Entity: create()
    NPCFactory->>Entity: addComponent(AnimationRenderComponent)
    NPCFactory->>Entity: addComponent(NPCAnimationController)
    NPCFactory->>AnimationRenderComponent: addAnimation("idle", 0.1f)
    NPCFactory->>AnimationRenderComponent: addAnimation("walk", 0.1f)
```

### Triggering an Animation

```mermaid
sequenceDiagram
    participant AITaskComponent
    participant Entity
    participant NPCAnimationController
    participant AnimationRenderComponent
    
    AITaskComponent->>Entity: getEvents().trigger("walk")
    Entity->>NPCAnimationController: animateWalk()
    NPCAnimationController->>AnimationRenderComponent: startAnimation("walk")
```

### Rendering an Animation

```mermaid
sequenceDiagram
    participant GameLoop
    participant Entity
    participant AnimationRenderComponent
    
    GameLoop->>Entity: update()
    Entity->>AnimationRenderComponent: update()
    AnimationRenderComponent->>AnimationRenderComponent: getCurrentFrame()
    AnimationRenderComponent->>GameLoop: draw(SpriteBatch)
```