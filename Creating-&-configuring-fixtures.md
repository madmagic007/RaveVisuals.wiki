# Commands
### Create a fixture
To create a basic fixture, you simply run the command `/sv fixture create <name>`.  
The fixture hovers 2 blocks in front of you, move around to position it. Once you have found the good spot, click and it will stop following you.

---
### Edit mode
By typing `/sv fixture edit` you will enter edit mode where you can see all of the placed fixtures and their names. Click on any fixture and it will start following you to change its position.  
Creating a new fixture automatically puts you into edit mode.

---
### Saving fixtures
To save your newly created or updated fixture positions, type `/sv fixture save`. This stores all of the fixtures positions in the config and exits edit mode.  
Alternatively, reload the plugin by typing `/sv reload` to discard any changes.

---
### Removing fixtures
`/sv fixture remove <name>`
Alternatively delete it from the config.

---
### Turning a fixture on /off.
`/sv fixture <start/stop> <name>`

---
### Starting / stopping a motion
`/sv fixture <startmotion/stopmotion> <fixture name> <motion name>`
Only when starting a motion must a motion name be specified.

---

# Config

Examples can be found at the very bottom.

## Effect
Can be either:
* `guardian`: Guardian beam.
* `particle`: This will allow the fixture to create any kind of particle effects. Refer to the below particle configuration.

---
## Head
A boolean value, toggles whether the head will show. Recommended to set to false when not using guardian or line particle. 

## Particle
This section only applies (except for length) when effect is set to particle.

### Particle
Must be exact name (case insensitive) of any minecraft particle.

### Shape
Can be either: line, circle or none

### Color
6 digit hex color that the particle will be (if the particle supports changing colors)

### Direction
3 dimensional vector separated by `;`. If shape is set to `none`, this allows you to create particles in a large area. If shape is `line`, the particles will move relatively in that direction from the origin.

### Speed
How fast the particles move if a direction is set.

### Amount
Amount of particles created.

### Length
Length of the beam if shape is set to line or effect is set to guardian. When shape is set to circle, this is the diameter.

---
# Config Examples
![image](https://user-images.githubusercontent.com/51405665/209500611-1e7dcdc0-47f1-4c52-b1c0-e0a8fd67666e.png)
![image](https://user-images.githubusercontent.com/51405665/209500702-553b1667-5bf6-465e-927a-105dfd780cd1.png)

---
```yaml
testproj:
  location:
    ==: org.bukkit.Location
    world: world
    x: -71.0
    y: 85.0
    z: -31.0
    pitch: -90.0
    yaw: 0.0
  effect: particle
  head: false
  particle:
    particle: lava
    shape: line
    color: '#0071FD'
    direction: 0.0;0.0;0.0
    speed: 0
    amount: 0
    length: 3
```
![flamejet](https://user-images.githubusercontent.com/51405665/209654738-a12abb1e-f8ca-467b-a160-4d8b01c4e5df.gif)

---
```yaml
testproj:
  location:
    ==: org.bukkit.Location
    world: world
    x: -71.0
    y: 85.0
    z: -31.0
    pitch: 0.0
    yaw: 0.0
  effect: particle
  head: false
  particle:
    particle: drip_lava
    shape: line
    color: '#0071FD'
    direction: 3.0;3.0;3.0
    speed: 1
    amount: 30
    length: 1
```
![lava-drip](https://user-images.githubusercontent.com/51405665/209654779-fc83b302-2277-401c-a787-644cf3c8cbaa.gif)

---
```yaml
testproj:
  location:
    ==: org.bukkit.Location
    world: world
    x: -71.0
    y: 85.0
    z: -31.0
    pitch: 0.0
    yaw: 0.0
  effect: particle
  head: false
  particle:
    particle: campfire_cosy_smoke
    shape: line
    color: '#0071FD'
    direction: 0.0;1.0;0.0
    speed: 0.2
    amount: 0
    length: 1
```
![smokejet](https://user-images.githubusercontent.com/51405665/209654786-ca148692-1177-4d80-a465-09d5acc978fc.gif)

---
```yaml
testproj:
  location:
    ==: org.bukkit.Location
    world: world
    x: -71.0
    y: 85.0
    z: -31.0
    pitch: 0.0
    yaw: 0.0
  effect: particle
  head: false
  particle:
    particle: cloud
    shape: line
    color: '#0071FD'
    direction: 0.0;1.0;0.0
    speed: 0.2
    amount: 1
    length: 5
```
![circle](https://user-images.githubusercontent.com/51405665/209655323-649a6b9a-8d94-4d25-9754-c05414e820f0.gif)
