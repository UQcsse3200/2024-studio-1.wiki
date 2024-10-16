This page is about how players are able to 'pick up' an item, and what happens after this occurs.

# About the ItemPickupComponent
The `ItemPickupComponent` is a `Component` class that acts a way for the player to 'pickup' items on the level. This component attaches to a player and handles methods for picking up an item, detecting collisions, removing the item from the map, and handles the "reroll" item functionality and buyable item purchasing functionality. 
 entity and detects collisions with other entities in the `onCollisionStart()` method. This method updates a flag, `contact`, to be True and updates the item entity in collision (variable `itemEntity`) and the collectible representation (variable `item`). If the entity in collision is an item entity, and "E" is pressed, then the `handleItemPickup()` method is called. This method checks if the `contact` flag is true, and if so, then the 'pickup' method of that item is called, and the item is marked for removal. This may cause for the item to be stored in the inventory (for UsableItems) or may cause the effect of the item to immediately apply to the player (for BuffItems). 

## Key features
* Handling item pickups: This component has important variables such as `collision` (a flag that is True if there is a collision or False), `itemEntity` (the item entity in collision) and `item` (the Collectible representation of the item in collision). If an item is in collision with an item, the `collision` flag, `itemEntity` and `item` variables are updated. 
* Key presses: If "E" is pressed, the `handleItemPickup()` method is called, which uses the Inventory of the player's InventoryComponent to `pickup()` the item, if the `contact` flag is true. The item is then marked for removal, and the `item` and `itemEntity` variables are set to null.
* 


# Disposal of the items upon pickup
The ItemPickupComponent has a method, markEntityForRemoval(), to flag item entities for removal when the player comes in contact with them. In the EntityService class these marked entities are then prevented from being updated during the game update cycle and will ensure that the entity is safely disposed.




## Methods for Player Interaction upon collision with the item 

* Picking up an item is handled in the `handleItemPickup()` method of the ItemPickupComponent class. It is called upon collision with another item. Here, it calls 
<img width="440" alt="image" src="https://github.com/user-attachments/assets/922aae66-3563-4cd7-b0f9-83e7f4523b37">


## Removing the Item upon Player Contact:  

* In ItemPickupComponent.java, markEntityForRemoval()

<img width="583" alt="Screenshot 2024-08-28 at 12 06 31 am" src="https://github.com/user-attachments/assets/49b80f79-8795-49ef-88b2-7706e5ce5720">

* In EntityService.java, markEntityForRemoval() , update() , disposedMarkedUpdates() , dispose() methods to dispose of the marked entities.

<img width="624" alt="Screenshot 2024-08-28 at 12 15 54 am" src="https://github.com/user-attachments/assets/28577432-3003-4388-863e-4d9a227b50b2">

<img width="394" alt="Screenshot 2024-08-28 at 12 16 09 am" src="https://github.com/user-attachments/assets/ef6e22be-0731-4a89-9dac-4a02ee8fa7cb">
