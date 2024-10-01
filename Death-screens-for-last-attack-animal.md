# Overview
The LoseScreenDisplay class is responsible for displaying the "Game Over" or "Losing" screen in the game when the player dies. This screen displays an image of the animal that killed the player and a taunting message from the animal, along with a button to return to the main menu.

# Example
- Death screen for Bear:

![Screenshot 2024-10-02 at 01 35 06](https://github.com/user-attachments/assets/a4b00be9-5330-43e1-b678-9805f9e810d8)

# Implementation Logic
```
private void addActors() {
        table = new Table();
        table.setFillParent(true);
        LastAttackAnimal = readClass(String.class, "configs/LastAttack.json");
        Label youDied = new Label("You died...", skin, "cutscene");
        Label animalName;
        Image playerDead;
        if (LastAttackAnimal.equals("Rat")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[0])));
            animalName = new Label("Rat:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Bear")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[1])));
            animalName = new Label("Bear:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Bat")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[2])));
            animalName = new Label("Bat:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Dog")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[3])));
            animalName = new Label("Dog:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Snake")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[4])));
            animalName = new Label("Snake:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Dino")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[5])));
            animalName = new Label("Dino:", skin, "cutscene");
        }
        else if (LastAttackAnimal.equals("Minotaur")){
            playerDead = new Image(new Texture(Gdx.files.internal(animalImagePaths[6])));
            animalName = new Label("Minotaur:", skin, "cutscene");
        }
        else{
            // See assets/images/player/player_asset_citation.txt
            playerDead = new Image(
                    ServiceLocator.getResourceService().getAsset(PLAYER_DEAD, Texture.class)
            );
            animalName = new Label("", skin, "cutscene");
        }
        table.add(playerDead).padTop(Y_PADDING);
        table.row();
        table.add(animalName).padTop(Y_PADDING);

        Label Rat = new Label("You thought you were the predator, but turns out you are just prey!", skin, "cutscene");
        Label Bear = new Label("Too slow, too soft. You didn't stand a chance against my claws!", skin, "cutscene");
        Label Bat = new Label("Couldn't see in the dark, huh? My world, my rules. Better luck next time, human!", skin, "cutscene");
        Label Dog = new Label("Fetch? More like fight! Too bad you didn't put up much of one.", skin, "cutscene");
        Label Snake = new Label("Slither, slither... you never saw me coming, and now it is lights out for you!", skin, "cutscene");
        Label Dino = new Label("Extinct? Not me! Guess it is you who is heading for the history books!", skin, "cutscene");
        Label Minotaur = new Label("Lost in my labyrinth of power, and now you are just another trophy!", skin, "cutscene");

        table.row();
        if (LastAttackAnimal.equals("Rat")){
            table.add(Rat).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Bear")){
            table.add(Bear).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Bat")){
            table.add(Bat).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Dog")){
            table.add(Dog).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Snake")){
            table.add(Snake).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Dino")){
            table.add(Dino).padTop(30f);
        }
        else if (LastAttackAnimal.equals("Minotaur")){
            table.add(Minotaur).padTop(30f);
        }
        else{
            table.add(youDied).padTop(30f);
        }

        Button exitBtn = new TextButton("Back to menu", skin);
        exitBtn.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                logger.debug("Going back to menu from death screen");
                game.setScreen(MAIN_MENU);
            }
        });
        table.row();
        table.add(exitBtn).padTop(Y_PADDING);

        stage.addActor(table);
    }

```

- Animal Detection:
The last attacking animal is read from a JSON file (configs/LastAttack.json) using the readClass() method. Depending on the value of LastAttackAnimal, the corresponding animal image and taunting message are displayed on the screen.

- UI Elements:
The death screen contains:
An image of the animal responsible for the player's death.
A label showing the name of the animal.
A specific taunting message from the animal to the player.
A button to return to the main menu, which triggers a screen change to MAIN_MENU.

- Event Handling:
The "Back to menu" button listens for a click event and navigates back to the main menu when triggered. This is achieved through the game.setScreen(MAIN_MENU) call.

- Resource Management:
The dispose() method ensures the UI table is cleared and resources are properly managed when the component is no longer needed.
