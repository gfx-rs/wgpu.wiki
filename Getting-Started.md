Table of Contents:
- [Prerequisites](#prerequisites)
  - [Setting up the nightly toolchain](#setting-up-the-nightly-toolchain)
- [Generating header](#generating-header)
- [Generating static library](#generating-static-library)
- [Running an example](#running-an-example)
  - [Triangle](#triangle)
  - [Compute](#compute)
  - [Remote](#remote)

## Prerequisites
Before getting started with wgpu, there are some necessary components that have to be installed and configured.

To build wgpu:
- [Rust compiler](https://www.rust-lang.org/)
- (Windows only) Updated Windows SDK

To build wgpu examples:
- C compiler which matches the Rust target (e.g. [MSVC](https://visualstudio.microsoft.com/vs/features/cplusplus/), [Clang](https://clang.llvm.org/), or [GCC](https://gcc.gnu.org/))
- [GLFW 3](https://www.glfw.org/)
- (Windows only) [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)

To ensure the examples run correctly, it's also useful to ensure drivers for any installed graphics APIs (e.g. Vulkan, DirectX 12, etc.) are up-to-date.

## Generating header
The [wgpu](https://github.com/gfx-rs/wgpu/blob/master/ffi/wgpu.h) and [wgpu-remote](https://github.com/gfx-rs/wgpu/blob/master/ffi/wgpu-remote.h) headers are already included in the source code, but it'll be handy to know how to generate them yourself.

For header generation, wgpu is using [cbindgen](https://github.com/eqrion/cbindgen). This can be installed by using the following command:
```bash
cargo install cbindgen
```

cbindgen uses unstable features only available on the nightly toolchain. Install the nightly toolchain by using the following command:
```bash
rustup toolchain install nightly
```

In the Makefile, the header commands are prefixed by `ffi-`. [FFI](https://en.wikipedia.org/wiki/Foreign_function_interface) means "Foreign Function Interface", more information can be found in the link.

To generate the wgpu header, use the following command:
```bash
make ffi/wgpu.h
```

To generate the wgpu remote header, use the following command:
```bash
make ffi/wgpu-remote.h
```

The headers will be located in the [ffi](https://github.com/gfx-rs/wgpu/tree/master/ffi) folder in the repository.

## Generating static library
Both the [wgpu](https://github.com/gfx-rs/wgpu/tree/master/wgpu-native) and the [wgpu-remote](https://github.com/gfx-rs/wgpu/tree/master/wgpu-remote) Rust code can be compiled separately into a static library.

In the Makefile, the static library commands are prefixed by `lib-`. 

To generate the wgpu static library, use the following command:
```bash
make lib-native
```

To generate the wgpu remote static library, use the following command:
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
make run-example-triangle
```

### Compute
To generate the Compute example, use the following command:
```bash
make run-example-compute
```

### Remote
To generate the Remote example, use the following command:
```bash
make run-example-remote
```
