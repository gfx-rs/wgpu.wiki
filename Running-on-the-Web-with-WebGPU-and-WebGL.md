Running on the web is still work-in-progress. The WebGL backend is still experimental and is missing many features and WebGPU support in browsers is only available in nightly browsers.

#### WebGPU Support

As of 2021-01-23, you need to enable experimental flags on your browser to use WebGPU -- for up to date browser implementation status, check [webgpu.io](https://webgpu.io). Notably, `wgpu-rs` is often ahead in catching up with upstream WebGPU API changes. We keep the `gecko` branch pointing to the code that should work on latest Firefox.

#### WebGL Code Changes

To use WebGL, the following changes to your code must be made:
 - When creating an instance and enumerating adapters, you must use `wgpu::BackendBit::all()`.
 - Enable the `webgl` feature of wgpu.

## Compiling for WASM

To run examples on the `wasm32-unknown-unknown` target, first build the example as usual, then run `wasm-bindgen`:

```bash
# Checkout `gecko` branch that matches the state of Firefox
git checkout upstream/gecko

# Install or update wasm-bindgen-cli
cargo install -f wasm-bindgen-cli --version 0.2.73

# Build with the wasm target
# Since "cross" is enabled by default but useful for this target, we disable default features
RUSTFLAGS=--cfg=web_sys_unstable_apis cargo build --no-default-features --target wasm32-unknown-unknown --example hello-triangle

# Generate bindings in a `target/generated` directory for the hello-triangle example
wasm-bindgen --out-dir target/generated --web target/wasm32-unknown-unknown/debug/examples/hello-triangle.wasm
```

## Setting up WebGPU

Create an `index.html` file in `target/generated` directory and add the following code:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  </head>
  <body>
    <script type="module">
      import init from "./hello-triangle.js"; // Change this file to the name of the example you are using
      init();
    </script>
  </body>
</html>
```

## Setting up WebGL

First you need to copy the following files from spirv-cross's [wasm folder](https://github.com/grovesNL/spirv_cross/tree/master/wasm)
and into your `target/generated`:

- [`spirv_cross_wrapper_glsl.wasm`](https://github.com/grovesNL/spirv_cross/raw/master/wasm/spirv_cross_wrapper_glsl.wasm)
- [`spirv_cross_wrapper_glsl.js`](https://github.com/grovesNL/spirv_cross/raw/master/wasm/spirv_cross_wrapper_glsl.js)

Then, create an `index.html` file in `target/generated` directory and add the following code:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  </head>
<body>
  <script src="./spirv_cross_wrapper_glsl.js"></script>
  <script type="module">
    import init from "./hello-triangle.js"; <!-- Change this file to the name of the example you are using -->
    window.addEventListener("load", () => {
      const module = window.sc_internal_wrapper().then(module => {
        window.sc_internal = module;
        init();
      });
    });
  </script>
  </body>
</html>

```

## Running the Code

Now run a web server locally inside the `target/generated` directory to see the `hello-triangle` in the browser. Examples of servers are rust's
[`simple-http-server target/generated`](https://crates.io/crates/simple-http-server),
[`miniserve target/generated`](https://crates.io/crates/miniserve), or other languages
`ruby -run -e httpd -p 8000 target/generated`.
Python's debug server (`python -m http.server target/generated`) may have issues with MIME types causing failures.