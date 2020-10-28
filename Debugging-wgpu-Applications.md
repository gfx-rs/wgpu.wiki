This page describes all the tricks and tools aimed at investigating issues related to `wgpu`.

## Native API Validation

`wgpu` goal is to guarantee that only valid workloads reach the low-level APIs under the hood. If anything is not correct, we are going to complain about it. You should never need to listen to the low-level API complains.

This is a big [work-in-progress](https://github.com/gfx-rs/wgpu/issues?q=is%3Aopen+is%3Aissue+label%3Avalidation), however. So in the meantime, it's useful to hear what the low-level validation has to say.

### Vulkan and OpenGL
On Khronos APIs we redirect all the validation output to the console. You will see it as long as:
  1. you run a debug build
  2. you have the validation layers installed (i.e. LunarG SDK)
  2. you capture logging (with something like [env_logger](https://crates.io/crates/env_logger))

### D3D
We request a debug kind of device when running in debug builds. The output goes to the "Windows Debug Output". It can be intercepted with [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview), or you'll see it in the output window if you run the app directly from Visual Studio. To do that, you'll need to "Open Project" and select the executable (instead of a project file).

### Metal
You can either set `METAL_DEVICE_WRAPPER_TYPE=1` in the environment, or launch from XCode, where validation options are configurable in project menus (and enabled by default). To launch from XCode, you can create a project of "External Build System" type, picking `cargo` or any other command as the build system. Then you'd need to edit the target configuration and select the executable.

A full guide that explains how to launch from Xcode is available in [Debugging with Xcode](Debugging-with-Xcode.md).

## GPU Debugging

If the validation is clean, and you are getting incorrect rendering or computing, it's time to dive into GPU debugging. Many tools exist today:
  - RenderDoc can be used on Windows and Linux to capture Vulkan, D3D, and OpenGL.
  - XCode has powerful Metal GPU capture support with full shader debugging.

In order to run your application from XCode, you can create an empty project, select your executable binary, and provide the command line parameters in the project settings.

## CPU Debugging

As `wgpu` is a Rust project, all the regular methods of debugging would work. It's convenient to launch an application from XCode (e.g. as an "External build system" type project), or Visual Studio (just go to "Open Project" and select the executable, adjust the path and parameters).

When looking at a crash/panic, first step is typically enabling `RUST_BACKTRACE=1` in the environment. This will spew out the stack trace, which helps you to locate the problem.

## Rubber Duck Debugging

Hop on to "#wgpu:matrix.org" and try to explain what happens and why. Maybe we listen. Maybe you'll figure out the answer by then ;)

## Tracing Infrastructure

API tracing is built into `wgpu-core` under the "trace" feature. To record a trace through `wgpu-rs`, first make sure this feature is enabled (in wgpu-rs).

There is a `trace_path` optional parameter in [request_device](https://github.com/gfx-rs/wgpu/blob/48decb6d7886bfe85188e1765fcc84eeb0b3be3c/wgpu-core/src/instance.rs#L615). When it's set to an existing folder path, the device will be recording a trace of everything that's going on, to this folder.

Once the trace is recorded, you can zip the folder and attach it to an issue. This should allow anyone, including the developers, to reproduce the issue on their machines, using the `player`:
```bash
cd player
cargo run --features winit -- <trace_folder_path>
```
Read more at [initial PR](https://github.com/gfx-rs/wgpu/pull/619).