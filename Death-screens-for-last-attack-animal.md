# Overview
The LoseScreenDisplay class is responsible for displaying the "Game Over" or "Losing" screen in the game when the player dies. This screen displays an image of the animal that killed the player and a taunting message from the animal, along with a button to return to the main menu.

# Example
- Death screen for Bear:

![Screenshot 2024-10-02 at 01 35 06](https://github.com/user-attachments/assets/a4b00be9-5330-43e1-b678-9805f9e810d8)

# Implementation Logic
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
