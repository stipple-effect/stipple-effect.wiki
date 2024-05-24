[`< back to API overview`](Scripting-API)

## Overview
The global namespace for this API is `$SE`. All Stipple Effect functions that are not called on an object or "scope" are called on the global namespace.

## Typed functions
Typed functions are the global functions that return a value.

Form:
```js
$SE.func_name(parameters) -> return_type
```
<!-- get projects -->
### `get_projects`
```js
$SE.get_projects() -> project[]
```
Returns an array of the projects that are currently opened in Stipple Effect.

<!-- TODO -->
### `TODO`
```js
$SE.TODO(parameters) -> type
```
Returns TODO.

## Void functions
Void functions are the global functions that return nothing.

Form:
```js
$SE.func_name(parameters);
```

<!-- TODO -->
### `TODO`
```js
$SE.TODO(parameters);
```
Does TODO.
