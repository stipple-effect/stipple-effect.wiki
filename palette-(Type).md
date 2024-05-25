[`< back to Types`](API-%E2%80%93-Types)

## Overview
This represents a Stipple Effect palette, which is internally represented by the [`Palette`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/palette/Palette.java) class.

These following definitions use the arbitrary palette `P` as their scope.

## Properties
Form: `P.property_name -> property_type`

### `mutable`
```js
P.mutable -> bool
```
Returns `true` if `P` is a mutable palette, `false` otherwise. Mutable palettes can be renamed and have colors added to and removed from them.

## Typed functions
Typed functions are the functions of `palette` that return a value.

Form: `P.func_name(parameters) -> return_type`

### `colors`
```js
P.colors() -> color{}
```
Returns a set of the colors in the palette `P`.

### `included`
```js
P.included() -> color{}
```
Returns a set of the colors marked as "included" in the palette `P`.

## Void functions
Void functions are the functions of `palette` that return nothing.

Form: `P.func_name(parameters);`

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/add_color_to_palette.png) `add_color`
```js
P.add_color(color c);
```
Adds the color `c` to the palette `P` iff `P.mutable` and `!P.colors().has(c)`.

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/remove_color_from_palette.png) `remove_color`
```js
P.remove_color(color c);
```
Removes the color `c` from the palette `P` iff `P.mutable` and `P.colors().has(c)`.

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_color_left_in_palette.png) `move_color_left`
```js
P.move_color_left(color c);
```
Swaps the color `c` with the color to its left in the palette `P` iff `P.mutable`, `P.colors().has(c)`, and `c` is not the "leftmost" color in `P`.

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_color_right_in_palette.png) `move_color_right`
```js
P.add_color(color c);
```
Swaps the color `c` with the color to its right in the palette `P` iff `P.mutable`, `P.colors().has(c)`, and `c` is not the "rightmost" color in `P`.
