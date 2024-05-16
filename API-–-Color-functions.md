[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

## Expressions (functions that return a value)

References take the form `$func_name(args) -> return_type`.

### `$get_primary()`
```js
$get_primary() -> color
```
Returns the current Stipple Effect system primary color.
### `$get_secondary()`
```js
$get_secondary() -> color
```
Returns the current Stipple Effect system secondary color.
### `$get_pal()`
```js
$get_pal() -> color{}
```
Returns the currently selected Stipple Effect system palette as a set of its colors if one exists.
### `$has_pal()`
```js
$has_pal() -> bool
```
Returns `true` if there is at least one palette in Stipple Effect at the time of the call, `false` otherwise.
### `$hsv()`
1.  ```js
    $hsv(float h, float s, float v, int a) -> color
    ```
    Returns a color built from its hue, saturation, value and alpha components. Unlike `rgb()`, which takes as arguments integer values ranging from 0 to 255, each of the HSV component arguments (`h`, `s` and `v`) is a float ranging from 0.0 to 1.0. `a`, however, is still an integer from 0 to 255.
2.  ```js
    $hsv(float h, float s, float v) -> color
    ```
    Returns a color built from its hue, saturation and value components.

    `$hsv(h, s, v) <=> $hsv(h, s, v, 255)`
### `$hue()`
```js
$hue(color c) -> float
```
Returns the hue of a color `c` as a float ranging from 0.0 to 1.0. Since hue is a circular/angular property, a hue of 0.0 and a hue of 1.0 are identical. A hue of 0.0 is conventionally assigned to red ([`#ff0000`](https://en.wikipedia.org/wiki/Red), for example), while green is assigned to 1/3 (120°) and blue is assigned to 2/3 (240°). You can read more about hue [here](https://en.wikipedia.org/wiki/Hue#Defining_hue_in_terms_of_RGB).
### `$sat()`
```js
$sat(color c) -> float
```
Returns the [saturation](https://en.wikipedia.org/wiki/Colorfulness#Saturation) of a color `c` as a float ranging from 0.0 to 1.0.
### `$value()`
```js
$value(color c) -> float
```
Returns the [value](https://en.wikipedia.org/wiki/HSL_and_HSV) of a color `c` as a float ranging from 0.0 to 1.0.

## Statements (functions that return nothing)

### `$set_primary()`
```js
$set_primary(color c);
```
Sets the Stipple Effect primary color to `c`.
### `$set_secondary()`
```js
$set_secondary(color c);
```
Sets the Stipple Effect secondary color to `c`.
### ![](https://raw.githubusercontent.com/jbunke/stipple-effect/master/res/icons/new_palette.png) `$new_pal()`
```js
$new_pal(color{} cs, string name);
```
Creates a new palette in Stipple Effect from the set of colors `cs` with the name `name`.
