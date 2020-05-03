**This is the base object to which all the other components delegate.**

It store some generic information about any sub-component: id, parent, children.
**It also store getters functions, whose job are to find a property in this component or its parents.** When it does not find a property in this component or its parent, it returns the default value stored in [Defaults](https://github.com/felixmariotto/three-mesh-ui/wiki/Defaults).

MeshUIComponent also has a "set" method, which updates the component properties, take actions accordingly if necessary, then call the update function of the component whose parameters changed. **All the sub-components internally call MeshUIComponent.set() with the parameters you pass when constructing a new instance, so you should try to pass all the parameters on construction if possible, for better performance.**

```javascript
MeshUIComponent.set({
   attribute: value,
});
```