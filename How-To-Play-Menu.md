## **Introduction**
How To Play provides details Beast Breakout, covering essential aspects such as weapons, items, animals, gameplay mechanics, and key bindings.  This information equips players with a better understanding of how to play the game.

## **Overview**
The How To Play button can be found in the main menu, which leads to the How To Play page with instructions for the game (as in attached picture). In the next sprints, this page will be improved with icons and images of animals, items or weapons along with more detailed description.

![Screenshot 2024-08-27 at 21 32 04](https://github.com/user-attachments/assets/32ae5fb6-bd52-47be-a06d-293b0e36c7c9)

## **Technical Information**
`HowToPlayMenuDisplay.java` Java class contains all necessary components for the How To Play menu.

Components are positioned in the table, and texts of instruction are stored in the paragraphs array.
```
String[][] paragraphs = {{
                "Text goes here... "
                        + "...",
                "..."
            }, {
                "... "
            }, {
                "..."
            }
        };
```
