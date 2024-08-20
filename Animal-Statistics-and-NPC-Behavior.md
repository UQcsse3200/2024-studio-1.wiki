## Combat Statistics
`CombatStatsComponent` manages NPC health and attack power. It handles damage application and checks if an NPC is dead.

**Key Methods:**
- `takeDamage(int damage)`: Reduces health.
- `isDead()`: Returns true if health is 0.

## Damage Handling
`NPCDamageHandlerComponent` listens for damage events, updates health, and triggers death when health reaches zero.

**Key Method:**
- `onTakeDamage(int damage)`: Processes incoming damage.

## Death Behavior
`NPCDeathHandler` manages what happens when an NPC dies, including playing death animations and removing the NPC from the game.

**Key Method:**
- `onDeath()`: Handles NPC death cleanup.

## Health Bar Display
`NPCHealthBarComponent` displays and updates the NPC's health bar, keeping it aligned with the NPC's position.

**Key Method:**
- `draw(SpriteBatch batch)`: Renders the health bar.

## NPC Creation
`NPCFactory` creates various NPC types with predefined behaviors like wandering, chasing, and attacking.

**Key Methods:**
- `createRat(Entity target)`: Creates a Rat NPC.
- `createDog(Entity target)`: Creates a Dog NPC.

## UML Diagram

![UMLDiagram_Statistics](https://github.com/user-attachments/assets/ae56a378-4d88-4d8a-b8c9-f1aed90e5051)

## Usage Example

```java
// Create an NPC
Entity rat = NPCFactory.createRat(playerEntity);

// Apply damage to an NPC
rat.getEvents().trigger("takeDamage", 10);

// Check if an NPC is dead
if (rat.getComponent(CombatStatsComponent.class).isDead()) {
    // Handle death
}