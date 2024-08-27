The purpose of this plan is to test the basic functionality of all four items, through testing of the their 'get()' methods extending from the `Collectible` class. This includes getting the specification and name. 

# Test Environment
* **Framework:** JUnit 4
* **Objects Used:**  

1. lsdkjfsj





## 1. Writing basic JUnit tests to test all 'get()' methods of usable items (classes that extend from the `UsableItem` class) and of buff items (classes that extend from the `BuffItem` class)
All items classes will be tested. Methods such as `getType()`, `getSpecification()`, `getName()`, `getIcon(), `getItemSpecification()`, `getBuffSpecification()` will be tested, to ensure that they return the correct value

## 2. Testing that all items can appear on level
Create testing methods in ForestGameArea that create a new bandage, medkit, energy drink and shield potion entity on the map. (Refer to `spawnBandage()`, `spawnCollectibleTest()`, `spawnMedKit()` and `spawnShieldPotion()` methods). This step also tests that `create` methods in the `CollectibleFactory` and `ItemFactory` create the correct entity associated with the specification provided. 

## 3. Testing interaction with item entities
Upon collision with another item entity, print "It works!" to terminal.

## 4. Testing effect on player upon interaction
Usually, the pickup method for any usable items would simply add the item to the inventory, whilst the pickup method for any buff items would immediately apply an effect. However, for testing purposes, the pickup method for any usable item will immediately call the 'apply' method of that class. Use testing methods from 2. to observe effects on player.



`
