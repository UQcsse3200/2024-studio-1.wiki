## Combat Mechanic
`WeaponComponent` manages the player's weapon. Player will have 2 weapon components at all time. WeaponComponent suppports 3 main weapon types: melee, range, and none (bare hand).

#### Key Methods:
<ul>
<li> <code>updateWeapon(RangedWeapon rangedWeapon)</code>| <code> updateWeapon(MeleeWeapon meleeWeapon)</code> |<code>updateWeapon()</code>: Update this component with corresponding specification of the new weapon or drop weapon. 
<ul>
<li>
</li>
</ul></li>
<li> `attack()`: activate melee weapon in the walk direction of character.</li>
<li> `shoot(Vector2 direction)`: activate ranged weapon, spawn projectile in the `direction`.</li>
</ul>
## Pickup and drop mechanic
`RangedWeapon` | `MeleeWeapon` implement `Collectable` interface, handle updating the WeaponComponent.

**Key Method:**
- `pickup(Inventory inventory)`: Update the inventory of the character pick up this weapon.
- `drop(Inventory inventory)`: remove the weapon from the inventory and switch to default weapon (bare hands).

`ConcreteRangedWeapon` | `ConcreteMeleeWeapon` extends `RangedWeapon` and `MeleeWeapon` respectively. Used to store specific weapon properties (fire rate, ammo, etc).

**Key Method:**
- `ConcreteRangedWeapon(String specification)`: construct a ranged weapon from a specification string.
- `ConcreteMeleeWeapon(String specification)`: construct a melee weapon from a specification string.

## Spawn mechanic
`WeaponFactory` create weapon as collectables or entities on the map.

**Key Methods:**
- `Collectible create(Collectible.Type type, String specification)`: create weapon with of type `type` using `specification`.
- `Entity createKnifeEntity()`: create concrete knife entity.

## UML Diagram

![UML Diagram](https://github.com/user-attachments/assets/981b6b05-0659-43a9-8705-64b6e16bd283)
