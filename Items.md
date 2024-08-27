# Items

Items objects spawn on the level, and can be 'picked up' by the player. 'Picking up' occurs when the player comes into collision with an item, after which, the item disappears. There are four different items, each of which have a differing effect on the player when used. Depending on what type of item has been picked up, the item is either used immediately, or held in the player's [[Inventory]] to be used later.

# Description of the item effects
### Medkits/Bandages
Medkits and bandages are items that increase the player's health by 100 and 20 respectively. A cap is made on the health so that these health boost items can only increase the player's health to a maximum of 100. 
### Shield potion
The Shield potion is an item that grants the player temporary immunity against damage. The shield protects the player from taking two hits, after which, the shield is 'broken' and the player loses immunity. 
### Energy drink
The Energy drink is an item that when picked up by the player, immediately increases the speed of the player by a set value. The effect of this item lasts the duration of the whole level. 
### Usable items vs Buff items
A usable item is an item that can be stored in the player's inventory upon pickup. The player can then later use these items by pressing the use item button (`Q` by default). Usable items include: medkits, bandages and the shield potion. 
A buff item is an item that is used immediately upon pickup. As such, the unique effect is applied to the player. A buff item cannot be stored in the player's inventory. Buff items include: energy drink.


# Key methods
Divyanshu 
`Hello`