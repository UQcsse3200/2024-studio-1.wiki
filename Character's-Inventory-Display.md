
##  Objective
The objective of this task is provide users a real time display of the items on GUI during gameplay. As the player picks up items during gameplay, their information will be displayed in the bottom left corner of the screen, updating and informing the player of the items they have collected and can use during the game. These items can include energy bars, health potion, or any other items designed by items team. The information displayed includes the image of the item followed by the amount of that item player has collected. 

## Implementation Details: 
### Event System
To ensure the inventory display updates in real-time, an event system has been implemented
- **Event Listener**: Monitors changes in the player's inventory and triggers an update to the UI
- **Event Trigger**: Fires whenever the player collects an item, ensuring the inventory display is refreshed and updated. 

### Inventory Display
The inventory display is a simple UI componentt placed in the bottom left corner of the screen
- **Heading**: A heading "Collected:" is displayed above the items to label the inventory section.
- **Item's Placement**: Collected items are listed vertically, with each new item added on a new line.


### UI Structure
- **Inventory Table**: The items are displayed within a Table, allowing for a flexible position and easy updates.
- **Item Display**: Each item's name is displayed using a Label element, which is updated dynamically as the game progresses.
- **Image Display**: Each item's image is also displayed using `Image` object which was created using it's texture defined in `Items` class 


## Example
- An example of this on GUI as of sprint 1 is:  
### When no item is collected: 
<img width="1167" alt="image" src="https://github.com/user-attachments/assets/c2b5efef-665a-4ea5-ac5f-b9d00344a9f8">



### After collecting some items: 
<img width="1198" alt="image" src="https://github.com/user-attachments/assets/5d81d1e4-0f89-4cce-a315-8381876b70e9">
(NOTE: This design is initial design and is to be enhanced in later sprints after considering the maps and menus)

## Usage
Here's a basic example of how inventory display component can be used: 

```Java
Entity entity = new Entity();
// inventory to display 
InventoryComponent inventoryComponent = new InventoryComponent();
entity.addComponent(new PlayerInventoryDisplay(new inventoryComponent);
```
## UML DIAGRAM
<img width="617" alt="image" src="https://github.com/user-attachments/assets/dc32dda0-99d7-4789-816d-140b356b38f5">

## Behind the Scenes
### Why a Table-Based UI? 
Using a Table to display the inventory provides flexibility in layout and easy management of UI elements. The table layout ensures that new items are correctly aligned and spaced, improving readability and user experience.

## Further Reading

For more information on how to `Table` class for UI layout and dynamic updates in libGDX, refers to [LibGDX Scene 2D documentation](https://libgdx.com/wiki/graphics/2d/scene2d/scene2d)

