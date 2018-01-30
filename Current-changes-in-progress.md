* GMUI_Create() Now has a new first parameter for the object to use to create the new GMUI grid instance, which should now be called outside of the object
* GMUI_CreateEvent() Can be used instead if you prefer the old method of creating an object for each interface
* GMUI_GridDraw() has changed to GMUI_DrawEvent()
* Group, Menu, and Popup settings can now all be called anywhere in the interface after created
* Layer is no longer needed when creating controls or groups.
* The active layer is set to a new layer, or by calling GMUI_SetOnLayer()
* Bugfix: Incorrect scaling offset on group spritemap
* Positioning a control in a group will now stay relative to the group position
* Added option to 'consume' mouse event by clearing the state after clicking a GMUI control

