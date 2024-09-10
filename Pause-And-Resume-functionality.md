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

All entity coordinates will be added into the entities array as in the loop below. Then the coordinates in the array will be added to the `save.json` file located in the configs folder.
```
public void saveGame() {
    Array<EntityCoordinates> entities = new Array<>();
    for (Entity entity : ServiceLocator.getEntityService().getEntities()) {
       Vector2 pos = entity.getPosition();
       float x = pos.x;
       float y = pos.y;
       EntityCoordinates coordinates = new EntityCoordinates(x, y);
       entities.add(coordinates);
    }
    String filePath = "configs/save.json";
    FileLoader.writeClass(entities, filePath, FileLoader.Location.LOCAL);
    logger.debug("Game saved to: " + filePath);
  }