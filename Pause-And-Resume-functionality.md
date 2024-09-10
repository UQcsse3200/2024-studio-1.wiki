# Introduction
The Pause and resume feature provides user the ability to pause the current game process and continue playing at after resume time in the future.

# Overview
The "pause symbol" button and the pause  functionality can be found in the main game area screen.
The "resume" button and the resume functionality can be found in the pause menu.

![Screenshot 2024-09-11 at 00 01 19](https://github.com/user-attachments/assets/9087e9d9-032e-4922-a33a-011826ed2980)

## **Technical Information**
The updated render function inside MainGameScreen.java is used to call renderer.render() method based on value of the idPaused varible
```
public void render(float delta) {
        ui.earlyUpdate();
        ui.update();

        if (isPaused) {
            renderer.render();
            return;
        }
        physicsEngine.update();
        ServiceLocator.getEntityService().update();
        ServiceLocator.getGameAreaService().update();
        renderer.render();
    }
```

Created pauseGame and unpause function in MainGameExitDisplay.java. Assign the isPaused value based on the function being called.
```
public void pauseGame() {
    MainGameScreen.isPaused = true;
    stage.addActor(pauseTable);
    table.remove();
  }
  public void unpause() {
    MainGameScreen.isPaused = false;
    pauseTable.remove();
    stage.addActor(table);
  }
```
Added an listener to pause button and it will be triggered pauseGame() function and Added an listener to resume button and it will be triggered unpause()
in MainGameExitDisplay.java file.
```
pauseBtn.addListener(
      new ChangeListener() {
        @Override
        public void changed(ChangeEvent changeEvent, Actor actor) {
          pauseGame();
        }
      });
    resumeBtn.addListener(
      new ChangeListener() {
          @Override
          public void changed(ChangeEvent changeEvent, Actor actor) {
             unpause();
          }
      });