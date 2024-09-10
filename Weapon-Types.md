## Weapon Categories
There are many weapons that are used in the game, that has their own categories and specific implementations. These weapons are categorized into Melee and Ranged types, with various specific weapons derived from these categories.
- `WeaponComponent`: The base class for all weapon components in the game. It provides common functionality for managing weapons.
  - `MeleeWeapon`: It inherits from `WeaponComponent` and represents melee weapons that are used in close combat.
  - `RangedWeapon`: It inherits from `WeaponComponent` and represents ranged weapons that are used to attack from a distance.

## Weapon Types

### 1) Knife
**Category**: MeleeWeapon

**Description**: The Knife is a melee weapon designed for quick and precise attacks. It is effective in close combat and provides a fast attack rate with high damage output.

**Constructor(Attributes)**:

   ```java
     public Knife(){
        this.setDamage(100);
        this.setRange(0);
        this.setFireRate(10);
     }
   ```

**Key Methods:**
- `pickup(Inventory inventory)`: Adds the knife to the inventory and equips it as the current weapon.
- `pickup(Inventory inventory, Entity itemEntity)`: Adds the knife to the inventory and updates the WeaponComponent of the specified entity with the - equipped weapon.
- `getMeleeSpecification()`: Returns "knife" as the melee weapon's specification.
- `drop(Inventory inventory)`: Removes the knife from the inventory and switches back to the default weapon.
- `getName()`: Returns "knife" as the name of the weapon.
- `getIcon()`: Loads and returns the texture for the knife from the specified file path ("images/Weapons/knife.png").

### 2) Shotgun
**Category**: RangedWeapon

**Description**: The Shotgun is a powerful ranged weapon known for its high damage output and spread pattern. It is effective at close to medium range and is ideal for dealing with multiple enemies at once.

**Constructor(Attributes)**:

   ```java
     public Shotgun() {
        int damage = 30;
        int range = 5;
        int fireRate = 5;
        int ammo = 20;
        int maxAmmo = 20;
        int reloadTime = 3;
        setDamage(damage);
        setRange(range);
        setFireRate(fireRate);
        setAmmo(ammo);
        setMaxAmmo(maxAmmo);
        setReloadTime(reloadTime);
    }
   ```

**Key Methods:**
- `shoot(Vector2 direction)`: Fires the shotgun in the specified direction and decreases the ammo count; displays a message if out of ammo.
- `getName()`: Returns "shotgun" as the name of the weapon.
- `getIcon()`: Loads and returns the texture for the shotgun from "images/Weapons/Shotgun.png".
- `pickup(Inventory inventory)`: Adds the shotgun to the inventory and equips it as the current weapon.
- `pickup(Inventory inventory, Entity itemEntity)`: Adds the shotgun to the inventory and updates the WeaponComponent of the specified entity.
- `drop(Inventory inventory)`: Removes the shotgun from the inventory and reverts to the default weapon.
- `getRangedSpecification()`: Returns "shotgun" as the specification for this ranged weapon.

### 3) ConcreteMeleeWeapon
**Category**: MeleeWeapon

**Description**: The `ConcreteMeleeWeapon` class is a customizable melee weapon in the game. It is created from a specification string that defines its name, texture, damage, range, and fire rate.

**Constructor(Attributes)**:

   ```java
        public ConcreteMeleeWeapon(String specification) {
        Texture texture1;
        this.specification = specification;
        try {
            List<String> parts = Arrays.stream(specification.split(",")).toList();
            System.out.println(parts);
            this.name = parts.get(0);
            texture1 = new Texture(parts.get(1));
            this.texture = texture1;
            this.damage = Integer.parseInt(parts.get(2));
            this.range = Integer.parseInt(parts.get(3));
            this.fireRate = Integer.parseInt(parts.get(4));
        } catch (Exception e) {
            // defaulting to knife
            throw new IllegalArgumentException("Invalid weapon specification: " + e);
            //texture1 = new Texture("knife.png");
        }
    }
   ```

**Key Methods:**
- `ConcreteMeleeWeapon(String specification)`: Constructs a melee weapon using the provided specification, which includes the weapon's name, texture, damage, range, and fire rate.
- `pickup(Inventory inventory)`: Adds the melee weapon to the inventory and equips it as the current weapon.
- `pickup(Inventory inventory, Entity itemEntity)`: Adds the melee weapon to the inventory and updates the WeaponComponent of the specified entity.
- `drop(Inventory inventory)`: Removes the melee weapon from the inventory and reverts to the default weapon.
- `getMeleeSpecification()`: Returns the specification string for the melee weapon.
- `getName()`: Returns the weapon's name, which is set as "knife" by default.
- `getIcon()`: Returns the texture for the weapon using the specified texture file, in this case "pickaxe.png".

### 4) ConcreteRangedWeapon
**Category**: RangedWeapon

**Description**: The `ConcreteRangedWeapon` class is a customizable ranged weapon in the game. It is created from a specification string that defines its name, texture, damage, range, fire rate, ammo, maxammo and reload time.
**Constructor(Attributes)**:

   ```java
     public ConcreteRangedWeapon(String specification) {
        Texture texture1;
        this.specification = specification;
        try {
            List<String> parts = Arrays.stream(specification.split(",")).toList();
            System.out.println(parts);          
            this.name = parts.get(0);
            texture1 = new Texture(parts.get(1));
            this.texture = texture1;
            this.damage = Integer.parseInt(parts.get(2));
            this.range = Integer.parseInt(parts.get(3));
            this.fireRate = Integer.parseInt(parts.get(4));
            this.ammo = Integer.parseInt(parts.get(5));
            this.maxAmmo = Integer.parseInt(parts.get(6));
            this.reloadTime = Integer.parseInt(parts.get(7));
        } catch (Exception e) {
            // defaulting to shotgun
            throw new IllegalArgumentException("Invalid weapon spec: " + e);
            //texture1 = new Texture("images/Shotgun.png");
        }
   ```

**Key Methods:**
- `getName()`: Returns the name of the ranged weapon.
- `getIcon()`: Returns the texture for the weapon's icon.
- `getRangedSpecification()`: Returns the specification string used to create the weapon.
- `shoot(Vector2 direction)`: Defines the shooting behavior of the weapon (currently does nothing).
- `pickup(Inventory inventory)`: Adds the weapon to the player's inventory without an associated entity and logs the event.
- `pickup(Inventory inventory, Entity itemEntity)`: Adds the weapon to the player's inventory with an associated entity and logs the event.

