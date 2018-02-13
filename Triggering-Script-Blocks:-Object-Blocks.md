In HASSLE, an object is either an Interactable Object, an Actor or an Inventory Item. Interactable Objects and Actors exist in the game world and have hit-boxes so that players can interact. Inventory Items only exist in the UI but they can be interacted with via the UI.

Generally speaking these blocks consist of the object's name, an optional 'default verb' directive, some initial state (if required) and then any verb hooks for that object. 

Verb Hooks are where the bulk of the game's interactivity is created, configuring exactly what happens when the player attempts to VERB the THING or VERB the THING on the OTHERTHING.

## Object Blocks

### Actors

```
# old style
*SomeActor
  name = Some Actor
  @angry = YES
  verbTalkTo:
    -> talkToAngryActor
  verbLookAt:
    -> lookatAngryActor
  verbGive:
    with(bomb) ? -> detonateActor
    with(icecream) ? -> coolDownActor

# new style
*SomeActor
  name = Some Actor
  @angry = YES

:SomeActor.onTalkTo:
Player: Hello!

:SomeActor.onLookAt
Player: Oh boy he looks angry! [@SomeActor.angry == YES]
Player: He looks not at all angry! [@SomeActor.angry == NO]

:SomeActor.onGive
with(bomb) ? -> detonateActor
with(icecream) ? -> coolDownActor
```

Actor blocks are denoted by an asterisk (aka a star, because they're stars). Each actor block needs a name, any number of verb hooks, and you can set _flags_. 

```
  @angry = YES
```

Flags are both queryable state for objects AND part of the Hexr Animation Subsystem. Every sprite in a hexr/hassle game can have any number of animation states and then, in addition, certain animation __modifiers__. Flags map directly to these animation modifiers, so door sprites will typically only have an `idle` __animation state__ but have an `open` __modifier__ that can be applied to `idle` which can be turned on and off from Hassle scripts by setting the value of the flags.

So, for example, to remove the @angry flag (and therefore the `angry` animation modifier) from this character after the player has... soothed them... you can add the following to a script block:

```
@ActorName.angry = NO
```

This applies to both Actors and Interactable Objects but not Inventory Items which do not use the Animation Subsystem.

Generally speaking any other state around Actors and Interactable Objects that isn't related to the the Animation Subsystem should live in the global variables (the `!variable` type). 

### Interactable Objects

```
$SomeDoor
  name = some door or whatever
  default = open
  cursor = UP
  @open = NO
  verbLookAt:
    -> lookatSomeDoor
  verbOpen:
  verbPull:
  verbUse:
    -> goThroughSomeDoor
  verbPush:
  verbClose:
    @open == YES ? -> closeDoor : -> doorAlreadyClosed
```

Essentially the same as the Actor block except denoted with a $ sign. Here the `default = open` default verb config is more likely to be used (typically on doors), as well as the `cursor = UP` cursor override. 

Otherwise the verb hooks work identically to the Actor blocks. The only real difference between Actors and Interactable Objects is that Actors can have AI agents attached, as well as have lines of dialogue. Anything that needs to 'talk' or move should be an Actor.

### Inventory Items

```
^some-thing
  name = some thing
  ...
```

Also nearly identical to the previous two types except denoted with a ^ symbol. By convention in Hassle Scripts, the names of inventory items are always lower case, separated by hyphens. This is mostly to contrast between a world version of an object 'Cat' and the inventory version after that object has been picked up 'cat'. 

Sprites for inventory items are defined in the hexr editor and must be called `inventory-[INVENTORY_HASSLE_NAME]`, e.g, `inventory-some-thing`. This allows the UI to find the appropriate sprite if it exists.

## Verb Hooks

The main purpose of verb hooks is to deal with user input and jump to an appropriate script block. 

```
$Thing
  name = a thing
  verbLookAt:
    -> lookAtThing
  verbPickUp:
    !is_super_strong == YES ? -> pick_up_thing
    !is_a_bit_strong == YES ? -> nearly_pick_up_thing
    !tried_to_pick_up_thing == YES ? -> still_too_heavy ? -> oh_wow_this_is_heavy
```

In this example, if the player does 'Look at a thing' then this would cause the `:lookAtThing` script block to be executed.

The `verbPickUp` hook is a little more complicated and demonstrates the key `OR of ANDs` style of logic that HASSLE uses. 

There are three tests, with potentially 4 different script blocks the hook could jump to. The tests are executed in order until one is found that passes, then the rest are ignored. If none of the tests pass or if there is no specific verb hook for that verb, the system default response for failed attempts to use that verb is called (although this is implementation specific).

In this example, the first test checks if `!is_super_strong` is true. If it is, we jump to `pick_up_thing` and the rest are ignored. In this case though, `!is_super_strong` is false, so we move on to the next test. Sadly `!is_a_bit_strong` is also false, so we skip this and move on to the last test. 

Finally we hit the ternary operator, which means one of those two will be called. Let's say that the player has tried to pick up the thing before, so we've set `!tried_to_pick_up_thing` to true, so we're going to jump to `:still_too_heavy`

You are able to AND conditions together, like so:

```
!is_strong == YES AND has(spinach) ? -> do_thing
```

... however there is no OR or other logical operators. In reality there is an implicit 'OR' between each line of the verb hook. This is true for conditions in script blocks too.

## Notes

In earlier games made with Hassle, it was not possible to do conditional jumps within script blocks and so Object Blocks tended to become quite full of verb hooks. It is hoped that adding conditional jumps to script blocks will allow more dynamic content as well as allow Object Blocks to stay as minimal as possible. 

~~One future proposed change is to do away with the verb hook syntax and use naming conventions to simply declare the verb handler like so:~~ We implemented this so this is actually how newer hassle code will look -

```
:SomeThing.onPickUp
# put tests or actual stuff here

:SomeThing.onLookAt
Dog: Woof!

:SomeThing.onUse
with(mallet) ? -> flatten_thing
```

~~I expect this will make for cleaner, more easily readable script files so... this is probably going to happen.~~ We'll see about this! 

## Next

Next up is the final way of triggering script blocks. [Hassle Triggers](https://github.com/CharlotteGore/hassle-example/wiki/Triggering-Script-Blocks:-Triggers) where you kick off the dramatic ending once they've completed all three puzzles. 
