## **Projectile Overview**

Main Classes: `ProjectileConfig`, `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`. 

Updated Classes: `ProjectileFactory`, `ProjectileAnimationController`, and `ProjectileConfigs`

A Projectile is made up of two types of variable: 
- Re-usable (eg; animation asset, damage, speed, size, ect) - You'd read these variables on the side of the Ammunition box. 
- Instance specific (eg; position, direction) - These variables are new when the bullet is shot. 
 

The ProjectileConfig is used to store variables that a group of projectiles might share in common, they are re-usable. A ProjectileConfig object is then passed to the constructor createProjectile() along side Instance specific variables. 

The projectile constructor is part of the ProjectileFactory. ProjectileFactory is used to load assets and collate components that are needed for a projectile. Unique to this factory, are projectile specific components such as `ProjectileAttackComponent`, and `ProjectileActions`. Furthermore, the physics collider of a projectile entity is set to sensor, If you'd like projectiles to block or collide physically this sensor will need to be unset and managed. Assets are loaded according to LoadedFactory documentation. 

Projectile specific components are designed to be uncoupled from ProjectileFactory entities, many things can act like a projectile. Or have even potentially have a projectiles lifecycle. 

ProjectileActions. This component is dependant on a phsyicsMovmentComponent, and an animationRenderComponent. This component takes its entity to the position of its parent on the first update, then moves it in a straight line on a given layer at speed, it will also trigger an animation for its voyage. This action occurs on shoot() method.

ProjectileAttackComponent. This component depends on projectileActions, ColliderComponent, CombatStatsComponent and renderAnimaitonComponent. This component will force any qualifying entity into a projectile lifecycle. Entities with this component are expected to behave like a bullet. They are shot on creation, and a collision is waited on, when collided they attempt an attack, and are then disposed. 

![Projectile - sequence diagram](https://github.com/user-attachments/assets/1babd935-7e38-4373-aa05-45c689e3a6ba)

### Extension:
The updated `ProjectileFactory` class is responsible for creating and configuring different types of projectile entities within a game. It uses configuration data to set up entities with the appropriate components, animations, and behaviors, such as movement direction, attack stats, and collision properties. This factory supports multiple types of projectiles like "Dragon Projectile" and "Kitsune Projectiles," each with predefined properties and animations. The class also provides methods to load configurations from external JSON files and applies them to entities dynamically during runtime.

#### Key Components:
- Configuration Loading: The class reads projectile configurations from a JSON file (`projectiles.json`) and applies the loaded settings when creating projectile entities.
- Entity Creation: Multiple methods exist to create different projectile entities, each with specific attributes and animations based on the configuration files.
- Animation System: The `createAnimator` method builds an `AnimationRenderComponent` for a projectile using a texture atlas and its associated animation frames.
Physics and Combat Components: Each projectile entity is configured with physics components, combat stats, and movement logic based on the projectile's configuration.

#### Key Methods:
- `loadConfigs()`: Loads the projectile configuration from the projectiles.json file. This file contains detailed properties for each type of projectile, such as speed, health, attack stats, and animations. This is a static method called during the initialization of the factory. It allows the factory to access predefined projectile properties throughout the class.
- `create(String specification, Vector2 direction, Vector2 parentPosition)`: Factory method that returns a projectile entity based on the given specification, which can be "dragonProjectile", "kitsuneProjectile1", or "kitsuneProjectile2". The method uses the respective helper methods to create specific projectiles.
- `createAnimator(String atlasPath, ProjectileConfigs.BaseProjectileConfig.ProjectileAnimations[] animations)`: Helper method to generate an `AnimationRenderComponent` by loading animations from a texture atlas. Each projectile has its own atlas containing animation frames for its movement or attack actions.
- Updated `createProjectile`: This method constructs a new projectile entity with a set of predefined components. It handles adding components for physics, combat stats, movement, hitboxes, and animations. It also configures the entity's size and collider based on the projectile's configuration.

### **How to Use**

1. **Spawning**
   - **Description**: Projectiles are spawned separately from initiating the entity, the gridpoint they are spawned at is not used to set the projectiles position. the parentPosition Vector2 var in the constructor is used.

2. **Movement**
   - **Description**: Once spawned, projectiles are managed by the `ProjectileActions` component. It controls the projectile's movement in a specified direction at a predetermined speed, on a given layer.

3. **Collision Detection**
   - **Description**: Projectiles utilize the collision detection mechanisms provided by the `HitboxComponent`. When a projectile collides with an enemy, terrain, or other objects, the `ProjectileAttackComponent` oncollision() is activated. 


### **Assets**
Projectile default animation.  

Images/Projectile/GreenShoot.png 

Images/Projectile/GreenShoot.atlas 

https://github.com/UQcsse3200/2024-studio-1/tree/154-merge-projectiles-maps/source/core/assets/images/Projectiles  

Citation: (ho88it,2020) 

Made By: https://ho88it.itch.io/  date: 2020 

Sourced From: https://ho88it.itch.io/2-d-projectile-sprites-wild-west-character-pack  date: 2024 


this is the size they will approximately come up in the game.  
![bolt1_strip](https://github.com/user-attachments/assets/f2438046-1bcd-4e17-8343-77427b41f676)


A closer look. 
![big projectile ](https://github.com/user-attachments/assets/4f9f26ed-f253-4f6e-9211-80af524a752d)


ho88it has agreed for the public use of the pixel art. 


### **Conclusion**

By implementing a well-defined projectile system that includes the `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`, the game significantly enhances the combat experience. This provides players with various strategic options when using different weapons, ensuring a more engaging and dynamic gameplay experience. Understanding projectile behavior and their interactions within the game world is crucial for maintaining fun and challenge.