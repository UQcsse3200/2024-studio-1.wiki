# Structure of associated item classes and how they work together

## DeployableItemFactory Class
* The DeployableItemFactory is responsible for creating instances of deployable entities. It contains methods like `createBearTrap()`, `createTargetDummy()`, and `createRingFire()`, each of which sets up the components necessary for the specific item.
* Entity Creation: Each method in this class returns an Entity, which is the core object representing in-game items and characters. The Entity is composed of different components that define its behavior and appearance.

## CollectibleFactory Class
When a new collectible entity needs to be created, the CollectibleFactory is called with a specification. Depending on the type (item, buff, melee, or ranged) it will call either the ItemFactory or WeaponFactory to create the appropriate CollectibleItem. Once a 'Collectible' is created, CollectibleFactory can be used to compose an 'Entity' with the 'Collectible' previously created. 

## ItemFactory Class
Creates 'Collectible' items that are either a 'UsableItem' or a 'BuffItem'. A usable item is an item that can be stored in the inventory and used for later purposes whereas a buff item is an item that provides an immediate effect to the player upon pickup. 

## Collectible Interface
An interface implemented by various items that can be picked up and used in the game.

## UsableItem Class
Implements the 'Collectible' interface and represents items that can be stored in the players inventory (e.g., 'MedKit', 'Bandage', 'ShieldPotion','BearTrap').

## BuffItem Class
Implementes the 'Collectible' interface and represents items that apply effects to the player immediately upon pickup (e.g., EnergyDrink, Syringe, Heart, DivinePotion)

## Medkit, Bandage, ShieldPotion Classes
All of these classes extend the 'UsableItem' class and each of these classes apply specific effects to the player.

## EnergyDrink, Syringe, Heart, DivinePotion Class
This class extends the 'BuffItem' class and gives the player a specific buff.

# UML diagram
![UsableItem](https://github.com/user-attachments/assets/280c6dde-addc-43cc-a611-1c56ed515ff5)


# Sequence diagram 
The sequence diagram are created using [https://plantuml.com/](https://plantuml.com/)

## Medkit
 
![Screenshot 2024-10-02 123625](https://github.com/user-attachments/assets/e95939b3-d796-4a94-ad51-c4a593180817)

## Bandage
 
![Screenshot 2024-10-02 123803](https://github.com/user-attachments/assets/1ea62363-6831-4a56-bd25-3b71a06b7bf6)

## Syringe

![Screenshot 2024-10-02 124021](https://github.com/user-attachments/assets/06318ff8-19c0-464d-b1a4-04dd9908ddd2)

## Heart

![Screenshot 2024-10-02 124201](https://github.com/user-attachments/assets/5bff9958-02d2-49b9-8585-5661d8873c1a)

## Divine Potion

![Screenshot 2024-10-02 124327](https://github.com/user-attachments/assets/d8e880fb-5308-4d5a-b474-988d262b0ca5)

## Bear Trap

![Screenshot 2024-10-02 124517](https://github.com/user-attachments/assets/e9027dca-7c27-46ad-9450-be2c999a3be6)


## Damage Buff (`effect()` method)

![Sequence diagram](https://github.com/user-attachments/assets/f9f4873d-025f-4fdd-9238-69592cb848f8)

## Energy Drink (`effect()` method)

![Energy sequence](https://github.com/user-attachments/assets/d55e3734-889c-412b-aa3a-7254cd492a5b)

## Shield Potion('apply()' method)

![image](https://github.com/user-attachments/assets/d5551e27-e265-45a2-978d-e49d649d0334)

## Reroll ('apply()' method)

<img width="383" alt="Screenshot 2024-10-16 at 11 03 23 am" src="https://github.com/user-attachments/assets/9e3916d6-e0bf-4b86-ab37-8f806a76ba7f">

## Werewolf Fang ('effect()' method)

<img width="529" alt="Screenshot 2024-10-16 at 11 04 47 am" src="https://github.com/user-attachments/assets/9109b765-ef67-406b-bcd9-6eb0b769b7c1">
