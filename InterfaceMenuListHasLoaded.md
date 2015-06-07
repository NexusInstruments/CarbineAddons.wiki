An event fired by the game system to indicate that the Interface Menu has loaded.

This event is typically subscribed to by add-ons to fire events which include the add-on onto the interface menu and update it.

```lua
  Apollo.RegisterEventHandler("InterfaceMenuListHasLoaded", "OnInterfaceMenuListHasLoaded", self)
```