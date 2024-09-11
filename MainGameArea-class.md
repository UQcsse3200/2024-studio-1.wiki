The `MainGameArea` class is the interface the for the user, it deals with creating levels, terrains, and entity. It also deals with room/level changing, staging, and spawning. 

# Key Component

## Key variables
* `player`: the player of the game
* `levelFactory`: the level factory, in charge of creating level 
* `currentLevel`: the current level the player is in 
* `currentRoom`: the current room the player is in
* `roomVisited`: a list of visited room

## Public functions 
* `create()`: initialize creating the interface of the game
* `getPlayer()`: return the current player (`player`)
* `getCurrentRoom()`: return the current room (`currentRoom`)
* `getCurrentLevel()`: return the current level (`currentLevel`)
* `changeRooms()`: change the room (remove the current room and change it to the next one)
* `spawnCurrentRoom()`: spawns the current room
* `changeLevel()`: change the level (and set the room to be the first of the new level)


# Usage 
`
        LevelFactory levelFactory = new MainGameLevelFactory();
        if (gameOptions.difficulty == TEST) {
            new TestGameArea(levelFactory, player);
        } else {
            new MainGameArea(levelFactory, player);
        }
`
The above piece of code is when MainGameArea got initialize in MainGameScreen, which is called in the constructor of MainGameScreen, which was given the game level factory and player
# UML Diagram
<img width="469" alt="image" src="https://github.com/user-attachments/assets/04c74a79-dbbe-4dd7-9ed0-da8233c39fc6">
![image](https://github.com/user-attachments/assets/4f5e069b-c890-498a-a899-004b68c24e66)


