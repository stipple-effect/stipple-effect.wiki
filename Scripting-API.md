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
`$save(project);`
`$resize(project, int w, int h);`
`$pad(project, int l, int r, int t, int b);`
`$stitch(project, int dim, bool horizontal);`
`$split_px(project, int frm_w, int frm_h, bool horizontal, bool trunc_x, bool trunc_y);`
`$split(project, int cols, int rows, bool horizontal, bool trunc_x, bool trunc_y);`
`$new_project(int w, int h);`
`$flatten(project);`

## Layer
`$link_frames(layer);`
`$unlink_frames(layer);`
`$disable_layer(layer);`
`$enable_layer(layer);`
`$set_layer_index(project, int index);`
`$add_layer(project);`
`$duplicate_layer(project);`
`$remove_layer(project);`
`$move_layer_down(project);`
`$move_layer_up(project);`
`$merge_with_below(project);`
`$set_opacity(layer, float opacity);`

## Frame
`$set_frame_content(layer, int index, image content);`
`$edit_frame(layer, int index, image drawn);`
`$wipe_frame(layer, int index);`
`$set_frame_index(project, int index);`
`$add_frame(project);`
`$duplicate_frame(project);`
`$remove_frame(project);`
`$move_frame_back(project);`
`$move_frame_forward(project);`

## Color
`$set_primary(color);`
`$set_secondary(color);`
`$new_pal(color{}, string name);`

## Selection
`$set_selection(project, int[]{} selection);`
`$select_all(project);`
`$deselect(project);`
`$invert_selection(project);`
`$set_side_mask(int[] side_mask);`