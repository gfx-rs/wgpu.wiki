External resources
=======================

* wgpu examples, see [[Running the examples]]
* extensive wgpu tutorial https://sotrh.github.io/learn-wgpu/
* API docs https://docs.rs/wgpu/latest/wgpu/
* WebGPU specification (which wgpu follows closely) https://www.w3.org/TR/webgpu/


Important concepts
=======================

Device & Queue
------------------
* `wgpu::Device`
  * All resource creation
  * All functions are &self (no mut!) 
* `wgpu::Queue`
  * All gpu work submission

_Typically_ created once on startup, one each.
Created with set of Features & Limits, enforced independently of actual capabilities (E.g. texture size/formats, number of bound resources, native extensions, …)

Relationship of `RenderPipeline`s & Resources Binding
------------------------------------------------------

A slightly simplified overview of what you need to set up before rendering a frame.

![RenderPipeline & Resource Binding diagram](https://user-images.githubusercontent.com/1220815/196025259-bd9dde60-89ab-48d2-93fd-3d54372677af.svg)

_Round boxes: Temporary desc structs_  
_Cornered boxes: Resources created from a `wgpu::Device`_  
_Bold: What you deal with on a per-frame basis_

BindGroupLayoutEntry have (mostly) corresponding types to BindingResources.  
Compute Pipelines follow a similar pattern.


Drawing a "Frame"
-------------------

A simplified overview of what you need to do to draw a frame.

![life of a frame diagram](https://user-images.githubusercontent.com/1220815/196060082-5d1a4f51-77a5-422a-a071-43cfb07647e8.svg)


_Full lines: Needed for creation_  
_Dashed lines: Providing provided as "information"_

Finish consumes a `CommandEncoder`  
Submit consumes a `CommandBuffer`  
The `TextureView` on `RenderPassColorAttachment` could be from a `Surface`, a special target for the final output!