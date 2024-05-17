[`< back`](https://github.com/jbunke/stipple-effect/wiki/Scripting)

### Overview
TODO

### Contract

Preview scripts have somewhat flexible contracts.

They must take a single parameter<sup>a, b</sup>. This can either be an `image` (for scripts intended solely for use with projects that have a single frame) or an array of images `image[]` (these scripts are compatible with both animated and static projects).

They must return either an `image` or an array of images `image[]`. The return type is not correlated with the parameter type.

Thus, the head function of a preview script can take any of the following forms<sup>c</sup>:
1.  ```js
    (image img -> image) { /* contents here... */ }
    ```
2.  ```js
    (image img -> image[]) { /* contents here... */ }
    ```
3.  ```js
    (image[] imgs -> image) { /* contents here... */ }
    ```
4.  ```js
    (image[] imgs -> image[]) { /* contents here... */ }
    ```

<sup>a</sup> - The parameter names `img` and `imgs` are just used as examples.

<sup>b</sup> - The parameter represented by `img`/`imgs` can optionally be declared as immutable by prepending `final` or `~` to the declaration. For example:
```js
(~ image img -> image) { /* contents here... */ }
```

<sup>c</sup> - Preview scripts do not have to have complex function bodies `{ ... }`. For example, the following preview script is valid:
```js
(image[] imgs -> image) -> imgs[0]
```

### More
* [Preview script examples](https://github.com/jbunke/se-script-examples/tree/main/scripts/preview)