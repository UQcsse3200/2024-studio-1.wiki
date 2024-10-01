The purpose of this plan is to test the basic functionality of the "buyable" item feature. Specifically, this testing plan aims to test that buyable items can successfully be created, and test cases in which the buyable item is unaffordable and also affordable. 

# Test Environment
* **Framework:** JUnit 4

# Setup
* A mocked `EntityService` class is registered using the ServiceLocator
* A new entity is initialized, representing the player, who has an `InventoryComponent`, `ItemPickupComponent` and `CoinsComponent`
* A new item entity is initialized, representing the buyable item that can be purchased. It has a `BuyableComponent` and a `CollectibleComponent`

# Test case - Testing creation of a buyable item
* **Purpose:** To verify that buyable items can successfully be created through the create method of the `itemFactory`. The instance created should be a normal item, but with a `BuyableComponent`, due to the additional ":buyable" in the specification
* **Test methods**: `testCreateBuyableMedkit()`
* **Expected outcome**: An instance of a MedKit should be successfully created, similar to normal item creation