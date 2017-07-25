# Members

## `playerOutfit`
### Values:
* `CASUAL`
* `GOING_OUT`
* `NIGHTWEAR`
* `BUSINESS`
* `SEXY_NIGHTWEAR`
* `ATHLETIC`
* `WEDDING`

## `maleNpcs`
A list of [Male NPCs](./Classes:-Male-NPC) that will appear in the scene.
### Members
* `id`
  * This is the name of the variable at which a given NPC will be available at
* `outfit`
  * Can take values identical to [`playerOutfit`](#playerOutfit)

## `femaleNpcs`
A list of [Female NPCs](./Classes:-Female-NPC) that will appear in the scene.
Members are identical to those of [`maleNpcs`](#maleNpcs)

## `location`
* Usually used during sex scenes
### Members
* `wall`
  * The text that should appear whenever the wall is referenced
* `floor`
  * The text that should appear to describe the floor
* `hasBed`
  * Whether or not this location has a bed available
* `isOutside`
  * Whether the current location is outside
  * Mostly used to determine if the floor should be referred to as a "floor" or as the "ground"
