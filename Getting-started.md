## By the end of this tutorial, you will know how to create this kind of panel in your Three.js projects : 

![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/07.jpg)

## setup

What you need before to get started :     
[- node.js (server environment in JavaScript)](https://nodejs.org/en/download/)    
[- NPM (package manager for node.js)](https://www.npmjs.com/get-npm)    
[- GIT (version control manager)](https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/)

## get the minimal _three.js_ app

As **three-mesh-ui** is designed to work on top of a normal three.js workflow, we will start this tutorial by cloning a minimal Three.js VR application.

- Go to [**this repository**](https://github.com/felixmariotto/minimal-three-vr-app), click on `Clone or download`, and copy the url which appears.

- Open a terminal on your computer (command prompt) and navigate to the directory where you want your app directory the be, then type `git clone ` + the url you copied.

- Once the app is cloned, navigate to its directory, then type `npm install` in your terminal.

By the end of this step, you have a working minimal three.js VR app, that you can run locally by typing **`npm start`** in your terminal in the app directory, which should open a window of your default browser at the adress **`http://localhost:8080/`**

It is VR-ready, so if you visit this page with a VR headset, you can press the "Enter VR" button and start immersion.

You should see this :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/01.jpg)

## install _three-mesh-ui_

- In your terminal, type **`npm install three-mesh-ui`**, which will install three-mesh-ui in the node_modules directory as a dependency of your project.

- In your preferred code editor, open `src/index.js`, which contains the entirety of the Three.js code of this app, we will only work on this file.

## create a _three-mesh-ui_ panel

- Near the import statements at the top of the file, **import three-mesh-ui** :    
```javascript
import ThreeMeshUI from 'three-mesh-ui'
```

- In global scope, after `scene.add( room );`, create a THREE.Group, that will contain the entirety of the panel we will create, then position it so it is visible from the camera point of view : 
```javascript
const uiContainer = new THREE.Group();
uiContainer.position.set( 0, 1, -1.8 );
uiContainer.rotation.x = -0.55;
scene.add( uiContainer );
```

- Create a Block and add it to the THREE.Group : 
```javascript
const container = ThreeMeshUI.Block({
	height: 1.5,
	width: 1
});
uiContainer.add( container.threeOBJ );
```

This is what you should see :      
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/02.jpg)

## add sub-blocks

- Create two new blocks, that will contain a picture and some text : 
```javascript
const imageBlock = ThreeMeshUI.Block({
	height: 1,
	width: 1,
	offset: 0.1 // distance separating the inner block from its parent
});

const textBlock = ThreeMeshUI.Block({
	height: 0.4,
	width: 0.8,
	margin: 0.05, // like in CSS, horizontal and vertical distance from neighbour
	offset: 0.1 // distance separating the inner block from its parent
});

container.appendChild( imageBlock, textBlock );
```

This is what you should see :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/03.jpg)

## add an image to a block

- Instantiate a THREE.TextureLoader : 
```javascript
const loader = new THREE.TextureLoader();
```

- Load an image, then create a new material and pass it to a Block as `backgroundMaterial` attribute :
```javascript
loader.load('./assets/spiny_bush_viper.jpg', (texture)=> {

	const material = new THREE.MeshBasicMaterial({
		map: texture
	});

	imageBlock.set({
		backgroundMaterial: material
	});

});
```

This is what you should see :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/04.jpg)

## add text

- Before to add text to a Block, it needs a font. Add a font and choose a text type : 
```javascript
container.set({
	fontFamily: './assets/helvetiker_regular.typeface.json',
        textType: "geometry"
});
```
Note that when a Block does not have any font assigned, it look at the parent's font, that's why we are assigning this font to the `container` Block.
To create you own typeface fonts, you can use [this online converter.](https://gero3.github.io/facetype.js/)

- Add a Text component with some content : 
```javascript
const text = new ThreeMeshUI.Text({
	content: 'The spiny bush viper is known for its extremely keeled dorsal scales.'
});

textBlock.appendChild( text );
```

This is what you should see :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/05.jpg)

## style the text

- Set the font material and size : 
```javascript
text.set({
	fontMaterial: new THREE.MeshBasicMaterial({ color: 0xd2ffbd }),
	fontSize: 0.04
});
```

- Tell the text container where to render the text : 
```javascript
textBlock.set({
	alignContent: 'right', // could be 'center' or 'left'
	justifyContent: 'end', // could be 'center' or 'start'
	padding: 0.03
});
```

This is what you should see :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/06.jpg)

## add more text to the same paragraph
```javascript
textBlock.appendChild(
	new ThreeMeshUI.Text({
		content: ' Mind your fingers.',
		fontMaterial: new THREE.MeshBasicMaterial({ color: 0xefffe8 })
	})
);
```

This is what you should see :     
![preview](https://felixmariotto.s3.eu-west-3.amazonaws.com/three-mesh-ui-github/07.jpg)

## that's it
It's all it takes to add user interfaces to your VR experiences.   
Now that you grasped the basics, you can learn more advanced technics by [browsing the examples](https://three-mesh-ui.herokuapp.com) and studying their code.