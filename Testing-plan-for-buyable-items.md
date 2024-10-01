The purpose of this plan is to test the basic functionality of all four items, through testing of the their 'get()' methods extending from the `UsableItem` and `BufItem` classes, as well as testing methods that 'apply to' or 'affect' the player. Such methods are unique to each item. 

# Test Environment
* **Framework:** JUnit 4


# Test Cases - Testing 'get()' methods of all items
### 1. Retrieving name of the item
* **Purpose:** To verify that the name of the specific item is correctly returned
* **Test methods**: `testGetName()` and `getNameTest()`
* **Expected outcome**: The name retrieved using the `getName()` method should correctly return the name of the item