## Description of each three-mesh-ui component : 

**Text:**    
Inline component, it cannot be added directly to the scene. You must add it to a `Block` instance, because it is the parent Block that define its `position`. A `Text` instance look for the `textType` attribute in itself or its ancestors, and render a type of text accordingly. The different types of `Text` behave very differently, so for the sake of performance, you should [read more about this.](https://github.com/felixmariotto/three-mesh-ui/wiki/Choosing-a-Text-type)

**Block:**   
The basic building block of the library, it can be added directly to the `THREE.Scene`, and you can set its `position`, `rotation` and `scal`e like any other `THREE.Object3D`. It behaves like a [flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) by default, so you can add more `Block` inside a `Block`, and set their layout with `contentDirection`, `alignContent` and `justifyContent`, similarly to how you would do in CSS.

**Keyboard:**   
High-level component, it is constituted of `Blocks` and `Texts` components to provide a keyboard. To interact with the keys, you will want to use the `setupState` and `setState` methods of the keys. The `Keyboard` component has two special properties, `panels` and `keys`, assigned with arrays filled with the keyboard's inner `Blocks`.