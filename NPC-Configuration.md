# NPC Configuration

NPCs are configured using the `NPCConfigs` class and corresponding JSON files. These configurations define the NPC's stats, tasks, attacks, and animations.

## NPCConfigs.java

This class defines the structure for NPC configurations.

```java
public class NPCConfigs {
  public NPCConfig rat = new NPCConfig();
  public NPCConfig bear = new NPCConfig();
  // ... other NPCs

  public static class NPCConfig extends BaseEntityConfig {
    public int strength;
    public TaskConfig tasks = new TaskConfig();
    public AttackConfig attacks = new AttackConfig();
    public AnimationData[] animations = new AnimationData[0];
    public boolean isDirectional;
    // ...
  }
}
```

- **Attributes**:
  - `health`, `strength`, `baseAttack`: NPC stats.
  - `tasks`: Configurations for (tasks)[Animal-Tasks] the NPC can perform.
  - `attacks`: Configurations for (attack components)[Animal-Attack-System).
  - `animations`: List of (animations)[Animal-Animations] available to the NPC.
  - `isDirectional`: Indicates if the NPC has directional animations.

## NPCs.json

This JSON file contains the actual configurations for each NPC. If a task or attack component is not specified, the NPC will not be given it.

```json
{
  "rat": {
    "health": 100,
    "strength": 3,
    "baseAttack": 10,
    "tasks": {
      "straightWander": {
        "wanderSpeed": 2
      },
      // ... other tasks
    },
    "attacks": {
      "melee": {
        "range": 1.2,
        "rate": 2
      }
    },
    "animations": [
      {"name": "idle", "frameDuration": 0.1, "playMode": "LOOP"},
      // ... other animations
    ]
  },
  // ... other NPCs
}
```

- **NPC Entries**: Each NPC has its own entry with configurations for stats, tasks, attacks, and animations.
- **Task Configurations**: Specifies which tasks the NPC uses and their parameters.
- **Attack Configurations**: Details about the NPC's attack components.
- **Animation Configurations**: Available animations to the NPC with its settings.
