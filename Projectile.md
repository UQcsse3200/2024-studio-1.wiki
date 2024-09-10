## **Projectile Overview**

Main Classes: `ProjectileConfig`, `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`. 

A Projectile is made up of two types of variable: 
- Re-usable (eg; animation asset, damage, speed, size, ect) - You'd read these variables on the side of the Ammunition box. 
- Instance specific (eg; position, direction) - These variables are new when the bullet is shot. 
 

The ProjectileConfig is used to store variables that a group of projectiles might share in common, they are re-usable. A ProjectileConfig object is then passed to the constructor createProjectile() along side Instance specific variables. 

The projectile constructor is part of the ProjectileFactory. ProjectileFactory is used to load assets and collate components that are needed for a projectile. Unique to this factory, are projectile specific components such as `ProjectileAttackComponent`, and `ProjectileActions`. Furthermore, the physics collider of a projectile entity is set to sensor, If you'd like projectiles to block or collide physically this sensor will need to be unset and managed. Assets are loaded according to LoadedFactory documentation. 

Projectile specific components are designed to be uncoupled from ProjectileFactory entities, many things can act like a projectile. Or have even potentially have a projectiles lifecycle. 

ProjectileActions. This component is dependant on a phsyicsMovmentComponent, and an animationRenderComponent. This component takes its entity to the position of its parent on the first update, then moves it in a straight line on a given layer at speed, it will also trigger an animation for its voyage. This action occurs on shoot() method.

ProjectileAttackComponent. This component depends on projectileActions, ColliderComponent, CombatStatsComponent and renderAnimaitonComponent. This component will force any qualifying entity into a projectile lifecycle. Entities with this component are expected to behave like a bullet. They are shot on creation, and a collision is waited on, when collided they attempt an attack, and are then disposed. 

![Projectile - sequence diagram](https://github.com/user-attachments/assets/1babd935-7e38-4373-aa05-45c689e3a6ba)




### **How to Use**

1. **Spawning**
   - **Description**: Projectiles are spawned separately from initiating the entity, the gridpoint they are spawned at is not used to set the projectiles position. the parentPosition Vector2 var in the constructor is used.

2. **Movement**
   - **Description**: Once spawned, projectiles are managed by the `ProjectileActions` component. It controls the projectile's movement in a specified direction at a predetermined speed, on a given layer.

3. **Collision Detection**
   - **Description**: Projectiles utilize the collision detection mechanisms provided by the `HitboxComponent`. When a projectile collides with an enemy, terrain, or other objects, the `ProjectileAttackComponent` oncollision() is activated. 

### **Features**

- **Damage Output**: Each projectile can deal varying amounts of damage to targets upon impact, influenced by the attributes set in the `ProjectileConfig` and the weapon that fired it.

- **Speed and Velocity**: Projectiles have defined speeds based on their configuration, affecting how quickly they reach their targets. The movement speed can also be modified by the weapon's firing mechanics and the projectile's initialization.

- **Status Effects**: Specific projectiles can impose status effects on targets (e.g., freezing, burning, poisoning), altering enemy behaviors and health over time.

- **Visual and Audio Effects**: Projectiles come equipped with animations as defined in the `ProjectileConfig`, providing feedback to players and enhancing the overall combat experience.

### **Types of Projectile Effects**

Depending on the type of projectile, various behaviours may occur upon impact, such as:

- **Damage Application**: Standard projectiles deal direct damage to enemies upon impact, calculated using the combat stats defined in the `CombatStatsComponent`.

- **Area of Effect**: Explosive projectiles cause damage to all nearby enemies, affecting all targets within a specified radius, facilitating strategic gameplay.

### **Conclusion**

By implementing a well-defined projectile system that includes the `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`, the game significantly enhances the combat experience. This provides players with various strategic options when using different weapons, ensuring a more engaging and dynamic gameplay experience. Understanding projectile behavior and their interactions within the game world is crucial for maintaining fun and challenge.