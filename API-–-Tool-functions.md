[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

If you cannot find the function you are searching for, it may be categorized as a [selection function](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Selection-functions).

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/wand.png) `$wand()`
```js
$wand(image img, int x, int y, float tolerance, bool global, bool diag) -> int[]{}
```
Returns a set of arrays of two integers that represent the pixel coordinates of the result of a wand tool operation on the image `img`. `x` and `y` represent the initial target pixel of `img` that the operation is initiated from. `tolerance` is a value ranging from 0.0 (exact match) to 1.0 (trivial) that determines how tolerant the threshold of color similarity between the target pixel and any pixel to be included is. If `global` is true, the search algorithm searches the entire canvas irrespective of adjacency and includes all pixels that comply with the tolerance. If `global` is false, inclusions must be adjacent to the initial target pixel or at least one other inclusion. If `diag` is true, adjacency is defined as cardinal adjacency + diagonal adjacency. If `diag` is false, adjacency is simply defined as cardinal adjacency. For every `int[] coord` in the return set `int[]{}`, `coord[0]` is the pixel X coordinate and `coord[1]` is the pixel Y coordinate. The searching algorithm for `$wand()` and `$fill()` can be found [here](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/tools/ToolThatSearches.java).
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/fill.png) `$fill()`
```js
$fill(image img, color c, int x, int y, float tolerance, bool global, bool diag) -> image
```
Returns the resultant image of a fill operation applied to the image `img`. `$fill()` performs the exact same search and computation as `$wand()`. However, instead of returning a selection as a `int[]{}`, `$fill()` takes that selection and sets every pixel in that selection to the color `c` in `img`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/fill.png) `$fill_selection()`
1.  ```js
    $fill_selection(image img, color c, int[]{} selection) -> image
    ```
    Returns the resultant image of a fill operation applied to the image `img` where all the pixels in `selection` are set to `c` in `img`.
2.  ```js
    $fill_selection(image img, color c) -> image
    ```
    Returns the resultant image of a fill operation applied to the image `img` where all the pixels in the current selection in the active Stipple Effect project are set to `c` in `img`.