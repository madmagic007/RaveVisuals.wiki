Grouping fixtures allows you to toggle (motions) on and off for a bunch of fixtures at once.

# Commands

### Create
`/sv group create <group name> <fixture name(s)>`  
Creates a group with name `<group name>`. Optionally append fixture name(s) to add them to the group immediately.

---
### Delete
`/sv group delete <group name>`

---
### Adding fixtures
`/sv group addfixture <group name> <fixture name(s)>`  
Adds the mentioned fixtures to the mentioned group.

---
### Removing fixtures
`/sv group removefixture <group name> <fixture name(s)>`

---

### Turning groups on / off
`/sv group <start/stop> <groupname>`

---
### Starting motion for group
`/sv group <startmotion/stopmotion> <group name> <motion name>`
Only when starting a motion must a motion name be specified.

---
# Config
Groups can be created and modified all from within the config without the need for commands.  
To create or modify a group, edit `groups.yml` config file and make sure it is structured like following:

```yaml
groupname1:
   - fixturename1
   - fixturename2
   - ...
groupname2:
   - fixturename2
   - fixturename3
   - ...
```

Fixture and group names are case sensitive. Fixtures can be in multiple groups at the same time.