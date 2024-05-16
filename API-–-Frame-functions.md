[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

If you cannot find the function you are searching for, it may be categorized as a [layer function](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Layer-functions).

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### `$get_frame_content()`
```js
$get_frame_content(layer l, int i) -> image
```
Returns an image of the canvas contents of layer `l` at frame index `i`. If the frames of layer `l` are linked, the function will return the linked content.
### `$get_frame_index()`
```js
$get_frame_index(project p) -> int
```
Returns the current frame index of the project `p` in the workspace.
### `$get_frame_count()`
```js
$get_frame_count(project p) -> int
```
Returns the number of frames in the project `p`.
### `$is_anim()`
```js
$is_anim(project p) -> bool
```
Returns `true` if the project `p` has multiple frames, `false` otherwise (i.e. only has a single frame).

## Statements (functions that return nothing)

### `$set_frame_content()`
```js
$set_frame_content(layer l, int i, image content);
```
Sets the content to the frame at index `i` of the layer `l` to the image `content`. The dimensions of `content` must be the same as the canvas size of the project associated with `l`.

### `$edit_frame()`
```js
$edit_frame(layer l, int i, image drawn);
```
Like `$set_frame_content()`, but instead of overwriting the previous contents of the frame, `$edit_frame()` draws the image `drawn` on top of the frame's existing contents.
### `$wipe_frame()`
```js
$wipe_frame(layer l, int i);
```
Erases the contents of the frame at index `i` of the layer `l`. Resultingly, frame `i` of `l` will consist of a fully transparent image.
### `$set_frame_index()`
```js
$set_frame_index(project p, int i);
```
Sets the active frame index of the project `p` to `i`.

**Constraints:** `0 <= i < $get_frame_count(p)`

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/new_frame.png) `$add_frame()`
```js
$add_frame(project p);
```
Adds a new frame to the project `p` directly after the current active frame. The new frame becomes the new active frame.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/duplicate_frame.png) `$duplicate_frame()`
```js
$duplicate_frame(project p);
```
Duplicates the current active frame of project `p` and places the duplicate directly after the initial frame. The duplicate frame becomes the new active frame.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/remove_frame.png) `$remove_frame()`
```js
$remove_frame(project p);
```
Removes the current active frame of the project `p` if `p` has at least one other frame. If the frame to be removed is the first frame, the active frame becomes the new first frame after the removal. Otherwise, the new active frame becomes the frame before the frame that was removed.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_frame_back.png) `$move_frame_back()`
```js
$move_frame_back(project p);
```
Swaps the current active frame of the project `p` with the frame before it if it is not the first frame in `p`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/move_frame_forward.png) `$move_frame_forward()`
```js
$move_frame_forward(project p);
```
Swaps the current active frame of the project `p` with the layer after it if it is not the last frame in `p`.
