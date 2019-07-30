Table of Contents:
- [Prerequisites](#prerequisites)
  - [Setting up the nightly toolchain](#setting-up-the-nightly-toolchain)
- [Setup Windows](#setup-windows)
  - [Setting up GLFW 3](#setting-up-glfw-3)
- [Generating header](#generating-header)
- [Generating static library](#generating-static-library)
- [Running an example](#running-an-example)
  - [Triangle](#triangle)
  - [Compute](#compute)
  - [Remote](#remote)

## Prerequisites
Before getting started with Wgpu, there are some necessary components that have to be installed and configured. 

- [Rust compiler](https://www.rust-lang.org/)
- C compiler
  - [GCC](https://gcc.gnu.org/)
  - [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)
- [GLFW 3](https://www.glfw.org/)

### Setting up the nightly toolchain
Wgpu is using unstable features, which can only be accessed by using the nightly toolchain of Rust.

Install the nightly toolchain by using the following command:
```bash
rustup toolchain install nightly
```

Optionally, but useful is setting this toolchain as your default toolchain by using the following command:
```bash
rustup default nightly
```

## Setup Windows
TODO

### Setting up GLFW 3
TODO

## Generating header
The [wgpu](https://github.com/gfx-rs/wgpu/blob/master/ffi/wgpu.h) and [wgpu-remote](https://github.com/gfx-rs/wgpu/blob/master/ffi/wgpu-remote.h) headers are already included in the source code, but it'll be handy to know how to generate them yourself.

For header generation, Wgpu is using [Cbindgen](https://github.com/eqrion/cbindgen). This has to be installed by using the following command:
```bash
cargo install cbindgen
```

In the Makefile, the header commands are prefixed by `ffi-`. [FFI](https://en.wikipedia.org/wiki/Foreign_function_interface) means "Foreign Function Interface", more information can be found in the link.

To generate the Wgpu header, use the following command:
```bash
make ffi/wgpu.h
```

To generate the Wgpu remote header, use the following command:
```bash
make ffi/wgpu-remote.h
```

The headers will be located in the [ffi](https://github.com/gfx-rs/wgpu/tree/master/ffi) folder in the repository.

## Generating static library
Both the [wgpu](https://github.com/gfx-rs/wgpu/tree/master/wgpu-native) and the [wgpu-remote](https://github.com/gfx-rs/wgpu/tree/master/wgpu-remote) Rust code can be compiled seperately into a static library.

In the Makefile, the static library commands are prefixed by `lib-`. 

To generate the Wgpu static library, use the following command:
```bash
make lib-native
```

To generate the Wgpu remote static library, use the following command:
```bash
make lib-remote
```

The static libraries will be located in the `target` folder in the root of the project.

## Running an example
The examples are located under the [examples](https://github.com/gfx-rs/wgpu/tree/master/examples) directory. We are using a Makefile for running the examples.

In the Makefile, the example commands are prefixed by `example-`.

### Triangle
To generate the Triangle example, use the following command:
```bash
make example-triangle
```

### Compute
To generate the Compute example, use the following command:
```bash
make example-compute
```

### Remote
To generate the Remote example, use the following command:
```bash
make example-remote
```
