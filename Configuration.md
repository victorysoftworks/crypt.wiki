The `config.yml` file defines your adventure's metadata and game configuration data.

|Key|Description|
|-|-|
|`id`|Adventure ID, which must be all lowercase letters|
|`name`|Adventure name in title case|
|`description`|One-sentence description of the adventure with period at the end|
|`author`|Name of adventure author(s)|
|`version`|Adventure version—use semantic versioning|
|`year`|Adventure release year|
|`color`|Default terminal color, either `green` or `amber`|
|`maxScore`|Maximum number of points the player can potentially earn in the adventure|
|`startingArea`|ID of the area in which the player starts the adventure—area must be defined in `areas.yml`|
|`startingItems`|Array of item IDs representing the player's starting inventory—items must be defined in `items.yml`|
|`startingTags`|Array of [tags](#0) the player starts the adventure with|
|`light`|Turns of light the player starts the game with|
|`lightOnMessage`|Message to show when the player's light source turns on|
|`lightOffMessage`|Message to show when the player's light source turns off|
|`lowLightRemainingMessage`|Message to show when the player's light source is running low|
|`darkAreaDescription`|Area description to use when the player is in darkness|
|`ambientChance`|Percent chance each turn an area will show one of its ambient descriptions, chosen randomly|
|`gameOverMessage`|Message to show when the player loses the game|
|`victoryMessage`|Message to show when the player wins the game|
