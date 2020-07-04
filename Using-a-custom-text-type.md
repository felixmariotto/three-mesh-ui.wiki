If you don't want to use the default Text type `MSDF` in a component, you must provide a `textType` attribute to this component or one of its ancestors.

Your font file must be a JSON file, that you must hand the standard way to the three-mesh-ui components : 

```javascript
const container = new ThreeMeshUI.Block({
	fontFamily: YourJsonUrl,
	fontTexture: YourImageUrl // if any
});
```

You must update update the [TextManager module](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js).

In TextManager.createText, add a case with the name of your text type, and link to a buildText function in your custom text module : 

```javascript
case 'my-text-type' :
	return MyTextModule.buildText.call( this )
```

This function is supposed to return a THREE.Mesh of the whole text (all glyphs merged in one mesh).

In TextManager.getGlyphDimensions, add a case with the name of your text type, and link to a getGlyphDimensions function in your custom text module : 

```javascript
case 'my-text-type' :
	return MyTextModule.getGlyphDimensions( options )
```
