## Overview
In this game, players face a menagerie of genetically enhanced creatures, each possessing unique abilities and behaviors. From nimble vermin to mythical beasts, every encounter presents a distinct challenge that will test the player's skills and strategy.

## Basic Creatures

### Rat
![rat](https://github.com/user-attachments/assets/8c17411a-b402-4976-986f-559f5f9eb025)

These agile rodents may seem harmless, but their venomous bites can spell trouble. With erratic movements and sudden charges, rats can quickly overwhelm the unwary.

#### Stats
| Attribute         | Value              |
|-------------------|--------------------|
| Health            | 100                |
| Strength          | 3                  |
| Base Attack       | 10                 |
| Scale             | x: 0.75, y: 0.75   |
| Variable Density  | No                 |
| Directional       | No                 |
| Boss              | No                 |

#### Tasks
| Task            | Parameters                                                  |
|-----------------|-------------------------------------------------------------|
| Straight Wander | Wander Speed: 2                                             |
| Chase           | View Distance: 4<br>Chase Distance: 5<br>Chase Speed: 3     |
| Charge          | Activation Range: 1-2<br>Chase Speed: 4<br>Wait Time: 0.2s<br>Cooldown: 2s |

#### Attacks
| Type  | Range | Rate | Effects                         |
|-------|-------|------|---------------------------------|
| Melee | 0.9   | 2    | Poison (Duration: 3s, DPS: 3)     |

### Bat
![bat](https://github.com/user-attachments/assets/4500fb6b-da2f-4006-92ba-0415a9b88df0)

Silent and swift, bats are elusive targets that strike from the shadows. Their poison-laced attacks and rapid charges make them a persistent aerial threat.

#### Stats
| Attribute         | Value              |
|-------------------|--------------------|
| Health            | 50                 |
| Strength          | 3                  |
| Base Attack       | 5                  |
| Scale             | x: 0.85, y: 0.85   |
| Variable Density  | No                 |
| Directional       | No                 |
| Boss              | No                 |

#### Tasks
| Task            | Parameters                                                  |
|-----------------|-------------------------------------------------------------|
| Straight Wander | Wander Speed: 1.5                                           |
| Chase           | View Distance: 5<br>Chase Distance: 6<br>Chase Speed: 2.5     |
| Charge          | Activation Range: 3-6<br>Distance Multiplier: 1.4<br>Chase Speed: 5<br>Cooldown: 3s |

#### Attacks
| Type  | Range | Rate | Effects                         |
|-------|-------|------|---------------------------------|
| Melee | 1.0   | 1.2  | Poison (Duration: 4s, DPS: 3)     |

### Bear
![bear](https://github.com/user-attachments/assets/0d158a56-a5f9-453e-8a8c-c0d924d56a63)

These lumbering giants boast immense strength and resilience. When provoked, bears unleash devastating charges that can stun and throw back even the most prepared adversaries.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 600                  |
| Strength          | 6                    |
| Base Attack       | 35                   |
| Scale             | x: 1.5, y: 1.5       |
| Variable Density  | Yes (Density: 2)     |
| Directional       | Yes                  |
| Boss              | No                   |

#### Tasks
| Task   | Parameters                                                  |
|--------|-------------------------------------------------------------|
| Wander | Wander Radius: 3<br>Wait Time: 2s<br>Wander Speed: 0.5      |
| Chase  | View Distance: 5<br>Chase Distance: 5.5<br>Chase Speed: 1.5 |
| Charge | Activation Range: 4-5<br>Distance Multiplier: 1.2<br>Chase Speed: 4<br>Wait Time: 1.5s<br>Cooldown: 5s |

#### Attacks
| Type   | Range | Rate | Effects                             |
|--------|-------|------|-------------------------------------|
| Melee  | 1.7   | 1    | Knockback (Force: 3)<br>Stun (1s)     |

### Snake
![snake](https://github.com/user-attachments/assets/d8b3bdcc-0e0b-4969-adf3-d7505f331d1e)

Deceptively fast, snakes lie in wait before striking with lightning speed. Their powerful venom can cripple players, making every encounter a deadly game of reflexes.

#### Stats
| Attribute         | Value                  |
|-------------------|------------------------|
| Health            | 300                    |
| Strength          | 6                      |
| Base Attack       | 5                      |
| Scale             | x: 0.85, y: 0.85       |
| Variable Density  | Yes (Density: 0.6)     |
| Directional       | Yes                    |
| Boss              | No                     |

#### Tasks
| Task   | Parameters                                                  |
|--------|-------------------------------------------------------------|
| Wander | Wander Radius: 2<br>Wait Time: 6s<br>Wander Speed: 0.5      |
| Chase  | View Distance: 4<br>Chase Distance: 5<br>Chase Speed: 0.8   |
| Charge | Activation Range: 1-2<br>Distance Multiplier: 1.2<br>Chase Speed: 5<br>Wait Time: 0.5s<br>Cooldown: 3s |

#### Attacks
| Type  | Range | Rate | Effects                         |
|-------|-------|------|---------------------------------|
| Melee | 1.0   | 2    | Poison (Duration: 5s, DPS: 5)     |

### Dog
![dog](https://github.com/user-attachments/assets/8b798486-7bc7-49e1-93df-3f2d76bf993c)

Enhanced canines that combine speed with raw power. Their relentless pursuit and sudden lunges can catch even seasoned players off guard.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 300                  |
| Strength          | 3                    |
| Base Attack       | 20                   |
| Scale             | x: 1.2, y: 1.2       |
| Variable Density  | Yes (Density: 1.3)   |
| Directional       | Yes                  |
| Boss              | No                   |

#### Tasks
| Task   | Parameters                                                  |
|--------|-------------------------------------------------------------|
| Wander | Wander Radius: 4<br>Wait Time: 2s<br>Wander Speed: 0.7      |
| Chase  | View Distance: 6<br>Chase Distance: 6<br>Chase Speed: 2.5   |
| Charge | Activation Range: 0-5<br>Distance Multiplier: 1.5<br>Chase Speed: 3.5<br>Wait Time: 0.5s<br>Cooldown: 4s |

#### Attacks
| Type  | Range | Rate | Effects                         |
|-------|-------|------|---------------------------------|
| Melee | 1.5   | 2    | Knockback (Force: 1)            |

### Minotaur
![minotaur](https://github.com/user-attachments/assets/df8875c7-0321-4156-a813-e5c6c6a2face)

Half-man, half-bull, the Minotaur is a force of nature. Its sweeping attacks and surprising bursts of speed make it a formidable close-quarters combatant.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 400                  |
| Strength          | 10                   |
| Base Attack       | 35                   |
| Scale             | x: 3.0, y: 3.0       |
| Variable Density  | Yes (Density: 4)     |
| Directional       | Yes                  |
| Boss              | Yes                  |

#### Tasks
| Task   | Parameters                                                  |
|--------|-------------------------------------------------------------|
| Wander | Wander Radius: 4<br>Wait Time: 4s<br>Wander Speed: 0.4      |
| Chase  | View Distance: 4<br>Chase Distance: 5<br>Chase Speed: 1.5   |
| Charge | Activation Range: 4-5<br>Chase Speed: 3<br>Wait Time: 1s      |

#### Attacks
| Type  | Range | Rate | Effects                         |
|-------|-------|------|---------------------------------|
| Melee | 1.6   | 2    | Knockback (Force: 1)            |


### Dinosaur
![dino](https://github.com/user-attachments/assets/dd57d2ef-7a19-4ffe-8384-7f562b5dadf1)

Resurrected from extinction, these prehistoric predators combine raw power with primal ferocity. Their thick hides and powerful charges make them walking tanks on the battlefield.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 300                  |
| Strength          | 6                    |
| Base Attack       | 20                   |
| Scale             | x: 1.6, y: 1.6       |
| Variable Density  | Yes (Density: 2)     |
| Directional       | No                   |
| Boss              | No                   |

#### Tasks
| Task            | Parameters                                                  |
|-----------------|-------------------------------------------------------------|
| Straight Wander | Wander Speed: 1.5                                           |
| Chase           | View Distance: 4<br>Chase Distance: 5<br>Chase Speed: 2     |
| Charge          | Activation Range: 5-5.5<br>Chase Speed: 2.5<br>Wait Time: 0.2s |

#### Attacks
| Type  | Range | Rate | Effects |
|-------|-------|------|---------|
| Melee | 1.7   | 1    | —       |


### Dragon
![dragon](https://github.com/user-attachments/assets/c032a101-3398-47e7-ad5a-7a5146fcfe2a)

Mythical beings of immense power, dragons dominate both air and ground. Armed with breath attacks and crushing claws, they present a multifaceted threat that demands respect.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 200                  |
| Strength          | 9                    |
| Base Attack       | 15                   |
| Scale             | x: 3.5, y: 3.5       |
| Variable Density  | Yes (Density: 2.5)   |
| Directional       | Yes                  |
| Boss              | No                   |

#### Tasks
| Task          | Parameters                                                  |
|---------------|-------------------------------------------------------------|
| Wander        | Wander Radius: 4<br>Wait Time: 2s<br>Wander Speed: 2        |
| Chase         | View Distance: 7<br>Chase Distance: 7.5<br>Chase Speed: 2<br>Max Time: 5s |
| Charge        | Activation Range: 0-4<br>Distance Multiplier: 1.2<br>Chase Speed: 4<br>Wait Time: 0.5s<br>Cooldown: 3s |
| Range Attack  | Activation Range: 3-6<br>Attack Number: 6<br>Cooldown: 5s  |

#### Attacks
| Type   | Range | Rate | Effects         |
|--------|-------|------|-----------------|
| Melee  | 1.5   | 1.5  | —               |
| Ranged | 12    | 1.5  | Type: 0         |

## Boss Creatures

### The Birdman
![birdman](https://github.com/user-attachments/assets/eae42a60-49aa-4eb8-8474-892bd56ce79c)

A perfect fusion of human intellect and avian agility, the Birdman is a whirlwind of feathers and fury. Its aerial assaults and ground-shaking impacts can turn the tide of battle in an instant.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 4500                 |
| Strength          | 9                    |
| Base Attack       | 40                   |
| Scale             | x: 2.5, y: 2.5       |
| Variable Density  | Yes (Density: 8)     |
| Directional       | Yes                  |
| Boss              | Yes                  |

#### Tasks
| Task         | Parameters                                                  |
|--------------|-------------------------------------------------------------|
| Wander       | Wander Radius: 4<br>Wait Time: 4s<br>Wander Speed: 0.4      |
| Chase        | View Distance: 10<br>Chase Distance: 10.5<br>Chase Speed: 1.5<br>Max Time: 5s |
| Charge        | Activation Range: 3-10<br>Distance Multiplier: 2<br>Chase Speed: 6<br>Wait Time: 1s<br>Cooldown: 5s |
| Jump          | Activation Range: 2-6<br>Jump Duration: 0.8s<br>Wait Time: 1s<br>Cooldown: 4s |
| Run Away      | Activation Range: 0-2<br>Activation Health: 50%<br>Run Speed: 5<br>Stop Distance: 5<br>Max Run Time: 3s<br>Cooldown: 8s |

#### Attacks
| Type   | Range | Rate | Effects                         |
|--------|-------|------|---------------------------------|
| Melee  | 1.2   | 0.5  | Stun (Duration: 0.4s)           |
| AOE    | 2     | 10   | Knockback (Force: 4)            |

### The Kitsune
![kitsune](https://github.com/user-attachments/assets/d22420b2-9971-4981-8a56-aefe8fde1d07)

This mystical nine-tailed fox blends ancient magic with modern weaponry. Master of illusion and ranged combat, the Kitsune can fill the air with a storm of ethereal projectiles while evading retaliation.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 6000                 |
| Strength          | —                    |
| Base Attack       | 40                   |
| Scale             | x: 2.5, y: 2.5       |
| Variable Density  | Yes (Density: 8)     |
| Directional       | Yes                  |
| Boss              | Yes                  |

#### Tasks
| Task                 | Parameters                                                  |
|----------------------|-------------------------------------------------------------|
| Wander               | Wander Radius: 4<br>Wait Time: 4s<br>Wander Speed: 0.4      |
| Chase                | View Distance: 10<br>Chase Distance: 10.5<br>Chase Speed: 1.5<br>Max Time: 5s |
| Charge                | Activation Range: 2-3<br>Distance Multiplier: 1.5<br>Chase Speed: 3<br>Wait Time: 2s<br>Cooldown: 8s |
| Run Away              | Activation Range: 0-2<br>Activation Health: 100%<br>Run Speed: 2<br>Stop Distance: 5<br>Max Run Time: 3s<br>Cooldown: 6s |
| Range Attack          | Activation Range: 3-6<br>Attack Number: 10<br>Cooldown: 2s |
| Spread Range Attack   | Activation Range: 5-6<br>Attack Number: 4<br>Cooldown: 8s |
| Bullet Storm          | Duration: 15s                                               |

#### Attacks
| Type   | Range | Rate | Effects                         |
|--------|-------|------|---------------------------------|
| Melee  | 1.2   | 0.8  | Knockback (Force: 2)            |
| Ranged | 12    | 0.5  | Type: 1                         |

### Cthulhu, the Elder God
![cthulu](https://github.com/user-attachments/assets/905c2fba-3320-49d0-be3d-4d4a85e7dba9)

The ultimate amalgamation of science and cosmic horror. Cthulhu wields an arsenal of eldritch abilities, from reality-warping charges to sanity-shredding bullet storms. Facing this abomination is the ultimate test of a player's skill and resolve.

#### Stats
| Attribute         | Value                |
|-------------------|----------------------|
| Health            | 9000                 |
| Strength          | 9                    |
| Base Attack       | 30                   |
| Scale             | x: 3.0, y: 3.0       |
| Variable Density  | Yes (Density: 8)     |
| Directional       | Yes                  |
| Boss              | Yes                  |

#### Tasks
| Task            | Parameters                                                  |
|-----------------|-------------------------------------------------------------|
| Wander          | Wander Radius: 4<br>Wait Time: 4s<br>Wander Speed: 0.4      |
| Chase           | View Distance: 9<br>Chase Distance: 9.5<br>Chase Speed: 2.5<br>Max Time: 5s |
| Charge          | Activation Range: 3-8<br>Distance Multiplier: 1.5<br>Chase Speed: 4<br>Wait Time: 1s<br>Cooldown: 3s |
| Jump            | Activation Range: 4-6<br>Jump Duration: 1.5s<br>Wait Time: 1s<br>Cooldown: 5s |
| Run Away        | Activation Range: 0-2<br>Activation Health: 50%<br>Run Speed: 3<br>Stop Distance: 4<br>Max Run Time: 3s<br>Cooldown: 10s |
| AOE Attack      | Activation Range: 0-1.5<br>Preparation Time: 3s<br>Cooldown: 10s |
| Bullet Storm    | Duration: 20s                                               |

#### Attacks
| Type   | Range | Rate | Effects                         |
|--------|-------|------|---------------------------------|
| Melee  | 1.2   | 0.8  | Poison (Duration: 3s, DPS: 5)   |
| AOE    | 3     | 10   | Knockback (Force: 5)            |
| Ranged | 12    | 1.2  | Type: 0                         |

## Related Pages
- **Configuration**: [NPC Configuration](NPC-Configuration)
- **Tasks**: [AI Task System](AI-Task-System), [Animal Tasks](Animal-Tasks)
- **Attacks**: [Attack System](Attack-System), [Attack Effects](Attack-Effects)

---
[⬅ Back to Animal Overview](Animal-Overview)