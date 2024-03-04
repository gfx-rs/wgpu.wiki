
Running the examples
====================

This section will show you how to get the necessary dependencies for running the examples included in wgpu-rs.

Dependencies
------------
The project requires
- The rust compiler ([installation instructions](https://www.rust-lang.org/))
- Drivers for your graphics card. Note that some platforms have multiple possible driver backends (e.g. DX12 or Vulkan on Windows).
- git ([installation instructions](https://git-scm.com/downloads))

Cloning
-------

When you have installed the tools above then you can clone this repository

```bash
git clone --depth 1 https://github.com/gfx-rs/wgpu.git
cd wgpu
```

Running the examples
--------------------

You can run the examples using the `wgpu-examples` binary.

```bash
# Show a list of all examples
cargo run --bin wgpu-examples

# Run the cube example
cargo run --bin wgpu-examples cube
```