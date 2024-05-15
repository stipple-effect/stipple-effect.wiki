This is the scripting API for _Stipple Effect_. It covers all the extensions made to the _DeltaScript_ base language for _Stipple Effect_, including types and additional native functions.

# Types
### `project`
This represents a Stipple Effect project, which is internally represented by the [`SEContext`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/project/SEContext.java) class.

### `layer`
This represents a layer of a Stipple Effect project. Internally, the `layer` type is represented by objects of the record [`LayerRep`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/LayerRep.java). `LayerRep` stores an immutable reference to the project that contains the layer, and to its layer index. This means that a `layer` reference in script can be "spoiled" - i.e. cease to refer to the same layer or no longer refer to a valid layer at all - if the number of layers in the project are changed, or if the order of the layers in the project is changed.

# Getter functions
## Project
### `$get_project() -> project`
TODO

### `$get_projects() -> project[]`
TODO

### `$new_project(int w, int h) -> project`
TODO

## Layer
### `$get_layer() -> layer`
TODO

### `$get_layer(project) -> layer`
TODO

### `$get_layer(project, int index) -> layer`
TODO

### `$get_layers(project) -> layer[]`
TODO

### `$get_layer_index(project) -> int`
TODO

### `$is_linked(layer) -> bool`
TODO

### `$is_enabled(layer) -> bool`
TODO

### `$is_opaque(layer) -> bool`
TODO

### `$get_opacity(layer) -> float`
TODO

## Frame
### `$get_frame_content(layer, int index) -> image`
TODO

### `$get_frame_index(project) -> int`
TODO

### `$get_frame_count(project) -> int`
TODO

### `$is_anim(project) -> bool`
TODO

## Tools
### `$wand(image, int x, int y, float tolerance, bool global, bool diag) -> int[]{}`
TODO

### `$fill(image, color, int x, int y, float tolerance, bool global, bool diag) -> image`
TODO

### `$fill_selection(image, color, int[]{} selection) -> image`
TODO

### `$fill_selection(image, color) -> image`
TODO

## Color
TODO

## Selection
TODO

# Setter functions
## Project
TODO

## Layer
TODO

## Frame
TODO

## Color
TODO

## Selection
TODO