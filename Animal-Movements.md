# Animal Movement

## Introduction

In our game, animal movement is controlled by various task classes that dictate different types of behaviour. These classes allow animals to exhibit complex and varied movement patterns, enhancing the realism and interactivity of the environment.

This page provides an overview of the primary movement tasks available in the application, including `ChargeTask`, `ChaseTask`, `StraightWanderTask`,  `WanderTask`, and `AttackTask`.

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
AITaskComponent aicomponent = new AITaskComponent().addTask(ChargeTask);
```

### ChaseTask

**Purpose:** 
The `ChaseTask` class is responsible for making an animal chase a given entity. Unlike the `ChargeTask` task, `ChaseTask` will continue to update the given target's location, meaning it will follow the targets current location.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(ChaseTask);
```

### WanderTask

**Purpose:**  
The `WanderTask` class makes animals move in random directions for a given distance, followed by waiting for a given amount of time. After this the entity will continue to move.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(WanderTask);
```

### StraightWanderTask

**Purpose:**  
The `StraightWanderTask` class causes the animal to move in a straight line until it encounters an obstacle, at which point it will adjust its direction and continue wandering.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(StraightWanderTask);
```

### AttackTask

**Purpose:**  
The `AttackTask` class makes animals execute a quick movement towards player when in attack range. Usually being the task with the highest priority value, after this the entity will continue to execute other movement tasks with lower priorities.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(AttackTask);
```
