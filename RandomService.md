## Overview

`RandomService` is a service that provides a random number generator for individual classes to use. This limits different class implementations using the same RNG, resulting in repeatable "random" code.

## Using RandomService For Different Classes

After a RandomService is registered in ServiceLocator
```java
ServiceLocator.registerRandomService(new RandomService("Default Seed :p"));
```
Classes obtain their specific RNG by calling
```java
ServiceLocator.getRandomService().getRandomNumberGenerator(this.getClass());
```

## Visual Representation 

![image](https://github.com/user-attachments/assets/8bcae90e-e1dd-462d-91e2-48a3438599de)


