# Items

Items objects spawn on the level, and can be 'picked up' by the player. 'Picking up' occurs when the player comes into collision with an item, after which, the item disappears. There are four different items, each of which have a differing effect on the player when used. Depending on what type of item has been picked up, the item is either used immediately, or held in the player's [[Inventory]] to be used later.

# Creating an item entity
Call upon the `createCollectibleEntity(String specification)` method of the CollectibleFactory. Pass in the unique specification of the desired item. Examples of specifications that can be passed in are:
`buff:energydrink:Low`
`buff:energydrink:Medium`
`buff:energydrink:High`
`item:shieldpotion`
`item:bandage`
`item:medkit`


# Description of the item effects
### Medkit and Bandage
Medkits and bandages are items that increase the player's health by a Large Boost of 100 and a Small Boost of 20 respectively. A cap is made on the health so that these health boost items can only increase the player's health to a maximum of 100. 

### Syringe
Syringe is an item that when picked up by the player, immediately increases the health of player by 50 and work as an instant health booster. The item is not capped by any maximum health. It extends the Buff Item.

### Shield potion
The shield potion is an item that grants the player temporary immunity against damage. The shield protects the player from taking two hits, after which, the shield is 'broken' and the player loses immunity. 

### Energy drink
The Energy drink is an item that when picked up by the player, immediately increases the speed of the player by a set value. The effect of this item lasts the duration of the whole level. Currently, there are three types of energy drink speed boosts: "Low", "Medium" and "High". Currently, the "Low" boost will add 30% of the original speed on top of the current speed. This percentage value can be easily edited. Depending on the energy drink type, the icon will have a different color. Currently, the player has a max boost of x5.0, such that when the current speed is at this level, picking up additional energy drink items will have no effect. 

### Damage Buff
The Damage buff is an item that when used will increase your total/ player damage by increments of 5 with a cap of 200 additional damage. This allows the player to increase damage dealt per attack. It extends Buff Item


# Overview of UI element
Below the health stats, there are two progress bars. The upper-most bar shows the speed statistics, and below is the damage buff. The speed statistics show the total amount of extra speed that the player has accumulated so far. Upon picking up an energy drink, this progress bar will update by the percentage that the boost is worth (eg. +30% speed will update from x1.0 to x1.3). 

# Usable items vs Buff items
A usable item is an item that can be stored in the player's inventory upon pickup. The player can then later use these items by pressing the use item button (`Q` by default). Usable items include: medkits, bandages and the shield potion. 
A buff item is an item that is used immediately upon pickup. As such, the unique effect is applied to the player. A buff item cannot be stored in the player's inventory. Buff items include: energy drink.












     

