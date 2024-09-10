# Test Plan for NPC and Task Components

## Components being tested:
- NPCDeathHandler
- ChargeTask
- ChaseTask
- WanderTask
- StraightWanderTask
- WaitTask
- BossAttackTask
- RunAwayTask
- MeleeAttackComponent
- RangeAttackComponent

## Unit Testing

### NPCDeathHandler

1. **Death Event Triggering**: 
   - Ensure that the death event is properly triggered when the "died" event is fired.
   - Verify that the death animation starts when available.
   - Check that the entity's ID is added to the `deadEntities` list upon death.

2. **Multiple Death Prevention**: 
   - Verify that the death process is only called once, even if the "died" event is triggered multiple times.

3. **Handling Absence of Death Animation**: 
   - Ensure proper handling when no death animation is available.

### ChargeTask

1. **Initialization of subtasks**: Verify `movementTask` and `waitTask` are properly initialized when `ChargeTask` starts.
2. **Task lifecycle**: Test `start()`, `update()`, and `stop()` methods for correct behavior.
3. **Task priority**: Verify `getActivePriority()` and `getInactivePriority()` return correct values.
4. **Distance calculations**: Test accuracy of `getDistanceToTarget()`.
5. **Target visibility**: Verify correct determination of enemy visibility based on raycast.
6. **Edge cases**: Test handling of null or invalid targets during initialization and updates.
7. **Event triggers**: Verify "walk" and "gesture" triggers are appropriately called.

### ChaseTask

1. **Initialization of subtasks**: Verify `movementTask` is properly initialized with target's position and `chaseSpeed`.
2. **Task lifecycle**: Test `start()`, `update()`, and `stop()` methods for correct behavior.
3. **Task priority**: Verify `getActivePriority()` and `getInactivePriority()` return correct values.
4. **Distance calculations**: Test accuracy of `getDistanceToTarget()`.
5. **Target visibility**: Verify correct determination of target visibility based on raycast.
6. **Edge cases**: Test handling of null or invalid targets.
7. **Event triggers**: Verify "walk" event is appropriately triggered.

### WanderTask

1. **Initialization of subtasks**: Verify `movementTask` and `waitTask` are properly initialized.
2. **Task lifecycle**: Test `start()`, `update()`, and `stop()` methods for correct behavior.
3. **Random position generation**: Verify `getRandomPosInRange()` generates positions within `wanderRange`.
4. **Task transitions**: Test `startWaiting()` and `startMoving()` for proper transitions.
5. **Edge cases**: Test scenarios with very small or large `wanderRange` values.
6. **Event triggers**: Verify "walk" and "idle" events are appropriately triggered.

### StraightWanderTask

1. **Initialization of movement**: Verify `movementTask` is properly initialized with random direction and `wanderSpeed`.
2. **Task lifecycle**: Test `start()`, `update()`, and `stop()` methods for correct behavior.
3. **Random direction generation**: Verify `getRandomDirectionVector()` generates appropriate vectors.
4. **Collision handling**: Test `onCollisionStart()` for correct direction change.
5. **Edge cases**: Test cases with no collisions for extended periods or frequent collisions.
6. **Event triggers**: Verify "walk" event and appropriate logging.

### WaitTask

1. **Wait Duration**: 
   - Verify that the task remains active for the specified duration.
   - Ensure that the task finishes after the wait time has elapsed.

2. **Priority Handling**: 
   - Check that the task returns the correct priority.

### BossAttackTask

1. **Task Initialization**: Verify that the task starts with the ChaseTask when initialized.
2. **Chase Behavior**: Test chasing within range and stopping when out of maximum chase range.
3. **Priority Handling**: Verify correct priority based on target's distance.
4. **Task Transitions**: Test transitions between chase and other subtasks.
5. **Configuration Handling**: Verify correct use of provided configuration (view distance, chase distance, speeds, etc.).

### RunAwayTask

1. **Fleeing Behavior**: Test running away when 'runAway' event is triggered.
2. **Stop Fleeing**: Verify stopping when 'stopRunAway' event is triggered.
3. **Range-based Activation**: Test that entity doesn't run if target is not within specified range.
4. **Auto-stop Behavior**: Verify automatic stopping when far enough from target.
5. **Configuration Handling**: Test correct use of provided configuration.

