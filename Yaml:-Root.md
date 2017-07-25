# Members

## `xmlFileName`
This is the name of the Velocity file which contains the text for the scene.

## `sceneDescriptionTextId`
This is the name of the Velocity XML element which contains the description of the scene.

## [`testingInfo`](./Yaml:-Testing-Info)
This is the [player](./Classes:-Player), [NPC](./Classes:-NPC), and location information used in testing the scene using Testing mode.

## [`intro`](./Yaml:-Intro)
This is the first block of text that will be rendered when the scene is first entered.

## `defaultActions`
This is a hash of actions that are most commonly used in the scene.  Each action in the hash may make reference to a function call which resolves to a boolean, determining whether or not the action should appear.  If no function call is specified, the action will always appear.

This can be easily referenced from within any action with the `useDefaultActions` flag.

## [`actions`](./Yaml:-Actions)
This is the list of all possible actions that can be taken within the scene.  Each action describes an item that can appear in the action area of the game window during the scene.

## [`maleNpcActions`](./Yaml:-Male-Npc-Actions)
This is the list of all possible actions a [male NPC](./Classes:-Male-NPC) can take during the course of the scene.  Actions must specify that the active male NPC can take an action in order for these to become applicable.