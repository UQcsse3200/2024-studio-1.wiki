## Overview

The Boss Room and Dialogue System enhances boss encounters in our game by implementing dynamic health-based behavior changes, summoning mechanics, and interactive dialogue. This system creates more engaging and narrative-rich boss fights, adding depth to the gameplay experience.

## Key Features

1. **Health-based Dialogue Triggers**: Bosses initiate dialogue at specific health thresholds, adding narrative context to the fight.
2. **Dynamic Enemy Summoning**: Additional enemies are spawned at predetermined health points, increasing challenge and variety.
3. **Adaptive Boss Behavior**: Boss actions and strategies change based on their current health, creating a more dynamic fight.
4. **Seamless Integration**: The system integrates smoothly with existing dialogue, combat, and room management systems.

## Core Classes

### BossRoom

`BossRoom` extends `EnemyRoom` to create a specialized environment for boss encounters.

#### Key Methods:
```java
public void spawn(Entity player, MainGameArea area)
public void spawnOtherAnimals(Entity bossEntity)
```

#### Usage Example:
```java
BossRoom werewolfRoom = new BossRoom(npcFactory, collectibleFactory, terrainFactory, roomConnections, "werewolf_boss", "Werewolf Lair");
werewolfRoom.spawn(playerEntity, mainGameArea);
```

### BossHealthDialogueComponent

This component manages health-based dialogue and behavior changes for boss entities.

#### Key Methods:
```java
public void create()
public void update()
private void showDialogueAndPause()
private String getBossDialogue(int index)
private void spawnAdditionalEnemies()
```

#### Usage Example:
```java
Entity boss = new Entity()
    .addComponent(new BossHealthDialogueComponent())
    .addComponent(new CombatStatsComponent(1000, 10, 5))
    .addComponent(new AIComponent());
```

### NPCFactory

`NPCFactory` is responsible for creating various NPC entities, including bosses.

#### Key Methods:
```java
public Entity createWerewolf(Entity target)
```

#### Usage Example:
```java
NPCFactory factory = new NPCFactory();
Entity werewolfBoss = factory.createWerewolf(playerEntity);
```

### NPCHealthBarComponent

This component renders a visual health bar for NPCs, including bosses.

#### Key Methods:
```java
public void create()
public void draw(SpriteBatch batch)
```

#### Usage Example:
```java
Entity boss = new Entity()
    .addComponent(new NPCHealthBarComponent())
    .addComponent(new CombatStatsComponent(1000, 10, 5));
```

## Implementation Details

### Dialogue Trigger System

The `BossHealthDialogueComponent` uses an array of health thresholds to trigger dialogue:

```java
private final float[] healthThresholds = {0.75f, 0.5f, 0.25f};
```

When the boss's health drops below these percentages, it triggers the corresponding dialogue and potentially spawns additional enemies.

### Enemy Summoning

At 50% health, the boss summons additional enemies:

```java
if (healthThresholds[currentThresholdIndex] == 0.5f) {
    spawnAdditionalEnemies();
}
```

This method is implemented in `BossRoom` to maintain room-specific spawning logic.

### Dialogue Pausing

When dialogue is triggered, the game is paused to allow the player to read the message:

```java
MainGameScreen.isPaused = true;
// Show dialogue
// ...
MainGameScreen.isPaused = false;
```

## Class Diagram

![Boss-UML](https://github.com/user-attachments/assets/b408675f-0477-40ed-b3a9-a5782c2240bf)

## Sequence Diagram

![image](https://github.com/user-attachments/assets/74c4ef53-83ca-4896-ae3a-286133c6ef1f)


## Future Improvements

1. Implement more customized boss behaviors based on health thresholds.
2. Add support for multiple phases in boss fights.
3. Create a config file for easy adjustment of boss parameters (health thresholds, dialogue, etc.).
4. Implement a boss defeat cinematic or special effect.

## Contributing

When contributing to the Boss Room and Dialogue System, please:
1. Follow the existing code style and naming conventions.
2. Add appropriate comments, especially for complex logic.
3. Update this documentation if you make significant changes.
4. Write unit tests for any new functionality.

For major changes, please open an issue first to discuss what you would like to change.

---

[⬅ Back to Animal Overview](Animal-Overview)