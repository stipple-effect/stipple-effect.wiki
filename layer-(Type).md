[`< back to Types`](API-%E2%80%93-Types)

## Overview
This represents a layer of a Stipple Effect project. Internally, the `layer` type is represented by objects of the record [`LayerRep`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/LayerRep.java). `LayerRep` stores an immutable reference to the project that contains the layer, and to its layer index. This means that a `layer` reference in script can be "spoiled" - i.e. cease to refer to the same layer or no longer refer to a valid layer at all - if the number of layers in the project are changed, or if the order of the layers in the project is changed.

These following definitions use the arbitrary layer `L` as their scope.

## Properties
Form:
```js
L.property_name -> property_type
```

### `index`
```js
L.index -> int
```
Returns the layer index of `L`. The lowest layer in a project has an index of 0.

### `project`
```js
L.project -> project
```
Returns the `project` to which `L` belongs.

## Typed functions
Typed functions are the functions of `layer` that return a value.

Form:
```js
L.func_name(parameters) -> return_type
```

### `is_linked`
```js
L.is_linked() -> bool
```
Returns `true` if the frames in layer `L` are linked, `false` otherwise.

### `is_enabled`
```js
L.is_enabled() -> bool
```
Returns `true` if the layer `L` is enabled i.e. visible, `false` otherwise.

### `is_opaque`
```js
L.is_opaque() -> bool
```
Returns `true` if the layer `L` has an opacity of 1.0 (represented as 255 in Stipple Effect), `false` otherwise.

### `get_opacity`
```js
L.get_opacity() -> float
```
Returns the opacity of layer `L` as a float ranging from 0.0 (transparent) to 1.0 (opaque).

### `get_frame`
```js
L.get_frame(int i) -> image
```
Returns an image of the canvas contents of layer `L` at frame index `i`. If the frames of layer `l` are linked, the function will return the linked content.

## Void functions
Void functions are the functions of `layer` that return nothing.

Form:
```js
L.func_name(parameters);
```

### `set_opacity`
```js
L.set_opacity(float opacity);
```
Sets the opacity of the layer `L` to `opacity`. Opacity ranges from 0.0 (transparent) to 1.0 (opaque).

**Constraints:** `0.0 <= opacity <= 1.0`

### `set_frame`
```js
L.set_frame(int i, image content);
```
Sets the content to the frame at index `i` of the layer `L` to the image `content`. The dimensions of `content` must be the same as the canvas size of the project associated with `L`.

### `edit_frame`
```js
L.edit_frame(int i, image drawn);
```
Like `set_frame`, but instead of overwriting the previous contents of the frame, `edit_frame` draws the image `drawn` on top of the frame's existing contents.

### `wipe_frame`
```js
L.wipe_frame(int i);
```
Erases the contents of the frame at index `i` of the layer `L`. Resultingly, frame `i` of `L` will consist of a fully transparent image.
