## **Projectile Overview**

![Projectile - sequence diagram](https://github.com/user-attachments/assets/1babd935-7e38-4373-aa05-45c689e3a6ba)

# Main Classes:
 `ProjectileConfig`, `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`. 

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

### Config

You can see that the gun has a projectile config defined in the class. this.projectileConfig, If the gun needs to make quick changes to the projectiles stats, like the damage going up or down, or the speed changes. 

### Direction 
The direction var is which way the projectile is shot. This is given as a rectangular vector. The magnitude is also used as the projectiles speed. Effectively the speed var in the config will multiply the direction vectors Magnitude. So if you want the speed var in the config to reign supreme (which is mostly what you want), you should try to make sure the magnitude of this direction vector one. Note this is default behaviour for player direction variable and VectorUtils.LEFT/VectorUtils.UP and similar. 

If the word vector is scary: [LibreTexts-Vectors](https://math.libretexts.org/Bookshelves/Algebra/Algebra_and_Trigonometry_1e_(OpenStax)/10%3A_Further_Applications_of_Trigonometry/10.03%3A_Polar_Coordinates#:~:text=To%20convert%20from%20rectangular%20coordinates,%E2%88%9Ax2%2By2.)

This is also describes the polar transforms for calculating the shotgun bullet angles. 
 
### Position and Spawning
The SpawnEntityAt method will then unsurprisingly spawn the projectile on the map. However, the gridPoint is not used the projectile will move to the specified this.getEntity().getPosition() on the first update in projectileAttackComponent. 






# Factory 


Multiple projectiles can be created using this factory.

<img width="789" alt="Screenshot 2024-10-02 at 10 18 55 am" src="https://github.com/user-attachments/assets/63e483da-f9cf-41a7-86ae-3ffda90a618b">

 New projectile configurations can be made as public create<InsertCoolName>projectile() methods in this factory such as the shotgun projectile. 

<img width="892" alt="Screenshot 2024-10-02 at 10 22 59 am" src="https://github.com/user-attachments/assets/f50ac8da-8ec9-4dc6-a154-28bceed83259">






# Should I use projectile components on non-projectiles

Yes! 

Projectile specific components are designed to be uncoupled from ProjectileFactory entities, many things can act like a projectile, or have projectiles lifecycle (shot, collide, attack, dispose). By apply projectile components to non-projectile entities.

### Implementations

Lets say you want to make a npc that charges like a bull when a player shoots their gun. This is a perfect application for ProjectileActionsComponent. The bull will charge on command and stop charging after a collision. It wont be disposed and if it hits anything along the way the npc touchAttackComponent will trigger and attempt an attack. 

Similarly, lets say you are designing an object entity, that if bumped, shoots across the map in the direction pushed. Adding both ProjectileAttackComponent and ProjectileActionsComponent after being pushed for a few seconds would do the trick. Now that rock or tree is a big old flying wall. Give it a combatStatsComponent and now thats a serious weapon or leave it out and now you have some cool puzzle game style sliding walls or falling rocks. 

Now don't be fooled, that is a simple way of describing a hard little feature but its a good application either way. 

This uncoupling is important architecture. If you are extending projectiles, try to maintain the idea that components are contained value adds all on their own.  



# ProjectileActions. 
This component is dependant on a phsyicsMovmentComponent, and an animationRenderComponent. This component takes its entity to the position of its parent on the first update, then moves it in a straight line on a given layer at speed, it will also trigger an animation for its voyage. This action occurs on shoot() method.






# ProjectileAttackComponent. 
This component depends on projectileActions, ColliderComponent, CombatStatsComponent and renderAnimaitonComponent. This component will force any qualifying entity into a projectile lifecycle. Entities with this component are expected to behave like a bullet. They are shot on creation, and a collision is waited on, when collided they attempt an attack, and are then disposed. 






# **Assets**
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

## **Animal Projectiles**

### Dragon
Dragon projectile are from this file:
images/npc/dragon/dragon.png

![image](https://github.com/user-attachments/assets/95df864e-a97a-4226-8c5b-7f413e111839)
![image](https://github.com/user-attachments/assets/6a08dc62-01cf-4d94-8547-f1160d4a04f2)
![image](https://github.com/user-attachments/assets/7bedab67-0d8f-4c96-bfbf-be43c55fb425)
![image](https://github.com/user-attachments/assets/86cd0e7f-ac4f-46d3-8814-94f1a6890a08)



### Cthulhu and Kitsune
All the projectile assets are from the following open-source website:
[Free Effect and Bullet 16x16]https://bdragon1727.itch.io/free-effect-and-bullet-16x16)

#### Cthulhu:

![image](https://github.com/user-attachments/assets/1104cf64-c18b-41b2-8e31-ae53b1f80c8a)

#### Kitsune:

- Last phases:

![image](https://github.com/user-attachments/assets/263e8f23-5cdf-40d2-83e8-73f762145b37)

- Normal phases:

![image](https://github.com/user-attachments/assets/18b89dd2-0256-469a-9f64-c4c2d15ffbe2)


### **Conclusion**

By implementing a well-defined projectile system that includes the `ProjectileFactory`, `ProjectileAttackComponent`, and `ProjectileActions`, the game significantly enhances the combat experience. This provides players with various strategic options when using different weapons, ensuring a more engaging and dynamic gameplay experience. Understanding projectile behavior and their interactions within the game world is crucial for maintaining fun and challenge.