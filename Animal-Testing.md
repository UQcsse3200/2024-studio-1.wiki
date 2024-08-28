# Test Plan for NPC Components

## Components being tested:
- NPCDamageHandlerComponent
- NPCDeathHandler
- NPCHealthBarComponent

## Unit Testing

### NPCDamageHandlerComponent

The `NPCDamageHandlerComponent` class is primarily tested using JUnit tests in the `NPCDamageHandlerComponentTest` class. These tests cover:

1. **Damage Handling**: 
   - Test if damage is correctly applied to the entity.
   - Verify that the `CombatStatsComponent` is called to take damage.

2. **Death Event Triggering**: 
   - Ensure that the death event is triggered when the entity's health reaches 0.
   - Verify that the entity's ID is added to the `deadAnimals` list upon death.

3. **Multiple Death Prevention**: 
   - Check that the death event is not triggered more than once for the same entity.

### NPCDeathHandler

The `NPCDeathHandler` class is tested using JUnit tests in the `NPCDeathHandlerTest` class. These tests cover:

1. **Death Animation**: 
   - Verify that the death animation is started when available.
   - Ensure proper handling when no death animation is available.

2. **Component Disabling**: 
   - Check that the `PhysicsComponent` and `AITaskComponent` are disabled upon death.

3. **Entity Removal**: 
   - Verify that the entity is scheduled for removal after the death animation duration.

### NPCHealthBarComponent

While there are no provided JUnit tests for the `NPCHealthBarComponent`, we can outline manual testing procedures:

1. **Health Bar Rendering**: 
   - Visually confirm that the health bar appears above the NPC.
   - Verify that the health bar's color and size accurately reflect the NPC's current health.

2. **Health Bar Updates**: 
   - Ensure the health bar updates correctly when the NPC takes damage.
   - Check that the health bar disappears when the NPC dies.

## Integration Testing

1. **Damage-Death Interaction**: 
   - Verify that dealing damage through the `NPCDamageHandlerComponent` correctly triggers the `NPCDeathHandler` when health reaches 0.
   - Ensure that the health bar updates correctly as damage is taken and disappears on death.

2. **Entity Lifecycle**: 
   - Test the complete lifecycle of an NPC entity from spawning to death, ensuring all components interact correctly.

## Playtesting

Playtesting can be used to verify the following aspects:

1. **Visual Feedback**: 
   - Ensure that the health bar is clearly visible and understandable during gameplay.
   - Verify that the death animation (if implemented) plays smoothly and looks natural.

2. **Game Balance**: 
   - Assess if the NPC health and damage mechanics feel balanced and contribute positively to the game experience.

3. **Performance**: 
   - Check for any performance issues when multiple NPCs are present, taking damage, and dying simultaneously.

## Potential User Testing

If user testing is conducted, consider the following methods and topics:

1. **Think-aloud Protocol**: 
   - Have users verbalize their thoughts as they interact with NPCs, take damage, and observe NPC deaths.

2. **Questionnaires**: 
   - Ask users about their understanding of the NPC health system.
   - Gather opinions on the visual clarity of the health bars and death animations.

3. **Interviews**: 
   - Conduct post-play interviews to get detailed feedback on the NPC damage and death mechanics.

# Test Plan for Task Components

## Components being tested:
- ChargeTask
- ChaseTask
- WanderTask
- StraightWanderTask

## Unit Testing

### ChargeTask
The `ChargeTask` class component can be tested to verify to following aspects:

* **Initialisation of subtasks**: `movementTask` and `waitTask` are properly initialised when `ChargeTask` starts.
* **Task lifestyle**: `start()` method correctly initialises, the `update()` method correctly switches between waiting and moving, and `stop()` will end the `currentTask` and `chargeTask`.
* **Task priority**: Both `getActivePriority()` and `getInactivePriority() return the correct values when within a certain range of the target`
* **Distance calculations**: Accurate distance calculations between the owner and target are given from `getDistanceToTarget()`.
* **Target visibility**: Determines if the emery is visible based on the raycast.
* **Edge cases**: Handling of initialisation with null or invalid targets during initialisation and updates.
* **Event triggers**: "walk" and "gesture" triggers are appropriately called during the task lifecycle.

