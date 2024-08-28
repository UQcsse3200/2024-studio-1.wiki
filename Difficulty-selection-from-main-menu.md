There are three buttons on the main menu screen to set a difficulty: **Easy**, **Medium** and **Hard**.

# Game options
The newly created [GameOptions](https://github.com/UQcsse3200/2024-studio-1/blob/main/source/core/src/main/com/csse3200/game/options/GameOptions.java) class will contain the current game options (currently difficulty, but future sprints may add additional options such as game modes. Not to be confused with user settings).
```
public enum Difficulty {
        EASY {
            ...
        }, MEDIUM {
            ...
        }, HARD {
            ...
        }
    }
```
The game options are added as a field in [GdxGame](https://github.com/UQcsse3200/2024-studio-1/blob/main/source/core/src/main/com/csse3200/game/GdxGame.java).

# Setting game options
When one of the difficulty buttons is clicked on, a new instance of `GameOptions` is created in [MainMenuDisplay](https://github.com/UQcsse3200/2024-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/mainmenu/MainMenuDisplay.java) and the `"start"` event is triggered including this instance of the game options as a parameter:
```
difficultyBtns.forEach((difficulty, btn) -> btn.addListener(
                new ChangeListener() {
                    @Override
                    public void changed(ChangeEvent event, Actor actor) {
                        GameOptions options = new GameOptions(difficulty);
                        logger.debug("{} difficulty button clicked", difficulty.toString());
                        entity.getEvents().trigger("start", options);
                    }
                }
        ));
```

In [MainMenuActions](https://github.com/UQcsse3200/2024-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/mainmenu/MainMenuActions.java), the `gameOptions` field of the `game` is set to the new options, then the game begins.
```
private void onStart(GameOptions options) {
        logger.info("Start game");
        game.gameOptions = options;
        game.setScreen(GdxGame.ScreenType.MAIN_GAME);
    }
```