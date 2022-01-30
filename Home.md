# Home

**As most other documentation, this is still work in progress. You may notice mistakes or inconsistences.**

## What is Sokol?

Sokol is a custom item framework which gives full control to the developers and the server admins. Unlike other custom item frameworks, everything is modular and feature-based in Sokol.
* A developer writes a plugin to add a **feature**.
  * This defines the actions that a **component** performs in response to events like a user right clicking.
* A server admin writes a **component** in the configuration which uses these **features**.
  * The component can have configurations for its features, to modify their behaviour.
* Components can be placed into other components, as children.
  * The resulting tree is called the **node tree**.
  * A node tree is represented as one item in-game.
  * A node tree can be as simple as "a sword handle" or "a fully complete sword with a bunch of modifications".

## How is this better?

An example of a concrete implementation of this node tree system is in the old versions of [Calibre](https://github.com/aecsocket/calibre), a framework for designing guns. We can see the approach that is required for both a traditional gun engine, and Sokol's engine, to create a gun.

### A gun with attachments

Your aim is to make a gun where you can mount a magnified sight, and where you can mount an optional iron sight on the magnified one.

* Crackshot, along with other gun plugins, have support for attachments, but only attachments on the root. This means you cannot have irons on your sight.
  * A possible solution is to have permutations of one attachment with different combinations, however this quickly blooms in scale.
* Sokol's tree structure lends itself perfectly to having attachments on attachments - after all, it is a tree structure.

### Attachments with multiple functions

Your aim is to make an attachment that is both a laser pointer and a rangefinder.

* Typically, an attachment can only have one "type" - one function that it performs. So this is impossible.
* In Sokol, you can define a component which has both your "laser pointer" and your "rangefinder" features, making one component act with both. **You can even hold this one component separately from a gun, and it will function just the same, since features are processed independently of any "gun" root components.**

### Attachments with state

Your aim is to make a flashlight that holds a battery charge.

* Traditionally, good luck. You'd have to write your own plugin.
* If you're fine with writing your own feature, you can create one which holds the state of "how much charge do I have left?", and the configuration value of "how much charge do I drain per second?", and just apply this feature to a component. The state of your flashlight feature will be saved in the item itself, allowing you to work with it in-code.