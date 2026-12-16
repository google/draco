# Example

## Quick Start

To start using Draco, you could try the example `webgl_loader_draco.html`. The
code shows a simple example of integration of threejs and Draco Javascript or
WebAssembly decoder. From the example, you should be able to load an encoded
Draco mesh file and visualize it through threejs's fancy 3D tools.

How to run the example code:

1. Clone this project to a working directory, e.g. draco/.

2. From the project's root directory, start a local http server. E.g, with
Python, you could run `python3 -m http.server`.

3. Load javascript/example/webgl_loader_draco.html. You should be able to see a
bunny rendered by threejs using Draco loader.

## Advanced Example

Open `webgl_loader_draco_advanced.html` and click "Choose File" to load your own
encoded Draco file (.drc). To select the Javascript decoder in your code, see
[Force the Javascript Decoder](#force-the-javascript-decoder).

## Force the Javascript Decoder

By default, `DRACOLoader.js` uses the WASM decoder if the browser supports it.
Set the loader's decoder type to `js` to make it fetch `draco_decoder.js`.
Use this code with the three.js scene in a page under `javascript/example/`.

```js
var dracoLoader = new THREE.DRACOLoader();
dracoLoader.setDecoderPath( '../' );
dracoLoader.setDecoderConfig( { type: 'js' } );

// (Optional) Pre-fetch decoder source files (defaults to load on demand).
dracoLoader.preload();

dracoLoader.load( 'models/bunny.drc', function ( geometry ) {

  scene.add( new THREE.Mesh( geometry ) );

  // (Optional) Release the decoder workers when no more loads are needed.
  dracoLoader.dispose();

} );
```
