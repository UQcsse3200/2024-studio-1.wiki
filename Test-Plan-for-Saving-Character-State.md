# Objective
The purpose of this test plans to valid the functionality of saving character into a json file, specifically `PlayerConfigGenerator` class within the game as this class converts player's components into a writeable file.

# Test Environment
* **FrameWork**: JUnit4
* **Extensions**: `GameExtension` for handling libGDX components
* **Objects Used**:
`Entity` class representing the player, `InventoryComponent` and `CombatStatsComponent` representing the player's inventory and combat stats. `PlayerConfigGenerator` class under test.

# SetUp() Method

The `setUp()` method initializes key components before each test case, ensuring a consistent and clean test environment. 

- **Player Entity (`player`)**: A new `Entity` instance is created, representing the player.
- **InventoryComponent (`inventoryComponent`)**: Manages the player's inventory, crucial for testing item and weapon saving.
- **CombatStatsComponent (`statsComponent`)**: Stores the player's health and attack stats, initialized with default values.


# Test Cases
## 1. **Test Case 1: Initialization with Default Player Attributes**
   - **Objective:** Validate that the `PlayerConfigGenerator` correctly saves the player's state.
   - **Setup:** 
     - A player entity is created with an `InventoryComponent` and `CombatStatsComponent` (health = 100, attack = 30).
   - **Expected Outcome:** 
     - baseAttack is 30.
     - health is 100.
     - The items array is empty.


## 2. **Test Case 2: Customized Combat Stats**
   - **Objective:** Ensure that the `PlayerConfigGenerator` correctly saves custom combat stats.
   - **Setup:** 
     - Player's combat stats are customized (health = 50, attack = 20).
   - **Expected Outcome:** 
     - baseAttack is 20.
     - health is 50.


## 3. **Test Case 3: Melee Weapon Equipped**
   - **Objective:** Verify that the `PlayerConfigGenerator` correctly saves the equipped melee weapon.
   - **Setup:** 
     - A melee weaponis equipped.
     - the specification of melee weapon is customised as it has not been implemented by weapons team yet.
   - **Expected Outcome:** 
     - The melee attribute in `PlayerConfig` is set to "melee:".


## 4. **Test Case 4: Ranged Weapon Equipped**
   - **Objective:** Validate that the `PlayerConfigGenerator` correctly saves the equipped ranged weapon.
   - **Setup:** 
     - A ranged weapon is equipped.
     - the specification of melee weapon is customised as it has not been implemented by weapons team yet.
   - **Expected Outcome:** 
     - The ranged attribute in `PlayerConfig` is set to "ranged:".


## 5. **Test Case 5: No Weapons Equipped**
   - **Objective:** Ensure that `PlayerConfigGenerator` correctly handles cases where no weapons are equipped.
   - **Setup:** 
     - No weapons are equipped.
   - **Expected Outcome:** 
     - Both ranged and melee attributes in `PlayerConfig` are empty strings.


## 6. **Test Case 6: Single Item in Inventory**
   - **Objective:** Confirm that the `PlayerConfigGenerator` correctly saves a single item in the player's inventory.
   - **Setup:** 
     - A single item (Health Potion) is added to the inventory.
   - **Expected Outcome:** 
     - items array contains one string element: "Health Potion".


## 7. **Test Case 7: Multiple Items in Inventory**
   - **Objective:** Validate that the `PlayerConfigGenerator` correctly saves multiple items in the player's inventory.
   - **Setup:** 
     - Multiple items (Energy bar, Food) are added to the inventory.
   - **Expected Outcome:** 
     - items array contains two elements: ["Energy bar", "Food"].

# Execution
Tests were be executed using the JUnit framework within the development environment, ensuring that each test case passes independently, confirming the integrity and correctness of the `PlayerConfigGenerator` class.

# Conclusion
This test plan provides comprehensive coverage of the `PlayerConfigGenerator` functionality, ensuring that player states are correctly captured and saved across different scenario
