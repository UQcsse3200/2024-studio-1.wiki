# Items

Items objects spawn on the level, and can be 'picked up' by the player. 'Picking up' occurs when the player comes into collision with an item, after which, the item disappears. There are four different items, each of which have a differing effect on the player when used. Depending on what type of item has been picked up, the item is either used immediately, or held in the player's [[Inventory]] to be used later.

# Description of the item effects
### Medkit and Bandage
Medkits and bandages are items that increase the player's health by a Large Boost of 100 and a Small Boost of 20 respectively. A cap is made on the health so that these health boost items can only increase the player's health to a maximum of 100. 
### Shield potion
The shield potion is an item that grants the player temporary immunity against damage. The shield protects the player from taking two hits, after which, the shield is 'broken' and the player loses immunity. 

### Energy drink
The Energy drink is an item that when picked up by the player, immediately increases the speed of the player by a set value. The effect of this item lasts the duration of the whole level. Currently, there are three types of energy drink speed boosts: "Low", "Medium" and "High". Currently, the "Low" boost will add 30% of the original speed on top of the current speed. This percentage value can be easily edited. Depending on the energy drink type, the icon will have a different color. Currently, the player has a max boost of x5.0, such that when the current speed is at this level, picking up additional energy drink items will have no effect. 

### Damage buff and speed stats UI
Below the health stats, there are two progress bars. The upper-most bar shows the speed statistics, and below is the damage buff. The speed statistics show the total amount of extra speed that the player has accumulated so far. Upon picking up an energy drink, this progress bar will update by the percentage that the boost is worth (eg. +30% speed will update from x1.0 to x1.3). 

### Usable items vs Buff items
A usable item is an item that can be stored in the player's inventory upon pickup. The player can then later use these items by pressing the use item button (`Q` by default). Usable items include: medkits, bandages and the shield potion. 
A buff item is an item that is used immediately upon pickup. As such, the unique effect is applied to the player. A buff item cannot be stored in the player's inventory. Buff items include: energy drink.


# Key methods

## Describing Item Effects on the Player

### Medkit
* Increases the player's health by 100.

<img width="432" alt="Screenshot 2024-08-27 at 11 37 15 pm" src="https://github.com/user-attachments/assets/d10be56b-84b8-4ee8-9448-5db835216c24">

### Bandage:
* Increases the player's health by 20.

<img width="420" alt="Screenshot 2024-08-27 at 11 38 38 pm" src="https://github.com/user-attachments/assets/a3d4a906-5b9f-4973-a0d8-8139bf50a422">

* Uses addHealth() in CombatStatsComponent.java to update health

<img width="585" alt="Screenshot 2024-08-27 at 11 45 43 pm" src="https://github.com/user-attachments/assets/60b7e5ad-a9c9-4b5e-b0c3-160d9a211d22">

### EnergyDrink:
* Applies a speed boost to the player.

<img width="589" alt="Screenshot 2024-08-27 at 11 46 54 pm" src="https://github.com/user-attachments/assets/e667a402-4914-4068-85e8-ebea8325b461">

### ShieldPotion:
* Provides temporary immunity by negating the next two hits.

<img width="542" alt="Screenshot 2024-08-27 at 11 48 03 pm" src="https://github.com/user-attachments/assets/0fef9ecc-bea8-4a74-9309-ef7c14f26749">


## Methods to Create Item Entities

### Creating Instances of Items:

* Uses create() method in ItemFactory.java.

<img width="550" alt="Screenshot 2024-08-27 at 11 51 25 pm" src="https://github.com/user-attachments/assets/58d26737-fdaf-4036-9b73-1320a29bf37b">

### Creating Entities from Collectibles:

* Uses createCollectibleEntity() method in CollectibleFactory.java.

<img width="617" alt="Screenshot 2024-08-27 at 11 52 14 pm" src="https://github.com/user-attachments/assets/a32c49ce-7775-4a51-bbc1-f40b967c9d90">


## Methods to Display Items in ForestGameArea 

* Create() method used to spawn entities

<img width="315" alt="Screenshot 2024-08-27 at 11 57 00 pm" src="https://github.com/user-attachments/assets/6742af9e-da29-49e4-8ecd-4d2fb29d17ea">

* spawnBandage() , spawnMedkit() , spawnShieldPotion() , spawnCollectibleTest() added to the ForestGameArea.java to display the entities.

<img width="626" alt="Screenshot 2024-08-27 at 11 59 06 pm" src="https://github.com/user-attachments/assets/96a78544-722c-4eaa-86ec-2cf98abe0e5e">


## Methods for Player Interaction upon collision with the item 

* Implementing Pickup Action on Collision using onCollisionStart() in the ItemPickupComponent

<img width="624" alt="Screenshot 2024-08-28 at 12 04 37 am" src="https://github.com/user-attachments/assets/af00d05f-29ed-41cb-b06e-5e41df655f3f">


## Removing the Item upon Player Contact:  

* In ItemPickupComponent.java, markEntityForRemoval()

<img width="583" alt="Screenshot 2024-08-28 at 12 06 31 am" src="https://github.com/user-attachments/assets/49b80f79-8795-49ef-88b2-7706e5ce5720">

* In EntityService.java, markEntityForRemoval() , update() , disposedMarkedUpdates() , dispose() methods to dispose of the marked entities.

<img width="624" alt="Screenshot 2024-08-28 at 12 15 54 am" src="https://github.com/user-attachments/assets/28577432-3003-4388-863e-4d9a227b50b2">

<img width="394" alt="Screenshot 2024-08-28 at 12 16 09 am" src="https://github.com/user-attachments/assets/ef6e22be-0731-4a89-9dac-4a02ee8fa7cb">










     

