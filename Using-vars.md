# Commands

### Setting a var
`/rv var set <name> <value>`\
Changes the value of the named var.\
The value can be any number, even decimals.\
The value can also be the name of a different var, this will not be a permanent reference to the targetter var, only the current value of it will be applied.

### Getting a var
`/rv var get <name>`\
Prints the valued of the named var to chat.

# Config
To create vars, edit `plugins/RaveVisual/vars.yml`.\
Each root key is a new var.\
Define vars like following example:

```yaml
varA: 12
varB: 5.3
squareMotionDelay: 10
exampleVar: varA
```

# Usage of vars
Every number value in any config, instead of typing the number, you can also type the name of a var.\
Example:

Default:
```yaml
squareMotion:
  delay: 10
  relative: false
  motion:
  - 45 45
  - 45 -45
  - -45 -45
  - -45 45
```

Using vars:
```yaml
squareMotion:
  delay: squareMotionDelay
  relative: false
  motion:
  - 45 45
  - 45 -45
  - -45 -45
  - -45 45
```

Or

Default:
```yaml
centerSpot:
  location:
    ==: org.bukkit.Location
    world: world
    x: 480.5
    y: 67.2
    z: 94.3
    pitch: 0.0
    yaw: 180.0
  effect: guardian
  head: true
  particle:
    particle: "dust"
    shape: line
    color: '#0071FD'
    direction: 0.0;0.0;0.0
    speed: 0.0
    amount: 0
    length: 16.0
```

Using vars:
```yaml
centerSpot:
  location:
    ==: org.bukkit.Location
    world: world
    x: 480.5
    y: 67.2
    z: 94.3
    pitch: 0.0
    yaw: 180.0
  effect: guardian
  head: true
  particle:
    particle: "dust"
    shape: line
    color: '#0071FD'
    direction: 0.0;0.0;0.0
    speed: speedVar
    amount: amtVar
    length: lengthVar
```


Using vars, you can use the `/rv var set` command to chang the value of a var, this would update the value live, everything that is actively using the value will get updated instantly.\
In the above motion example, changing the `squareMotionDelay` var would instantly change the speed of any fixtures running the `squareMotion` motion.

# Exceptions
Vars can be used where any numerical value is used, with exception of:
* Any field in the location field of fixtures
* Any field that contains 2 numbers in one value, such as `rotation` for states, `direction` for the particle in fixtures, motion entry in motions, ...