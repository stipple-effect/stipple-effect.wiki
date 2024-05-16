This is the scripting API for _Stipple Effect_. It covers all the extensions made to the _DeltaScript_ base language for _Stipple Effect_, including types and additional native functions.

# Types
### `project`
This represents a Stipple Effect project, which is internally represented by the [`SEContext`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/project/SEContext.java) class.

### `layer`
This represents a layer of a Stipple Effect project. Internally, the `layer` type is represented by objects of the record [`LayerRep`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/LayerRep.java). `LayerRep` stores an immutable reference to the project that contains the layer, and to its layer index. This means that a `layer` reference in script can be "spoiled" - i.e. cease to refer to the same layer or no longer refer to a valid layer at all - if the number of layers in the project are changed, or if the order of the layers in the project is changed.

# Getter functions i.e. native function call expressions
References take the form `$func_name(args) -> return_type`.

## Project
```js
$get_project() -> project
```
Returns the current active project in Stipple Effect.
```js
$get_projects() -> project[]
```
Returns an array of all of the projects that are currently loaded into Stipple Effect.
```js
$new_project(int w, int h) -> project
```
Creates a new project with a canvas size specified by `w` x `h` pixels, and returns its reference.

**Constraints:** `w > 0 && h > 0 && w <= 800 && h <= 800`
## Layer
```js
$get_layer() -> layer
```
Returns the current editing layer of the active project in Stipple Effect.
```js
$get_layer(project p) -> layer
```
Returns the current editing layer of the project `p`.
```js
$get_layer(project p, int i) -> layer
```
Returns the layer at layer index `i` in project `p`.
```js
$get_layers(project p) -> layer[]
```
Returns an array of all the layers in project `p`, with the lowest layer at index 0.
```js
$get_layer_index(project p) -> int
```
Returns the layer index of the current editing layer of project `p`.
```js
$is_linked(layer l) -> bool
```
Returns `true` if the frames in layer `l` are linked, `false` otherwise.
```js
$is_enabled(layer l) -> bool
```
Returns `true` if the layer `l` is enabled i.e. visible, `false` otherwise.
```js
$is_opaque(layer l) -> bool
```
Returns `true` if the layer `l` has an opacity of 1.0 (represented as 255 in Stipple Effect), `false` otherwise.
```js
$get_opacity(layer l) -> float
```
Returns the opacity of layer `l` as a float ranging from 0.0 (transparent) to 1.0 (opaque).
## Frame
```js
$get_frame_content(layer l, int i) -> image
```
TODO
```js
$get_frame_index(project p) -> int
```
TODO
```js
$get_frame_count(project p) -> int
```
TODO
```js
$is_anim(project p) -> bool
```
TODO
## Tools
```js
$wand(image img, int x, int y, float tolerance, bool global, bool diag) -> int[]{}
```
TODO
```js
$fill(image img, color c, int x, int y, float tolerance, bool global, bool diag) -> image
```
TODO
```js
$fill_selection(image img, color c, int[]{} selection) -> image
```
TODO
```js
$fill_selection(image img, color c) -> image
```
TODO
## Color
```js
$get_primary() -> color
```
TODO
```js
$get_secondary() -> color
```
TODO
```js
$get_pal() -> color{}
```
TODO
```js
$has_pal() -> bool
```
TODO
```js
$hsv(float h, float s, float v, int a) -> color
```
TODO
```js
$hsv(float h, float s, float v) -> color
```
TODO
```js
$hue(color c) -> float
```
TODO
```js
$sat(color c) -> float
```
TODO
```js
$value(color c) -> float
```
TODO
## Selection
```js
$is_selected(project p, int x, int y) -> bool
```
TODO
```js
$get_selection(project p) -> int[]{}
```
TODO
```js
$has_selection(project p) -> bool
```
TODO
```js
$outline(int[]{} selection, int[] side_mask) -> int[]{}
```
TODO
```js
$single_outline(int[]{} selection, int border_px) -> int[]{}
```
TODO
```js
$double_outline(int[]{} selection, int border_px) -> int[]{}
```
TODO
```js
$get_side_mask() -> int[]
```
TODO

# Setter functions i.e. native function call statements
## Project
```js
$save(project p);
```
TODO
```js
$resize(project p, int w, int h);
```
TODO
```js
$pad(project p, int l, int r, int t, int b);
```
TODO
```js
$stitch(project p, int dim, bool horizontal);
```
TODO
```js
$split_px(project p, int frm_w, int frm_h, bool horizontal, bool trunc_x, bool trunc_y);
```
TODO
```js
$split(project p, int cols, int rows, bool horizontal, bool trunc_x, bool trunc_y);
```
TODO
```js
$new_project(int w, int h);
```
TODO
```js
$flatten(project p);
```
TODO

## Layer
```js
$link_frames(layer l);
```
TODO
```js
$unlink_frames(layer l);
```
TODO
```js
$disable_layer(layer l);
```
TODO
```js
$enable_layer(layer l);
```
TODO
```js
$set_layer_index(project p, int i);
```
TODO
```js
$add_layer(project p);
```
TODO
```js
$duplicate_layer(project p);
```
TODO
```js
$remove_layer(project p);
```
TODO
```js
$move_layer_down(project p);
```
TODO
```js
$move_layer_up(project p);
```
TODO
```js
$merge_with_below(project p);
```
TODO
```js
$set_opacity(layer l, float opacity);
```
TODO

## Frame
```js
$set_frame_content(layer l, int i, image content);
```
TODO
```js
$edit_frame(layer l, int i, image drawn);
```
TODO
```js
$wipe_frame(layer l, int i);
```
TODO
```js
$set_frame_index(project p, int i);
```
TODO
```js
$add_frame(project p);
```
TODO
```js
$duplicate_frame(project p);
```
TODO
```js
$remove_frame(project p);
```
TODO
```js
$move_frame_back(project p);
```
TODO
```js
$move_frame_forward(project p);
```
TODO

## Color
```js
$set_primary(color c);
```
TODO
```js
$set_secondary(color c);
```
TODO
```js
$new_pal(color{} cs, string name);
```
TODO

## Selection
```js
$set_selection(project p, int[]{} selection);
```
TODO
```js
$select_all(project p);
```
TODO
```js
$deselect(project p);
```
TODO
```js
$invert_selection(project p);
```
TODO
```js
$set_side_mask(int[] side_mask);
```
TODO