[`< back`](Scripting)

### Overview
TODO

Example:
```js
(~ color c -> color) {
    // TODO - greyscale
}
```
Explanation: TODO

### Contract

Color scripts must have take a single `color` parameter<sup>a, b</sup> and return a `color`. Thus, the head function of a color script should be of the following form<sup>c</sup>:
```js
(color c -> color) {
    // contents here...
}
```

<sup>a</sup> - The parameter name `c` is just used as an example.

<sup>b</sup> - The parameter represented by `c` can optionally be declared as immutable by prepending `final` or `~` to the declaration. For example:
```js
(~ color c -> color) { /* contents here... */ }
```

<sup>c</sup> - Color scripts do not have to have complex function bodies `{ ... }`. For example, the following preview script is valid:
```js
(color c -> color) -> rgb(c.r, 0, c.b / 2)
```

### More
* [Color script examples](https://github.com/jbunke/se-script-examples/tree/main/scripts/color)