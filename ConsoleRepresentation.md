## Console Representation

The Console Representation indicates how an element is displayed on the screen. Effectively, its role is being the element's sprite.

It's composed of two elements:
- `BackgroundColor`: The color under the Console Representation's `Character`. It has four components: Red, Green, Blue and Alpha, all of them between 0 and 255.
- `ForegroundColor`: The color of the Console Representation's `Character`. It has four components: Red, Green, Blue and Alpha, all of them between 0 and 255.
- `Character`: The single character the element is represented by. Just like the Dungeon Editor shows it, it's **strongly recommended** to use an IBM437 character for it, as Extended ASCII is not guaranteed to be supported by the game's font.