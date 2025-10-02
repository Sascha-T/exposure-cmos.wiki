Controls a Camera Stand which may be placed upon it.
Has the following methods:

* `isPresent(): boolean` Returns whether a camera stand is presently attached
* `isMalfunctioned(): boolean` Returns whether stand has malfunctioned
* `getYaw(): double` Returns the yaw of the attached camera stand
* `getPitch(): double` Returns the pitch of the attached camera stand
* `setYaw(double): boolean` Sets the yaw of the camera stand
* `setPitch(double): boolean` Sets the pitch of the camera stand
* `trigger(): boolean` Attempts to trigger the camera on the stand (false if no stand attached)
* `canTrigger(): boolean` Checks whether it is possible to trigger the camera (conditions depend on camera)
* `getAvailableShutterSpeeds(): string[]` Returns all available shutter speeds (in " notation) of the attached camera or nil
* `getShutterSpeed(): string` Returns current shutter speed or nil
* `setShutterSpeed(string)` Sets shutter speed of attached camera
* `getFocalRange(): [int, int]` Returns minimum and maximum focal range
* `getZoom(): double` Gets the current camera zoom (-1 if no camera/stand)
* `setZoom(double): boolean` Sets the current zoom (false if no camera/stand)
* `setFlash(int): boolean` Very finnicky (0 = off, 1 = on, 2 = auto), (false if no camera / stand)
* `getFlash(): string` Returns current flash state
* `fix(): boolean` Fixes malfunctioning camera (false if no camera/stand)

* `attachEvents(): boolean` Attached to yaw/pitch events, false if no stand
* `detachEvents()` Detaches from yaw/pitch events

This peripheral emits: 
* `stand_controller_rotation (string side, double yRot, double xRot)` yRot is yaw in degrees (0 south, 90 west, 180 north, 270 east), xRot is pitch in degrees (90 down, -90 up)