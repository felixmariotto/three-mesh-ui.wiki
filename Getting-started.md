## setup

What you need before to get started :     
[- node.js (server environment in JavaScript)](https://nodejs.org/en/download/)    
[- NPM (package manager for node.js)](https://www.npmjs.com/get-npm)    
[- GIT (version control manager)](https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/)

## get the minimal _three.js_ app

As **three-mesh-ui** is designed to work on top of a normal three.js workflow, we will start this tutorial by cloning a minimal Three.js VR application.

- Go to [**this repository**](https://github.com/felixmariotto/minimal-three-vr-app), click on `Clone or download`, and copy the url which appears.

- Open a terminal on your computer (command prompt) and navigate to the directory where you want your app directory the be, then input `git clone ` + the url you copied.

- Once the app is cloned, navigate to its directory, then input `npm install` in your terminal.

By the end of this step, you have a working minimal three.js VR app, that you can run locally by inputing **`npm start`** in your terminal in the app directory, which should open a window of your default browser at the adress **`http://localhost:8080/`**

It is VR-ready, so if you visit this page with a VR headset, you can press the "Enter VR" button and start immersion.

## install _three-mesh-ui_

- In your terminal, input **`npm install three-mesh-ui`**, which will install three-mesh-ui in the node_modules directory as a dependency of your project.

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