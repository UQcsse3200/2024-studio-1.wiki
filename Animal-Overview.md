# Introduction
The animal system in the game serves as a core gameplay element, providing players with engaging challenges through diverse enemy encounters. Animals in the game are designed to act as hostile entities that challenge the player through combat. Each animal type has unique movement patterns, attack styles, and animations, all of which contribute to the player’s strategic decisions during encounters. By differentiating animals through configuration, the system allows for a wide variety of enemies that require different approaches to overcome.

# System Architecture
## Animal Instantiation
All animals are created using the `NPCFactory` class, which provides a `create()` method to instantiate animals based on their specifications. The configuration for each animal, including its tasks, animations, and combat stats, is defined in a JSON file (`NPCs.json`). The factory uses these configurations to build animals with various components that dictate their behaviour and abilities.

## Configuration of Animals
The behaviour and characteristics of each animal are defined in the `NPCs.json` file. This file specifies key parameters such as health, attack range, attack rate, and movement tasks, which the factory uses to assemble each animal entity. A section of this file containing the dog configuration is shown below.

```json
  "dog": {
    "health": 300,
    "baseAttack": 20,
    "attackRange": 1.5,
    "attackRate": 1,
    "isDirectional": true,
    "tasks": {
      "wander": {
        "wanderRadius": 4,
        "waitTime": 2,
        "wanderSpeed": 0.7
      },
      "charge": {
        "priority": 10,
        "viewDistance": 5,
        "chaseDistance": 6,
        "chaseSpeed": 2.5,
        "waitTime": 2
      }
    },
    "animations": [
      {"name": "idle_left", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "idle_right", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "gesture_left", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "gesture_right", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "walk_left", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "walk_right", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "attack_left", "frameDuration": 0.1, "playMode": "NORMAL"},
      {"name": "attack_right", "frameDuration": 0.1, "playMode": "NORMAL"},
      {"name": "death_left", "frameDuration": 0.1, "playMode": "NORMAL"},
      {"name": "death_right", "frameDuration": 0.1, "playMode": "NORMAL"}
    ]
  },
```

## Key Components
The following components are used in animal creation:
- **`AITaskComponent`**: 
- **`AnimationRenderComponent`**:
- **`ColliderComponent`**: 
- **`CombatStatsComponent`**: 
- **`DirectionalNPCComponent`**: 
- **`HitboxComponent`**: 
- **`MeleeAttackComponent`**: 
- **`NPCAnimationController`**: 
- **`NPCDeathHandler`**: 
- **`NPCHealthBarComponent`**: 
- **`PhysicsComponent`**: 
- **`PhysicsMovementComponent`**: 

# Integration with Other Systems
- **AI System**: Animals use the AI Task system, where tasks are prioritised and executed based on their configuration. This allows animals to react dynamically to the player and environment.
- **Physics and Interaction**: Managed by physics components, animals interact with the game world and player through collisions and movement dynamics.
- **Animation and Rendering**: The AnimationRenderComponent synchronises animations with the animal’s actions, ensuring great visual representation of behaviour.

# Future Plans