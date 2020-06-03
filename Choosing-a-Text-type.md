## MSDF text

_Multi-channel signed distance field_ is a texture representation that can be used along with a shader to draw sharp shapes from low resolution images. In our implementation of MSDF text, each glyph is a four-vectors plane with an MSDF texture mapped on it. At run-time, a shader compute the right pixel color and transparency from this texture.

This means that your text is composed of relatively few vectors, **it saves CPU time and improves overall performance greatly for big texts. However, it can't be used with a custom material.**

In order to create MSDF texts, your components must be assigned an MSDF font **and** an MSDF texture, like so : 
```javascript
const container = ThreeMeshUI.Text({
	textType: "MSDF",
	fontFamily: './assets/Roboto-msdf.json',
	fontTexture: './assets/Roboto-msdf.png'
});
```

Note that MSDF is the default textType, so you only need to manually set textType when you want to override another textType setting, higher in the component tree.

Live demo : https://three-mesh-ui.herokuapp.com/#msdf_text

TTF/MSDF converter : https://msdf-bmfont.donmccurdy.com (produce both font and texture file)   
Note that if you use this converter, you must create a 512x512 texture in order to contain all the glyphs of the charset provided bellow.

More about MSDF here : https://github.com/Chlumsky/msdfgen

## Geometry text

Geometry text is relatively expensive in CPU resource.    

**It creates a glyph geometry for each of the glyphs of your text. Depending on the font you uploaded, glyphs can be made of up to 400 vectors each, so drawing a lot of text with Geometry text is not a good idea.**

**However, you can use Geometry text if you want to use a custom material for your fonts.**
```javascript
const container = ThreeMeshUI.Text({
	textType: "geometry",
	fontFamily: './assets/helvetiker_regular.typeface.json',
	fontMaterial: myCoolMaterial
});
```
This type of text must be used with a facetype font.

Facetype converter for Geometry text :  https://gero3.github.io/facetype.js/

## Charset

In order to use the `Keyboard` with all the supported keymaps (English, Greek... etc.. ), you must provide font files with all the necessary glyphs. Here is the charset containing all the glyphs that you need in order to use the `Keyboard` component : 

`azertyuiopqsdfghjklmwxcvbnAZERTYUIOPQSDFGHJKLMWXCVBN/\*-–+7894561230,;:!?.%$£€={}()[]&~"'#_|°@АаБбВвГгДдЕеЁёЖжЗзИиЙйКкЛлМмНнОоПпРрСсТтУуФфХхЦцЧчШшЩщЪъЫыЬьЭэЮюЯяüÜöÖäÄñÑςερτυθιοπασδφγηξκλζχψωβνμΕΡΤΥΘΙΟΠΑΣΔΦΓΗΞΚΛΖΧΨΩΒΝΜåÅæÆøØ`