Motions are what makes the fixtures move around. Only changes the direction the head is facing (if head is enabled) and the direction of the beam if effect is set to `guardian` or shape is set to `line`.

# Config
To create motions, edit `motions.yml` config file.
Make individual motions structured like following:
(Note, all keys/values must be lower case, except for motion names)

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
Must be a list containing direction values, yaw and pitch separated by a space. Either can be in range of -190 to 190 including 0.