Table of Contents:
- [Prerequisites](#prerequisites)
- [Setup Windows](#setup-windows)
- [Generating headers](#generating-headers)
- [Running an example](#running-an-example)

## Prerequisites
Before getting started with Wgpu, there are some necessary components that have to be installed and configured. 

- [Rust compiler](https://www.rust-lang.org/)
- C compiler
  - [GCC](https://gcc.gnu.org/)
  - [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)
- [GLFW 3](https://www.glfw.org/)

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

## Generating headers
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

## Running an example
TODO
