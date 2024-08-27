# Animal Movement in [Your Application Name]

## Introduction

In [Your Application Name], animal movement is controlled by various task classes that dictate different types of behavior. These classes allow animals to exhibit complex and varied movement patterns, enhancing the realism and interactivity of the environment.

This page provides an overview of the primary movement tasks available in the application, including `ChargeTask`, `ChaseTask`, `StraightWanderTask`, and `WanderTask`.

## Class Descriptions

### ChargeTask

**Purpose:**  
The `ChargeTask` class is responsible for making an animal charge towards a specific target with increased speed. This behavior is often used when the animal is aggressively pursuing an objective or enemy.

**Key Features:**
- Direct, high-speed movement towards a target.
- Ignores obstacles in its path.

**Usage:**
```java
ChargeTask chargeTask = new ChargeTask(target);
animal.setTask(chargeTask);