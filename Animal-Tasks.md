## Description

The Animal Tasks system is a collection of AI behavior components designed to create realistic and dynamic animal behaviors in our game. These tasks are built on top of the AI task framework, which allows for priority-based task execution and seamless switching between different behaviors.

## Core Components

1. **AITaskComponent**: The main component that manages and executes tasks based on their priorities.
2. **DefaultTask**: An abstract base class for tasks, providing common functionality.
3. **PriorityTask**: An interface that extends Task, adding priority functionality.

## Configuration

The behavior of NPCs (Non-Player Characters) is defined using configuration files. The `NPCConfigs` class contains the configuration for different types of NPCs.

```java
public class NPCConfigs {
  public NPCConfig rat = new NPCConfig();
  public NPCConfig bear = new NPCConfig();
  // ... other NPC configurations ...

  public static class NPCConfig extends BaseEntityConfig {
    public TaskConfig tasks = new TaskConfig();
    public EffectConfig[] effects;
    public AnimationData[] animations = new AnimationData[0];
    public float attackRange;
    public float attackRate;

    public static class TaskConfig {
      public WanderTaskConfig wander = null;
      public StraightWanderTaskConfig straightWander = null;
      public ChaseTaskConfig chase = null;
      public ChargeTaskConfig charge = null;
      public BossAttackTaskConfig bossAttack = null;
      public RunAwayTaskConfig runAway = null;

      // ... task-specific configurations ...
    }

    // ... other configuration classes ...
  }
}
```

## Animal-Specific Tasks

### WanderTask

Makes an entity wander randomly within a specified range, with pauses between movements.

#### Configuration:
```java
public static class WanderTaskConfig {
  public float wanderRadius;
  public float waitTime;
  public float wanderSpeed;
}
```

### StraightWanderTask

Makes an entity wander in straight lines, changing direction randomly.

#### Configuration:
```java
public static class StraightWanderTaskConfig {
  public float wanderSpeed;
}
```

### ChaseTask

Makes an entity chase a target until they get too far away or lose line of sight.

#### Configuration:
```java
public static class ChaseTaskConfig {
  public int priority;
  public float chaseSpeed;
  public float viewDistance;
  public float chaseDistance;
}
```

### ChargeTask

Makes an entity charge towards a target, wait, and then charge again.

#### Configuration:
```java
public static class ChargeTaskConfig {
  public int priority;
  public float viewDistance;
  public float chaseDistance;
  public float chaseSpeed;
  public float waitTime;
}
```

### BossAttackTask

A complex behavior that combines chasing, charging, and waiting to create a dynamic boss enemy attack pattern.

#### Configuration:
```java
public static class BossAttackTaskConfig {
  public int priority;
  public float viewDistance;
  public float chaseDistance;
  public float chaseSpeed;
  public float chargeSpeed;
  public float waitTime;
}
```

### RunAwayTask

Makes an entity run away from a target when triggered.

#### Configuration:
```java
public static class RunAwayTaskConfig {
  public int priority;
  public float viewDistance;
  public float maxRunDistance;
  public float runSpeed;
  public float waitTime;
}
```

### FollowTask

Makes an entity follow a target by moving to random positions within a specified range around the target, with pauses between movements.

#### Configuration:
```java
public static class FollowTaskConfig {
  public float followRadius;
  public float waitTime;
  public float followSpeed;
}
```

## Implementation

The tasks are implemented in the `NPCFactory` class, which creates the `AITaskComponent` based on the configuration:

```java
private AITaskComponent createAIComponent(Entity target, NPCConfigs.NPCConfig.TaskConfig tasks) {
  AITaskComponent aiComponent = new AITaskComponent();

  if (tasks.wander != null) {
    aiComponent.addTask(new WanderTask(new Vector2(tasks.wander.wanderRadius, tasks.wander.wanderRadius),
            tasks.wander.waitTime, tasks.wander.wanderSpeed));
  }
  if (tasks.straightWander != null) {
    aiComponent.addTask(new StraightWanderTask(tasks.straightWander.wanderSpeed));
  }
  if (tasks.chase != null) {
    aiComponent.addTask(new ChaseTask(target, tasks.chase.priority, tasks.chase.viewDistance,
            tasks.chase.chaseDistance, tasks.chase.chaseSpeed));
  }
  // ... other tasks ...

  return aiComponent;
}
```

## Integration

To integrate these tasks into your game:

1. Define the NPC configurations in the `NPCConfigs` class.
2. Use the `NPCFactory` to create NPCs with the desired behaviors.
3. The factory will automatically create and add the `AITaskComponent` with the configured tasks.

Example configuration in `NPCConfigs`:

```java
public NPCConfig bear = new NPCConfig();
bear.tasks.wander = new TaskConfig.WanderTaskConfig();
bear.tasks.wander.wanderRadius = 5f;
bear.tasks.wander.waitTime = 2f;
bear.tasks.wander.wanderSpeed = 1.5f;
bear.tasks.chase = new TaskConfig.ChaseTaskConfig();
bear.tasks.chase.priority = 5;
bear.tasks.chase.chaseSpeed = 3f;
bear.tasks.chase.viewDistance = 10f;
bear.tasks.chase.chaseDistance = 15f;
```

## Extensibility

The task system is designed to be easily extensible. To create a new task:

1. Create a new configuration class in `NPCConfigs.NPCConfig.TaskConfig`.
2. Implement the task class extending `DefaultTask` and implementing `PriorityTask`.
3. Add the task creation logic in the `NPCFactory.createAIComponent` method.

This modular design allows for the creation of complex behaviors by combining simpler tasks, all configurable through the `NPCConfigs` class.