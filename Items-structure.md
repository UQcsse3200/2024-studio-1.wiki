# Structure of associated item classes and how they work together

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


# Sequence diagram (Key methods - Health items)
Medkit (`apply()`method)

![MedKit_apply](https://github.com/user-attachments/assets/a06bcc80-b57d-427b-af67-32b045daf266)

Bandage (`apply()`method)

![Bandage_apply](https://github.com/user-attachments/assets/6beed4c4-ac50-45ed-b987-397255dec7f9)

Syringe (`effect()`method)

![Syringe_effect](https://github.com/user-attachments/assets/4173edb2-28a1-4253-8b74-e0ef62108aa6)

Damage Buff (`effect()` method)

![Sequence diagram](https://github.com/user-attachments/assets/f9f4873d-025f-4fdd-9238-69592cb848f8)

Energy Drink (`effect()` method)

![Energy sequence](https://github.com/user-attachments/assets/d55e3734-889c-412b-aa3a-7254cd492a5b)

Shield Potion('apply()' method)

![image](https://github.com/user-attachments/assets/d5551e27-e265-45a2-978d-e49d649d0334)
