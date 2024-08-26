# Objective
This plan aims to ensure the robust functionality of the Character Loading System, which is responsible for accurately loading and initializing a player entity with the saved state from a JSON file. This includes validating that the player's health, items, and equipped weapons are correctly loaded and applied to the entity.

# Current Issues:
Conducting a real JUnit test at this stage is highly complex due to the need to mock numerous inputs. Additionally, since the items and weapons are not fully implemented, the current tests may not provide convincing results. Therefore, adjustments will likely be necessary in Sprint 2 to address these challenges.

# Test Environment
**Framework:** JUnit 4

**Extensions:** GameExtension for handling libGDX components

**Objects Used:**
* PlayerFactory class for creating the player entity.
* PlayerConfig class for storing the player’s saved state.
* FileLoader utility for reading the JSON file.
* Entity class representing the player.

# Test Cases
## Test Case 1: Load Player Health

**Objective:** Verify that the player's health is correctly loaded and applied to the player entity.

**Setup:** 

* Create a JSON file with a PlayerConfig that includes a specific health value.
* Use the FileLoader to read this config and initialize a player entity via PlayerFactory.

**Execution:** Check the CombatStatsComponent of the player entity to ensure it reflects the correct health value.

**Expected Outcome:** The health in the CombatStatsComponent should match the value stored in the JSON file.

## Test Case 2: Load Player Inventory Items

**Objective:** Ensure that all items in the saved state are correctly loaded into the player’s inventory.

**Setup:**

* Create a JSON file with a PlayerConfig that includes an array of items (e.g., "Health Potion", "Energy Drink").
* Use PlayerFactory to create a player entity from this config.

**Execution:** Retrieve the items from the InventoryComponent of the player entity.

**Expected Outcome:** The items retrieved from the InventoryComponent should match the items listed in the JSON file.

## Test Case 3: Load Equipped Melee Weapon

**Objective:** Verify that the equipped melee weapon is correctly loaded and assigned to the player entity.

**Setup:**

* Create a JSON file with a PlayerConfig that specifies a melee weapon (e.g., "Knife").
* Initialize the player entity using PlayerFactory.

**Execution:** Check the InventoryComponent to verify the melee weapon is correctly set as equipped.

**Expected Outcome:** The melee weapon in the InventoryComponent should match the melee weapon specified in the JSON file.

## Test Case 4: Load Equipped Ranged Weapon

**Objective:** Ensure that the equipped ranged weapon is correctly loaded and assigned to the player entity.

**Setup:**

* Create a JSON file with a PlayerConfig that specifies a ranged weapon (e.g., "Shotgun").

* Initialize the player entity using PlayerFactory.

**Execution:** Check the InventoryComponent to verify the ranged weapon is correctly set as equipped.

**Expected Outcome:** The ranged weapon in the InventoryComponent should match the ranged weapon specified in the JSON file.