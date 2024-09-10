# Overview

This manual testing plan details the process for verifying the functionality of item usage in the `KeyboardPlayerInputComponent`, `PlayerActions`, `KeyMapping` and `InventoryComponent` classes within a game. The tests will ensure that key bindings for item usage work correctly and that items are used and removed from the inventory as expected. This plan will include steps for both functional and edge-case testing.

## Testing Environment
- GUI 

### Testing Goals
1. **Verify Key Bindings**: Ensure that the correct key bindings trigger the usage of items.
2. **Verify Inventory Management**: Confirm that items are used and removed from the inventory correctly.
3. **Verify UI Updates**: Ensure that the UI reflects the correct state of the inventory and player actions.
4. **Test Edge Cases**: Handle scenarios where items are not available, inventory is null, or invalid inputs are provided.

### Test Scenarios

1. **Functional Tests**

   - **Scenario 1: Basic Item Usage**
     - **Objective**: Verify that pressing the correct key triggers the usage of an item.
     - **Steps**:
       1. Start the game and navigate to the main screen.
       2. Open the inventory UI.
       3. Collect MedKit and Ensure the inventory contains a MedKit by checking the count of MedKit displayed in the UI.
       4. Press 1 as it is the first item collected.
       5. Observe the UI to confirm the MedKit is removed from the inventory.
       6. Verify that any effects of using the MedKit (e.g., health restoration) are applied to the player.
     - **Expected Result**: The MedKit is removed from the inventory, and the player's health is updated.
   
  * Evidence: 
Before Key Press:
![image](https://github.com/user-attachments/assets/a2f9d427-87d8-4859-b20a-30b739f47237)
 
After Key Press:
![image](https://github.com/user-attachments/assets/ea2c18de-ec22-4ed3-b1a4-78b668b501af)


   - **Scenario 2: Multiple Items**
     - **Objective**: Ensure that using one item does not affect other items in the inventory.
     - **Steps**:
       1. Start the game and navigate to the main screen.
       2. Open the inventory UI.
       3. Pick up a MedKit and Bandage and ensure the inventory contains a MedKit by checking the count of MedKit displayed in the UI.
       4. Press 1
       5. Verify the MedKit is removed from the inventory but the Bandage remains.
       6. Ensure the Bandage is still usable if its key is pressed.
     - **Expected Result**: The MedKit is removed from the inventory, and the Bandage remains.

   - **Scenario 3: Non-Existent Item Usage**
     - **Objective**: Verify that trying to use an item not present in the inventory has no effect.
     - **Steps**:
       1. Start the game and navigate to the main screen.
       2. Ensure the inventory does not contain any inventory
       3. Press 1 (key press for MedKit)
       4. Observe the UI and player actions to confirm no changes occur.
     - **Expected Result**: No changes in the inventory or player state.

2. **Edge Case Tests**

   - **Scenario 4: Invalid Key Binding**
     - **Objective**: Ensure the system handles invalid key presses properly.
     - **Steps**:
       1. Start the game and navigate to the main screen.
       2. Press a key not bound to any action .
       3. Observe the UI and player actions.
     - **Expected Result**: The system ignores the invalid key press without any impact on the inventory or player actions.

   - **Scenario 6: Item Use After Player Death**
     - **Objective**: Verify that no items can be used if the player is dead.
     - **Steps**:
       1. Start the game and navigate to the main screen.
       2. Set the player's `CombatStatsComponent` to indicate the player is dead.
       3. Press 1
       4. Observe the UI and player actions to confirm no items are used.
     - **Expected Result**: No items are used or removed from the inventory when the player is dead.

This plan provides a comprehensive approach to manually testing the item usage functionality, covering both normal and edge cases to ensure robustness and reliability. Adjustments may be necessary based on your specific game's implementation and requirements.