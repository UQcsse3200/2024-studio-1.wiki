## Description

The Animal Health System in our game provides a comprehensive system for managing Non-Player Character (NPC) health, death animations, and health bar visualisation. This system enhances the game's visual feedback and contributes to a more immersive player experience.

## Components

### 1. NPCDeathHandler

The `NPCDeathHandler` component manages the death process for NPCs.

#### Key Features:
- Plays a death animation when the NPC's health reaches zero
- Disables physics and AI components upon death
- Removes the entity from the game after the death animation completes

#### Implementation:

```java
public class NPCDeathHandler extends Component {
    public static final float DEATH_ANIMATION_DURATION = 1.0f;
    public static final List<Integer> deadEntities = new ArrayList<>();

    // ... (rest of the code as provided)

    private void onDeath() {
        if (!isDead) {
            isDead = true;
            deadEntities.add(entity.getId());

            // Play death animation if available
            if (animator != null && animator.hasAnimation("death")) {
                animator.startAnimation("death");
            }

            // Disable physics and AI components
            entity.getComponent(PhysicsComponent.class).setEnabled(false);
            entity.getComponent(AITaskComponent.class).setEnabled(false);

            // Schedule entity removal
            Timer.schedule(new Timer.Task() {
                @Override
                public void run() {
                    ServiceLocator.getEntityService().unregister(entity);
                    entity.dispose();
                    deadEntities.remove(Integer.valueOf(entity.getId()));
                }
            }, DEATH_ANIMATION_DURATION);
        }
    }
}
```

### 2. NPCHealthBarComponent

The `NPCHealthBarComponent` renders a visual health bar above NPCs.

#### Key Features:
- Displays current health as a percentage of maximum health
- Uses color-coding (red for empty, green for filled) for intuitive visualization

#### Implementation:

```java
public class NPCHealthBarComponent extends RenderComponent {
    public static final float WIDTH = 1f;
    public static final float HEIGHT = 0.1f;
    public static final float OFFSET_Y = 1.2f;

    // ... (rest of the code as provided)

    @Override
    public void draw(SpriteBatch batch) {
        // ... (drawing logic as provided)
    }
}
```

## Logic and Working

1. **Health Management**: 
   - The `CombatStatsComponent` (not shown in the provided code) manages the NPC's health.
   - When health reaches zero, it triggers the "died" event.

2. **Death Handling**:
   - The `NPCDeathHandler` listens for the "died" event.
   - Upon death, it plays the death animation, disables physics and AI, and schedules the entity's removal.

3. **Health Bar Visualization**:
   - The `NPCHealthBarComponent` continuously renders the health bar above the NPC.
   - It calculates the health percentage and draws a proportional green bar over a red background.

## Integration Guide

To integrate these components into an NPC entity:

1. Add the components to your NPC entity creation method:

```java
Entity createNPC() {
    return new Entity()
        .addComponent(new CombatStatsComponent(100, 10))  // health, attack
        .addComponent(new NPCDeathHandler())
        .addComponent(new NPCHealthBarComponent())
        // ... other components
}
```

2. Ensure your NPC entity has an `AnimationRenderComponent` with a "death" animation for the death sequence to work properly.

3. Make sure to call the `draw()` method of `NPCHealthBarComponent` in your rendering loop.

## Design Considerations

- **Modularity**: The separation of death handling and health bar rendering into distinct components allows for easy reuse and maintenance.
- **Performance**: The use of `ShapeRenderer` for health bars is efficient for rendering multiple NPCs.
- **Extensibility**: The current design allows for easy addition of new features, such as different types of status effects or more complex health systems.

## Reflection on Changes

During development, we made the following adjustments to our original plan:

1. **Centralized Dead Entity Tracking**: We added a static list `deadEntities` in `NPCDeathHandler` to keep track of dead entities globally. This change was made to facilitate easier cleanup and prevent potential issues with interacting with dead entities.

2. **Delayed Entity Removal**: Instead of immediately removing the entity upon death, we introduced a delay to allow for the death animation to play. This significantly improved the visual feedback for players.

3. **ShapeRenderer for Health Bars**: We opted to use `ShapeRenderer` instead of sprites for health bars. This decision was made to reduce memory usage and improve rendering performance, especially when dealing with many NPCs on screen.

## Reflection on Changes

During development, we made the following adjustments to our original plan:

1. **Simplified Combat Statistics Management**:
   - Original Plan: We had a separate `NPCDamageHandlerComponent` to listen for damage events and update health.
   - Change: We integrated damage handling directly into the `CombatStatsComponent`, eliminating the need for a separate component. This streamlined the code and reduced complexity.
   - Reason: This change improved code maintainability and reduced the number of inter-component communications.

2. **Enhanced Death Handling**:
   - Original Plan: The `NPCDeathHandler` was primarily focused on cleanup.
   - Change: We expanded its functionality to include death animation playback and delayed entity removal.
   - Reason: This change significantly improved visual feedback for players, making the death of NPCs more impactful and clear.

3. **Centralized Dead Entity Tracking**:
   - Original Plan: There was no specific mechanism for tracking dead entities.
   - Change: We introduced a static `deadEntities` list in `NPCDeathHandler`.
   - Reason: This addition facilitates easier cleanup and prevents potential issues with interacting with dead entities, improving game stability.

4. **Optimized Health Bar Rendering**:
   - Original Plan: The health bar was to be displayed using sprites.
   - Change: We implemented the health bar using `ShapeRenderer` instead of sprites.
   - Reason: This decision was made to reduce memory usage and improve rendering performance, especially when dealing with many NPCs on screen.

5. **Flexible NPC Creation**:
   - Original Plan: `NPCFactory` had specific methods for each NPC type.
   - Change: We implemented a more generic `createBaseNPC` method with customizable parameters.
   - Reason: This change allows for easier addition of new NPC types and more flexible customization of NPC properties.

6. **Integrated AI Component Creation**:
   - Original Plan: AI components were to be added separately for each NPC type.
   - Change: We created a helper method `createAIComponent` in the `NPCFactory` to generate AI components based on configuration.
   - Reason: This change improved code reusability and made it easier to customize NPC behaviors.

These changes resulted in a more robust, performant, and visually appealing system for managing NPC statistics and providing feedback to the player. The revised architecture allows for easier expansion and maintenance of the Animal Statistics feature, aligning well with our goals of creating an immersive and responsive game environment.

## UML Diagram

![UML_Statistics_Updated](https://github.com/user-attachments/assets/4c5e1827-6c28-4d4f-92ff-791e0d83170c)

---

[⬅ Back to Animal Overview](Animal-Overview)