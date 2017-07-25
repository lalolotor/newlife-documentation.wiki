
# Character
## Base (doesn't extend anything)

### Actions
#### These are functions that don't return any value, but are used to change the state of the character, such as by increasing alcohol or arousal

* `addAlcoholLarge() => void`
* `addAlcoholMed() => void`
* `addAlcoholSmall() => void`
* `addArousalHuge() => void`
* `addArousalLarge() => void`
* `addArousalMedium() => void`
* `addArousalSmall() => void`
* `addArousalTiny() => void`
* `clearAlcohol() => void`
* `reduceAlcoholLarge() => void`
* `reduceAlcoholMed() => void`
* `reduceAlcoholSmall() => void`
* `reduceArousalHuge() => void`
* `reduceArousalLarge() => void`
* `reduceArousalMedium() => void`
* `reduceArousalSmall() => void`
* `reduceArousalTiny() => void`
* `stripNaked() => void`

### Getters
#### These functions return human-readable data from the character

* `getAge() => string`
* `getDescription() => string`
* `getEyeColour() => string`
* `getHairColour() => string`
* `getName() => string`
* `getRace() => string`
* `getSkinColour() => string`

### Conditions
#### These functions are used to get conditional information. They return `true` or `false` -- think of this like them saying yes and no

* `isArousalClose() => boolean`
* `isArousalComfort() => boolean`
* `isArousalEnjoy() => boolean`
* `isArousalOrgasm() => boolean`
* `isDrunk() => boolean`
* `isMaxDrunk() => boolean`
* `isNaked() => boolean`
* `isVeryDrunk() => boolean`

### Metadata
#### These are used for getting data about the core character object

* `getId() => Integer`