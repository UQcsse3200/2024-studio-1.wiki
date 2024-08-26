The purpose of this plan is to test the basic functionality of Inventory System through testing of the inventory component class. This includes picking up inventory, retrieving them, and resetting the inventory as required.

# Test Environment
* **Framework**: JUnit 4
* **Extensions**: `GameExtension` for handling libGDX components
* **Objects Used**:
  - `Entity` class representing the player.
  - `InventoryComponent` class under test.

# Test Cases

## 1. **Test Case 1: Pickup Melee Weapon**
   - **Objective:** Verify that a melee weapon can be picked up and retrieved correctly.
   - **Setup:**
     - A player entity is created with an `InventoryComponent`.
     - A `MeleeWeapon` instance is created with specific attributes.
     - The melee weapon is picked up using the pickup() method of `InventoryComponent`.
   - **Expected Outcome:**
     - The `InventoryComponent` should contain the melee weapon after pickup.
     - The weapon retrieved from the inventory should match the one added.

## 2. **Test Case 2: Reset Melee Weapon**
   - **Objective:** Ensure that the melee weapon can be reset correctly in the inventory.
   - **Setup:**
     - A player entity with an `InventoryComponent` and a picked-up melee weapon.
     - Call `resetMelee()` on `InventoryComponent` to remove the melee weapon.
   - **Expected Outcome:**
     - The inventory should be empty for melee weapons after the reset.


# Conclusion
This test plan provides comprehensive coverage of the `InventoryComponent` functionality, ensuring that the class correctly handles picking up, retrieving, and resetting melee weapons.
