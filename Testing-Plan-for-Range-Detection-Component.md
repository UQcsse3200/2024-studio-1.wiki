# Objective
The purpose of this test plan is to validate the functionality of the RangeDetectionComponent class within the game. This component is responsible for detecting entities within a certain range, which is crucial for gameplay mechanics such as combat and interaction. The tests aim to ensure that all functionalities such as component creation, entity detection, and attribute handling work as expected.

# Test Environment

**Framework:** JUnit 4 and JUnit 5 (Jupiter)

**Extensions:** Mockito for mocking dependencies

**Objects Used:**
* RangeDetectionComponent class representing the range detection functionality.
* Entity class representing game entities (player, enemy).
* CombatStatsComponent for combat-related attributes.
* WeaponComponent for weapon-related functionality.
* HitboxComponent for collision detection.
* PhysicsLayer enum for specifying collision layers.

**Setup:** 

* The setUp() method initializes key components before each test case, ensuring a consistent and clean test environment.
* Mocks are created for Entity, CombatStatsComponent, WeaponComponent, and HitboxComponent.
* A RangeDetectionComponent is created with PhysicsLayer.NPC.

# Test Cases

## Test Case 1: Range Detection Component Creation

**Objective:** Validate that the RangeDetectionComponent is created successfully.

**Setup:** Create a RangeDetectionComponent with PhysicsLayer.NPC.

**Expected Outcome:** rangeDetectionComponent is not null.

---

## Test Case 2: Update Weapon Entity

**Objective:** Ensure that the updateWeaponEntity method correctly sets the HitboxComponent.

**Setup:** 
1. Create a RangeDetectionComponent.
2. Call updateWeaponEntity with a mocked player Entity.

**Expected Outcome:** 
* Before updateWeaponEntity, getHitboxComponent() returns null.
* After updateWeaponEntity, getHitboxComponent() returns a non-null HitboxComponent.

---

## Test Case 3: Create Entities List

**Objective:** Verify that the entities list is properly initialized.

**Setup:** Create a new RangeDetectionComponent.

**Expected Outcome:** 
* getEntities() returns a non-null ArrayList.
* The initial size of the entities list is 0.

---

## Test Case 4: Get Entities

**Objective:** Validate that the getEntities method returns the correct list of entities.

**Setup:** Create a RangeDetectionComponent and add entities to it.

**Expected Outcome:** 
* getEntities() returns a non-null ArrayList.
* The size of the returned list matches the number of added entities.
---
Note: some functionality such as add element or remove elements from the entities list can not be test as this will be triggered via events service call (CollisionStart).

# Conclusion
This test plan provides comprehensive coverage of the RangeDetectionComponent functionality, ensuring that entity detection, range management, and physics layer interactions are correctly handled across different scenarios. The tests validate the component's ability to track entities within its range and interact with other game components, which is crucial for proper game mechanics and interactions.