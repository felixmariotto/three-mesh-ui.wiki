Text -> [InlineComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/InlineComponent) -> [MeshUIComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/MeshUIComponent)

### inline-like text, that line break when necessary

Keeps a Three.Object3D that contains its text content.    
When set, it parse the text content into individual geometries.   
Triggers the re-computation of its size, whose job is delegated to [InlineComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/InlineComponent) and the containing component's [InlineManager](https://github.com/felixmariotto/three-mesh-ui/wiki/InlineManager).    
Forwards updates to inner components