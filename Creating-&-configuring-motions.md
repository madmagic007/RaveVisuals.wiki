# Commands

### Starting a motion
`/rv (fixture/group) startmotion <fixture/group name> <motion name>`\
Starts the specified motion on the specified fixture or group.\
Starting a motion on a fixture or group that is already running a motion, stops the previous motion and starts the new one.\

### Sopping a motion
`/rv (fixture/group) stopmotion <fixture/group name>`\
Stops any active motion on the specified fixture or group.\
If a motion is started on a group and stopped on an individual fixture, only that fixture will stop, the other keep running.\
Stopping a fixture or group itself (`/sv (fixture/group) stop <fixture/group name>`), will also stop the sequence on it from running.

# Config
To create motions, edit `plugins/RaveVisuals/motions.yml`.\
Each root key is a new motion.\
Make individual motions structured like following:

```yaml
motionname:
  delay: 10
  relative: false
  motion:
  - 45 45
  - 45 -45
  - -45 -45
  - -45 45
```
This creates a square motion.

### Delay
Time it takes in ticks to move between each of the individual angles. This value also means the amount of steps it will perform in between each of the angles (one step every tick).

### Relative
If set to false, the listed angles will be absolute positions. If set to true, the listed angles will be relative to the direction the fixture is currently facing by adding the values. Eg: `0 + 45 = 45` `180 + -45 = 135`

### Motion
Must be a list containing direction values, yaw and pitch separated by a space. Values range from -180 to 180.