The `areas.yml` file defines the areas in your game world and the relationships between them.

## Data Fields

**Each area in the array** has the following fields:

|Key|Description|
|-|-|
|`id`|Area ID, which must be all lowercase letters and dashes|
|`name`|Area name in title case. This name appears at the top of the terminal when the player is in the area.|
|`tags`|**Optional**. Array of [tags](https://github.com/victorysoftworks/crypt/wiki/Tags) the area starts the game with.|
|`light`|Set to `true` if the area is lit; `false` otherwise|
|`description.initial`|The description to be shown to the player the first time she enters an area. This description is not shown again unless the player uses the `LOOK` command or the room's `visited` status is reset by a game event.|
|`description.repeat`|A shorter description to be shown to the player on subsequent visits to the area|
|`decoration`|**Optional**. Array of nouns representing mundane objects in the area the player can inspect (but not take). These nouns typically appear in the area description and the player will likely try to interact with them, but are not significant enough to be represented as actual props or items. Using decoration nouns can help the world feel more reactive to the player and cut down on immersion-breaking `Unknown command`/`There's nothing like that here` messages. If the player uses the `LOOK [NOUN]` command, she will get a message saying `You don't notice anything remarkable`. If she tries the `TAKE [NOUN]` command, she will get a message saying `You feel like this won't help you on your journey`. If she tries to apply a verb to one of the nouns, like `KICK [NOUN]`, she will get that same message. These messages can be configured in [`config.yml`](https://github.com/victorysoftworks/crypt/wiki/Configuration).|
|`ambience`|Array of one-sentence ambient descriptions shown at random to the player. The chance an ambient description will be shown is defined in [`config.yml`](https://github.com/victorysoftworks/crypt/wiki/Configuration). Ambient descriptions should be limited to intangible details (sounds, scents, taste), or distant/fleeting events—the player should not be confused into thinking that there is something new to be interacted with in the area. Aim for 2-3 ambient descriptions per area, more for areas the player must pass through regularly.|
|`exits`|Defines the area's exits. Valid directions are `exits.north`, `exits.south`, `exits.east`, `exits.west`, `exits.up`, and `exits.down`.|
|`exits.[direction].destination`|ID of area to which the exit leads. This area must be defined in `areas.yml`.|
|`exits.[direction].description.initial`|As `description.initial`. Be sure to always include the cardinal direction in an exit's description so the player knows what command to type.|
|`exits.[direction].description.repeat`|As `description.repeat`. Be sure to always include the cardinal direction in an exit's description so the player knows what command to type.|
|`exits.[direction].locked`|**Optional**. If true, the player cannot pass through the exit. If she tries to move in the exit's direction, she will be shown the message defined in `lockedMessage`.|
|`exits.[direction].locked`|Required if `locked` is `true`. Message to show the player when she tries to move through the locked exit.|

## Example

```yaml
###############################################################################
# 1. Barrow Entrance
###############################################################################

- id: barrow-entrance
  name: Barrow Entrance
  tags:
    - desecrated
  light: true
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
        initial: An iron trap door leading down is set into the dirt covered by thorny black vines.
        repeat: A trap door leading down is set into the dirt.
      locked: true
      lockedMessage: The trap door is barred from the other side.

###############################################################################
# 2. Barrow Mound
###############################################################################

- id: barrow-mound
  name: Barrow Mound
  # etc ...
```