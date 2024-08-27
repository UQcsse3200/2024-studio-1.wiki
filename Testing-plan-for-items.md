The purpose of this plan is to test the basic functionality of all four items, through testing of the their 'get()' methods extending from the `UsableItem` and `BufItem` classes, as well as testing methods that 'apply to' or 'affect' the player. Such methods are unique to each item. 

# Test Environment
* **Framework:** JUnit 4
* **Objects Used:**  

# Test Cases - Testing 'get()' methods of all items
### 1. Retrieving name of the item
* **Purpose:** To verify that the name of the specific item is correctly returned
* **Test methods**: `testGetName()` and `getNameTest()`
* **Expected outcome**: The name retrieved using the `getName()` method should correctly return the name of the item


### 2. Retrieving the specific specification of the item
* **Purpose:** To verify that the specific specification of the item is correctly returned
* **Test methods**: `testGetItemSpecification()` and `getItemSpecificatonTest()`
* **Expected outcome**: The string retrieved using the `getItemSpecification()` and `getBuffSpecification()`method should correctly return the specification associated with item (but not the full specification, which has a ":")


### 3. Retrieving the full specification of the item
* **Purpose:** To verify that the full specification of the item is correctly returned
* **Test methods**: `testGetSpecification()` and `getSpecificationTest()`
* **Expected outcome**: The string retrieved using the `getSpecification()` method should correctly return the full specification associated with item. For example, "item:bandage"


### 4. Retrieving the type of the buff item
* **Purpose:** To verify that the type of the buff item is correctly returned
* **Test methods**: `getTypeTest()` in EnergyDrinkTest
* **Expected outcome**: The Type returned by this method should be the Type.BUFF_ITEM

# Test Cases - Testing methods that 'apply to' or 'affect' the player




`
