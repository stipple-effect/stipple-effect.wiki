[`< back to API overview`](Scripting-API)

## Properties
The _DeltaScript_`color` type has been extended for _Stipple Effect_ with properties for hue, saturation and value.

These following definitions use the arbitrary color `C` as their scope.

### Hue (`hue`)
```js
C.hue -> float
```
Returns the hue of a color `C` as a `float` ranging from 0.0 to 1.0. Since hue is a circular/angular property, a hue of 0.0 and a hue of 1.0 are identical. A hue of 0.0 is conventionally assigned to red ([`#ff0000`](https://en.wikipedia.org/wiki/Red), for example), while green is assigned to 1/3 (120°) and blue is assigned to 2/3 (240°). You can read more about hue [here](https://en.wikipedia.org/wiki/Hue#Defining_hue_in_terms_of_RGB).

### Saturation (`sat`)
```js
C.sat -> float
```
Returns the [saturation](https://en.wikipedia.org/wiki/Colorfulness#Saturation) of a color `C` as a `float` ranging from 0.0 to 1.0.

### Value (`val`)
```js
C.val -> float
```
Returns the [value](https://en.wikipedia.org/wiki/HSL_and_HSV) of a color `C` as a `float` ranging from 0.0 to 1.0.
