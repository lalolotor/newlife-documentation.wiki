# Members

## `textId`
**Required**

This is the name of the Velocity file which contains the introductory text for the scene.  This is the text that will first appear whenever the scene is activated.

## `effects`
This is a list of effects which should happen when the scene first opens.  Effects may have conditions which determine whether or not they should be applied.
### Members
* `effect`
  * **Required**
  * This is the actual function call which will be made when the effect is applied.
* `condition`
  * The condition determining whether or not the effect should actually be applied.

## `followupActions`
**Required**

This is a hash of the actions which can be made when the scene is first entered.  Each action in the hash may make reference to a function call which resolves to a boolean, determining whether or not the action should appear.  If no function call is specified, the action will always appear.