The following manual testing plan ensures that the `PlayerInventoryDisplay` class works as expected on the UI and handles different scenarios, including edge cases. The goal is to verify that the inventory system reflects real-time changes when items are picked up and used, ensuring accurate display of quantities and UI updates. Since UI Components are not testable, manual testing in with the following plan was conducting. This document provides evidence of correct functionality

---

# **Objective**
Test the functionality of the `PlayerInventoryDisplay` class, focusing on the following:
- Correct display of items and their quantities in the inventory.
- Real-time updates when items are picked up or used.
- Appropriate handling of edge cases (e.g., no items, using the last item).
- Display consistency across different screen resolutions and game stages.

---

## Functionality Tests

**1. Initial Setup**

**Purpose:** Ensure that the `PlayerInventoryDisplay` component is correctly initialized when the game starts.
**Test Steps:**
1. Launch the game.
2. Start a new game session.
3. Verify that the inventory display appears on the bottom left corner of the screen with the heading "Collected:" and then underneath images and name of the item with zero count.

_Successful upon testing_
**Expected Results:**
- The inventory display is visible on the bottom left.
- The heading "Collected:" is shown, with all items with zero count.
_Successful when tested_
Evidence: 
![image](https://github.com/user-attachments/assets/de806c16-107b-418a-881e-70bbe38d0b00)


--------------------------
**2. Item Pickup Updates**

**Purpose:** Test that the inventory display updates when the player picks up items and shows the correct item count.
**Test Steps:**
1. Have the player pick up all the usable items randomly spawned on the item
2. Observe that the count increments but their position remains the same:
3. observe that Only usable items are displayed not buff items

_Successful upon testing_
#### **Expected Results:**
- all the Usable items that were once on screen are displayed with their count in the list
_Successful when tested_
Evidence: 
Items on the map

![image](https://github.com/user-attachments/assets/63072fc0-fc9a-4381-9fdc-2dfcad6f5e09)

After Picking up usable items (as expected)

![image](https://github.com/user-attachments/assets/79b2f7b9-6e51-408e-b418-1c75a2033ab8)

---

**3. Item Usage Updates**

**Purpose:** Verify that the inventory display updates correctly when items are used, reducing the item count on the display.
**Test Steps:**
1. Collect 2 MedKits
1. Use 1 Medkit from the player's inventory.
2. Observe the inventory display after the item is used.

**Expected Results:**
- After using 1 Medkit, the inventory displays "Medkit x1".
- After using the last MedKit, the inventory displays "Medkit x0".
- The item counts decrease immediately after each item is used, reflecting accurate quantities.

_successful when tested_
Evidence:
after collecting two medkits:

![image](https://github.com/user-attachments/assets/1a194bad-53ae-42f3-a242-f4b6a7d4e1ae)

after using 1 medkit, there is still one remaining:

![image](https://github.com/user-attachments/assets/0ec09d66-ce7d-4579-8831-9952b9beafc1)

after using all the medkits:

![image](https://github.com/user-attachments/assets/3aaeb507-9c4c-4fde-b1bf-266b4d505b97)

---
**4. Edge Case: Item Count Reaches Zero**

**Purpose:** Test that the inventory display handles the case where the item count reaches zero correctly and does not hide the item.

**Test Steps:**
1. Use all remaining items in the inventory (e.g., Medkits, Shield Potions, Bandages) until their quantities reach zero.
2. Observe the inventory display when the item count reaches zero.

 **Expected Results:**
- The items remain visible in the inventory display, but their count shows as "x0" instead of disappearing.
- The count updates correctly when the player uses the last item.

_Successful upon testing_
Evidence:
after collecting different items:

![image](https://github.com/user-attachments/assets/501e1fe8-e270-4787-b61a-388cf7565e4c)

after using all the items: 

![image](https://github.com/user-attachments/assets/7bddc4ac-6c80-4160-8e7a-d19406b606b5)

---

**5. Edge Case: Picking Up Additional Items After Zero Count**

**Purpose:** Verify that the inventory display updates correctly when the player picks up additional items of the same type after the count has reached zero.

**Test Steps:**
1. Pick up an additional Medkit after the inventory displays "Medkit x0".
2. Observe the inventory display.

**Expected Results:**
- After picking up a Medkit, the inventory updates from "Medkit x0" to "Medkit x1".
- The count updates correctly after additional items are picked up, even after reaching zero.

_Successful upon testing_
Evidence:
after collecting different items:

![image](https://github.com/user-attachments/assets/501e1fe8-e270-4787-b61a-388cf7565e4c)


after using all the items: 

![image](https://github.com/user-attachments/assets/7bddc4ac-6c80-4160-8e7a-d19406b606b5)

Now collecting more items:

![image](https://github.com/user-attachments/assets/0c3779d5-9c17-4f36-a17e-8c88ab9eedf6)

---

### **7. UI Consistency Across Resolutions**

**Purpose:** Ensure that the inventory display maintains its layout and functionality across different screen resolutions.

**Tst Steps:**
1. Test the game in different screen resolutions i.e 1280x720, 1920x1080).
2. Observe the inventory display's placement, alignment, and functionality in each resolution.

**Expected Results:**
- The inventory display remains at the bottom left of the screen and scales appropriately.
- Items and text are clearly visible and aligned correctly.
- The functionality (item pickups and usage) works consistently across all resolutions.

_Successful upon testing_
Evidence: 
The UI demonstrated consistency across different resolutions as follow:

![image](https://github.com/user-attachments/assets/5245597a-791c-46ab-97bf-62ac875d4ff2)

---

**9. Performance Testing**
**Purpose:** Test the performance of the inventory display when many items are picked up and used during extended gameplay.

**Test Steps:**
1. Play the game for an extended period and pick up and use a variety of items.
2. Monitor the performance of the UI and ensure that there are no delays or stutters when updating the inventory display.

**Expected Results:**
- The inventory display updates smoothly and without delay, even after extended gameplay and numerous item pickups and usages.
- No performance degradation or UI glitches occur.

_Successful upon testing_
Evidence:
The game was left on for an hour and then tried to pick up inventory:
Attempted to collect items:

![image](https://github.com/user-attachments/assets/501e1fe8-e270-4787-b61a-388cf7565e4c)

after using all the items: 

![image](https://github.com/user-attachments/assets/7bddc4ac-6c80-4160-8e7a-d19406b606b5)

---

# **Conclusion**
This manual testing plan covers essential functional and edge case scenarios for the `PlayerInventoryDisplay` class. It ensures that the real-time display of items on the GUI behaves as expected, providing a smooth and accurate representation of the player’s inventory during gameplay.