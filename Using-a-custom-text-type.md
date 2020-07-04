**This article is strictly about using a custom Text component. To use a custom font, read [this article](https://github.com/felixmariotto/three-mesh-ui/wiki/Creating-your-own-fonts) instead !**

## You don't want to use three-mesh-ui default Text component ?

Although three-mesh-ui only supports one Text component, its architecture makes it easy to stick in your own custom Text component.   

All logic contained in the [`/components` directory](https://github.com/felixmariotto/three-mesh-ui/tree/master/src/components) is Text type agnostic.  
Logic related to the default Text type (MSDF text), is contained in the [`/content` folder](https://github.com/felixmariotto/three-mesh-ui/tree/master/src/content), in [MSDFGlyph.js](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/content/MSDFGlyph.js) and [MSDFText.js](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/content/MSDFText.js)

The process to use your custom Text component is explained bellow, step by step : 

### 1 - Provide your font file

You must provide a `textType` attribute to your Text component or one of its ancestors, containing the name of your custom text type.   
Your font file must be a JSON file, that you must hand the standard way to the three-mesh-ui components :  

```javascript
const container = new ThreeMeshUI.Block({
	textType: 'my-text-type',
	fontFamily: YourJsonUrl,
	fontTexture: YourImageUrl // if any
});
```

### 2 - Provide individual glyph dimension

In [TextManager.getGlyphDimensions](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js#L63-L77), add a case with the name of your text type, and link to a `getGlyphDimensions` function in your custom text module : 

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

In [TextManager.createText](https://github.com/felixmariotto/three-mesh-ui/blob/master/src/components/core/TextManager.js#L23-L57), add a case with the name of your text type, and link to a `buildText` function in your custom text module : 

```javascript
case 'my-text-type' :
	return MyTextModule.buildText.call( this )
```

This function is supposed to return a THREE.Mesh of the whole text (all glyphs merged in one mesh).

In order to build the text mesh, you want to use the information contained in the Text component (`this`) `inlines` parameter.  

`this.inlines` is an array containing one instance of this object for each glyph:

**glyph :** _string : single glyph whose dimensions must be computed_  
**width :** _float : width of the glyph in world unit_  
**height :** _float : height of the glyph in world unit_  
**offsetX :** _float : horizontal offset of the glyph in world unit (if it's a "p" for instance)_  
**offsetY :** _float : vertical offset of the glyph in world unit (if it's a "p" for instance)_  
**anchor :** _float : additional vertical offset of the glyph in world unit related to the glyph type (if it's a "p" for instance)_  

Unlikely to be useful for your purpose but still contained in the `inline` object :   
**fontSize :** _float : font size required by the user (default is 0.05)_  
**lineBreak :** _string : null, "possible" or "mandatory", whether this glyph is line-break-friendly_
