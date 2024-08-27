# Animal Movement

## Introduction

In our game, animal movement is controlled by various task classes that dictate different types of behaviour. These classes allow animals to exhibit complex and varied movement patterns, enhancing the realism and interactivity of the environment.

This page provides an overview of the primary movement tasks available in the application, including `ChargeTask`, `ChaseTask`, `StraightWanderTask`, and `WanderTask`.

## Class Descriptions

### ChargeTask

**Purpose:**  
The `ChargeTask` class is responsible for making an animal charge towards a specific target's current position in a straight line. Upon arrival to the target's old position, the animal will wait for a given time.

**Key Features:**
- Direct movement towards a target.
- View distance that will activate this task if the player gets in range can be changed.
- Modifiable chase distance that give the range the animal will continue to activate this task.
- Variable speed in which the entity charges at the player.
- The wait time between charges can be passed as a parameter.

**Usage:**
```java
ChargeTask chargeTask = new ChargeTask(target);
animal.setTask(chargeTask);
```java

### ChaseTask


### WanderTask


### StraightWanderTask