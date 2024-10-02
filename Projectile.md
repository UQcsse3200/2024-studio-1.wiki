## **Projectile Overview**

# Main Classes:
 `ProjectileConfig`, `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`. 

# Updated Classes:
 `ProjectileFactory`, `ProjectileAnimationController`, and `ProjectileConfigs`

# Speed-run Summary
A Projectile is made up of two types of variable: 
- Config -> Re-usable (eg; animation asset, damage, speed, size, ect) - You'd read these variables on the side of the Ammunition box. 
- Constructor Args -> Instance specific (eg; position, direction) - These variables are new when the bullet is shot. 
 

The ProjectileConfig is used to store variables that a group of projectiles might share in common, they are re-usable. A ProjectileConfig object is then passed to the constructor createProjectile() along side Instance specific variables. 

The projectile constructor is part of the ProjectileFactory. ProjectileFactory is used to load assets and collate components that are needed for a projectile. Unique to this factory, are projectile specific components such as `ProjectileAttackComponent`, and `ProjectileActions`. Furthermore, the physics collider of a projectile entity is set to sensor, If you'd like projectiles to block or collide physically this sensor will need to be unset and managed. Assets are loaded according to LoadedFactory documentation. 


# How to make a projectile

Here is an example of creating and spawning a projectile from Components/Weapon/FiringController

## Sample Implementation
<img width="745" alt="Screenshot 2024-10-02 at 10 52 29 am" src="https://github.com/user-attachments/assets/b21bf0ae-5837-4557-a8c1-376832a77e44">

## Having a Closer Look. 

You can see that the gun has a projectile config defined in the class. this.projectileConfig, If the gun needs to make quick changes to the projectiles stats, like the damage going up or down, or the speed changes. 

The direction var is which way the projectile is shot. This is given as a rectangular vector. The magnitude is also used as the projectiles speed. Effectively the speed var in the config will multiply the direction vectors Magnitude. So if you want the speed var in the config to reign supreme (which is mostly what you want), you should try to make sure the magnitude of this direction vector one. Note this is default behaviour for player direction variable and VectorUtils.LEFT/VectorUtils.UP and similar. 

If the word vector is scary: [LibreTexts-Vectors](https://math.libretexts.org/Bookshelves/Algebra/Algebra_and_Trigonometry_1e_(OpenStax)/10%3A_Further_Applications_of_Trigonometry/10.03%3A_Polar_Coordinates#:~:text=To%20convert%20from%20rectangular%20coordinates,%E2%88%9Ax2%2By2.)

This is also describes the polar transforms for calculating the shotgun bullet angles. 
 

The SpawnEntityAt method will then unsurprisingly spawn the projectile on the map. However, the gridPoint is not used the projectile will move to the specified this.getEntity().getPosition() on the first update in projectileAttackComponent. 

# Factory 

<img width="371" alt="Screenshot 2024-09-26 at 4 07 05 pm" src="https://github.com/user-attachments/assets/7c744c85-0ad1-45a9-a2c6-02339e909d95">

Multiple projectiles can be created using this factory.

<img width="789" alt="Screenshot 2024-10-02 at 10 18 55 am" src="https://github.com/user-attachments/assets/63e483da-f9cf-41a7-86ae-3ffda90a618b">

 New projectile configurations can be made as public create<InsertCoolName>projectile() methods in this factory such as the shotgun projectile. 

<img width="892" alt="Screenshot 2024-10-02 at 10 22 59 am" src="https://github.com/user-attachments/assets/f50ac8da-8ec9-4dc6-a154-28bceed83259">


# Should I use projectile components on non-projectiles

Yes! and you could continue design and build as such. 

Projectile specific components are designed to be uncoupled from ProjectileFactory entities, many things can act like a projectile, or have projectiles lifecycle (shot, collide, attack, dispose). By apply projectile components to non-projectile entities.

### Implementations

Lets say you want to make a npc that charges like a bull when a player shoots their gun. For a while the Bull might act like a projectile and zoom in a straight line unaffected by other projectiles and control instructions attempting to hit the player. This is a perfect application for ProjectileActionsComponent. 

Similarly, lets say you are designing an object entity, that if bumped, shoots across the map in the direction pushed. Well you'd like it to be a object that gets a projectileAttackComponent when bumped.

This uncoupling is important architecture. If you are extending projectiles, try to maintain the idea that components are contained value adds all on their own.  



# ProjectileActions. 
This component is dependant on a phsyicsMovmentComponent, and an animationRenderComponent. This component takes its entity to the position of its parent on the first update, then moves it in a straight line on a given layer at speed, it will also trigger an animation for its voyage. This action occurs on shoot() method.

# ProjectileAttackComponent. 
This component depends on projectileActions, ColliderComponent, CombatStatsComponent and renderAnimaitonComponent. This component will force any qualifying entity into a projectile lifecycle. Entities with this component are expected to behave like a bullet. They are shot on creation, and a collision is waited on, when collided they attempt an attack, and are then disposed. 

![Projectile - sequence diagram](https://github.com/user-attachments/assets/1babd935-7e38-4373-aa05-45c689e3a6ba)

### Extension:
The updated `ProjectileFactory` class is responsible for creating and configuring different types of projectile entities within a game. It uses configuration data to set up entities with the appropriate components, animations, and behaviors, such as movement direction, attack stats, and collision properties. This factory supports multiple types of projectiles like "Dragon Projectile" and "Kitsune Projectiles," each with predefined properties and animations. The class also provides methods to load configurations from external JSON files and applies them to entities dynamically during runtime.

#### Key Components:
- Configuration Loading: The class reads projectile configurations from a JSON file (`projectiles.json`) and applies the loaded settings when creating projectile entities.
- Entity Creation: Multiple methods exist to create different projectile entities, each with specific attributes and animations based on the configuration files.
- Animation System: The `createAnimator` method builds an `AnimationRenderComponent` for a projectile using a texture atlas and its associated animation frames.
Physics and Combat Components: Each projectile entity is configured with physics components, combat stats, and movement logic based on the projectile's configuration.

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