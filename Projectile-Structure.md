## Projectile Component

`ProjectileComponent` manages the behavior and properties of projectiles in the game. Each projectile is instantiated when a weapon is fired and carries specific attributes, such as damage, speed, and special effects.

### Key Methods:
- `update()`: Updates the projectile's position and checks for collisions with other entities or environment obstacles.
- `activate()`: Marks the projectile as active, allowing it to start moving toward its target.
- `collide(Entity target)`: Handles the logic when the projectile collides with another entity, applying damage and effects as necessary.

## Projectile Factory
`ProjectileFactory` is responsible for creating instances of projectiles with specific configurations.

### Key Methods:
- `Entity createProjectile(ProjectileConfig stats, Vector2 direction)`: Creates a new Entity with projectile components configured based on the provided `ProjectileConfig` and direction.

## Spawn Mechanic
`ProjectileSpawner` handles the spawning of projectiles in the game when a weapon is fired.

### Key Methods:
- `spawnProjectile(Weapon weapon, Vector2 position, Vector2 direction)`: Spawns a projectile at the specified position in the direction of the weapon fire.

## UML Diagram

![UML Diagram](https://github.com/user-attachments/assets/your-project-uml-diagram.png)  <!-- Update this link with the actual UML diagram URL -->
