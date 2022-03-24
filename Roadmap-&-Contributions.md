## If you wish to take part in the development, reading this will help : 

three-mesh-ui is open for contributions and collaborations, and happy to welcome you in.

To better understand the inner working of this library, you can read this [article about three-mesh-ui organisation in Plain English](https://github.com/felixmariotto/three-mesh-ui/wiki/App-organisation-in-Plain-English). It will save you some time running across the library files looking for clues.

A few words about the library purpose : it is designed to be easy to add in existing three.js projects, and must provide only and strictly user interfaces. Three-mesh-ui makes no assumptions as to how the THREE.Object3Ds it creates will be interacted with. All the code used for interacting with user interfaces in the [live demos](https://felixmariotto.github.io/three-mesh-ui) is situated in the [examples directory](https://github.com/felixmariotto/three-mesh-ui/tree/master/examples) of this app, just to provide examples of interactions. All future ways of interacting with UI in examples should be placed in this directory as well. If you wish to extend three-mesh-ui in a way that goes past its boundaries, it may be good to consider creating a fork instead.

A few rules for contributing : 
- Create or post in an [issue](https://github.com/felixmariotto/three-mesh-ui/issues) about your modification project before to work on it, in order to know if this work is already being addressed by another contributor.
- Use `npm run lint` to lint your code according to the style rules of the project.

# Roadmap / Wishlist : 

Ordered by expected difficulty.   
Click to access the related Github issue.

### Easy

- [Adding more keyboard layouts](https://github.com/felixmariotto/three-mesh-ui/issues/21)
- [x] [Support kerning](https://github.com/felixmariotto/three-mesh-ui/issues/22)
- [x] [Update Webpack to output a minified bundle](https://github.com/felixmariotto/three-mesh-ui/issues/23)

### Intermediate

- [Adding a default font](https://github.com/felixmariotto/three-mesh-ui/issues/20)
- [Creating example of how to scroll with a VR controller](https://github.com/felixmariotto/three-mesh-ui/issues/24)
- [x] [Support `justifyContent: 'space-between' and 'space-evenly'`](https://github.com/felixmariotto/three-mesh-ui/issues/25)
- [x] [Reducing three.js bundling size](https://github.com/felixmariotto/three-mesh-ui/issues/26)
- [Support `width/height: 'auto'`](https://github.com/felixmariotto/three-mesh-ui/issues/27)

### Hard

- [Add support for more text types](https://github.com/felixmariotto/three-mesh-ui/issues/28)
- [Support text background (for text selection)](https://github.com/felixmariotto/three-mesh-ui/issues/29)
