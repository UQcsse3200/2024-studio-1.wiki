# Overview
Compared to UsableItems, a buff item is not added to the inventory and thus, cannot be used at any time by the player. Instead, buff items immediately apply an effect upon pickup. The buff items impact the player in various ways, such as the speed of the player, the player's total damage, or creating a pet for the player. 

# Key features of buff items
* The type: Buff items have the type `Type.BUFF_ITEM`
* Picking up a buff item: The pickup method of the buff item is different from the UsableItems, as such, the `effect()` method of the item is immediately called. 
* The specification: The specification of a buff item differs from UsableItems, where it includes "buff:" before the buff item specification (eg. "buff:damagebuff")

# Buff item usage
## EnergyDrink
* `effect()`: Applies the effect to the player by adding the 'speed' vector associated with this specific energy drink type. This methods also handles updates to the UI.
<img width="686" alt="image" src="https://github.com/user-attachments/assets/0d2e2ca2-75fe-43dd-8d47-b1b5a6ed2a47">

* `setScalar()`: This method is called when an EnergyDrink class is first initialized. It sets the specific speed effect based on the 'speedType' parameter that was obtained previously from the specification. The 'speedType' may either be "Low", "Medium" or "High". The 'speedPercentage' (used for the UI) is a simple percentage. Whereas, the 'speed' is calculated by finding a vector which is a specific percentage of the original base speed. 
<img width="654" alt="image" src="https://github.com/user-attachments/assets/0360e3ea-0762-4e89-8ce9-e58f2c220023">

* `setIcon()`: This method is called when an EnergyDrink class is first initialized. It sets the icon of this energy drink based on the 'speedType' parameter that was obtained previously from the specification. As such, a "Low" powered energy drink is blue, "Medium" is purple and "High" is red.
<img width="677" alt="image" src="https://github.com/user-attachments/assets/80a6916c-f901-4170-93b7-417b64a9eabb">

## DamageBuff
* Applies the effect to the player that increases total damage
![DamageBuff](https://github.com/user-attachments/assets/f23e4c7b-ed69-431d-8d08-10aa8a81ef53)

## Tombstone
* `effect()`: This method is called when the tombstone item is initialised. This method selects a random number then accesses the `randomPetGenerator()` to declare the pet. This specification creates the entity of the pet in the `PetFactory.java` which is then spawned by the `effect()` method. This can be seen below:
<img width="745" alt="Screen Shot 2024-10-02 at 1 34 11 am" src="https://github.com/user-attachments/assets/cbd73cb0-b2b3-4514-af7b-c732ce6ffeb8">

## Ring of fire
* `effect()`: This method is called when the Ring Of Fire item is initialised. This method then creates a ring which is declared as a pet. This ring creates the entity of the pet in the `PetFactory.java` which is then spawned by the `effect()` method. This can be seen below:
<img width="691" alt="Screen Shot 2024-10-02 at 1 34 55 am" src="https://github.com/user-attachments/assets/3ec112ce-5d9a-44e2-b020-13974b281135">