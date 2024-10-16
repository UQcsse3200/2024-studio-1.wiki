# Key methods

## Describing Item Effects on the Player

### Bear Trap

* BearTrap.java

`spawnBearTrap(Entity entity)`: Spawns a bear trap entity at the player's current position using the DeployableItemFactory.

`getName()`: Returns the name of the bear trap item as a string ("Bear Trap").

`getIcon()`: Provides the texture for the bear trap's icon, used in the inventory or UI.

`getItemSpecification()`: Returns the specification identifier ("beartrap") for the bear trap item.

`apply(Entity entity)`: Applies the bear trap to an entity by calling `spawnBearTrap()` to deploy the trap in the game world.

![Screenshot 2024-10-16 103404](https://github.com/user-attachments/assets/cc132c3c-f840-4f9f-8141-041eb3040225)


* TrapComponent.java

`create()`: Registers the event listener for detecting collisions when the trap is initialized.

`onCollisionStart(Fixture me, Fixture other)`: Handles collision events, applies damage to enemies, immobilizes them, and removes the trap after use.

`isEnemy(Entity enemy)`: Determines if the colliding entity is an enemy (non-pet) by checking for specific AI task configurations.

`markEntityForRemoval(Entity trap)`: Marks the trap entity for removal from the game after it has been used.

`immobilizeEnemies(Entity enemy)`: Stops the tasks of the enemy entity and then restarts them after a set time (5 seconds) to simulate immobilization.

![Screenshot 2024-10-16 103551](https://github.com/user-attachments/assets/f788c988-7b0f-4e97-9b44-6028ab61b92c)


![Screenshot 2024-10-16 103615](https://github.com/user-attachments/assets/ffb1090c-b962-4954-b664-2d068b505537)


![Screenshot 2024-10-16 103641](https://github.com/user-attachments/assets/79204044-eaee-4089-8108-e6d413854625)


### Medkit
* Increases the player's health by a large boost of 100 and caps it at player's current maximum health when required.

![Screenshot 2024-10-16 102824](https://github.com/user-attachments/assets/0ed62ec5-e6a9-4e20-846a-8d701d7ccf67)

* Uses `setHealth()` in `CombatStatsComponent.java` to update health.

### Bandage:
* Increases the player's health by a small health boost of 20 and caps it at 100 when required.


![Screenshot 2024-10-16 102921](https://github.com/user-attachments/assets/0edefae9-5532-43b7-9c0e-58df3e86e259)

* Uses `setHealth()` in `CombatStatsComponent.java` to update health.

![Screenshot 2024-10-16 103016](https://github.com/user-attachments/assets/c0ae4a7f-93f9-4362-941d-2deadc1440a4)

***

### Syringe

* Gives an instant boost of 50 to player and it does not care about the capping.

 
![Screenshot 2024-09-11 111500](https://github.com/user-attachments/assets/b524b0ef-788b-42dc-9d7a-91428dba3503)

* It uses `addHealth()` in `CombatStatsComponent.java` to increase health
***

***
### ShieldPotion:
* Provides temporary immunity by negating the next two hits.

<img width="542" alt="Screenshot 2024-08-27 at 11 48 03 pm" src="https://github.com/user-attachments/assets/0fef9ecc-bea8-4a74-9309-ef7c14f26749">

***
### Big Red Button
* This item's `effect()` instantly kills all enemies in the current room.
<img width="928" alt="Screen Shot 2024-10-02 at 1 32 48 am" src="https://github.com/user-attachments/assets/106d8e5d-7cba-41e3-af0d-a8280766c5bf">

***
### Teleporter
* This item's `effect()` allows the player to instantly teleport to the boss room bypassing all other rooms

<img width="814" alt="Screen Shot 2024-10-02 at 1 33 11 am" src="https://github.com/user-attachments/assets/687c571a-1309-4520-894e-c76c799f472a">

***
## Reroll item
### Reroll creation
* The reroll item is created using...
```java
CollectibleFactory collectibleFactory = new CollectibleFactory()
Entity collectible = collectibleFactory.createCollectibleEntity("item:reroll")
//Creates a usable reroll item
```
### Relevant classes
- **Reroll.java**: The class for a reroll item
- **ItemPickupComponent.java**: Contains a method `handleReroll()` that handles the reroll item effect. It spawns another item in place of the other item in collision. The random newly spawned item is handled in the `randomItemGenerator()` method of this class. 

### Important features
- **Key presses**: Unlike most UsableItems, the reroll item is "used" by pressing "R" when in collision with another item

### Testing
This item is currently only tested manually. 

***


## Methods to Create Item Entities
### Creating a collectible entity (returns Entity)
* Use `createCollectibleEntity(String specification)` method in CollectibleFactory.java. This method then creates a Collectible instance of an item based on the specification using the `create()` method of this class. If the string specifies an "item" or "buff", the `create()` method of the ItemFactory is called (see below for 'Creating a collectible item')
<img width="394" alt="image" src="https://github.com/user-attachments/assets/8b0b5cdb-51da-4444-bc89-25d275177d02">

* After the Collectible instance is obtained, the second `createCollectibleEntity(String specification, Collectible collectible)` method is called, which returns the Entity of this collectible item. This method also checks for "mystery" in the specification. If this is the case, then the TextureRenderComponent has the mystery box icon associated with that collectible and is otherwise the collectible icon. This method also checks for "buyable" in the specification. If this is the case, then it adds a BuyableComponent to this entity, with a default cost of 10.

<img width="374" alt="image" src="https://github.com/user-attachments/assets/54cfbe58-659f-4135-8da7-9eabf8be4dc3">

### Creating a collectible item (returns Collectible)

* Uses `create()` method in ItemFactory.java. This method checks that the item type specification is correct. It then calls upon the `loadCreators()` method of this class to create the items based on the specification. 
<img width="376" alt="image" src="https://github.com/user-attachments/assets/8d1041fb-1861-45cb-a820-0729ddcb313e">
<img width="350" alt="image" src="https://github.com/user-attachments/assets/54b5ba6a-a76f-43f6-a91e-592d7fc6d196">



## Methods for Player Interaction upon collision with the item 

* Implementing Pickup Action on Collision using onCollisionStart() in the ItemPickupComponent

<img width="624" alt="Screenshot 2024-08-28 at 12 04 37 am" src="https://github.com/user-attachments/assets/af00d05f-29ed-41cb-b06e-5e41df655f3f">


## Removing the Item upon Player Contact:  

* In ItemPickupComponent.java, markEntityForRemoval()

<img width="583" alt="Screenshot 2024-08-28 at 12 06 31 am" src="https://github.com/user-attachments/assets/49b80f79-8795-49ef-88b2-7706e5ce5720">

* In EntityService.java, markEntityForRemoval() , update() , disposedMarkedUpdates() , dispose() methods to dispose of the marked entities.

<img width="624" alt="Screenshot 2024-08-28 at 12 15 54 am" src="https://github.com/user-attachments/assets/28577432-3003-4388-863e-4d9a227b50b2">

<img width="394" alt="Screenshot 2024-08-28 at 12 16 09 am" src="https://github.com/user-attachments/assets/ef6e22be-0731-4a89-9dac-4a02ee8fa7cb">