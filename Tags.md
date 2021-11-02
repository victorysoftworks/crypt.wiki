* All entities in the game world can have any number of **tags**. This includes the player, areas, props, and items.
* Tags can be defined in an adventure's data files or added/removed as a result of game events.
* Tags are descriptors that are added to an entity to track some information about it. These descriptors must be lowercase letters and dashes only, such as `cursed` or `seen-dwarf-axe-thrower`.
* Tags do not have any behavior on their own. Instead, game events can use tags to conditionally execute only if certain entities have (or lack) specific tags. For example, you could design an event that only executes when the player enters the chapel area while she has the `cursed` tag.
* Tags can be used to emulate "status effects" common in both tabletop and computer roleplaying games.
* Tags are internal to the game engine and never visible to the player.