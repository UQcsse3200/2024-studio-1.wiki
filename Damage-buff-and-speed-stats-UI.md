# Objective
This UI element is for items that are "Buff Items" (effect is applied immediately upon pickup). The reason that this was created was because these items do not get added to inventory, therefore making it difficult to know exactly what item did to the player, especially if it appears as a mystery box. In addition, since buff item effects are stackable (eg. an energy drink will apply an additional boost to the current speed), it is difficult for the player to keep track of the "boosts" that they have so far. Therefore, the objective of the UI element of the items is to resolve these issues, by showing the player's current stats of the buff items effects, which will update upon picking up an item. 

# Implementation details of UI
Using the Energy Drink as an example...
1. Upon creating a PlayerStatsDisplay component, a listener is created to activate the `updateSpeedPercentageUI` method of this class, when the "updateSpeedPercentage" event is triggered
2. The speed progress bar is setup to be empty, and have a set animation of 2.0f (which allows the progress bar to increase slower whenever it is updated)
3. Upon pickup, the `effect()` method of the EnergyDrink class is called
4. The speed percentage shown on the UI is obtained using `getCurrSpeedPercentage()` of the PlayerActions class, and the new updated speed percentage is calculated based on the item effect
5. The event "updateSpeedPercentage" is triggered from the `effect()` method, passing in the new updated speed percentage 
6. As explained above, the `updateSpeedPercentageUI` method of the PlayerStatsDisplay class is called, which sets the value of the progress bar to the new updated speed percentage
This process is similar with the damage buff UI, however, the event "updateDamageBuff" is triggered.

# Examples

