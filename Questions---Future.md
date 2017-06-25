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

It's possible that these sort of scripts would be easier to read and understand, as well as faster to type?

## Questions

One of the big unanswered questions is the wisdom of adding conditional jumps. Technically it's trivial to do, and conditional jumps would then make HASSLE turing complete. The problem is that once conditional jumps are available then the complexity of the scripts that can be written jumps exponentially, and thus the issue of adequate tooling comes up. More experience using HASSLE is required.

The other big question is what I am provisionally calling asynchronous script blocks. These would be blocks that do not block the player, so they could theoretically run forever in a loop allowing characters and objects to perform scripted actions over time. Many of these could be running at once. This isn't a requirement for games where characters only ever do things in response to the player's actions but in terms of making scenes look more alive and interesting this is clearly the current highest priority.

## Let's Talk!

If this is even slightly interesting to you, hey, [talk to me on Twitter](https://twitter.com/CharlotteGore) about it! 