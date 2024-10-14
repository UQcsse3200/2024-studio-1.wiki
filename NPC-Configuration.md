## Overview

This page outlines the structure and configuration of NPC entities within the game, including their tasks, animations, and attack components. NPC configurations are stored in JSON format and loaded into the game via the `NPCConfigs` class. Each NPC is defined by its name and a set of attributes such as health, strength, tasks, attacks, and animations.

## NPCConfigs.java

The `NPCConfigs` class loads all NPC configurations from the `NPCs.json` file and maps each NPC's string name to its corresponding configuration. This allows the game to dynamically create NPCs using these configurations.

### NPCConfig

The `NPCConfig` class defines the structure of an NPC's configuration. Each NPC configuration includes the following properties:

- `name`: The name of the NPC - does not need to be specified in JSON file.
- `health`: The NPC's max health.
- `baseAttack`: The NPC's base attack damage.
- `strength`: The NPC's strength level.
- `isBoss`: A boolean indicating if the NPC is a boss. Is false if not specified in the JSON file.
- `isDirectional`: A boolean indicating if the NPC uses directional movement.
- `isScaled`: A boolean indication if the NPC is scaled to a different size on creation.
- `scale`: A list containing a floats for scaling `x` and `y`.
- `tasks`: A set of task configurations for the NPC, detailing the actions the NPC can perform (e.g., wander, chase, charge).
- `attacks`: A set of attack configurations, defining the types of attacks the NPC can use (e.g., melee, ranged, AOE).
- `animations`: An array of animations, defining the visual representation of the NPC's actions (e.g., idle, walk, attack).

### AnimationData

Each NPC can have multiple animations, which are defined by the `AnimationData` class. Each animation includes:
- `name`: The name of the animation.
- `frameDuration`: The duration of each frame in the animation.
- `playMode`: The play mode of the animation (e.g., LOOP, NORMAL).

## TaskConfig.java

The `TaskConfig` class defines the set of tasks that an NPC can perform. Tasks represent the behaviours and actions an NPC can execute, such as wandering, chasing, or attacking. Each task has its own configuration structure. If a task is not specified in the JSON file, it will not be added to the entity on creation.

### Task Types and Configurations

- **WanderTaskConfig**: Defines parameters for wandering behaviour, including `wanderRadius`, `waitTime`, and `wanderSpeed`.
- **StraightWanderTaskConfig**: Defines the straight wandering parameter `wanderSpeed`.
- **FollowTaskConfig**: Configures NPC following behavior, including `followRadius`, `waitTime`, and `followSpeed`.
- **ChaseTaskConfig**: Defines NPC chasing behavior, with attributes such as `chaseSpeed`, `viewDistance`, and `chaseDistance`.
- **ChargeTaskConfig**: Configures charging behavior, including activation ranges, speed, and cooldown time.
- **JumpTaskConfig**: Defines the NPC's jumping behavior, with parameters such as `jumpDuration`, `cooldownTime`, and activation ranges.
- **RunAwayTaskConfig**: Configures running away behavior based on NPC health and distance from the player.
- **RangeAttackTaskConfig**: Defines ranged attack parameters, such as attack range, number of attacks, and cooldown.
- **AOEAttackTaskConfig**: Configures AOE (Area of Effect) attacks with parameters for preparation time, range, and cooldown.
- **BulletStormTaskConfig**: Configures bullet storm attacks with a single parameter for duration.

## AttackConfig.java

The `AttackConfig` class defines the attack capabilities of an NPC, including melee, ranged, and AOE attacks. Each attack has its own configuration structure. If an attack is not specified in the JSON file, it will not be added to the entity on creation.

### Attack Types and Configurations

- **MeleeAttack**: Configures melee attack properties such as `range`, `rate`, and possible `effects` (e.g., knockback, poison).
- **RangeAttack**: Defines ranged attack parameters including `range`, `rate`, and attack type (e.g., projectile).
- **AOEAttack**: Configures area of effect attacks with parameters such as `range`, `rate`, and `effects`.

## EffectConfig

Each attack can optionally have one or more effects defined by the `EffectConfig` class. These effects include properties such as:
- `type`: The type of effect (e.g., knockback, stun, poison).
- `force`: The force of the effect (e.g., for knockback).
- `duration`: The duration of the effect (e.g., for stun or poison).
- `damagePerSecond`: The damage dealt per second (e.g., for poison effects).

## Example Configuration (JSON)

Below is an example of how an NPC is configured in the JSON file:

```json
{
  "rat": {
    "health": 100,
    "strength": 3,
    "baseAttack": 10,
    "isScaled": true,
    "scale": {
        "x": 0.75,
        "y": 0.75
    },
    "tasks": {
      "straightWander": {
        "wanderSpeed": 2
      },
      "chase": {
        "viewDistance": 4,
        "chaseDistance": 5,
        "chaseSpeed": 2
      },
      "charge": {
        "activationMinRange": 1,
        "activationMaxRange": 2,
        "chaseSpeed": 3,
        "waitTime": 0.2
      }
    },
    "attacks": {
      "melee": {
        "range": 1.2,
        "rate": 2
        "effects": [
          {
            "type": "POISON",
            "duration": 3,
            "damagePerSecond": 3
          }
        ]
      }
    },
    "animations": [
      {"name": "idle", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "gesture", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "walk", "frameDuration": 0.1, "playMode": "LOOP"},
      {"name": "attack", "frameDuration": 0.1, "playMode": "NORMAL"},
      {"name": "death", "frameDuration": 0.1, "playMode": "NORMAL"}
    ]
  }
}
```
This configuration defines an NPC named “rat” with health, strength, attack, tasks, and animations.

---

[⬅ Back to Animal Overview](Animal-Overview)