## Combat Mechanic
`WeaponComponent` manages the player's weapon. Player will have 2 weapon components at all time. WeaponComponent suppports 3 main weapon types: melee, range, and none (bare hand).

#### Key Methods:

- **`updateWeapon()`**: Updates the component with the specifications of the newly equipped weapon, either melee or ranged.
  - **`updateWeapon(RangedWeapon rangedWeapon)`**: Updates the component with the stats of the specified ranged weapon and recalculates the attack interval based on its fire rate.
    ```java
    public void updateWeapon(RangedWeapon rangedWeapon) {
        this.damage = rangedWeapon.getDamage();
        this.range = rangedWeapon.getRange();
        this.fireRate = rangedWeapon.getFireRate();
        this.ammo = rangedWeapon.getAmmo();
        this.maxAmmo = rangedWeapon.getMaxAmmo();
        this.reloadTime = rangedWeapon.getReloadTime();
        this.lastAttack = 0L;
        if (this.fireRate == 0) {
            this.attackInterval = 0L;
        } else {
            this.attackInterval = (1000L / this.fireRate);
        }
    }
    ```
  - **`updateWeapon(MeleeWeapon meleeWeapon)`**: Updates the component with the attributes of the specified melee weapon and recalculates the swing interval based on its swing rate.
    ```java
    public void updateWeapon(MeleeWeapon meleeWeapon) {
        this.swingDamage = meleeWeapon.getDamage();
        this.swingRange = meleeWeapon.getRange();
        this.swingRate = meleeWeapon.getFireRate();
        this.lastSwing = 0L;
        if (this.swingRate == 0) {
            this.swingInterval = 0L;
        } else {
            this.swingInterval = (1000L / this.swingRate);
        }
    }
    ```

- **`attack()`**: Executes a melee attack in the direction of character walking based on the swing interval. Also , it updates the last swing time and plays an attack sound.
   ```java
    public void attack() {
        Entity entity = this.getEntity();
        long currentTime = System.currentTimeMillis();
        if (entity != null) {
            if (currentTime - this.lastSwing <= this.swingInterval) {
                logger.info("Melee weapon not ready");
                return;
            }
            this.lastSwing = currentTime;
            ServiceLocator.getResourceService()
                    .getAsset("sounds/Impact4.ogg", Sound.class)
                    .play();
            logger.info("Melee weapon attack");
        } else {
            logger.info("No melee weapon");
        }
    }
   ```

- **`shoot(Vector2 direction)`**: Fires a ranged weapon in the specified direction, handles ammo and reloading, plays shooting and reloading sounds.
   ```java
   public void shoot(Vector2 direction) {
        Entity entity = this.getEntity();
        long currentTime = System.currentTimeMillis();
        if (entity != null) {
            if (currentTime - this.lastAttack <= this.attackInterval) {
                // Weapon not ready
                logger.info("Ranged weapon not ready");
                return;
            }
            if (this.getAmmo() == 0) {
                // Reloading
                this.setAmmo(-2);
                // Offset time so that the weapon must wait extra long for reload time
                currentTime += this.getReloadTime() * 1000L - this.attackInterval;
                ServiceLocator.getResourceService()
                        .getAsset("sounds/shotgun1_r.ogg", Sound.class)
                        .play();

                logger.info("Ranged weapon reloading");
                entity.getEvents().trigger("RELOAD");
            } else {
                // Shooting
                this.setAmmo(-1);
                // Spawn projectile
                ServiceLocator.getResourceService()
                        .getAsset("sounds/shotgun1_f.ogg", Sound.class)
                        .play();
                ProjectileFactory.createProjectile(this.bulletConfig, direction);
                logger.info("Ranged weapon shoot");
                entity.getEvents().trigger("RANGED_ATTACK");

            }
            // Reset lastAtttack time
            this.lastAttack = currentTime;
        } else {
            logger.info("No ranged weapon");
        }
    }
  ```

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
