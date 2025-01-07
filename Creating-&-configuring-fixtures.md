# Commands
### Create a fixture
To create a basic fixture, you simply run the command `/rv fixture create <name>`.\
The fixture hovers 2 blocks in front of you, move around to position it. Once you have found the good spot, click and it will stop following you.\
Rememer to run `/rv fixture save` to save your changes after removing a fixture.

### Edit mode
By typing `/rv fixture edit` you will enter edit mode where you can see all of the placed fixtures and their names. Click on any fixture and it will start following you to change its position.\
Creating a new fixture automatically puts you into edit mode.

### Saving fixtures
To save your newly created or updated fixture positions, type `/rv fixture save`. This stores all of the fixtures positions in the config and exits edit mode.\
Alternatively, reload the plugin by typing `/rv reload` to discard any changes.

### Removing fixtures
`/rv fixture remove <name>`\
This removes a fixture from the game. Rememer to run `/rv fixture save` to save your changes after removing a fixture.\
Alternatively, you can delete it from the config and reload the plugin with `/rv reload`.

### Turning a fixture on /off.
`/rv fixture <start/stop> <name>`\
This will turn a fixture "on" or "off". This only means it will show its configured effect, this wil not start any motions or sequences.

### Starting a motion
`/rv fixture startmotion <fixture name> <motion name>`\
Starts the specified motion on the specified fixture.\
Refer to [starting a motion](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-motions#starting-a-motion)

### Stopping a motion
`/rv fixture stopmotion <fixture name>`\
Stops any active motion on the specified fixture.\
Refer to [stopping a motion](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-motions#stopping-a-motion)

### Applying a state
`/rv fixture applystate <stateName> <fixtureName>`\
Applies the settings from the specified state on the specified fixture.
Refer to [applying a state](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-states#applying-a-state)

### Running a sequence
`/rv fixture startsequence <sequenceName> <fixtureName>`\
Starts the specified sequence on the specified fixture.\
Refer to [starting a sequence](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-sequences#starting-a-sequence)

### Stop a sequence
`/rv fixture stopsequence <fixtureName>`\
Stops any active sequence on the specified fixture.\
Refer to [stopping a sequence](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-sequences#stopping-a-sequence)

---

# Config
Examples can be found at the [bottom](https://github.com/madmagic007/RaveVisuals/wiki/Creating-&-configuring-fixtures#config-examples).
To create or modify a fixture, edit `plugins/RaveVisuals/fixtures.yml`

Each root key will be a config section for a new fixture. The name of this key is the name of the fixture.\
An example fixture is as follows:

fixtures.yml:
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

| key      | type       | possible values          | description                                                                                                             |   |
|----------|------------|--------------------------|-------------------------------------------------------------------------------------------------------------------------|---|
| location | sub config | <table><tr><td>key</td><td>type</td><td>possible values</td><td>description</td><td></td></tr><tr><td>==</td><td>/</td><td>/</td><td>This is a parsing key, used internally. DO NOT REMOVE</td><td></td></tr><tr><td>world</td><td>string</td><td>name of the world</td><td>defines what world a fixture is in</td><td></td></tr><tr><td>x</td><td>decimal number</td><td>any minecraft coordinate value</td><td>x location of the fixture</td><td></td></tr><tr><td>y</td><td>decimal number</td><td>any minecraft coordinate value</td><td>y location of the fixture</td><td></td></tr><tr><td>z</td><td>decimal number</td><td>any minecraft coordinate value</td><td>z location of the fixture</td><td></td></tr><tr><td>pitch</td><td>decimal number</td><td>-180 to 180</td><td>pitch of the fixture head</td><td></td></tr><tr><td>yaw</td><td>decimal number</td><td>-180 to 180</td><td>yaw of the fixture head</td><td></td></tr></table>                         | The location & rotation of the fixture                                                                                  |   |
| effect   | string     | "guardian" or "particle" | The effect the fixture will display                                                                                     |   |
| head     | boolean    | true or false            | Shows the "spotlight" texture on the fixture. Recommended to turn off when effect is not guardian or line particle type |   |
| particle | sub config | <table><tr><td>key</td><td>type</td><td>possible values</td><td>description</td></tr><tr><td>particle</td><td>string</td><td>[particle name](https://minecraft.wiki/w/Particles_(Java_Edition))</td><td>when effet is set to &quot;particle&quot;, this particle effect will be used. name is case insensitive, make sure to include the underscores</td></tr><tr><td>shape</td><td>string</td><td>refer to particle shapes below</td><td>shape of the particle effects</td></tr><tr><td>color</td><td>hexadecimal string</td><td>any 6 character hex string. Must start with &#39;#&#39; and encased in quotes</td><td>color of the particle, if the particle supports colors</td></tr><tr><td>direction</td><td>string</td><td>3 decimal numbers seperated by &#39;;&#39;</td><td>direct offset of the particle. When &#39;speed&#39; is defined, particles will have a motion in this offset applied to them</td></tr><tr><td>speed</td><td>decimal number</td><td>any number</td><td>speed the particles will move in</td></tr><tr><td>amount</td><td>positive integer</td><td>any positive number</td><td>although there is no max value, its recommended to not use a too high value. This is the amount of particles that will spawn per step. Keep in mind the particle shapes spawn multiple particles by themselves. its recommended to keep this at 0 for non volumetric intended effects</td></tr><tr><td>length</td><td>positive decimal number</td><td>any positive value</td><td>how long the particle effect is. This key also works for guardian effect type</td></tr></table>                         | Configuration for the particle effect (if effect is set to particle). Only length will also apply to guardian effect    |   |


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
