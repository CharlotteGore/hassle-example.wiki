Script blocks are simple lists of instructions for the game to follow, and where the bulk of the work to progress the game's story and puzzles are actually done. The most common instruction is to have a character say a line of dialogue, but you can also set variables, edit the player's inventory and generally manipulate the game world.

### A Basic Example

```hassle
:war_begins
Cat: Meow!
Human: Sorry Robert Meowney Jn, it's time to take you to the vet.
{pickup(Cat, cat)}
Human: Hey, no scratching!
```

First the characters `Cat` and `Human` say some lines of dialogue. Next, we run a special function that removes `Cat` from the game world and places an (actually totally different) object called `cat` in the player's inventory. Finally we have another line of dialogue and we're done. 

### Conditionals

Lines of dialogue can have conditions attached before they will play. This doesn't __block__ the script though. If a line of dialogue's conditions aren't met then the engine __skips__ the line of dialogue and moves on to the next step. 

This is a powerful tool for making dialogue more varied and responsive to the changing conditions in your game world. For example:

```hassle
:random_greeting
!random = RND 1 TO 3
Human: Hello! [random == 1]
Human: Hiya! [random == 2]
Human: Ey up! [random == 3]
```

Here we are setting a global variable `!random` to either 1, 2, or 3. Each of the subsequent lines will only play if `!random` equals the number it's looking for. In HASSLE, `==` tests if both sides are the same whilst `=` sets the left hand side to be the same as the right hand side. 

So, if `!random` ends up being `2` then only `Human: Hiya!` can run. The other two lines will be ignored.

You can also do multiple conditions to perform more complicated logic. 

```hassle
:look_at_thing
Human: Hey! It's a thing! [seen_thing == NO AND taken_thing == NO]
Human: Yep. Still a thing [seen_thing == YES AND taken_thing == NO]
Human: I've already got the thing. [taken_thing == YES]
!seen_thing = YES 
```

In this example we get a different line of dialogue the second time this script runs. The first time it runs, `!seen_thing` is `NO`, so the second line of dialogue definitely cannot be played. We will either play the first line or the third line depending on whether `!taken_thing` is `YES` or `NO`. The last line of the script sets `!seen_thing` to `YES`, which means the next time this script runs only the second or third lines can play, depending, again, on whether `!taken_thing` is `YES` or `NO`. Maybe there's another script block for taking the thing which sets `!taken_thing`, like:

```hassle
:take_thing
Human: Right, I'm taking that!
{give(thing)}
!taken_thing = YES
```

### Functions

HASSLE as a language doesn't have a list of functions it supports, it leaves that up to the implementation to decide but for _our_ implementation there are a small number of useful functions that can be added to _Script blocks_. 

- `{pickup(ObjectInTheWorld, inventoryObject)}`: Adds `inventoryObject` to the player's inventory and destroys `ObjectInTheWorld` in the world, removing any sprites etc.
- `{give(inventoryObject)}`: Adds `inventoryObject` to the player's inventory without destroying anything else.
- `{replace(oldInventoryObject, newInventoryObject)}`: Deletes `oldInventoryObject` from the player's inventory and adds `newInventoryObject`
- `{destroy(inventoryObject)}`: Deletes `inventoryObject` from the player's inventory.
- `{goToRoom(room, StartingPosition)}`: Unloads the current room and then loads and moves the player in `room` and has them starting at `StartingPosition`. The second condition is necessary because there are often several entrances to most rooms in most games. 
- `{runCredits()}`: Essentially triggers the end of the game. A You Win button.
- `Human: {goTo(PositionMark)}`: Causes the named character `Human` to move to `PositionMark` inside the existing room.
- `Human: {SomeAnimation}`: Equivalent to `Human: {runAnimation(SomeAnimation)}`. Running a specific animation on a character _is the default function_ on character. Here we're running `SomeAnimation` on `Human`.
- `{pause(1.2)}`: Delays running the next step in the script for `1.2` seconds.

These functions, together, are enough to put together a full point and click graphic adventure. The list of functions actually implemented in the game engine may grow over time but this seems to be a solid core. 

### Jumping to other script blocks

You can jump to another script block with:
```hassle
-> another_script_block
```

By default this will be another script block in the same HASSLE script, but you can also jump to script blocks in different HASSLE scripts with:

```hassle
-> different_script.another_script_block
```

This jumps to `another_script_block` in `different_script.hassle`. This is pretty helpful when it comes to breaking things up into logical areas. These jumps are essential for returning players back to dialogue puzzles. The player chooses an option which runs a script block containing the response, then jumps back to the list of options for the player to select another or exit.

## Future Versions

The thinking here is to get rid of the syntax noise switching to a more natural language where possible. So one of the proposed suggestions is that functions become more like:

```hassle
Pickup Cat and add cat
Replace cat with dog
ChangeRoom to kitchen and start at StartRight
```

Perhaps setting global variables should be 

```hassle
Set seen_thing to YES
```

Jumping to a script block:

```
run lookat_block
```

It's possible that these sort of scripts would be easier to read and understand, as well as faster to type?

## Questions

One of the big unanswered questions is the wisdom of adding conditional jumps. Technically it's trivial to do, and conditional jumps would then make HASSLE turing complete. The problem is that once conditional jumps then the complexity of the scripts that can be written jumps exponentially, and thus the issue of adequate tooling comes up. Debugging, unit tests etc. 

## Next

Next we look at ways of triggering script blocks. First, [Dialogue Puzzles](https://github.com/CharlotteGore/hassle-example/wiki/Triggering-Script-Blocks:-Dialogue-Puzzles)