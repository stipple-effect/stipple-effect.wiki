[`< back to API overview`](https://github.com/jbunke/stipple-effect/wiki/Scripting-API)

### `project`
This represents a Stipple Effect project, which is internally represented by the [`SEContext`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/project/SEContext.java) class.

### `layer`
This represents a layer of a Stipple Effect project. Internally, the `layer` type is represented by objects of the record [`LayerRep`](https://github.com/jbunke/stipple-effect/blob/master/src/com/jordanbunke/stipple_effect/scripting/util/LayerRep.java). `LayerRep` stores an immutable reference to the project that contains the layer, and to its layer index. This means that a `layer` reference in script can be "spoiled" - i.e. cease to refer to the same layer or no longer refer to a valid layer at all - if the number of layers in the project are changed, or if the order of the layers in the project is changed.
