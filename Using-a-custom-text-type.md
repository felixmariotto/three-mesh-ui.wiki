## You don't want to use three-mesh-ui default Text component ?

Although three-mesh-ui only supports one Text component, its architecture makes it easy to stick in your own custom Text component.   
This process is explained bellow, step by step : 

### 1 - Load your font file

You must provide a `textType` attribute to this component or one of its ancestors, containing the name of your custom text type.   
Your font file must be a JSON file, that you must hand the standard way to the three-mesh-ui components :  

```javascript
const container = new ThreeMeshUI.Block({
	textType: 'my-text-type',
	fontFamily: YourJsonUrl,
	fontTexture: YourImageUrl // if any
});
```

### 2 - Provide individual glyph dimension

In [TextManager.getGlyphDimensions](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js#L63-L77), add a case with the name of your text type, and link to a getGlyphDimensions function in your custom text module : 

```javascript
case 'my-text-type' :
	return MyTextModule.getGlyphDimensions( options )
```

The `options` parameter passed in this function has these parameters :   

**font :** _object : your parsed font JSON file_  
**fontSize :** _float : font size required by the user (default is 0.05)_  
**glyph :** _string : single glyph whose dimensions must be computed_  
**textType :** _string : textType attribute content_  

It must return an object with these parameters : 

**width :** _float : width of the glyph in world unit_  
**height :** _float : height of the glyph in world unit_  
**anchor :** _float : vertical offset of the glyph in world unit_  
 

### 3 - Provide Text mesh creation

You must update update the [TextManager module](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js).

In TextManager.createText, add a case with the name of your text type, and link to a buildText function in your custom text module : 

```javascript
case 'my-text-type' :
	return MyTextModule.buildText.call( this )
```

This function is supposed to return a THREE.Mesh of the whole text (all glyphs merged in one mesh).

