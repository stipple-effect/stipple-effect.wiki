[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

If you cannot find the function you are searching for, it may be categorized as a [tool function](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Tool-functions).

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### `$is_selected()`
```js
$is_selected(project p, int x, int y) -> bool
```
Returns `true` if the pixel at `x`, `y` is part of the current selection in the project `p`, `false` otherwise.
### `$get_selection()`
```js
$get_selection(project p) -> int[]{}
```
Returns the current selection of the project `p` as a set of two-element integer arrays. For every `int[] coord` in the return set `int[]{}`, `coord[0]` is the pixel X coordinate and `coord[1]` is the pixel Y coordinate.
### `$has_selection()`
```js
$has_selection(project p) -> bool
```
Returns `true` if the project `p` currently has a selection, `false` otherwise.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/outline.png) `$outline()`
```js
$outline(int[]{} selection, int[] side_mask) -> int[]{}
```
Returns the outline of the initial selection `selection` when outlined with the side mask `side_mask`. The outlining algorithm can be found [here](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/selection/Outliner.java).
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/outline.png) `$single_outline()`
```js
$single_outline(int[]{} selection, int border_px) -> int[]{}
```
Returns the outline of the initial selection `selection` when outlined with the single outline side mask with a border thickness of `border_px` pixels. A single outline outlines along the cardinal directional borders of the selection only.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/outline.png) `$double_outline()`
```js
$double_outline(int[]{} selection, int border_px) -> int[]{}
```
Returns the outline of the initial selection `selection` when outlined with the double outline side mask with a border thickness of `border_px` pixels. A double outline outlines along the cardinal directional borders of the selection as well as the diagonal borders.
### `$get_side_mask()`
```js
$get_side_mask() -> int[]
```
Returns the current system outline side mask. This is an eight-element integer array. In order, the indices correspond to the following directions: `TOP`, `LEFT`, `RIGHT`, `BOTTOM`, `TL`, `TR`, `BL`, `BR`.

## Statements (functions that return nothing)

### `$set_selection()`
```js
$set_selection(project p, int[]{} selection);
```
Sets the current pixel selection of the project `p` to `selection`.

**Constraints:**

`for (int[] coord in selection) #|coord == 2`

### `$select_all()`
```js
$select_all(project p);
```
Sets the current pixel selection of the project `p` to be all the pixels of its canvas.
### `$deselect()`
```js
$deselect(project p);
```
Empties the current pixel selection of the project `p`.
### `$invert_selection()`
```js
$invert_selection(project p);
```
Inverts the current pixel selection of the project `p`. That is, for every pixel on the project canvas, it will be included in the updated selection if and only if it is not part of the current selection.
### `$set_side_mask()`
```js
$set_side_mask(int[] side_mask);
```
Sets the Stipple Effect outline side mask to `side_mask`. In order, the indices in `side_mask` correspond to the following directions: `TOP`, `LEFT`, `RIGHT`, `BOTTOM`, `TL`, `TR`, `BL`, `BR`.

**Constraints:** `#|side_mask == 8`
