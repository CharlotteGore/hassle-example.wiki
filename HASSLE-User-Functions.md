# Hassle User Function

* [Inventory functions](#inventory-functions)
* [Actor/Player control](#actorplayer-control)
* [Script Control](#script-execution-control)
* [Sound and Music](#sound-and-music)
* [Camera control](#camera-control)
* [Screen effects](#screen-effects)
* [Steam](#steam)
* [Hexr](#hexr)

These are the currently implemented user functions in Yorkshire Gubbins v1.5.

## Inventory Functions


### pickup(WorldObject, inventoryItem)

Adds `inventoryItem` to the player's inventory and removes `WorldObject` from the world permanently.

### replace(removeItem, addItem)

Adds `addItem` to the player's inventory and removes `removeItem`.

### destroy(inventoryItem)

Removes `inventoryItem` from the player's inventory.

### give(inventoryItem)

Adds `inventoryItem` to the player's inventory.

### rename(WorldObject, New Name)

Permanently changes the displayed name of `World Object` to `New Name`. This can be a free form string with standard dialogue syntax rules.


## Actor/Player Control

### runAnimation(WorldActor, animationState)

Sets `WorldActor` to `animationState` and waits for this animation to complete before continuing execution. This state will not be persisted in the game state. 

### setAnimationState(WorldActor, animationState)

Sets `WorldActor` to `animationState` and continue executing scripts. This state will be persisted in the game state.

### moveActor(WorldActor, markId)

Asynchronously moves AI enabled `WorldActor` to `markId`.

### moveActorSync(WorldActor, markId)

Moves AI enabled `WorldActor` to `markId` and waits for the character to arrive before continuing script execution.

### faceCharacter(WorldActor, targetObject)

Makes `WorldActor` face `targetObject`

### teleportActor(WorldActor, markId)

Instantly teleports `WorldActor` to `markId`. Mainly used to teleport actors on and off screen when required.


## Script Execution Control

### pause(number)

Waits for `number` seconds before continuing execution.

### runCredits()

Moves to the level in the episode called `credits`.

### goToRoom(roomId, markId)

Loads `roomId` placing the player character at `markId`

### slowFadeToRoom(roomId, markId, duration)

Fade the screen to black over `duration` sections then it is equivalent to  `goTo(roomId, markId)`

### disableAllVerbs()

Really only used for the tutorial, this replaces all verb icons with padlocks and prevents their use.

### enableVerb(talkto|pickup|lookat|open|close|give|use|push|pull)

Enables a disabled verb. 

### triggerComplete(triggerId)

Notify the system that a Hassle Trigger's work is done and that it is safe for save-games to continue from that point. Triggers that do not have a matching `triggerComplete` will cause the script to fail to compile.


## Sound and Music

### playSound(soundId)

Plays a sound asynchronously.

### playSoundSync(soundId)

Plays a sound and waits for the sound effect to finish before continuing execution. 

### museTrigger(triggerId)

Attempts to run a hexMuse transition. Script execution continues regardless. 

### museTriggerSync(triggerId)

Attempts to run a hexMuse transition and waits for the transition to complete before continuing.

### museCut(sourceId)

Plays the default hexMuse section from `sourceId`. This happens immediately.


## Camera Control

### cutToCloseUp(WorldObject, zoomLevel, verticalOffset)

Causes the camera to immediately point at `WorldObject` at `zoomLevel`.

### cutToTracking()

In effect resetting the camera back to its default.

### cutToFraming(WorldObject, WorldObject,  zoomLevel)

Sets the camera to `zoomLevel` and aims the camera in the middle of the referenced `WorldObject`s. You can name as many world objects as you like but ultimately only the left-most and right-most on the screen are used to calculate the camera's target.

### crashZoomToCloseUp(WorldObject, zoomLevel, duration)

Causes the camera to zoom to `zoomLevel` on `WorldObject` over `duration` sections.

### crashZoomToTracking(duration)

Causes the camera to zoom back to the default zoom level for that room over `duration` sections, then normal tracking mode is resumed.

### pushCamera(zoomLevel, duration)

Slowly adjusts the base zoom level to `zoomLevel` over `duration` sections (although normal tracking rules apply so camera attractors will continue to override the base zoom if present).


## Screen Effects

### fadeIn(duration)

Fade the screen from black. Please note that the room should have a tint of 0,0,0 for this to work correctly.

### screenShake(duration), screenShake(duration, intensity)

Causes an asynchronous screen shake. Default intensity is 0.5.

### setAmbientLight(r, g, b)

These are gl style colours, so `r`, `g` and `b` should be floating point numbers between 0 and 1. Causes the ambient light's colour to change.

### resetAmbientLight()

Resets the ambient light for the room to the configured colour.

### setThreshold(number)

Changes the bloom threshold. Useful values are between 0 and 1

### resetThreshold()

Resets the bloom threshold

### setSaturation(number)

Sets the saturation. This can be any number, positive or negative.

### resetSaturation()

Resets the saturation to the configured default

### setTint(r, g, b)

See setAmbientLight. This sets the overall screen tint which colourises the UI and screen elements not subject to ambient lighting.

### resetTint()

### resetCamera()

Resets tint, ambient light, threshold and saturation settings.


## Steam


### incrementSteamStat(steamstatId)

Causes a increment stat signal to be sent to steam

### activateAchievement(achievementId)

Causes an activate achievement signal to be sent to steam

## Hexr

### hexrTrigger(hexrObjectId, method)

Call a method on a non-hassle game engine entity (a 'hexr' entity). This ultimately bypasses the Hassle scripting system and the game state and therefore should really only be used for cosmetic effects to avoid bugs. 
