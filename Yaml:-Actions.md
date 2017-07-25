# Members

## `id`
**Required**

This is the unique identifier of the action, and is how the action is referenced elsewhere in [`followUpActions`](#followUpActions)

## `shortDesc`
**Required**

This is the short description of the action, which is what displays in the action section (left bottom) of the game window.
This may either be the text of the description or the name of the Velocity XML element which contains the text.

## `longDesc`
**Required**

This is the long description of the action, which is what displays in the descriptive section (middle bottom) of the game window when the action is selected, before it is taken.  This may either be the text of the long description or the name of the Velocity XML element which contains the text.

## `textId`
**Required**

This is the name of the Velocity XML element which contains the text that will be rendered when this action is taken.

## `followUpActions`
**Required -- unless [`useDefaultActions`](#useDefaultActions) is specified as true**

This is a hash of the actions which can be made after the action is taken.  Each action in the hash may make reference to a function call which resolves to a boolean, determining whether or not the action should appear.  If no function call is specified, the action will always appear.

## `finishScene`
This can take a function call that, if true, means that this scene will end after the action is taken.

## `useDefaultActions`
This can take a function call that, if true, means that the actions available after this action is taken will be the [`defaultActions`](./Yaml:-Intro#defaultActions)

## `allowNpcActions`
This can take a function call that, if true, means that the active male NPC will take an action following this one, from the available [`maleNpcActions`](./Yaml:-Male-Npc-Actions)

## `effects`
This is a list of effects which should happen when the action is taken.  Effects may have conditions which determine whether or not they should be applied.
### Members
* `effect`
  * **Required**
  * This is the actual function call which will be made when the effect is applied.
* `condition`
  * The condition determining whether or not the effect should actually be applied.

## [`sceneTransition`](./Yaml:-Scene-Transition)
If a `sceneTransition` is specified, it means that this scene will be left, and another scene started.  If `returningId` is specified in the transition, then the scene transitioned into will be a sub-scene, and upon the sub-scene ending, the player will be returned to this scene.
