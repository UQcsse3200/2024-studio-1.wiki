## Disclaimer
Without the ability to test any GameArea usages it is difficult to unit test any of the current Shop Room or NPC Room   
Therefore the video testing is the method available

# Objectives - Shop Room
Objective: Verify Room loads with correct objects spawned randomly  
Setup: Clear obstacle to NPC room location  
Execution: Walk into room  
Expected Outcomes: Room spawns the items in a straight line and the room is exittable on entering and no enemies are spawned  

Objective: Verify when funds are below $10 that the $10 items cannot be bought and this is displayed  
Setup: Enter the room with less than $10  
Execution: Walk into room and press "p" to purchase item  
Expected Outcomes: Insufficient funds displayed  

Objective: `ShopRoomDisplay` displayed for 3 seconds upon entry  
Setup: Clear prior room  
Execution: Walk into room   
Expected Outcomes: Display is presented at the top of the screen for 3 seconds and is cleared after   

# Objectives - Gambling Room