Scenarios are used to automate fixtures. You can schedule multiple effects or motions to run sequentially all automatically.

# Config
To create scenarios, edit `scenarios.yml` config file. Make individual scenarios structured like following:  
(Note, all keys/values must be lower case, except for scenario names)

```yaml
scenarioname:
  0:
    delay: 0
    fixturename:
      motion: motionname
  1:
    delay: 100
    groupname:
      motion: motionname2
      effect: particle
  2:
    delay: 200
    fixturename:
      active: false
    groupname:
      active: false
```
This example scenario called `scenarioname` executes the indexed sections sequentially after a delay of `delay` in ticks:
* Immediately it starts the motion `motionname` for fixture with name `fixturename`.
* 100 ticks later it changes the effect of all the fixtures in group with name `groupname` to `particle` **and** sets the motion to `motionname2`.
* Another 200 ticks later (after the last section has executed) it sets the `active` value of both all fixtures in group with name `groupname` and the fixture named `fixturename` to `false` which means to turn off.

---
### Delay:
Integer value in ticks it will wait before executing this section.

## Available options for both individual fixtures and groups:
Multiple groups and multiple fixtures can be targeted at the same time, do so by creating a sub section with the key being the name of the group or fixture and defining any of the below values.

### Active
Boolean value, if set to `true` it turns the fixture(s) on without any motion in its default direction. If set to `false` it will turn it off, stop any ongoing motion and reset it to its default orientation.

### Motion
String value, case sensitive name of the motion you wish to apply. Will start the motion sequence from the very beginning.

### Color
Hex string value of the color to change the beam to, if the effect is particle and the particle supports color changing, will be ignored otherwise.

### Effect
Changes beam type between `guardian` or `particle` by specifying either.

---

# Commands

### Running a secenario
`/sv scenario run scenarioname`
Runs the secified scenario from position 0. Multiple scenarios can run at the same time, so try to not run the same scenario twice without it completing or any other scenarios that target the same fixtures as it could have some undesirable effects.  
Note: after a scenario has finished running, everything will remain as is after the last step, it will not reset to how it was before the first step.