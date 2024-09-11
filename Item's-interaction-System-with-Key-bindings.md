# Objective

Implement a system that allows the player to interact with items in the inventory using key bindings. The system enables players to use specific items from their inventory by pressing designated keys (e.g., '1' for the first item, '2' for the second item). The inventory's UI updates in real-time to reflect the count of each item, ensuring players can see the effects of item usage and the availability of items even when their count is zero. An item is usable as long as the count is more than zero, otherwise the keypress is disabled

# Code Structure

The implementation involves several key components and classes that work together to achieve the desired functionality. Below is a detailed breakdown of each component and its role in the system.

### 1. KeyboardPlayerInputComponent

This class handles player input from the keyboard and triggers corresponding actions based on key presses. 

- **Constructor**
  - `KeyboardPlayerInputComponent(KeyMapping keyMapping)`: Initializes the component with a given key mapping.
  - `KeyboardPlayerInputComponent()`: Initializes with default key bindings.

- **Methods**
  - `useItem(Integer num)`: Triggers the use of the item based on the number (e.g., `use1`, `use2`).
  - `getDownActions()`, `getUpActions()`: Define the actions associated with key presses and releases.

### 2. KeyMapping

This class defines the mapping of keyboard keys to player actions. 

- **Fields**
  - `keyMap`: A map of key codes to actions.

- **Constructor**
  - `KeyMapping(Map<Integer, KeyBinding> keyMap)`: Initializes with a custom key map.
  - `KeyMapping()`: Initializes with a default key map.

### 3. PlayerActions

This class manages player actions such as walking, attacking, and using items.

- **Methods**
  - `use(UsableItem item)`: If that item exists in the inventory, applies the effects of an item and delete it from inventory after use.

### 4. InventoryComponent

This class manages the player's inventory, including item pickup and dropping.

- **Fields**
  - `inventory`: The underlying inventory model that contains user's inventory .

- **Methods**
  - `pickup(Collectible item)`: Adds an item to the inventory so that the count can be incemented for it to be usable.
  - `drop(Collectible item)`: Removes an item from the inventory and decrements t.

# Usage
### Key Bindings

- **Default Bindings**

  - `1`: Use the first item in the inventory
  - `2`: Use the second item in the inventory
  - `3`: Use the third item in the inventory

# Example Scenario
1. **Item Pickup**
   - The player picks up a MedKit. The count of MedKit is updated in the UI and the player's inventory.

2. **Using an Item**
   - The player presses '1' to use the MedKit. The `useItem(1)` method is triggered, which calls the `apply()` method of the MedKit to apply its effects and updates the inventory count in the UI.

3. **Inventory Update**
   - If the MedKit was the last one, its count is updated to zero in the UI and the key press is disabled, disabling users from using the item if it doesn't exists

# Example Usage
**In order to add more items:**

1. Create a KeyBinding enum:
```java
    KeyMapping.KeyBinding Press_1;
    setKeyBinding(Input.Keys.NUM_1, Press_1);
```
2. Map it to an action:
```Java
private Map<KeyMapping.KeyBinding, Action> getUpActions(){
actionMap.put(PRESS_1,  (i) -> useItem(1));
```
# Example 
When `2` is pressed on keyboard, shield is activated and is displayed on UI: 
![image](https://github.com/user-attachments/assets/8036010e-6955-4f5e-924c-0a7bde654430)

# UML Diagram:
![PlayerActions](https://github.com/user-attachments/assets/81e55ea4-c347-4e1e-a1d7-afa8c9818631)

# Sequence Diagram:
<img width="437" alt="image" src="https://github.com/user-attachments/assets/72335ad1-e195-4f79-86fd-094aa05b94e4">

