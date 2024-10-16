# Introduction
The Pause and resume feature provides user the ability to pause the current game process (that is freezing all the entities) and continue playing after resume time in the future.

# Overview
The "pause symbol" button and the pause functionality can be found in the main game area screen.
The "resume" button and the resume functionality can be found in the pause menu.

# This is Paused screen
![Paused image](https://github.com/UQcsse3200/2024-studio-1/blob/main/assets/wiki/Screenshot%20(751).png)

# This is Resumed screen
![Resumed image](https://github.com/UQcsse3200/2024-studio-1/blob/main/assets/wiki/Screenshot%20(754).png)

## UML

![WhatsApp Image 2024-09-11 at 10 08 38](https://github.com/user-attachments/assets/c932fdeb-7974-4ba0-a7d0-7d2d8b039f77)

## **Technical Information**
The updated render function inside MainGameScreen.java is used to call renderer.render() method based on value of the isPaused variable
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

```
![pause_wiki](https://github.com/user-attachments/assets/13b34546-eed5-42c0-9e3e-dba1c3fe4b1e)

![pause_wiki]



