# Updating things : 

In order for the components to display a new state after you create, update, or add them to parents, you must call `ThreeMeshUI.update()`.   

This is typically placed in the render loop.

# three-mesh-ui components : 

### Text:    
Inline component, it cannot be added directly to the scene. You must add it to a `Block` instance, because it is the parent Block that define its `position`.

### Block:   
The basic building block of the library, it can be added directly to the `THREE.Scene`, and you can set its `position`, `rotation` and `scale` like any other `THREE.Object3D`. It behaves like a [flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) by default, so you can add more `Block` inside a `Block`, and set their layout with `contentDirection`, `alignContent` and `justifyContent`, similarly to how you would use `flex-direction`, `align-items`, and `justify-content` in CSS.

### InlineBlock: 
It's like a `Block`, but you can add it in a `Block` along with some text, and it will position itself inline with the text, like a letter. It can be used for icons and emojis for instance.

### Keyboard:   
High-level component, it is constituted of `Blocks` and `Texts` components to provide a keyboard. To interact with the keys, you will want to use the `setupState` and `setState` methods of the keys. The `Keyboard` component has two special properties, `panels` and `keys`, assigned with arrays filled with the keyboard's inner `Blocks`.

# MeshUIComponent

Internally, all components, whether `Text`, `Block` or `Keyboard` have something important in common : they inherit from [`MeshUIComponent`](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/MeshUIComponent.js).     
MeshUIComponent is the core of this library, here we will look more closely into its methods (accessible from any component).

### `MeshUIComponent.update( updateParsing,  updateLayout, updateInner )`   
Schedule an update for this component, which will only happen when you call `ThreeMeshUI.update()`.   
The three parameters are booleans, and correspond to the type of update that you want to schedule.   
Usage of `update` is advanced and not necessary for a basic usage of three-mesh-ui, since it is called internally by `MeshUIComponent.set`.

### `MeshUIComponent.setupState( options )`    
Creates a `state` with parameters, that is recorded internally and that you will later be able to set at runtime with `setState`. It takes an object with the following parameters :   
- _state (string)_ : name of the new state
- _attributes (object)_ : object containing attributes (`attributeName: value`)
- _onSet (function)_ : callback function, called when the state is set

### `MeshUIComponent.setState( state: string )`    
Set a saved state as this component's current state, and update its attributes with the attributes you passed in `setupState`. When you call `setState`, it calls the callback you passed in `setupState`.

### `MeshUIComponent.set( options )`   
Set the component's attributes, then call updates according to the type of attributes you set. It takes an object, with `key: value` corresponding to the possible attributes and their possible values. More about this bellow.

### `MeshUIComponent.onAfterUpdate`   
Optional callback that get called after any update.   
Example [here](https://felixmariotto.github.io/three-mesh-ui/#onafterupdate)

# Attributes

Attributes are a component's parameters. You should avoid setting them directly (`component.attribute = value`), unless you manually call `component.update` with the right parameters (see above). The easiest way to use this library is to set attributes with `component.set` and/or `component.setupState` + `component.setState`.

### List of attributes

- __width:__    
Width of the component.   
Value in world units.   
Not effective on Text.   
This attribute does not propagate to children.   

- __height:__    
Height of the component.   
Value in world units.   
Not effective on Text.   
This attribute does not propagate to children.   

- __fontSize:__
Font Size of the text content.   
Height in world space.   
Propagate to the children components.   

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
This attribute does not propagate to children.   

- __alignContent:__   
Position the `Blocks` inside this components in the direction perpendicular to the direction of `contentDirection`.   
If `contentDirection` is `row` or `row-reverse`, then `alignContent` can be `top`, `center` or `bottom`.   
If `contentDirection` is `column` or `column-reverse`, then `alignContent` can be `right`, `center` or `left`.   
Not effective on inline components.   
This attribute does not propagate to children.   

- __justifyContent:__    
Position the `Blocks` inside this components along the direction of `contentDirection`.   
Can be `start`, `center` or `end`.   
Not effective on inline components.   
This attribute does not propagate to children.   

- __content:__    
String representing the text content of this component.   
Only useful on a Text component.   
This attribute does not propagate to children.   

- __interLine:__    
Distance between each lines of inline components inside this component.   
Not effective on an inline component, it is the parent component that compute the positions of inline components.   

The attributes bellow will only trigger a paint update, which is faster than a layout update.   
If you want to animate your layouts at 60FPS, you should stick to updating these attributes.

- __fontColor:__    
Color of the text.   
It does not propagate to children.     

- __fontOpacity:__    
Opacity of the text.   
It does not propagate to children.     

- __backgroundColor:__    
Color of the background.   
It does not propagate to children.     

- __backgroundOpacity:__    
Opacity of the background.   
It does not propagate to children.     

- __backgroundTexture:__    
[THREE.Texture](https://threejs.org/docs/#api/en/textures/Texture) to be used for this background.   
It does not propagate to children.     

- __backgroundSize:__   
Texture mapping of the panel.   
Can be `stretch`, `contain` or `cover`.   
Example [here](https://felixmariotto.github.io/three-mesh-ui/#background_size).  

- __borderRadius:__    
Radius of the rounded edges.   
Only effective on `Blocks` and `InlineBlocks`.   

- __borderWidth:__    
Width of the border.   
Only effective on `Blocks` and `InlineBlocks`.   

- __borderColor:__    
A three.js [Color](https://threejs.org/docs/?q=Color#api/en/math/Color).   
Color of the border.
Only effective on `Blocks` and `InlineBlocks`.   

- __offset:__    
Distance on the Z direction between this component and its parent.    

The attributes bellow will trigger no update at all.

- __hiddenOverflow:__   
Similar to CSS `overflow: 'hidden'`, it crops the parts of children that are out of its inner limit (width - padding).   
This feature uses three.js local clipping, so don't forget to enable local clipping with `renderer.localClippingEnabled = true`   
Example [here](https://felixmariotto.github.io/three-mesh-ui/#hidden_overflow)
