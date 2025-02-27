# Android API functions
Note: 
- Arguments encased in square brackets "[]" are optional.
- Functions returning an "Error" return a table with a true boolean and an error message as text
- Functions marked as "Requires fuel" will fail if the android has no fuel.


### getState() -> Text
Returns one of the following depending on what the android is doing:
- idle: If the android is doing nothing
- attacking: If the android is attempting to kill a mob
- breakingBlock: If the android is attempting to break a block
- usingBlock: If the android is attempting to use (right click on) a block
- usingEntity: If the android is attempting to use an entity
- movingToBlock: If the android is moving to a position
- movintToEntity: If the android is moving to an entity


### getSelf() -> Table
Returns a table containing the following:
- uuid: The android's universally unique identifier
- name: The android's entity name or a custom name if the android has one
- posX: The android's X coordinate in the world
- posY: The android's Y coordinate in the world
- posZ: The android's Z coordinate in the world
- health: The android's current health


### attack(Text entityUUID) -> Error | Requires fuel
Moves to and attacks the entity until it is dead.

Errors if
- The entity is dead or does not exist.


### goto(Text entityUUID) -> Error | Requires fuel
Moves to the entity until it is within 2 blocks distance.

Errors if 
- The entity is dead or does not exist.


### moveTo(Num x, Num y, Num z) -> Error | Requires fuel
Moves to the x y z coordinates.

Errors if 
- The position is outside the world build limit.


### breakBlock(Num x, Num y, Num z) -> Error | Requires fuel
Moves to and breaks the block at x y z coordinates.

Does nothing if the block at x y z is air or unbreakable

Errors if 
- The position is outside the world build limit.
- The distance to the position exceeds 100 blocks.


### useBlock(Num x, Num y, Num z) -> Error | Requires fuel
Moves to and uses (right clicks on) the block with the item in the android's main hand

Errors 
- The position is outside the world build limit.
- The distance to the position exceeds 100 blocks.


### useEntity(Text entityUUID) -> Error | Requires fuel
Moves to and uses (right clicks on) the entity with the item in the android's main hand

Errors if 
- The entity is dead or does not exist


### pickup(Text itemEntityUUID) -> Error
Equips item from the ground into the android's main hand

Errors if 
- The item does not exist
- The item is not within 2 blocks
- The android already has an item in its main hand


### dropHeldItem() -> Error
Drops the item in the android's main hand

Errors if
- The android's main hand is empty


### stashHeldItem(Num index) -> Error
Stashes the item in the android's main hand at the index.

Errors if
- The android's main hand is empty
- The index is outside 0 and 9
- There is already an item stashed at the current index


### equipFromStash(Num index) -> Error
Removes the item from the android's stash and equips it in the android's main hand.

Errors if
- The android's main hand is occupied
- The index is outside 0 and 9


### getItemInStash(Num index) -> Table or Text
Returns the name of the item in the stash at index and false if the item is not air

Errors if
- The index is outside 0 and 9


### refuel([Num amount]) -> Table or Error
Uses the item held in the android's main hand for fuel. (if it is redstone or redstone based like redstone blocks)
If amount is not nil then only uses the amount specified

Returns a table containing a false boolean and the new fuel level as text

Errors if
- The android's main hand is empty
- The held stack cannot be used for fuel


### getFuelLevel() -> num
Returns the android's stored fuel as an integer


### getClosestPlayer() -> Table
Attempts to find a player within 100 blocks

Returns an empty table if no player is found.

Returns a table with the following values:
- uuid: The player's universally unique identifier
- name: The player's name
- posX: The player's X coordinate in the world
- posY: The player's Y coordinate in the world
- posZ: The player's Z coordinate in the world
- health: The player's current health


### getNearbyMobs([Text type]) -> List
Returns a list of every mob found within a square radius of 10 with the following values:
- uuid: The mob's universally unique identifier
- name: The mob's name
- posX: The mob's X coordinate in the world
- posY: The mob's Y coordinate in the world
- posZ: The mob's Z coordinate in the world
- health: The mob's current health IF the mob has health

If type is not nil then only entities where type fits within the entity's internal name (e.g "minecraft:creeper") are returned.

The parameter "type" only has to fit within a slice of an entity's "Type", so the following examples are acceptable:
- "minecraft:creeper"
- "minecraft"
- "zombie"
- "aft:zom"


### getClosestMob([[Text type]) -> Table
Returns a table of the closest mob found within a square radius of 10 with the following values:
- uuid: The mob's universally unique identifier
- name: The mob's name
- posX: The mob's X coordinate in the world
- posY: The mob's Y coordinate in the world
- posZ: The mob's Z coordinate in the world
- health: The mob's current health IF the mob has health

Returns an empty table if no mob is found.
Also read getNearbyMobs() for more info on "type"


### getGroundItems([Text type], [Num max]) -> List
Returns a list of all items within a square radius of 5 with the following values:
- uuid: The item's universally unique identifier
- name: The item's name
- posX: The item's X coordinate in the world
- posY: The item's Y coordinate in the world
- posZ: The item's Z coordinate in the world


### getBlocksOfType(Text type) -> List
Returns a list of tables with x y z coordinates for blocks that match the type, can be seen by the android and are within 10 blocks distance.

An android can "see" a block if
- The block has an exposed side (An adjacent non solid block)
- The android can draw a line from its eye position to any adjacent block that is non solid


### sendChatMessage(Text message)
Sends a chat message to all players within a 50 block radius prefixed with the android's name