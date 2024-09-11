`GameAreaService` is a service for classes that need to spawn and dispose entities in the gamearea within their own class.
## Registering Service for Use
``` java
ServiceLocator.registerGameAreaService(new GameAreaService(this));
```
Registering within `MainGameArea` to be used as a service. Then from other classes it can be called for spawning and disposing
``` java
// spawning created entity
ServiceLocator.getGameAreaService().getGameArea().spawnEntity(entity);
// disposing entity
ServiceLocator.getGameAreaService().getGameArea().disposeEntity(entity);
```
## When you should use GameAreaService
`GameAreaService` should be used when you are needing to spawn or dispose entities from within a class that doesn't directly deal with the game's area by extension or arguments useage.
### Sample Usage
**Correct** implementation - is the `WeaponComponent`, that needs to spawn a projectile entity based off a triggered event acting within the bound of its class.  
**Incorrect** implementation - is using the service in Rooms unnecessarily when the `GameArea` is passed as an argument to the function