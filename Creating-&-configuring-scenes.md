# Commands

### Running a secene
`/rv scene run <sceneName>`\
Runs the secified scene from position 0.\
Multiple scenes can run at the same time, so try to not run the same scene twice without it completing or any other scenes that target the same fixtures as it could have some undesirable effects.

### Stopping a scene
`/rv scene stop <sceneName>`\
Stops the specified scene from running.\
Note: after a scene has finished running, everything will remain as is after the last step, it will not reset to how it was before the first step. Consider creating a default state to apply after scenarios to reset the fixtures.

# Config
To create scenes, edit `plugins/RaveVisuals/scenes.yml`.\
Each root key is a new scene.\
Make individual scenes structured like following:

```yaml
exampleScene1:
  repetitions: 5
  scene:
    0:
      delay: 0
      exampleFixture1:
        motion: motionName1
      vars:
        exampleMotionSpeed: 10
    1:
      delay: 100
      exampleGroup1:
        motion: motionName2
        effect: particle
    2:
      delay: 50
      exampleFixture1:
        state: idleState
      exampleGroup1:
        state: idleState
      vars:
        exampleMotionSpeed: 20
    3:
      delay: 200
      exampleFixture1:
        enable: false
      exampleGroup1:
        enable: false
```
This example scene called `exampleScene1` executes the indexed sections under `scene` sequentially after a delay of `delay` in ticks:
* Immediately it starts the motion `motionName1` for fixture with name `fixtureName1`. It also changes the value of `exampleMotionSpeed` var to 10.
* 100 ticks later it changes the effect of all the fixtures in group with name `groupName1` to `particle` **and** starts motion with name `motionName2`.
* 50 ticks later it applies state with name `idleState` to fixture with name `fixtureName1` and all fixtures in group with name `groupName1`. It also changes the value of `exampleMotionSpeed` var to 20.
* 200 ticks later it sets the `enable` value of both all fixtures in group with name `groupname` and the fixture named `fixturename` to `false` which means to turn off.\
This will be looped 5 times, after wich it stops execution.


### repetitions:
Integer value defining how many times it loops. Set to 0 to run indefinetly untill stopped externally.

### delay:
Integer value in ticks it will wait before executing this section.

## Available options for both individual fixtures and groups:
Multiple groups and multiple fixtures can be targeted at the same time, do so by creating a sub section with the key being the name of the group or fixture.\
The structure of each of these fields is either `state:` followed by the name of a defined state in `states.yml` **or** it can be structured just like a state.

## Setting vars
In each step, you can also change vars.\
Do so by using the `vars` key and listing the names of any vars and their new value.\
You can also reference the name of another var as the value.