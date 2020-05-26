## Description of each three-mesh-ui component : 

**Text:**    
Inline component, it cannot be added directly to the scene. You must add it to a `Block` instance, because it is the parent Block that define its `position`. A `Text` instance look for the `textType` attribute in itself or its ancestors, and render a type of text accordingly. The different types of `Text` behave very differently, so for the sake of performance, you should [read more about this.](https://github.com/felixmariotto/three-mesh-ui/wiki/Choosing-a-Text-type)

**Block:**   
The basic building block of the library, it can be added directly to the `THREE.Scene`, and you can set its `position`, `rotation` and `scal`e like any other `THREE.Object3D`. It behaves like a [flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) by default, so you can add more `Block` inside a `Block`, and set their layout with `contentDirection`, `alignContent` and `justifyContent`, similarly to how you would do in CSS.

**Keyboard:**   
High-level component, it is constituted of `Blocks` and `Texts` components to provide a keyboard. To interact with the keys, you will want to use the `setupState` and `setState` methods of the keys. The `Keyboard` component has two special properties, `panels` and `keys`, assigned with arrays filled with the keyboard's inner `Blocks`.

## MeshUIComponent

Internally, all components, whether `Text`, `Block` or `Keyboard` have something important in common : they inherit from [`MeshUIComponent`](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/MeshUIComponent.js).     
MeshUIComponent is the core of this library, here we will look more closely into its methods (accessible from any component).

**`MeshUIComponent.update( updateParsing,  updateLayout, updateInner )`**   
Schedule an update for this component. It will only happen when you call `ThreeMeshUpdate.update()`.   
The three parameters are booleans, and correspond to the type of update that you want to schedule.   
Usage of `update` is advanced and not necessary for a basic usage of three-mesh-ui, since it is called internally by `set`.

**`MeshUIComponent.set( options )`**   
Set the component's attributes, then call updates according to the type of attributes you set. It takes an object, with `key: value` corresponding to the possible attributes and their possible values. More about this bellow.

**`MeshUIComponent.setupState( options )`**    
Creates a `state` with parameters, that is recorded internally and that you will later be able to set at runtime with `setState`. It takes an object with the following parameters :   
- _state (string)_ : name of the new state
- _attributes (object)_ : object containing attributes (`attributeName: value`)
- _onSet (function)_ : callback function, called when the state is set

**`MeshUIComponent.setState( state )`**    
Set a saved state as this component's current state, and update its attributes with the attributes you passed in `setupState`. When you call `setState`, it calls the callback you passed in `setupState`.

## Attributes

Attributes are a component's parameters. You should avoid setting them directly (`component.attribute = value`), unless you manually call `component.update` with the right parameters (see above). The easiest way to use this library is to set attributes with `component.set` and `component.setupState` + `component.setState`.

### List of attributes

- __width:__    
Width of the component.   
Value in world units.   
Not effective on inline components.

- __height:__    
Height of the component.   
Value in world units.   
Not effective on inline components   .

- __padding:__    
Space between the component border and its content outer border.   
Value in world units.   
Not effective on inline components.

- __margin:__    
Space between the component border and outer or neighbours components outer border.   
Value in world units.   
Not effective on inline components.   

- __contentDirection:__    
Similar to CSS `flex-direction`, direction of the `Blocks` inside this component.   
Can be `row`, `row-reverse`, `column`, `column-reverse`.   
Not effective on inline components.   

- __alignContent:__   
Position the `Blocks` inside this components in the direction perpendicular to the direction of `contentDirection`.   
If `contentDirection` is `row` or `row-reverse`, then `alignContent` can be `top`, `center` or `bottom`.   
If `contentDirection` is `column` or `column-reverse`, then `alignContent` can be `right`, `center` or `left`.   
Not effective on inline components.   

- __justifyContent:__ gergregreger
- __content:__ gergrgergre
- __interLine:__ grgregregregre
- __textType:__ gregrgergergre
- __fontColor:__ erggergergre
- __fontOpacity:__ gregreger
- __borderRadius:__ gregregergre

The attributes bellow will only trigger a paint update, which is more efficient. If you want to animate your layouts at 60FPS, you should stick to these attributes for updates.
- __fontMaterial:__ gergregreger
- __offset:__ regregregregre
- __backgroundMaterial:__ egregregreg
