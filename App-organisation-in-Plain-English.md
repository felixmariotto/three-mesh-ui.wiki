In this article we will see how three-mesh-ui works internally. It will be explained in Plain English, with however the assumption that you have at least a basic understanding of how [three.js](https://github.com/mrdoob/three.js) works and how to use it.

## three-mesh-ui purpose

three-mesh-ui primary purpose is to provide an easy way to add user interfaces for virtual reality experiences built with three.js. It is designed to be integrated easily in an existing three.js project, as opposed to a framework like React360 or aFrame.

It doesn't make any assumption as to how the user interfaces can be interacted. That is, it is designed to produce [THREE.Object3Ds](https://threejs.org/docs/#api/en/core/Object3D), and from there the user can decide how to interact with this in a normal three.js workflow ( it can be tested for intersection with [THREE.Raycaster](https://threejs.org/docs/#api/en/core/Raycaster) ). This way, the user is free to integrate three-mesh-ui components in any kind of experience, involving any kind of controls (even VR hands controls).

## How a component is built

A three-mesh-ui component is an object inheriting from [THREE.Object3Ds](https://threejs.org/docs/#api/en/core/Object3D). So far there is 4 of them : [Block](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Block.js), [InlineBlock](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/InlineBlock.js), [Text](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Text.js) and [Keyboard](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Keyboard.js).
Keyboard is different because it is the only component that is composed with other components. Therefore, it could be deemed a high-level component.

If you look at the code of these components, you will see that they are composed of several modules. For instance, [this file](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Block.js) is the main module of the Block component. [Here](https://github.com/felixmariotto/three-mesh-ui/blob/2bbd609e7fb54dd0d03960438606f6612fb8c69d/src/components/Block.js#L24-L30), it [composes](https://en.wikipedia.org/wiki/Composition_over_inheritance) the component with the several modules that are needed for its behaviour, over a THREE.Object3D instance. We will study these behaviour modules in the next chapter.

## Components behaviour modules

Components behaviour modules are all placed in [this directory](https://github.com/felixmariotto/three-mesh-ui/tree/master/src/components/core).

### [BoxComponent](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/BoxComponent.js)

Behaviour of [Block](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Block.js), [InlineBlock](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/InlineBlock.js) and [Keyboard](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Keyboard.js), it is used for retrieving this component size (acccording to children dimension if undefined), and positioning children components inside itself. A BoxComponent (component with BoxComponent behaviour) is not responsible for positioning itself inside its parent, its parent is the only responsible for this.

### [InlineComponent](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/InlineComponent.js)

At the moment it does not add any behaviour to a component, but an `isInline = true` parameter, so that parents can know how to position this component. Used for the composition of [InlineBlock](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/InlineBlock.js) and [Text](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Text.js).

### [InlineManager](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/InlineManager.js)

Responsible for positioning inline components children of a component. It only works if its children have a `component.inlines` property. This property is set by the children themselves in their `parseParams` function, it's an array containing objects with at least these properties : `height`, `width`, `anchor` and `lineBreak`.   
`width` and `height` obviously contain the dimension of the element to position.   
`anchor` is the distance between the lowest point of the element to position, and the line in which it's positioned. Principally responsible for offsetting letter like "p" or "q".   
`lineBreak` is either `null` or `'possible'` or `'mandatory'`, it indicates how much a line break is desirable on this element.

### [MaterialManager](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/MaterialManager.js)

Responsible for assigning and updating materials to its component. Materials are created once, then their parameters ([shader uniforms](https://threejs.org/docs/#api/en/materials/ShaderMaterial.uniforms)) are updated when necessary. [Material clipping planes](https://threejs.org/docs/#api/en/materials/Material.clippingPlanes) are updated every frame for each component, in order to dynamically hide every part of this component which is overflowing out of ancestor components with `hiddenOverflow === true`.

### [TextManager](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js)

Only used in the composition of [Text](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/Text.js), its methods are called by Text for :   
- Determining the size of a given glyph
- Creating individual [MSDFGlyph](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/content/MSDFGlyph.js) and merging them to create a single text [THREE.Mesh](https://threejs.org/docs/#api/en/objects/Mesh)