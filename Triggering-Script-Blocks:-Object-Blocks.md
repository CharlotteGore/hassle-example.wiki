In HASSLE, an object is either an Interactable Object, an Actor or an Inventory Item. Interactable Objects and Actors exist in the game world and have hit-boxes so that players can interact. Inventory Items only exist in the UI but they can be interacted with via the UI.

Generally speaking these blocks consist of the object's name, an optional 'default verb' directive, some initial state (if required) and then any verb hooks for that object. 

Verb Hooks are where the bulk of the game's interactivity is created, configuring exactly what happens when the player attempts to VERB the THING or VERB the THING on the OTHERTHING.

## Object Blocks

### Actors

```
Actor:SomeActor
  name is Some Actor
  @angry is on
  on talkto
    run talkToAngryActor
  on lookat
    run lookatAngryActor
  on give
    if (with bomb) run detonateActor
    if (with icecream) run coolDownActor
```

Each actor block needs a name, any number of verb hooks, and you can set _flags_. 

```
  @angry is (on|off)
```

Flags are both queryable state for objects AND part of the Hexr Animation Subsystem. Every sprite in a hexr/hassle game can have any number of animation states and then, in addition, certain animation __modifiers__. Flags map directly to these animation modifiers, so door sprites will typically only have an `idle` __animation state__ but have an `open` __modifier__ that can be applied to `idle` which can be turned on and off from Hassle scripts by setting the value of the flags.

So, for example, to remove the @angry flag (and therefore the `angry` animation modifier) from this character after the player has... soothed them... you can add the following to a script block:

```
(@ActorName.angry is off)
```

This applies to both Actors and Interactable Objects but not Inventory Items which do not use the Animation Subsystem.

Generally speaking any other state around Actors and Interactable Objects that isn't related to the the Animation Subsystem should live in the global variables (the `!variable` type). 

### Interactable Objects

```
Object:SomeDoor
  name is some door or whatever
  default is open
  cursor is UP
  @open is off
  on lookat
    run lookatSomeDoor
  on open use pull
    run goThroughSomeDoor
  on push close
    if @open is on run closeDoor otherwise run doorAlreadyClosed
```

Here the `default is open` default verb config is more likely to be used (typically on doors), as well as the `cursor is UP` cursor override. 

Otherwise the verb hooks work identically to the Actor blocks. The only real difference between Actors and Interactable Objects is that Actors can have AI agents attached, as well as have lines of dialogue. Anything that needs to 'talk' or move should be an Actor.

### Inventory Items

```
Inventory:some-thing
  name is some thing
  ...
```

By convention in Hassle Scripts, the names of inventory items are always lower case, separated by hyphens. This is mostly to contrast between a world version of an object 'Cat' and the inventory version after that object has been picked up 'cat'. 

Sprites for inventory items are defined in the hexr editor and must be called `inventory-[INVENTORY_HASSLE_NAME]`, e.g, `inventory-some-thing`. This allows the UI to find the appropriate sprite if it exists.

## Verb Hooks

The main purpose of verb hooks is to deal with user input and jump to an appropriate script block. 

```
$Thing
  name = a thing
  on lookat
    run lookAtThing
  on pickup
    if !is_super_strong run pick_up_thing
    if !is_a_bit_strong run nearly_pick_up_thing
    if !tried_to_pick_up_thing run still_too_heavy otherwise run oh_wow_this_is_heavy
```

In this example, if the player does 'Look at a thing' then this would cause the `:lookAtThing` script block to be executed.

The `on pickup` hook is a little more complicated and demonstrates the key `OR of ANDs` style of logic that HASSLE uses. 

There are three tests, with potentially 4 different script blocks the hook could jump to. The tests are executed in order until one is found that passes, then the rest are ignored. If none of the tests pass or if there is no specific verb hook for that verb, the system default response for failed attempts to use that verb is called (although this is implementation specific).

In this example, the first test checks if `!is_super_strong` is true. If it is, we jump to `pick_up_thing` and the rest are ignored. In this case though, `!is_super_strong` is false, so we move on to the next test. Sadly `!is_a_bit_strong` is also false, so we skip this and move on to the last test. 

Finally we hit the ternary operator, which means one of those two will be called. Let's say that the player has tried to pick up the thing before, so we've set `!tried_to_pick_up_thing` to true, so we're going to jump to `:still_too_heavy`

You are able to AND conditions together, like so:

```
if !is_strong (has spinach) run do_thing
```

... however there is no OR or other logical operators. In reality there is an implicit 'OR' between each line of the verb hook. This is true for conditions in script blocks too.

## Notes

In earlier games made with Hassle, it was not possible to do conditional jumps within script blocks and so Object Blocks tended to become quite full of verb hooks. It is hoped that adding conditional jumps to script blocks will allow more dynamic content as well as allow Object Blocks to stay as minimal as possible. 

## Next

Next up is the final way of triggering script blocks. [Hassle Triggers](https://github.com/CharlotteGore/hassle-example/wiki/Triggering-Script-Blocks:-Triggers) where you kick off the dramatic ending once they've completed all three puzzles. 
