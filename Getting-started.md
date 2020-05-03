## What is it for ?

**three-mesh-ui** is a small library for building VR user interfaces. The objects it creates are [Three.Mesh](https://github.com/mrdoob/three.js/blob/dev/src/objects/Mesh.js), usable directly in a [three.js](https://threejs.org) scene like any other mesh.

## Why ?

In a normal three.js workflow, most people build the user interfaces with HTML/CSS, either the normal way on top of the Canvas element in which the scene is drawn, or with Three.CSS3DRenderer, which visually transforms normal DOM elements so they look like they are in a 3D scene.   

In immersive VR, none of these two options is available. The goal of **three-mesh-ui** is to offer a tool similar to HTML/CSS to build genuine meshes that can be used the normal way inside a three.js scene rendered with WebGLRenderer.

## Tutorial

As **three-mesh-ui** is designed to work on top of a normal three.js workflow, we will start our tutorial at the end of the [starter three.js tutorial](https://threejs.org/docs/#manual/en/introduction/Creating-a-scene). By the end of the tutorial, we will have created a scene similar to [this demo](https://three-mesh-ui.herokuapp.com/0_basic_setup.html), viewable in VR.

_Rest of this article under construction_