## Combat Mechanic
`WeaponComponent` manages the player's weapon. Player will have 2 weapon components at all time. WeaponComponent suppports 3 main weapon types: melee, range, and none (bare hand).

#### Key Methods:

- **`updateWeapon()`**: Updates the component with the specifications of the newly equipped weapon, either melee or ranged.
  
  - **`updateWeapon(RangedWeapon rangedWeapon)`**: Updates the component with the stats of the specified ranged weapon and recalculates the attack interval based on its fire rate.
  

  - **`updateWeapon(MeleeWeapon meleeWeapon)`**: Updates the component with the attributes of the specified melee weapon and recalculates the swing interval based on its swing rate.
  

- **`meleeAttack()`**: Executes a melee attack in the direction of character walking based on the swing interval. Also , it updates the last swing time and plays an attack sound.
  

- **`shoot(Vector2 direction)`**: Fires a ranged weapon in the specified direction, handles ammo and reloading, plays shooting and reloading sounds.


## Pickup and drop mechanic
Both `RangedWeapon` and `MeleeWeapon` implement the `Collectible` interface and are responsible for managing weapon pickup and drop in the inventory system.

**Key Method:**
- `pickup(Inventory inventory)`: Add this weapon to the inventory and update the `WeaponComponent` of the entity with the newly equipped weapon.
 
- `drop(Inventory inventory)`: Removes this weapon from the specified inventory and switches the `WeaponComponent` of the entity to a default weapon (bare hands).
  
## Spawn mechanic
`WeaponFactory` create weapon as collectables or entities on the map.

**Key Methods:**
- `Collectible create(Collectible.Type type, String specification)`: create weapon with of type `type` using `specification`.

## UML Diagram
![Full Diagram for Weapon](https://github.com/user-attachments/assets/df8449bc-367c-4488-8b38-4a930f87f608)

This including Weapon Factory which create melee and range weapons based on the name specified in the config file and the pre-set weapon data.

Each Weapon entity include 3 main components: 
- WeaponAnimationController for controlling animation.
- PositionTracker for tracking the position of the player (entity) and move along with it.
- FiringController for controlling different attack type and deal damage.

