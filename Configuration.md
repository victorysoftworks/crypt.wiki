The `config.yml` file defines your adventure's metadata and game configuration data.

## Data Fields

|Key|Description|
|-|-|
|`id`|Adventure ID, which must be all lowercase letters and dashes|
|`name`|Adventure name in title case|
|`description`|One-sentence description of the adventure with period at the end|
|`author`|Name of adventure author|
|`version`|Adventure version—use semantic versioning|
|`year`|Adventure release year|
|`color`|Default terminal color, either `green` or `amber`|
|`maxScore`|Maximum number of points the player can potentially earn in the adventure|
|`startingArea`|ID of the area in which the player starts the adventure—area must be defined in [`areas.yml`](https://github.com/victorysoftworks/crypt/wiki/Areas)|
|`startingItems`|Array of item IDs representing the player's starting inventory—items must be defined in `items.yml`. Use `[]` if player starts with no items.|
|`startingTags`|Array of [tags](https://github.com/victorysoftworks/crypt/wiki/Tags) the player starts the adventure with. Use `[]` if player starts with no tags.|
|`light`|Turns of light the player starts the game with|
|`lightOnMessage`|Message to show when the player's light source turns on|
|`lightOffMessage`|Message to show when the player's light source turns off|
|`lowLightRemainingMessage`|Message to show when the player's light source is running low|
|`darkAreaDescription`|Area description to use when the player is in darkness|
|`darknessDeathMessage`|Message to show when the player attempts to move while in darkness|
|`ambientChance`|Percent chance each turn an area will show one of its ambient descriptions, chosen randomly|
|`lookDecorationMessage`|Message to show when the player uses the `LOOK` command with one of an area's [decorative nouns](https://github.com/victorysoftworks/crypt/wiki/Areas#data-fields)|
|`interactDecorationMessage`|Message to show when the player tries to take or interact with one of an area's decorative nouns|
|`gameOverMessage`|Message to show when the player loses the game|
|`victoryMessage`|Message to show when the player wins the game|

## Example

```yaml
id: crypt
name: Colossal Crypt Adventure
description: Descend into a vast necropolis in search of occult artifacts that will make you a sorceress of unrivaled power.
author: Victory Softworks
version: 1.0.0
year: 1977
color: green
maxScore: 350
startingArea: barrow-entrance
startingItems:
  - crow-skull
  - onyx-ring
startingTags: []
light: 10000
lightOnMessage: Your ankh glows in the darkness.
lightOffMessage: Your ankh dims itself.
lowLightRemainingMessage: The magic of your ankh of light grows faint.
darkAreaDescription: It is pitch black. You are likely to fall into a pit.
darknessDeathMessage: You stumble into a pit lined with poison-tipped spikes!
ambientChance: 10
lookDecorationMessage: You don't notice anything remarkable.
interactDecorationMessage: You feel like this won't help you on your journey.
gameOverMessage: You died.
victoryMessage: Victory achieved! The power of the Mother Witch is yours!
```
