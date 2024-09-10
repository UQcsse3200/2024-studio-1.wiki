# Animal Movement

## Introduction

In our game, animal movement is controlled by various task classes that dictate different types of behaviour. These classes allow animals to exhibit complex and varied movement patterns, enhancing the realism and interactivity of the environment.

This page provides an overview of the primary movement tasks available in the application, including `ChargeTask`, `ChaseTask`, `StraightWanderTask`,  `WanderTask`, and `AttackTask`.

## Class Descriptions

### ChargeTask

**Purpose:**  
The `ChargeTask` class is responsible for making an animal charge towards a specific target's current position in a straight line. Upon arrival to the target's old position, the animal will wait for a given time.

**Key Features:**
- Once the target steps within a given range of the entity, the task will be active.
- Straight movement towards a target's position at one given moment.
- Waits for a set amount of time after the charge.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(ChargeTask);
```

### ChaseTask

**Purpose:** 
The `ChaseTask` class is responsible for making an animal chase a given entity. Unlike the `ChargeTask` task, `ChaseTask` will continue to update the given target's location, meaning it will follow the targets current location.

**Key Features:**
- Continuously updates the target's position.
- Moves towards the target position indefinitely if they are within a given range.

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(ChaseTask);
```

### WanderTask

**Purpose:**  
The `WanderTask` class makes animals move in random directions for a given distance, followed by waiting for a given amount of time. After this the entity will continue to move.

**Key Features:**
- Randomised, movement within a range of starting position
- Waits between movements

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(WanderTask);
```

### StraightWanderTask

**Purpose:**  
The `StraightWanderTask` class causes the animal to move in a straight line until it encounters an obstacle, at which point it will adjust its direction and continue wandering.

**Key Features:**
- Moves in a random direction
- Direction changes upon obstacle collision

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(StraightWanderTask);
```

### AttackTask

**Purpose:**  
The `AttackTask` class makes animals execute a quick movement towards player when in attack range. Usually being the task with the highest priority value, after this the entity will continue to execute other movement tasks with lower priorities.

**Key Features:**
- Close-range fast movement towards the target's position

**Usage:**
```java
AITaskComponent aicomponent = new AITaskComponent().addTask(AttackTask);
```

## Boss Ai (Sprint 2)
BossAiTaskComponent implements the task allocation based not on priority but randomly from a list tasks. 
```java
  public BossAITaskComponent addTask(PriorityTask task) {
    logger.debug("{} Adding task {}", this, task);
    Tasks.add(task);
    task.create(this);
    return this;
  }

  private PriorityTask getRandomTask(){
    //for when attacks can be stored in sequence
    return getRandomMovement();
  }

  private PriorityTask getRandomMovement(){
    Random random = new Random();
    int randomIndex = random.nextInt((Tasks.size()-1)); 
    return Tasks.get(randomIndex); 
  }
```


## UML Diagram
![UML_Movements](https://github.com/user-attachments/assets/d1170ae3-832d-4c6b-8429-3c7cea40c58b)

