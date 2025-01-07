States are collections of settings for fixtures, which can be applied to given fixtures or groups.

# Commands

### Applying a state
`/rv fixture applystate <stateName> <fixtureName>`\
Applies the settings from the specified state on the fixtures in the specified group.

`/rv group applystate <stateName> <groupName>`\
Applies the settings from the specified state on the specified fixture.

# Config
To create states, edit `plugins/RaveVisual/states.yml`.\
Each root key is a new state.\
Make individual states structured like following examples:

```yaml
idleState:
  enable: false
  rotation: -180 45

guardianSquareMotion:
  enable: true
  motion: square
  effect: guardian

particelLR:
  enable: true
  motion: leftRight
  effect: particle
  particle: dust
  color: '#0071FD'
```

### Configurable settings:

Each below key is entirely optional. If not defined, the current values of the fixture will remain.
| key      | type               | possible values                                                     | description                                                              |
|----------|--------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------|
| enable   | boolean            | true or false                                                       | turns the fixture on or off                                              |
| motion   | string             | motion names defined in motions.yml                                 | runs the specified motion on the fixture                                 |
| rotation | string             | 2 decimal numbers spaced by a space, ranging from -180 to 180       | the pitch and yaw of the fixture                                         |
| effect   | string             | "guardian" or "particle"                                            | sets the effect type                                                     |
| particle | string             | [particle name](https://minecraft.wiki/w/Particles_(Java_Edition))  | changes the particle type, must use underscores                          |
| shape    | string             | particle shapes, refer to particle shapes                           | changes the shape oft he particle when using particle effect type        |
| color    | hexadecimal string | any 6 character hex string, must start with # and encased in quotes | changes the color of the particle for particles where this is applicable |
| sequence | string             | sequence names defined in sequences.yml                             | runs the specified sequence on the fixture                               |