The `areas.yml` file defines the areas in your game world and the relationships between them.

## Data Fields

**Each area in the array** has the following fields:

|Key|Description|
|-|-|
|`id`|Area ID, which must be all lowercase letters and dashes|
|`name`|Area name in title case. This name appears at the top of the terminal when the player is in the area.|
|`description.initial`|The description to be shown to the player the first time she enters an area. This description is not shown again unless the player uses the `LOOK` command or the room's `visited` status is reset by a game event.|
|`description.repeat`|A shorter description to be shown to the player on subsequent visits to the area|

## Example

```yaml
###############################################################################
# 1. Barrow Entrance
###############################################################################

- id: barrow-entrance
  name: Barrow Entrance
  description:
    initial: The barrow entrance is dark and damp. Cobwebs drift on the chilly breeze.
    repeat: The barrow entrance is dark and damp.
  decoration:
    - cobwebs
    - webs
  ambience:
    - Wailing issues from the mouth of the barrow.
    - Rattling bones echo from somewhere in the distance.
  exits:
    north:
      destination: barrow-mound
      description:
        initial: A tunnel leads north into the mouth of the barrow.
        repeat: A tunnel leads north.
    down:
      destination: catacombs-landing
      description:
        initial: An iron trap door is set into the dirt covered by thorny black vines.
        repeat: A trap door is set into the dirt.
      locked: true
      lockedMessage: The trap door is barred from the other side.
```