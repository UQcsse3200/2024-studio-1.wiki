# AI Task System
The AI task system is the core mechanism that controls NPC behaviours in the game. It uses a priority-based approach to decide which [task](Animal-Tasks) an NPC should execute at any given time.

---

## AITaskComponent

The `AITaskComponent` is the core of the AI system. It manages a list of `PriorityTask`s and decides which task the NPC should execute based on their priorities.

```java
public class AITaskComponent extends Component implements TaskRunner {
  private final List<PriorityTask> priorityTasks = new ArrayList<>(2);
  private PriorityTask currentTask;
  // ...
}
```

Key functionalities:

- **Adding Tasks**: Tasks are added to the AI component, each with its own dynamic priority.
- **Task Selection**: On each update, the AI component selects the task with the highest priority that is ready to run.
- **Task Switching**: If a new task has a higher priority than the current one, the AI component stops the current task and starts the new one.
- **Target Management**: Updates the attack target for attack components when the task changes.

## PriorityTask Interface

All tasks implement the `PriorityTask` interface, which extends the `Task` interface and adds a `getPriority()` method.

```java
public interface PriorityTask extends Task {
  int getPriority();
}
```

- **Dynamic Priorities**: Tasks can have dynamic priorities that change based on game conditions.
- **Negative Priority**: A negative priority indicates that the task should not be run.

## Task Selection Logic

The `AITaskComponent` uses the following logic to select and execute tasks:

1. **Get Highest Priority Task**: It iterates through all added tasks and selects the one with the highest priority.
2. **Check Priority Validity**: If the highest priority is negative, no task is run.
3. **Task Switching**: If the desired task is different from the current task, it stops the current task and starts the new one.
4. **Task Execution**: The current task's `update()` method is called on each update cycle.

---

## UML Diagram
![UML_Movements](https://github.com/user-attachments/assets/d1170ae3-832d-4c6b-8429-3c7cea40c58b)

---

## Conclusion

The AI task system provides a flexible and dynamic way to control NPC behaviours. By utilizing priorities and task interfaces, we can create complex AI behaviours that respond to the game's state.
