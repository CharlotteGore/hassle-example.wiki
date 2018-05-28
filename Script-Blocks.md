Script blocks are simple lists of instructions for the game to follow, and where the bulk of the work to progress the game's story and puzzles are actually done. The most common instruction is to have a character say a line of dialogue, but you can also set variables, edit the player's inventory and generally manipulate the game world.

### A Basic Example

```hassle
scene:war_begins
Cat: Meow!
Human: Sorry Robert Meowney Jn, it's time to take you to the vet.
call pickup with Cat, cat
Human: Hey, no scratching!
```

First the characters `Cat` and `Human` say some lines of dialogue. Next, we run a special function that removes `Cat` from the game world and places an (actually totally different) object called `cat` in the player's inventory. Finally we have another line of dialogue and we're done. 

### Conditionals

Lines of dialogue can have conditions attached before they will play. This doesn't __block__ the script though. If a line of dialogue's conditions aren't met then the engine __skips__ the line of dialogue and moves on to the next step. 

This is a powerful tool for making dialogue more varied and responsive to the changing conditions in your game world. For example:

```hassle
scene:random_greeting
(randomise !random from 1 to 3)
Human: Hello! [!random is 1]
Human: Hiya! [!random is 2]
Human: Ey up! [!random is 3]
```

Here we are setting a global variable `!random` to either 1, 2, or 3. Each of the subsequent lines will only play if `!random` equals the number it's looking for.

So, if `!random` ends up being `2` then only `Human: Hiya!` can run. The other two lines will be ignored.

You can also do multiple conditions to perform more complicated logic. 

```hassle
scene:look_at_thing
Human: Hey! It's a thing! [(notTaken thing) !seen_thing is false]
Human: Yep. Still a thing [(notTaken thing) !seen_thing ]
Human: I've already got the thing. [(taken thing)]
(!seen_thing is true)
```

In this example we get a different line of dialogue the second time this script runs. The first time it runs, `!seen_thing` is false, so the second line of dialogue definitely cannot be played. We will either play the first line or the third line depending on whether `(notTaken thing)` evaluates to true or false. The last line of the script sets `!seen_thing` to true, which means the next time this script runs only the second or third lines can play, depending, again, on whether `(notTaken thing)` is true or false. 

`taken` and `notTaken` are some of the built in conditional functions for evaluating the player's inventory. More on this later. 

### User Functions

HASSLE as a language doesn't have a list of functions it supports, it leaves that up to the implementation to decide. A full list of the currently supported functions are [here](https://github.com/CharlotteGore/hassle-example/wiki/HASSLE-User-Functions). 

### Jumping to other script blocks

You can jump to another script block in the same `.hassle` file with:
```hassle
run another_script_block
```

You can also jump to script blocks in different HASSLE scripts with:

```hassle
run different_script.another_script_block
```

This jumps to `another_script_block` in `different_script.hassle`. This is pretty helpful when it comes to breaking things up into logical areas. These jumps are essential for returning players back to dialogue puzzles. The player chooses an option which runs a script block containing the response, then jumps back to the list of options for the player to select another or exit.

## Conditional Jumps

Hassle uses a somewhat ugly C style ternary (and sometimes binary) operator for conditionals. This is something we want to change eventually, but for now you can evaluate variables to make conditional jumps. Please note that jumps immediately terminate the current script block and no further lines of the script are evaluated. This is to keep Hassle's logic an 'OR of ANDs'

```
:random_jump
(randomise !random from 1 to 3)
if !random is 1 run random_one
if !random is 2 run random_two otherwise run random_three
```

In this example if `!random` is one we run the `random_one` script block. If it's either 2 or 3, we continue onto the next line. Here we have a ternary operator. If `!random` is 2, then we run `:random_two` otherwise we run `:random_three`.

## Condition Functions

There are a number of utility functions that can be used as tests for conditions within Script Blocks saving an awful lot of work managing variables, these are `has` and `notHas` (player's current inventory), `had` and `notHad` (inventory that player used to have), `taken` and `notTaken` (inventory the player may have had or may still currently have), `inRoom` and `notInRoom` (the player's current location).   

## Next

Next we look at ways of triggering script blocks. First, [Dialogue Puzzles](https://github.com/CharlotteGore/hassle-example/wiki/Triggering-Script-Blocks:-Dialogue-Puzzles)