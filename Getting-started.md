## setup

What you need before to get started :     
[- node.js (server environment in JavaScript)](https://nodejs.org/en/download/)    
[- NPM (package manager for node.js)](https://www.npmjs.com/get-npm)    
[- GIT (version control manager)](https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/)

## get the minimal three.js app

As **three-mesh-ui** is designed to work on top of a normal three.js workflow, we will start this tutorial by cloning a minimal Three.js VR application.

- Go to [**this repository**](https://github.com/felixmariotto/minimal-three-vr-app), click on `Clone or download`, and copy the url which appears.

- Open a terminal on your computer (command prompt) and navigate to the directory where you want your app directory the be, then input `git clone ` + the url you copied.

- Once the app is cloned, navigate to its directory, then input `npm install` in your terminal.

By the end of this step, you have a working minimal three.js VR app, that you can run locally by inputing **`npm start`** in your terminal in the app directory, which should open a window of your default browser at the adress **`http://localhost:8080/`**

It is VR-ready, so if you visit this page with a VR headset, you can press the "Enter VR" button and start immersion.

## install three.js and three-mesh-ui

- In your terminal, input **`npm install three three-mesh-ui`**, which will download everything you need to build compelling VR experiences.

