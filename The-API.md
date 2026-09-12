This is just the documentation on the API used in scripting Androids. This page does not include how to program in Lua or how ComputerCraft works, for information on ComputerCraft take a look at [their wiki](https://tweaked.cc/)

## Android API functions
Note: 
- Arguments encased in square brackets "[]" are optional.
- Functions that take x y z arguments can be supplied a table with these values as well for convenience. 
- Functions that fail in most cases return a table with a true boolean indicating that they failed and an error message.

***

### currentTask()
Returns one of the following depending on what the android is doing:
- idle: If the android is doing nothing
- attacking: If the android is attempting to kill a mob
- breakingBlock: If the android is attempting to break a block
- usingBlock: If the android is attempting to use (right click on) a block
- usingEntity: If the android is attempting to use an entity
- movingToBlock: If the android is moving to a position
- movintToEntity: If the android is moving to an entity

***

### getSelf()
Returns a table containing the following:
- uuid: The android's universally unique identifier
- name: The android's entity name or a custom name if the android has one
- posX: The android's X coordinate in the world
- posY: The android's Y coordinate in the world
- posZ: The android's Z coordinate in the world
- health: The android's current health

***

### attack(Text entityUUID)
Moves to and attacks the entity until it is dead.

Errors if
- The entity is dead or does not exist.

Requires fuel.

***

### goTo(Text entityUUID)
Moves to the entity until it is within 2 blocks distance.

Errors if 
- The entity is dead or does not exist.

Requires fuel.

***

### jump()
Makes the android jump. (this one was added by the fork, it is not in the original mod. i just really wanted it)

Errors if
- The android has no fuel.

Requires fuel.

***

### moveTo(Num x, Num y, Num z)
Moves to the x y z coordinates.

Errors if 
- The position is outside the world build limit.

Requires fuel.

***

### breakBlock(Num x, Num y, Num z)
Moves to and breaks the block at x y z coordinates.

Does nothing if the block at x y z is air or unbreakable

Errors if 
- The position is outside the world build limit.
- The distance to the position exceeds 100 blocks.

Requires fuel.

***

### useBlock(Num x, Num y, Num z)
Requires fuel.

Moves to and uses (right clicks on) the block with the item in the android's main hand

Errors 
- The position is outside the world build limit.
- The distance to the position exceeds 100 blocks.

Requires fuel.

***

### useEntity(Text entityUUID)
Moves to and uses (right clicks on) the entity with the item in the android's main hand

Errors if 
- The entity is dead or does not exist

Requires fuel.

***

### pickup([Text type])
Looks for the closest item on the ground and
equips it into the android's main hand

Errors if 
- No item could be found
- The android already has an item in its main hand

***

### dropItem()
Drops the item in the android's main hand

Errors if
- The android's main hand is empty

***

### storeItem(Num index)
Stashes the android's held item into the slot of index.

Errors if
- The android's main hand is empty
- The index is outside 0 and 8
- There is already an item stored at the current slot

***

### equipSlot(Num index)
Removes the item from the android's inventory and equips it in the android's main hand.

Errors if
- The android's main hand is occupied
- The index is outside 0 and 8

***

### swapHands()
Swaps the android's main hand and off hand items.

***

### getHandInfo(Text handName)
Gets the name and count of the itemStack in the hand.

Valid hand names are:
- "right" or "main"
- "left" or "off"

Errors if:
- handName is invalid.

***

### getSlotInfo(Num index)
Returns the name of the item in the stash at index and false if the item is not air

Errors if
- The index is outside 0 and 9

***

### refuel([Num amount])
Uses the item held in the android's main hand for fuel. (if it is redstone or redstone based like redstone blocks)
If amount is not nil then only uses the amount specified

Returns a table containing a false boolean and the new fuel level as text

Errors if
- The android's main hand is empty
- The held stack cannot be used for fuel

***

### fuelLevel()
Returns the android's stored fuel as an integer

***

### getClosestPlayer()
Attempts to find a player within 100 blocks

Returns an empty table if no player is found.

Returns a table with the following values:
- uuid: The player's universally unique identifier
- name: The player's name
- posX: The player's X coordinate in the world
- posY: The player's Y coordinate in the world
- posZ: The player's Z coordinate in the world
- health: The player's current health

***

### getNearbyMobs([Text type])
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

***

### getClosestMob([Text type])
Returns a table of the closest mob found within a square radius of 10 with the following values:
- uuid: The mob's universally unique identifier
- name: The mob's name
- posX: The mob's X coordinate in the world
- posY: The mob's Y coordinate in the world
- posZ: The mob's Z coordinate in the world
- health: The mob's current health IF the mob has health

Returns an empty table if no mob is found.
Also read getNearbyMobs() for more info on "type"

***

### getBlocksOfType(Text type)
Returns a list of tables with x y z coordinates for blocks that match the type, can be seen by the android and are within 10 blocks distance.

An android can "see" a block if
- The block has an exposed side (An adjacent non solid block)
- The android can draw a line from its eye position to any adjacent block that is non solid

***

### getContainerInfo(Num x, Num y, Num z)
Returns the contents, number of slots and whether the targeted container is locked.
Returns nothing if the targeted block does not have an inventory.

Errors if:
- The target block is out of range
***

### storeHeldItemInContainer(Num x, Num y, Num z, Num slot)
Attempts to store the item the android is holding into the targeted block.
Does nothing if the targeted block does not have an inventory or the slot is blocked or invalid for the held item.

Errors if:
- The target block is out of range

***

### grabItemFromContainer(Num x, Num y, Num z, Num slot)
Attempts to retrieve an item from the targeted block and place it into the android's hand.
Does nothing if the targeted block does not have an inventory or the android is holding an item of a different type already.

***

### sendChatMessage(Text message)
Sends a chat message to all players within a 50 block radius prefixed with the android's name

***

### changeFace(Text faceName)
Changes the android's face texture depending on the face name.
Supplying an invalid face name will return the android's face texture
to the default texture.

Valid faces are:
- "angry"
- "annoyed"
- "happy"
- "sad"
- "woozy"

***

### cancelTask()
Will force the android to stop whatever they are doing and return to
an idle state.

## API Events
Events fired by the mod that an android script can listen for.

### onChatMessage {message, senderName, senderUUID}
Fired when a chat message is sent by an entity within a radius of 50 blocks.