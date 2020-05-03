InlineManager -> [MeshUIComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/MeshUIComponent)

Keeps track and decides of a component's InlineComponents position, split, etc..   
When a [BoxComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/BoxComponent) updates, it delegates to InlineManager the computation of the inner InlineComponents to InlineManager.   
InlineComponents should have a _chars_ property, that contains the geometries that must be positioned inside this component.