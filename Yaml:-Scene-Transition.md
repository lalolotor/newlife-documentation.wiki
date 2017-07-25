# Members

## `condition`
**Required**

A condition determining whether the scene transition will take place when the action is taken

## `type`
**Required**

An identifier for the scene being transitioned into
### Values:
* `HOME_DATE`
* `STANDING_MAKEOUT`
    * Must always be specified as a sub-scene (with a `returningId`)

## `maleNpcs`
A list of all male NPCs which will be brought from this scene into the next scene
### Members
* `id`
  * The id expected from the next scene for the male NPC
* `npc`
  * The name of the variable of the male NPC to bring into the next scene

## `femaleNpcs`
A list of all male NPCs which will be brought from this scene into the next scene.  Members are the same as for [`maleNpcs`](#maleNpcs).

## `returningId`
If specified, the scene transition will be a sub-scene, meaning that when the sub-scene ends, the player will be returned to this scene.  Takes an action [`id`](./Yaml:-Action#id) which should be the action the player returns to this scene at

## `location`
The location the next scene should take place at.  Usually used during sex scenes.

### Members
* `wall`
  * **Required**
  * The text that should appear whenever the wall is referenced
* `floor`
  * **Required**
  * The text that should appear to describe the floor
* `hasBed`
  * **Required**
  * Whether or not this location has a bed available
* `isOutside`
  * **Required**
  * Whether the current location is outside
  * Mostly used to determine if the floor should be referred to as a "floor" or as the "ground"
* `useCurrentLocation`
  * May take a condition
  * If specified as true, none of the above members are required, and instad, the current location will be used in the next scene
