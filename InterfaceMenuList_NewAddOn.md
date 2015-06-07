Raises an event to the interface menu to indicate that a new add-on should be added. 
  ```lua
  Event_FireGenericEvent("InterfaceMenuList_NewAddOn", AddonName, {PressFunction, Tooltip, SpriteImage})
  ```

Parameter     | Required | Type    | Description
------------- | -------- | ------- | -----------
AddonName     | Yes      | String  | The name of your add-on.
PressFunction | No       | String  | Function name to be invoked when the button is pressed. If `nil`, then nothing happens.
Tooltip       | No       | String  | Tooltip text to display when hovered on.  Can be `nil`.
SpriteImage   | No       | String  | The asset name to use for the button image. If `nil`, then the first letter of the AddonName will be used.

This is typically fired in the event handler that is subscribed to the [[InterfaceMenuListHasLoaded]] event.