### ChaseTask
The `ChaseTask` class component can be tested to verify the following aspects:

* **Initialisation of subtasks**: movementTask is properly initialised with the target’s position and `chaseSpeed` when `ChaseTask` starts.
* **Task lifecycle**: `start()` correctly initialises, `update()` continuously updates the target’s position and resumes `movementTask` if inactive, and `stop()` ends the `movementTask` and `ChaseTask`.
* **Task priority**: `getActivePriority()` and `getInactivePriority()` return correct values based on the target’s distance and visibility.
* **Distance calculations**: Accurate distance calculations between the owner and target are provided by `getDistanceToTarget()`.
* **Target visibility**: Correctly determines if the target is visible based on raycast results.
* **Edge cases**: Handles null or invalid targets during initialisation and updates.
* **Event triggers**: “walk” event is appropriately triggered when the task starts.

### WanderTask

The `WanderTask` class component can be tested to verify the following aspects:

* **Initialisation of subtasks**: `movementTask` and `waitTask` are properly initialised when `WanderTask` starts, with `movementTask` set to a random position within the `wanderRange` and `wonderSpeed`.
* **Task lifecycle**: `start()` correctly initialises, `update()` switches between waiting and moving based on task status, and `stop()` ends the `currentTask`.
* **Random position generation**: `getRandomPosInRange()` accurately generates a random position within the specified wanderRange relative to `startPos`.
* **Task transitions**: `startWaiting()` and `startMoving()` properly transition between `waitTask` and `movementTask`.
* **Edge cases**: Handles scenarios such as very small or large `wanderRange` values, ensuring proper functionality.
* **Event triggers**: “walk” and “idle” events are appropriately triggered during the task lifecycle.

### StraightWanderTask

The StraightWanderTask class component can be tested to verify the following aspects:

* **Initialisation of movement**: `movementTask` is properly initialised when `StraightWanderTask` starts, setting a random direction and the `wanderSpeed`.
* **Task lifecycle**: `start()` initialises the task and registers the collision listener, `update()` keeps the entity moving and restarts movement if needed, and `stop()` ends the `movementTask`.
* **Random direction generation**: `getRandomDirectionVector()` accurately generates a random direction vector within a 360-degree range, scaled by `MAX_WANDER_LIMIT`.
* **Collision handling**: `onCollisionStart()` correctly triggers a direction change by restarting the movement in a new random direction.
* **Edge cases**: Handles cases such as no collisions occurring for an extended period or frequent collisions.
* **Event triggers**: “walk” event is triggered on start, and appropriate logging occurs during collision and movement initiation.

## Integration Testing
The approach to make sure movement tasks integrate well with other components like physics, AI and animation is outlined below.

1. **NPC Creation**: Use the NPCFactory to create different NPCs (e.g., Rat, Bear, Snake) and verify that their movement tasks (StraightWanderTask, WanderTask, ChaseTask, etc.) work as expected.
2. **Task Execution**: Verify that the tasks execute correctly in the game environment:
   - Movement: Check that NPCs move according to their assigned tasks.
   - Collisions: Test that StraightWanderTask correctly handles direction changes on collisions.
   - Task Transitions: Ensure smooth transitions between tasks (e.g., from wandering to chasing).
3. **Animation Synchronisation**: Ensure that NPC animations are correctly triggered and synchronised with their movements and actions.

## Playtesting
A few key elements to observe in the NPC behaviour during gameplay are listed below.

* **Natural and responsive movements**: Watch the NPC's to see if their movement feels natural and are responsive to their environment.
* **Response to player**: Observe how the NPC's act around the player and compare to the expected interaction.
* **Edge case scenarios**: Assess how NPC's movements responds in several game situations, such as crowded environments or complex terrain.

## Potential User Testing
A few potential approaches for user testing are listed below.

* **Direct player feedback**: Have a group of users play the game and provide feedback specifically on how NPCs move and interact with the environment.
* **Surveys/Interviews**: Conduct surveys or interviews to understand how players perceive NPC behaviour, such as whether the movement feels realistic and whether NPCs are challenging or fun to interact with.
* **User Experience (UX) Metrics**: Track metrics like time spent engaging with NPCs, player frustration, or enjoyment levels, and correlate these with the NPC movement behaviour.