### MeleeAttackComponent

1. **Perform Attack In-range**: 
   - Check if an attacker successfully damages the target when the target is within attack range and sufficient time has passed for the attack to occur.
   - Verify that the target's health decreases as expected, indicating the attack was successful.
   - Time is simulated to allow an attack.

2. **No Attack during Cooldown**: 
   - Verify that the attacker cannot deal damage during the attack cooldown period.
   - The attacker and target are positioned within attack range.

3. **No Attack Out-of-range**: 
   - Ensure that the attacker cannot damage the target if the target is out of attack range.
   - The attacker and target are positioned far apart, beyond the attack range.
   - Time is simulated to pass and then verify that no damage is inflicted on the target since it is out of range.

### RangeAttackComponent

1. **Perform Attack In-range**: 
   - Tests if the RangeAttackComponent successfully creates and shoots a projectile towards the target when within range.
   - The attacker and target are positioned within shooting range and simulates time passage to trigger the attack.
   - After triggering the attack, it verifies that the projectile moves by comparing its position before and after updates.

2. **No Attack during Cooldown**: 
   - Ensures that a new projectile is not created during the attack cooldown period.
   - The attacker and target are positioned within attack range. The attacker updates, firing a projectile.
   - Simulates a time passage of 0.2f seconds (not enough to reset the cooldown)
   - Check whether the same projectile is still the latest one after another update call, meaning no new projectile was created.

3. **Attack after Cooldown**: 
   - Tests whether a new projectile is created after the attack cooldown period has elapsed.
   - The attacker and target are positioned within attack range. The attacker updates, firing a projectile.
   - Simulates a time passage of 5f seconds (enough for cooldown).
   - Check if a new projectile is created after the cooldown period by comparing the old and new projectiles.

3. **No Attack Out-of-range**: 
   - Verifies that no projectile is created when the target is out of the attack range.
   - The attacker and target are positioned far apart, beyond the attack range. Simulates time passage to allow for an attack attempt.
   - Checks whether a projectile is created.

## Integration Testing

1. **NPC Lifecycle**: 
   - Test the complete lifecycle of an NPC entity from spawning to death.
   - Verify that chase and movement tasks work correctly with physics components.

2. **Task Transitions**: 
   - Ensure smooth transitions between different tasks (e.g., from chasing to waiting).

3. **Death Handling**: 
   - Verify that ongoing tasks are properly stopped when the NPC dies.

4. **NPC Creation**: Test creation of different NPCs (Rat, Bear, Snake) and verify their movement tasks.

5. **Task Execution**: Verify correct execution of tasks in the game environment:
   - Movement: Check NPC movement according to assigned tasks.
   - Collisions: Test StraightWanderTask's direction changes on collisions.
   - Task Transitions: Ensure smooth transitions between tasks.

6. **Animation Synchronization**: Verify correct triggering and synchronization of NPC animations with movements and actions.

## Playtesting

Focus on the following aspects:

1. **NPC Behavior**: 
   - Ensure that NPCs chase the player naturally and consistently.
   - Verify that waiting behaviors look natural and don't cause NPCs to appear stuck.

2. **Death Animations**: 
   - Check that death animations play smoothly and look natural.

3. **Performance**: 
   - Assess any performance issues with multiple NPCs present, chasing, and dying simultaneously.

4. **Natural and responsive movements**: Observe if NPC movement feels natural and responsive to the environment.

5. **Response to player**: Assess NPC behavior around the player compared to expected interaction.

6. **Edge case scenarios**: Evaluate NPC movements in various game situations (crowded environments, complex terrain).

## Potential User Testing

Consider the following methods and topics:

1. **Think-aloud Protocol**: 
   - Have users verbalize thoughts as they interact with NPCs, take damage, and observe NPC deaths.

2. **Questionnaires**: 
   - Ask about understanding of the NPC health system.
   - Gather opinions on visual clarity of health bars and death animations.

3. **Interviews**: 
   - Conduct post-play interviews for detailed feedback on NPC damage and death mechanics.

4. **Direct player feedback**: Get feedback on NPC movement and environmental interaction.

5. **Surveys**: Understand player perception of NPC behavior, realism, and enjoyment.

6. **User Experience (UX) Metrics**: Track engagement time, frustration levels, and enjoyment related to NPC interactions.