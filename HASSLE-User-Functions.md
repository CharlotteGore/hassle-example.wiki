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


### call __pickup__ with ObjectInWorld, itemToAdd

Adds `itemToAdd` to the player's inventory and removes `ObjectInWorld` from the world permanently.

### call __replace__ with itemToRemove, itemToAdd

Adds `addToAdd` to the player's inventory and removes `itemToRemove`.

### call __destroy__ with itemToRemove

Removes `itemToRemove` from the player's inventory.

### call __give__ with itemToAdd

Adds `itemToAdd` to the player's inventory.

### call rename with ObjectInWorld, New Name

Permanently changes the displayed name of `ObjectInWorld` to `New Name`. This can be a free form string with standard dialogue syntax rules.


## Actor/Player Control

### call __runAnimation__ with ActorName, animationState

Sets `ActorName` to `animationState` and waits for this animation to complete before continuing execution. This state will not be persisted in the game state. `ActorName`, here, is their __script name__, i.e, the actor's game engine identifier.

### call __setAnimationState__ with ActorName, animationState

Sets `ActorName` to `animationState` and continue executing scripts. This state will be persisted in the game state.

### call __moveActor__ with ActorName, MARKID

Asynchronously moves AI enabled `ActorName` to `MARKID`. There's a built in macro for this in hassle v2:

```
(ActorName moves to MARKID)
```

### call __moveActorSync__ with ActorName, MARKID

Moves AI enabled `ActorName` to `MARKID` before moving onto the next script step. There's a built in macro for this in hassle v2:

```
(wait until ActorName moves to MARKID)
```

### call __teleportActor__ with ActorName, MARKID

Instantly teleports `WorldActor` to `markId`. Mainly used to teleport actors on and off screen when required. There's a built in macro for this in hassle v2:

```
(ActorName teleports to MARKID)
```

## Script Execution Control

### call __pause__ with number

Waits for `number` seconds before continuing execution. This can be an integer or a float.

### call __runCredits__

Moves to the level in the episode called `credits`.

### call __goToRoom__ with roomId, MARKID

Loads `roomId` placing the player character at `MARKID`

### call __slowFadeToRoom__ with roomId, MARKID, fadeDuration

Fade the screen to black over `fadeDuration` sections then does a `goToRoom` call.

### call __disableAllVerbs__

Really only used for the tutorial, this replaces all verb icons with padlocks and prevents their use.

### call __enableVerb__ with (talkto|pickup|lookat|open|close|give|use|push|pull)

Enables a disabled verb. 

### call __triggerComplete__ with triggerId

Notify the system that a Hassle Trigger's work is done and that it is safe for save-games to continue from that point. Triggers that do not have a matching `triggerComplete` will cause the script to fail to compile.

## Sound and Music

### call __playSound__ with soundId

Plays a sound asynchronously.

### call __playSoundSync__ with soundId

Plays a sound and waits for the sound effect to finish before continuing execution. 

### call __museTrigger__ with triggerId

Attempts to run a hexMuse transition. Script execution continues regardless. 

### call __museTriggerSync__ with triggerId

Attempts to run a hexMuse transition and waits for the transition to complete before continuing.

### call __museCut__ with sourceId

Plays the default hexMuse section from `sourceId`. This happens immediately.


## Camera Control

### call __cutToCloseUp__ with WorldObject, zoomLevel, verticalOffset

Causes the camera to immediately point at `WorldObject` at `zoomLevel`.

### call __cutToTracking__

In effect resetting the camera back to its default.

### call __cutToFraming__ with WorldObjectA, WorldObjectB,  zoomLevel

Sets the camera to `zoomLevel` and aims the camera in the middle of the referenced `WorldObject`s. You can name as many world objects as you like but ultimately only the left-most and right-most on the screen are used to calculate the camera's target.

### call __crashZoomToCloseUp__ with WorldObject, zoomLevel, duration

Causes the camera to zoom to `zoomLevel` on `WorldObject` over `duration` sections.

### call __crashZoomToTracking__ with duration

Causes the camera to zoom back to the default zoom level for that room over `duration` sections, then normal tracking mode is resumed.

### call __pushCamera__ with zoomLevel, duration

Slowly adjusts the base zoom level to `zoomLevel` over `duration` sections (although normal tracking rules apply so camera attractors will continue to override the base zoom if present).


## Screen Effects

### call __fadeIn__ with duration

Fade the screen from black. Please note that the room should have a tint of 0,0,0 for this to work correctly.

### call __screenShake__ with duration, call __screenShake__ with duration, intensity

Causes an asynchronous screen shake. Default intensity is 0.5.

### call __setAmbientLight__ with r, g, b

These are gl style colours, so `r`, `g` and `b` should be floating point numbers between 0 and 1. Causes the ambient light's colour to change.

### call __resetAmbientLight__

Resets the ambient light for the room to the configured colour.

### call __setThreshold__ with number

Changes the bloom threshold. Useful values are between 0 and 1

### call __resetThreshold__

Resets the bloom threshold

### call __setSaturation__ with number

Sets the saturation. This can be any number, positive or negative.

### call __resetSaturation__

Resets the saturation to the configured default

### call __setTint__ r, g, b

See setAmbientLight. This sets the overall screen tint which colourises the UI and screen elements not subject to ambient lighting.

### call __resetTint__

### call __resetCamera__

Resets tint, ambient light, threshold and saturation settings.


## Steam


### call __incrementSteamStat__ with steamstatId

Causes a increment stat signal to be sent to steam

### call __activateAchievement__ with achievementId

Causes an activate achievement signal to be sent to steam

## Hexr

### call __hexrTrigger__ with hexrObjectId, method, [params...]

Call a method on an underlying game engine entity (a 'hexr' entity). This is the escape hatch to get into Javascript, basically, and is where any functionality that's too advanced for Hassle is enabled.
