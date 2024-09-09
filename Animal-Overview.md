# Introduction
The animal system in the game serves as a core gameplay element, providing players with engaging challenges through diverse enemy encounters. Animals are enemies that interact with the player primarily through combat, offering a range of behaviours and attack patterns to create dynamic and varied gameplay experiences.

# Role and Significance
Animals in the game are designed to act as hostile entities that challenge the player through combat. Each animal type has unique movement patterns, attack styles, and animations, all of which contribute to the player’s strategic decisions during encounters. By differentiating animals through configuration, the system allows for a wide variety of enemies that require different approaches to overcome.

# System Architecture
All animals are created using the `NPCFactory` class, which provides a `create()` method to instantiate animals based on their specifications. The configuration for each animal, including its tasks, animations, and combat stats, is defined in a JSON file (`NPCs.json`). The factory uses these configurations to build animals with various components that dictate their behaviour and abilities.

# Core Features

# Key Components

# Configuration and Customisation

# Integration with Whole System

# Future Plans