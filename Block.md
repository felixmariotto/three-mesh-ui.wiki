Block -> [BoxComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/BoxComponent) -> [InlineManager](https://github.com/felixmariotto/three-mesh-ui/wiki/InlineManager)-> [MeshUIComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/MeshUIComponent)

### flex-box-like component, used as container for other components

Keep a [Three.Object3D](https://github.com/mrdoob/three.js/blob/dev/src/core/Object3D.js) that contains its [Frame](https://github.com/felixmariotto/three-mesh-ui/wiki/Frame).    
Trigger the re-computation of its size, whose job is delegated to [BoxComponent](https://github.com/felixmariotto/three-mesh-ui/wiki/BoxComponent).    
Forward updates to inner components