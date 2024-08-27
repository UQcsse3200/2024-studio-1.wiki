## **Projectile Overview**

Projectiles are dynamic objects in the game that are instantiated when a weapon is fired. They interact with various game elements, including enemies and the environment. Each projectile carries specific attributes and behaviors, which are managed by several components: `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`. 

### **Projectile Behavior**

1. **Spawning**
   - **Description**: Projectiles are instantiated by the `ProjectileFactory` when a weapon is activated (e.g., when the player fires). The `ProjectileConfig` provides the necessary configurations, including damage, speed, direction, and texture properties, for each projectile.

2. **Movement**
   - **Description**: Once spawned, projectiles are managed by the `ProjectileActions` component. It controls the projectile's movement in a specified direction at a predetermined speed, which can be affected by gravity and other environmental factors.

3. **Collision Detection**
   - **Description**: Projectiles utilize the collision detection mechanisms provided by the `HitboxComponent`. When a projectile collides with an enemy, terrain, or other objects, the `ProjectileAttackComponent` is activated, triggering a predefined behavior such as applying damage or status effects.

### **Features**

- **Damage Output**: Each projectile can deal varying amounts of damage to targets upon impact, influenced by the attributes set in the `ProjectileConfig` and the weapon that fired it.

- **Speed and Velocity**: Projectiles have defined speeds based on their configuration, affecting how quickly they reach their targets. The movement speed can also be modified by the weapon's firing mechanics and the projectile's initialization.

- **Status Effects**: Specific projectiles can impose status effects on targets (e.g., freezing, burning, poisoning), altering enemy behaviors and health over time.

- **Lifetime Limit**: Projectiles generally have a predefined lifespan. Once the lifespan is over, projectiles are removed from the game to enhance performance and free up memory resources.

- **Visual and Audio Effects**: Projectiles come equipped with animations and sounds as defined in the `ProjectileConfig`, providing feedback to players and enhancing the overall combat experience.

### **Types of Projectile Effects**

Depending on the type of projectile, various behaviors may occur upon impact, such as:

- **Damage Application**: Standard projectiles deal direct damage to enemies upon impact, calculated using the combat stats defined in the `CombatStatsComponent`.

- **Area of Effect**: Explosive projectiles cause damage to all nearby enemies, affecting all targets within a specified radius, facilitating strategic gameplay.

### **UML**
![UML_FINAL](https://github.com/UQcsse3200/2024-studio-1/blob/team-4-Projectiles/assets/wiki/projectile%20uml.png)

### **Conclusion**

By implementing a well-defined projectile system that includes the `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`, the game significantly enhances the combat experience. This provides players with various strategic options when using different weapons, ensuring a more engaging and dynamic gameplay experience. Understanding projectile behavior and their interactions within the game world is crucial for maintaining fun and challenge.