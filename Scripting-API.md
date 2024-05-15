This is the scripting API for _Stipple Effect_. It covers all the extensions made to the _DeltaScript_ base language for _Stipple Effect_, including types and additional native functions.

# Types
### `project`
This represents a Stipple Effect project, which is internally represented by the [`SEContext`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/project/SEContext.java) class.

### `layer`
This represents a layer of a Stipple Effect project. Internally, the `layer` type is represented by objects of the record [`LayerRep`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/LayerRep.java). `LayerRep` stores an immutable reference to the project that contains the layer, and to its layer index. This means that a `layer` reference in script can be "spoiled" - i.e. cease to refer to the same layer or no longer refer to a valid layer at all - if the number of layers in the project are changed, or if the order of the layers in the project is changed.

# Getter functions i.e. native function call expressions
## Project
```js
$get_project() -> project
```
TODO
```js
$get_projects() -> project[]
```
TODO
```js
$new_project(int w, int h) -> project
```
TODO
## Layer
```js
$get_layer() -> layer
```
TODO
```js
$get_layer(project) -> layer
```
TODO
```js
$get_layer(project, int index) -> layer
```
TODO
```js
$get_layers(project) -> layer[]
```
TODO
```js
$get_layer_index(project) -> int
```
TODO
```js
$is_linked(layer) -> bool
```
TODO
```js
$is_enabled(layer) -> bool
```
TODO
```js
$is_opaque(layer) -> bool
```
TODO
```js
$get_opacity(layer) -> float
```
TODO
## Frame
```js
$get_frame_content(layer, int index) -> image
```
TODO
```js
$get_frame_index(project) -> int
```
TODO
```js
$get_frame_count(project) -> int
```
TODO
```js
$is_anim(project) -> bool
```
TODO
## Tools
```js
$wand(image, int x, int y, float tolerance, bool global, bool diag) -> int[]{}
```
TODO
```js
$fill(image, color, int x, int y, float tolerance, bool global, bool diag) -> image
```
TODO
```js
$fill_selection(image, color, int[]{} selection) -> image
```
TODO
```js
$fill_selection(image, color) -> image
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
$hue(color) -> float
```
TODO
```js
$sat(color) -> float
```
TODO
```js
$value(color) -> float
```
TODO
## Selection
```js
$is_selected(project, int x, int y) -> bool
```
TODO
```js
$get_selection(project) -> int[]{}
```
TODO
```js
$has_selection(project) -> bool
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
$save(project);
```
TODO
```js
$resize(project, int w, int h);
```
TODO
```js
$pad(project, int l, int r, int t, int b);
```
TODO
```js
$stitch(project, int dim, bool horizontal);
```
TODO
```js
$split_px(project, int frm_w, int frm_h, bool horizontal, bool trunc_x, bool trunc_y);
```
TODO
```js
$split(project, int cols, int rows, bool horizontal, bool trunc_x, bool trunc_y);
```
TODO
```js
$new_project(int w, int h);
```
TODO
```js
$flatten(project);
```
TODO

## Layer
```js
$link_frames(layer);
```
TODO
```js
$unlink_frames(layer);
```
TODO
```js
$disable_layer(layer);
```
TODO
```js
$enable_layer(layer);
```
TODO
```js
$set_layer_index(project, int index);
```
TODO
```js
$add_layer(project);
```
TODO
```js
$duplicate_layer(project);
```
TODO
```js
$remove_layer(project);
```
TODO
```js
$move_layer_down(project);
```
TODO
```js
$move_layer_up(project);
```
TODO
```js
$merge_with_below(project);
```
TODO
```js
$set_opacity(layer, float opacity);
```
TODO

## Frame
```js
$set_frame_content(layer, int index, image content);
```
TODO
```js
$edit_frame(layer, int index, image drawn);
```
TODO
```js
$wipe_frame(layer, int index);
```
TODO
```js
$set_frame_index(project, int index);
```
TODO
```js
$add_frame(project);
```
TODO
```js
$duplicate_frame(project);
```
TODO
```js
$remove_frame(project);
```
TODO
```js
$move_frame_back(project);
```
TODO
```js
$move_frame_forward(project);
```
TODO

## Color
```js
$set_primary(color);
```
TODO
```js
$set_secondary(color);
```
TODO
```js
$new_pal(color{}, string name);
```
TODO

## Selection
```js
$set_selection(project, int[]{} selection);
```
TODO
```js
$select_all(project);
```
TODO
```js
$deselect(project);
```
TODO
```js
$invert_selection(project);
```
TODO
```js
$set_side_mask(int[] side_mask);
```
TODO