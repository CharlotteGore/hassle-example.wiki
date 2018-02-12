## Future Versions?

One of the ideas is to ditch all the symbols and switch to a more natural language approach. The benefits are that the language becomes easier to read and learn which are very good benefits indeed. The concern about the current version of HASSLE is that it has a lot of idiosyncratic syntax that comes from the language's origins and there is, currently, absolutely no reason to hang on to any of it. 

Some of the thinking:

```hassle
Pickup Cat and add cat
Replace cat with dog
ChangeRoom to kitchen and start at StartRight
```

Perhaps setting global variables should be:

```hassle
Set seen_thing to YES
```

In terms of object blocks, again this could be more natural:

```hassle
$Thing named a big scary thing
By default set flag pushed to NO
On Use with fish and if knows_needs_fish = YES then run make_fishy
On Look run lookat_fish
On Push set flag pushed to YES
On Pull set flag pushed to NO
```

Jumping to a script block:

```
run lookat_block
```

## Alternatives...


Going full natural language may not happen but it's possible that efforts to simplify the language and reduce some of the syntax noise would be helpful. Specifically, do we really need the moustache braces around function calls? Can we do away with using the exclamation point for setting global variables? Maybe setting flags and states should be functions rather than built into the language? Maybe the ternary operators for object blocks should just be IF/ELSE instead of `test ? true : false`, a construct familiar to C-style language coders but incomprehensible to everyone else?

## Questions

~~One of the big unanswered questions is the wisdom of adding conditional jumps. Technically it's trivial to do, and conditional jumps would then make HASSLE turing complete. The problem is that once conditional jumps are available then the complexity of the scripts that can be written jumps exponentially, and thus the issue of adequate tooling comes up. More experience using HASSLE is required.~~ We added conditional jumps in script blocks. Turns out this is the only way to manage some of the more complex logic as well as implement different kinds of puzzles. It was easy. It's done. It's not a problem.

~~The other big question is what I am provisionally calling asynchronous script blocks. These would be blocks that do not block the player, so they could theoretically run forever in a loop allowing characters and objects to perform scripted actions over time. Many of these could be running at once. This isn't a requirement for games where characters only ever do things in response to the player's actions but in terms of making scenes look more alive and interesting this is clearly the current highest priority.~~ Still not sure about this, I think it's more reasonable to fall-over to native Hexr entities to implement anything that would be required here. Still not convinced its necessary as HASSLE really shouldn't be getting down to that sort of level.

## How and When Things Will Change

It's very easy to get carried away with ideas for features and ways that the language can be improved, so internally we have rules about WHEN changes can be made:

- Bugs can and must be fixed immediately.
- New Features or language changes can only be added between 'seasons'

Seasons are groups of five or six games that together form a single arc. These would be the equivalent of a trade paperback in comics, which each game representing a single issue. The plan is to make these 5 or 6 games with the language and runtime as it is and _only then_ consider what changes are required, and then our priorities have to be:

- Does the feature fix a real problem the players have?
- Does the feature add genuinely valuable new gameplay opportunities?
- Does the feature offer concrete, measurable productivity improvements when constructing games?
- Does it HAVE to be a language change?

It's only really with experience of using the language in the real world and running up against real friction or limitations that good decisions can be made.

## Let's Talk!

If this is even slightly interesting to you, hey, [talk to me on Twitter](https://twitter.com/CharlotteGore) about it! 