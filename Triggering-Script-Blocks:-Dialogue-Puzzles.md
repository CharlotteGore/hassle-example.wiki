HASSLE started life as a way of authoring dialogue puzzles, and is based on the dialogue puzzle script format created by Ron Gilbert for Thimbleweed Park. It's designed to make authoring the rich, dynamic and complex dialogue puzzles Lucasarts were famous for fairly easy and, speaking from experience, it works extremely well. Basically authors get to spend more time writing jokes than they do fussing with flow charts and nodes.  

## Basic example

```hassle
puzzle:options
1  Give me that thing! -> ask_for_thing
2  Say, nice weather we're having today isn't it? -> weather
3  I've changed my mind. GOOD DAY SIR. -> bye
```

You wouldn't want to use this in a real game. The player would trigger the puzzle by talking to a character, and then these are the three dialogue options they'd have. And would always have. The player may still get different results (see _conditionals_ in __Script blocks__), but this is a pretty bad and boring script puzzle. 

Let's break it down though.

## Standard Options

```hassle
2  Please, stop messing me around and just give me the thing! -> begging
```

First we have a number, in this case `2`. These aren't really used in Standard Options (See _conditional options_ below), but you need to number them anyway. Next is a line of dialog for the player to choose, then a `jump to` instruction. In other words, if the player selects `Please, stop messing me around and just give me the thing!` then the game will jump to the `:begging` script block.


## Conditional options

```
1  Hey! Hey you! -> shout [once]
1  Oi! Listen to me! -> shout_louder [once]
1  SHOUTING REALLY LOUD NOW -> final_straw [once]
2  How about now? -> begin_chat [!got_megaphone]
3  Hey can I have your cricket bat? -> bat [!got_megaphone AND !needs_bat]
4  I give up! -> bye
```

Conditions are how you make much more interesting and dynamic dialogue puzzles. There are two directives that can be added to options, `once` and `showonce`. Adding `once` means that the player won't see that dialog option again after choosing it. `showonce` is a bit more strict: if the player doesn't choose it when they see it then the dialogue option disappears, never to be seen again. This is usually used for dialogue options that continue straight on from another character's greeting that may not make sense if selected later on. 

You can also test specific global variables (as with script blocks) and combine directives and tests.

## Option Numbers

In the previous example you may have noticed that there are three options numbered 1. Numbers are never displayed to the player, they are used to group dialog options into specific puzzles. There is one golden rule here:

__RULE ONE: Only the first valid dialogue option with each number can be shown__

Consider:
```
2  Hello! -> hello
2  Hiya! -> hello
```
In this example, the `Hiya!` option can never be shown to the player because `Hello!` is always going to be a valid option and therefore the `2` slot will always already been taken. However look at the same puzzle using directives:

```
2  Hello! -> hello [once]
2  Hiya! -> hello [once]
```

The first time this puzzle runs, the game will display `Hello!` and ignore `Hiya!` because there's already an option using the `2` slot. If the player chooses `Hello!` then the next time `Hello!` can't be displayed because it can only be used once, so `Hiya!` is now the only valid option for the `2` slot. If the player then chooses `Hiya!` then the next time _neither_ option will be valid so nothing from the `2` slot will be offered to the player. 

## Control flow

Anything can jump to any dialogue puzzle, and the dialog puzzles link to script blocks which can also jump anywhere they like. __Typically__, though, the linked script blocks are going to link back to the same dialog puzzle with a special 'goodbye!' option being used to escape from it.

This isn't compulsory or enforced though. You could, theoretically, trap your players in an infinite dialog puzzle which would be pretty bad. 

Here's an artificial and badly contrived example of jumping between two different dialog puzzles. Note that the `:done` block doesn't have a `jump` at the end, so this just returns control back to the player and the game continues as normal. 

```hassle
puzzle:first
1  I love puzzle one! -> one
2  Hmm let's try puzzle two! -> two
3  I AM BORED NOW -> done

scene:one
Human: Puzzle One is the Best!
run first

scene:two
Human: Jumping to puzzle two!
run second

scene:done
Human: This is a boring game!

puzzle:second
1  I love puzzle two! -> yay
2  Actually I hate puzzle two! -> one
3  Actually bored of all this -> done

scene:yay
Human: Puzzle two woo!!
run second
```

## Next

We now have two ways of triggering script blocks. The first was by jumping from one script block to another, and now we have dialogue puzzles. The next way is [Object blocks](https://github.com/CharlotteGore/hassle-example/wiki/Triggering-Script-Blocks:-Object-Blocks) where we actually wire the game's puzzles up. 