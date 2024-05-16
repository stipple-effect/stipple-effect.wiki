[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

If you cannot find the function you are searching for, it may be categorized as one of the following:
* [Layer functions](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Layer-functions)
* [Frame functions](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Frame-functions)
* [Color functions](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Color-functions)
* [Selection functions](https://github.com/jbunke/stipple-effect/wiki/API-%E2%80%93-Selection-functions)

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### `$get_project()`
```js
$get_project() -> project
```
Returns the current active project in Stipple Effect.
### `$get_projects()`
```js
$get_projects() -> project[]
```
Returns an array of all of the projects that are currently loaded into Stipple Effect.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/new_project.png) `$new_project()`
```js
$new_project(int w, int h) -> project
```
Creates a new project with a canvas size specified by `w` x `h` pixels, sets it to be the active project in Stipple Effect, and returns its reference.

**Constraints:** `0 < w <= 800 && 0 < h <= 800`

## Statements (functions that return nothing)

### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/save.png) `$save()`
```js
$save(project p);
```
Saves the project `p` if `p` has a valid save association. That is, `p` has been assigned a folder, a file name, a valid project type for its contents (whether STIP, single PNG, GIF, etc.) and any associated metadata.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/resize.png) `$resize()`
```js
$resize(project p, int w, int h);
```
Resizes the project `p` with a new canvas of dimensions `w` x `h` pixels.

**Constraints:** `0 < w <= 800 && 0 < h <= 800`
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/pad.png) `$pad()`
```js
$pad(project p, int l, int r, int t, int b);
```
Pads the project `p` by `l` pixels to the left, `r` pixels to the right, `t` pixels upwards, and `b` pixels downwards. Arguments for `l`, `r`, `t` and `b` can be negative if one wants to trim the project rather than pad it in any direction.

**Constraints:**

* Let `p.w` represent the current canvas width of project `p` in pixels
* Let `p.h` represent the current canvas height of project `h` in pixels
* Let `p.w' = l + p.w + r`
* Let `p.h' = t + p.h + b`

`0 < p.w' <= 800 && 0 < p.h' <= 800`
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/stitch_split_frames.png) `$stitch()`
```js
$stitch(project p, int dim, bool horizontal);
```
Stitches the frames of the project `p` together, allotting `dim` frames to every row if `horizontal` is true, or to every column if `horizontal` is false.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/stitch_split_frames.png) `$split_px()`
```js
$split_px(project p, int frm_w, int frm_h, bool horizontal, bool trunc_x, bool trunc_y);
```
Splits the project `p` into frames of `frm_w` x `frm_h` pixels. If `horizontal` is true, frames are sequenced left to right, top to bottom. If `horizontal` is false, frames are sequenced top to bottom, left to right. If `trunc_x` is true, any remaining content on the X-axis will be truncated and discarded. If `trunc_x` is false and `p.w % frm_w != 0`, an additional frame is allotted for every row that is partially populated by the remaining content. `trunc_y` follows by analogy.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/stitch_split_frames.png) `$split()`
```js
$split(project p, int cols, int rows, bool horizontal, bool trunc_x, bool trunc_y);
```
Splits the project `p` into `cols` x `rows` frames where `cols` is the number of columns and `rows` is the number of rows into which `p` is subdivided. If `horizontal` is true, frames are sequenced left to right, top to bottom. If `horizontal` is false, frames are sequenced top to bottom, left to right. If `trunc_x` is true, any remaining content on the X-axis will be truncated and discarded. If `trunc_x` is false and `p.w % cols != 0`, an additional frame is allotted for every row that is partially populated by the remaining content. In this case, the project would end up being divided into (`cols` + 1) columns rather than `cols` columns. `trunc_y` follows by analogy.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/new_project.png) `$new_project()`
```js
$new_project(int w, int h);
```
Creates a new project with a canvas size specified by `w` x `h` pixels, and sets it to be the active project in Stipple Effect.

**Constraints:** `0 < w <= 800 && 0 < h <= 800`