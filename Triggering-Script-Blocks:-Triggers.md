Hassle Triggers are ways of monitoring the game's state in order to trigger specific script blocks the moment the conditions set have been met. Triggers will only ever fire once, making them useful for progressing the game's state forward.

However, in addition to this is there also the `onEnterRoom` system script block which, unlike Hassle Triggers, runs every time the player enters the room. In practice the ability to configure rooms on entry in combination with the Hassle Triggers appears to be enough for now, but other system script blocks may be added over time as the need arises.

```
:onEnterRoom
# Stuff
```

## Hassle Trigglers

```
+TriggerName
  !thing == YES
  !otherthing == YES
  -> things_done

:things_done
# do whatever it is you need to do
triggerComplete(TriggerName)
```
Triggers are denoted with a + symbol. 

In this example, `TriggerName` will fire when `!thing` and `!otherthing` both evaluate to YES. Once the current script has finished executing, it will jump to `:things_done`.

Note that `:things_done` contains a call to a function. `triggerComplete(TriggerName)`. This is necessary because triggers often have important work to do and interrupting a triggered function (as players are likely to do) can leave the game in an uncertain state. The triggerComplete function tells the system that this work has been done and it is safe to continue.  

Whenever a player resumes a HASSLE game, the system automatically checks that each trigger fired previous has been completed and will roll back the player's save game to just before a trigger was fired if it finds anything that is incomplete. This effectively eliminates the possibility of bugs caused by the player killing the game in the middle of some important sequence.

Also note the HASSLE compiler will not allow you to build a HASSLE script with a trigger that does not have a matching trigger.

Eventually the trigger complete should probably not be a user function and instead be a specific language construct, possibly something like:

```
+SomeTrigger
   ... stuff
   -> run_this

:run_this
# do lots of stuff
-SomeTrigger

### You're Done

This concludes the HASSLE Primer!