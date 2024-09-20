# Overview

The `CoinsComponent` is designed to manage the coin collection and spending mechanics in the game. It tracks of player's attacks and when player has successfully killed an NPC, it adds their strength as coins which can be be used later in the game. Moreover, this system also updates the coins on UI accordingly. 

## Rationale
The implementation of the `CoinsComponent` follows a component-based architecture, allowing for modular and reusable components across different entities. This design enables easier maintenance and scalability of the game code. By decoupling the coin management from the player entity, it is convenient to extend or modify the coin system without affecting other parts of the codebase.

### Key Features
- **Coin Component**: Tracks the number of coins owned by the player, allowing for adding and spending of coins.
- **Event Handling**: Listens for coin collection events triggered by other components, particularly NPCs, to update the player's coin count in real time.
- **Integration with Inventory**: Links with the player's inventory to ensure seamless updates and interactions.

## Relevant Classes 
- **CoinsComponent.java**: Responsible for handling the coins, this includes adding coins, setting coins to a value and spending coins

- **PlayerCoinDisplay**: This UI component displays the current coin count on the screen. It listens out for any change in coin amount and updates the label whenever it changes, ensuring players can see their current currency at a glance.
  
- **NPCDeathHandler**: This component triggers coin collection events when an NPC dies based on the NPC's strength, which directly affects how many coins are awarded to the player.

- **InventoryComponent**: The `CoinsComponent` relies on the `InventoryComponent` to access the player's events and trigger updates related to coin management.


