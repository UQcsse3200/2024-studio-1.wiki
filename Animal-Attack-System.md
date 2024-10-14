# Overview
Animal attacks are a core component of enemy behaviour in the game, providing unique challenges to players. Each animal can perform specific attacks, defined by their range, rate, and effects. The attack system is designed to be highly configurable, allowing for varied combat encounters that are tailored to each animal type.

# System Architecture

## Attack Components
Animal attacks are managed through AttackComponent classes, which handle the logic for executing attacks when certain conditions are met (e.g., proximity to the player). The architecture includes:

- **AttackBehaviour Interface**: Defines the key methods `performAttack`, `applyEffects`, and `canAttack`, ensuring consistency across different attack types.
- **AttackComponent (Abstract Class)**: Implements `AttackBehaviour` and extends `Component`. It provides the base functionality for attacks, including cooldown management and effect application.
- **MeleeAttackComponent**: Extends `AttackComponent` and handles close-range attacks. This component triggers when the animal is within a specified attack range of the target (usually the player). Is activated within `ChaseTask` and `ChargeTask`.
- **RangeAttackComponent**: Extends `AttackComponent`, handling ranged attacks. This component also triggers when the target is within a specified range. It takes an extra parameter for the type of ranged attack - single shot or spread shot. Is activated within `RangeAttackTask`.
- **BossRangeAttackComponent**: A component for certain boss entities only that allows a boss to unload a barrage of projectiles. Is activated in the `BulletStormTask`.
- **AOEAttackComponent**: Extends `AttackComponent`, managing Area of Effect attacks. This component introduces a preparation phase before the actual attack, allowing for visual cues or strategic positioning. It defines an AOE radius and can affect multiple targets within that area. The component supports both instant AOE attacks and delayed attacks with a preparation time. Is activated within `JumpTask` and `AOEAttackTask`.


## Effects
Attack effects are additional actions triggered by attacks, including knockback, poison, or stun. These effects can be applied to the target to enhance the complexity and strategy of combat. The architecture includes:

- **Effect Interface**: Defines effect's key methods, `apply`, `update` and `remove`.
- **Effect Factory**: Responsible for creating various effects based on configurations specified in the `NPCs.json` file. The factory supports different types of effects, with some currently implemented such as knockback, and others planned for future updates.

### Types of Effects
#### Knockback

#### Poison

#### Stun

### EffectComponent

### EffectFactory

# Configuration
Animal attacks are configured in the `NPCs.json` file, where parameters for each animal's attack component can be changed. Example configuration for a dragon is shown below. Further explanation can be found within [NPC Configuration](https://github.com/UQcsse3200/2024-studio-1/wiki/NPC-Configuration).

```json
"dragon": {
    "health": 200,
    "baseAttack": 15,
    "attacks": {
      "melee": {
        "range": 1,
        "rate": 0.5,
        "effects": [
          {
            "type": "knockback",
            "force": 2
          }
        ]
      },
      "ranged": {
        "range": 10,
        "rate": 2,
        "type": 0,
        "effects": [
          {
            "type": "stun",
            "duration": 0.5
          }
        ]
      }
    },
    ...
}
```

This dragon has a melee attack when the target is within a range of 1, and attacks 0.5 times per second, applying knockback on each hit. Its ranged attack shoots at a target within a range of 10, shooting twice per second and applying a stun effect for 0.5 seconds to the target when hit.

# Attack Execution
1. **Initialisation**: The attack component(s) are added to the animal entity during its creation in the NPCFactory taking parameters from the configuration file.
2. **Behaviour Check**: During each update cycle, the component checks if the animal can attack (by default this is if the target is in a given range) and whether the cooldown period has passed.
3. **Performing Attack**: If the conditions are met, the component executes the `performAttack` method, with triggers an attack and with any associated effects. Attack animations are also triggered to provide visual feedback to the player.
4. **Cooldown Management**: After an attack is performed, the component resets its cooldown timer to prevent immediate subsequent attacks.

# Expanding Attack Capabilities
The system is designed to be extensible, allowing new types of attacks and effects to be added with minimal changes to existing code:

- **New Attack Types**: To add a new attack type, create a new class that extends `AttackComponent` and implements the required methods - most importantly, `performAttack()`. Add logic specific to the new attack type, such as area-of-effect damage or line of sight damage. Update the `NPCConfigs` class and `NPCs.json` file to include configurations for the new attack method. 
- **New Effects**: Create a new class that implements the `Effect` interface. Add new effect types to the `EffectFactory`.
