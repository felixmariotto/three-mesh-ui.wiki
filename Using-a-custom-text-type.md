If you don't want to use the default Text type `MSDF` in a component, you must provide a `textType` attribute to this component or one of its ancestors.

Your font file must be a JSON file, that you must hand the standard way to the three-mesh-ui components : 

```javascript
const container = new ThreeMeshUI.Block({
	fontFamily: YourJsonUrl,
	fontTexture: YourImageUrl // if any
});
```