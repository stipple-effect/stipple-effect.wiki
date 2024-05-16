[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

If you cannot find the function you are searching for, it may be categorized as a [frame function](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Frame-functions).

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### `$get_layer()`
1.  ```js
    $get_layer() -> layer
    ```
    Returns the current editing layer of the active project in Stipple Effect.
2.  ```js
    $get_layer(project p) -> layer
    ```
    Returns the current editing layer of the project `p`.
3.  ```js
    $get_layer(project p, int i) -> layer
    ```
    Returns the layer at layer index `i` in project `p`.
### `$get_layers()`
```js
$get_layers(project p) -> layer[]
```
Returns an array of all the layers in project `p`, with the lowest layer at index 0.
### `$get_layer_index()`
```js
$get_layer_index(project p) -> int
```
Returns the layer index of the current editing layer of project `p`.
### `$is_linked()`
```js
$is_linked(layer l) -> bool
```
Returns `true` if the frames in layer `l` are linked, `false` otherwise.
### `$is_enabled()`
```js
$is_enabled(layer l) -> bool
```
Returns `true` if the layer `l` is enabled i.e. visible, `false` otherwise.
### `$is_opaque()`
```js
$is_opaque(layer l) -> bool
```
Returns `true` if the layer `l` has an opacity of 1.0 (represented as 255 in Stipple Effect), `false` otherwise.
### `$get_opacity()`
```js
$get_opacity(layer l) -> float
```
Returns the opacity of layer `l` as a float ranging from 0.0 (transparent) to 1.0 (opaque).

## Statements (functions that return nothing)

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/frames_linked.png) `$link_frames()`
```js
$link_frames(layer l);
```
Links the frames of the layer `l` together. This means that all of the frames in `l` will display the same image, and that changes made on any frame of layer `l` will extend to all other frames as well. The linked content will be set from the current frame index.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/frames_unlinked.png) `$unlink_frames()`
```js
$unlink_frames(layer l);
```
Unlinks the frames of the layer `l`. If `l` was previously linked, all its frames will still initially appear to be the same, but can now be modified independently.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/layer_disabled.png) `$disable_layer()`
```js
$disable_layer(layer l);
```
Disables the layer `l`, i.e. makes it invisible.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/layer_enabled.png) `$enable_layer()`
```js
$enable_layer(layer l);
```
Enables the layer `l`, i.e. makes it visible.
### `$set_layer_index()`
```js
$set_layer_index(project p, int i);
```
Sets the editing layer index of project `p` to `i`. Layers are ordered from the bottom up, so an index of 0 will correspond to the lowest layer.

**Constraints:** `0 <= i < #|$get_layers(p)`

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/new_layer.png) `$add_layer()`
```js
$add_layer(project p);
```
Adds a new layer to the project `p` directly above the current editing layer. The new layer becomes the new editing layer.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/duplicate_layer.png) `$duplicate_layer()`
```js
$duplicate_layer(project p);
```
Duplicates the current editing layer of project `p` and places the duplicate directly on top of the initial layer. The duplicate layer becomes the new editing layer.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/remove_layer.png) `$remove_layer()`
```js
$remove_layer(project p);
```
Removes the current editing layer of the project `p` if `p` has at least one other layer. If the layer to be removed is the bottommost layer, the editing layer becomes the new bottommost layer after the removal. Otherwise, the new editing layer becomes the layer below the layer that was removed.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_layer_down.png) `$move_layer_down()`
```js
$move_layer_down(project p);
```
Swaps the current editing layer of the project `p` with the layer below it if it is not the lowest layer in `p`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_layer_up.png) `$move_layer_up()`
```js
$move_layer_up(project p);
```
Swaps the current editing layer of the project `p` with the layer above it if it is not the top layer in `p`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/merge_with_layer_below.png) `$merge_with_below()`
```js
$merge_with_below(project p);
```
Merges the current editing layer of the project `p` with the layer below it if the editing layer is not the lowest layer in `p`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/flatten.png) `$flatten()`
```js
$flatten(project p);
```
Flattens project `p`, compressing all of its contents down to a single layer.
### `$set_opacity()`
```js
$set_opacity(layer l, float opacity);
```
Sets the opacity of the layer `l` to `opacity`. Opacity ranges from 0.0 (transparent) to 1.0 (opaque).

**Constraints:** `0.0 <= opacity <= 1.0`
