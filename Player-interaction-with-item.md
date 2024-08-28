This page is about how players are able to 'pick up' an item, and what happens after this occurs.

# About the ItemPickupComponent
The `ItemPickupComponent` is a `Component` class that acts a way for the player to 'pickup' items on the level. This component attaches to a player entity and detects collisions with other entities in the `onCollisionStart()` method. If the entity in collision is an item entity, the 'pickup' method of that item is called. This may cause for the item to be stored in the inventory (for UsableItems) or may cause the effect of the item to immediately apply to the player (for BuffItems)

# Disposal of the items upon pickup
The ItemPickupComponent has a method, markEntityForRemoval(), to flag item entities for removal when the player comes in contact with them. In the EntityService class these marked entities are then prevented from being updated during the game update cycle and will ensure that the entity is safely disposed.

