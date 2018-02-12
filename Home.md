# The HASSLE Primer

This is reference material for the first version of the HASSLE scripting language. HASSLE stands for Hexr Adventure System Scripting LanguagE. Hexr is a proprietary 2D game engine built with web technology (WebGL & WebAudio API etc) targeting ~~Electron~~ NW.JS for distribution as a downloadable, native app. The _Hexr Adventure System_ is a set of Hexr Entities including a verb based point and click adventure interface, related interactable objects and a system for playing back recorded dialogue with Lucasarts style captions and lip sync. A combination of HASSLE script files and data created in the Hexr Editor application are used to make adventure games.

This documentation is about the HASSLE scripting language specifically, mostly for our own internal use but also as part of a 'working in the open' strategy.

It should be noted that this is a very early implementation and the language is not currently considered final. There are some inconsistencies that need ironing out, as well as perhaps moving in a more natural language direction for some of the more mechanic parts.


## Blocks!!

HASSLE scripts are composed of _blocks_. There are four kinds of block:

- __Script Block__: A list of instructions for the game to follow
- __Dialogue Puzzle Options__: A list of dialogue options which trigger _script blocks_.
- __Object Block__: Describes objects and what to do when specific verb commands are used on an object
- __Trigger Block__: A list of conditions that, when successfully passed, jumps to a _script block_.

This documentation goes through each block type explaining the syntax, mostly through examples.

We'll start with the actual meat of HASSLE, where most of the work is done. The [Script Blocks](https://github.com/CharlotteGore/hassle-example/wiki/Script-Blocks)
