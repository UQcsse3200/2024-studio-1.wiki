# Key methods

## Describing Item Effects on the Player

### Medkit
* Increases the player's health by a large boost of 100 and caps it at 100 when required.

![Screenshot 2024-09-11 110345](https://github.com/user-attachments/assets/ba6b2ac2-2a81-4939-9b1d-b2bbbb6e81b0)

* Uses `setHealth()` in `CombatStatsComponent.java` to update health.

### Bandage:
* Increases the player's health by a small health boost of 20 and caps it at 100 when required.

![Screenshot 2024-09-11 110942](https://github.com/user-attachments/assets/15434fb3-1165-476a-a24e-75987ec066b6)

* Uses `setHealth()` in `CombatStatsComponent.java` to update health.

![Screenshot 2024-09-11 111152](https://github.com/user-attachments/assets/5f8a756c-2fbf-40f0-96cc-653ae9bd3137)

### Syringe

* Gives an instant boost of 50 to player and it does not care about the capping.

 
![Screenshot 2024-09-11 111500](https://github.com/user-attachments/assets/b524b0ef-788b-42dc-9d7a-91428dba3503)

* It uses `addHealth()` in `CombatStatsComponent.java` to increase health

### EnergyDrink:
* `effect()`: Applies the effect to the player by adding the 'speed' vector associated with this specific energy drink type. This methods also handles updates to the UI.
* `setScalar()`: This method is called when an EnergyDrink class is first initialized. It sets the specific speed effect based on the 'speedType' parameter that was obtained previously from the specification. The 'speedType' may either be "Low", "Medium" or "High". The 'speedPercentage' (used for the UI) is a simple percentage. Whereas, the 'speed' is calculated by finding a vector which is a specific percentage of the original base speed. 
* `setIcon()`: This method is called when an EnergyDrink class is first initialized. It sets the icon of this energy drink based on the 'speedType' parameter that was obtained previously from the specification. As such, a "Low" powered energy drink is blue, "Medium" is purple and "High" is red.


### ShieldPotion:
* Provides temporary immunity by negating the next two hits.

<img width="542" alt="Screenshot 2024-08-27 at 11 48 03 pm" src="https://github.com/user-attachments/assets/0fef9ecc-bea8-4a74-9309-ef7c14f26749">


## Methods to Create Item Entities

### Creating Instances of Items:

* Uses create() method in ItemFactory.java. This method checks that the item type specification is correct, then calls the creation methods based on the specification. The creation methods are also shown below:
<img width="650" alt="image" src="https://github.com/user-attachments/assets/2ab5eb8e-fc19-4876-8306-7933c2722111">
<img width="638" alt="image" src="https://github.com/user-attachments/assets/f064e46f-7e98-4d89-9bf3-ece2130d37b0">
<img width="581" alt="image" src="https://github.com/user-attachments/assets/4a222e12-ce40-4fbd-8e0a-1fe1a4718069">


### Creating Entities from Collectibles:

* Uses createCollectibleEntity() method in CollectibleFactory.java. This method also checks for "mystery" in the specification. If this is the case, then the TextureRenderComponent has the mystery box icon associated with that collectible and is otherwise the collectible icon. 

<img width="551" alt="image" src="https://github.com/user-attachments/assets/1962e7eb-bee6-41fa-9211-37a49a3de11f">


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