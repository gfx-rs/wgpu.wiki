Learning materials:
- [Learn wgpu tutorial](https://github.com/sotrh/learn-wgpu)
- [Draw you a triangle for great good](https://github.com/dwbrite/wgpu-rendering-project/wiki/Draw-You-a-Triangle-for-Great-Good)
- Chinese version of [学习 wgpu](https://jinleili.github.io/learn-wgpu-zh/)

Runtimes:
- [Deno](https://deno.land/) JS/TS runtime

[[Middleware|Encapsulating Graphics Work#middleware-libraries]] Libraries that can integrate with your existing `wgpu` application:

- [iced](https://github.com/hecrj/iced) - a cross-platform GUI library
- [terra](https://github.com/fintelia/terra) - large scale terrain renderer
- [glyphon](https://github.com/grovesNL/glyphon) - for your text-y rendering needs
- [wgpu-pbr](https://github.com/tedsta/wgpu-pbr) - realtime PBR renderer for games
- [ReUI](https://github.com/lain-dono/reui) - Renderer for User Interface
- [emu](https://github.com/calebwin/emu) - a GPGPU compute library
- [smaa-rs](https://github.com/fintelia/smaa-rs) - Post process anti-aliasing
- [encase](https://github.com/teoxoy/encase) - WGSL buffer IO helper

Libraries that work with `wgpu`:

- [vent](https://github.com/Snowiiii/Vent-Engine) - A Game-Engine written in Rust with the Goal to be very Fast & User Friendly 
- [coffee](https://github.com/hecrj/coffee) - a whole 2D engine
- [rgx](https://github.com/cloudhead/rgx) - a 2D graphics library
- [imgui-wgpu](https://github.com/Yatekii/imgui-wgpu-rs) - Dear ImGui interfacing
- [pixels](https://github.com/parasyte/pixels) - the easiest way to create a hardware-accelerated pixel frame buffer
- [kas](https://github.com/dhardy/kas) - toolKit Abstraction System
- [oxidator](https://github.com/Ruddle/oxidator) - RTS game engine
- [nannou](https://github.com/nannou-org/nannou) - a creative coding framework
- [harmony](https://github.com/StarArawn/harmony) - a modern 2D/3D engine
- [brawlib](https://github.com/rukai/brawllib_rs) - brawl file parser
- [riddle](https://github.com/vickles/riddle) - an SDL-like native library
- [dotrix](https://github.com/lowenware/dotrix) - 3D game engine for the "Mystic Game"
- [rend3](https://github.com/BVE-Reborn/rend3) - easy 3D library
- [BlueEngine](https://github.com/ElhamAryanpur/BlueEngine) - graphics engine
- [easygpu](https://github.com/khonsulabs/easygpu) - simplifying wrapper
- [wonnx](https://github.com/haixuanTao/wonnx) - ONNX Provider for every GPU on all platforms

Libraries that have support for `wgpu`:

- [conrod](https://github.com/PistonDevelopers/conrod) - shader-based UI
- [grr-2d](https://github.com/norse-rs/grr-2d) - experimental 2D renderer
- [lyon](https://github.com/nical/lyon) - a path tessellation library
- [thyme](https://github.com/Grokmoo/thyme) - theme-able immediate mode GUI
- [egui](https://github.com/emilk/egui) - pure Rust UI library
- [femtovg](https://github.com/adamnemecek/femtovg) - a 2D rendering library
- [nokhwa](https://github.com/l1npengtul/nokhwa) - webcam capture

Applications using `wgpu`:
- https://github.com/raphamorim/rio (A hardware-accelerated GPU terminal emulator)
- https://github.com/dskart/rustcraft (A simple Minecraft like engine)
- https://github.com/kvark/vange-rs (A Vangers game clone)
- https://github.com/timokoesters/nbodysim (Physics N-body simulation)
- https://github.com/arnfaldur/deeper (rogue-like game and engine)
- https://github.com/kunalmohan/dodge-game (Simple driving game)
- https://github.com/expenses/hectic-rs (Small bullet hell game)
- https://github.com/MatusT/vis2-molecules (Render molecular structures)
- https://github.com/Wumpf/blub (3D fluid simulation)
- https://github.com/BVE-Reborn/bve-reborn (train simulator)
- https://github.com/cormac-obrien/richter (Quake renderer)
- https://github.com/Uriopass/Egregoria (society simulator)
- https://github.com/Vurich/goeld (half life clone)
- https://github.com/paulkernfeld/glx (city renderer)
- https://github.com/JMS55/sandbox (falling sand game)
- https://github.com/PolyMeilex/Neothesia (midi visualizer)
- https://github.com/antonok-edm/ampli-Fe (cross-platform VST2 plugin UI)
- https://github.com/khuttun/labyrinth (labyrinth marble game)
- https://github.com/Yatekii/sailor (Open Street Map renderer)
- https://github.com/sajattack/wgputris (wgpu tetris clone)
- https://github.com/ruffle-rs/ruffle (Flash player)
- https://github.com/expenses/cheese (game about mice), also [on itch.io](https://expenses.itch.io/cheese)
- https://github.com/Technici4n/voxel-rs (minecraft clone)
- https://github.com/adamnemecek/shadertoy (shadertoy)
- https://ldjam.com/events/ludum-dare/48/depth-first-search (space dogfighting game)
- https://github.com/niklaskorz/linon/ (non-linear ray casting)
- https://github.com/bmatthieu3/wgpu-sky-rendering (allsky projection rendering)
- https://foo.net/projects/wgpu-life/ (game of life)
- https://veloren.net/
- https://github.com/sajattack/wgputris (tetris)
- https://github.com/MultisampledNight/tic-tac-gpu (tic-tac-toe)
- https://github.com/Blatko1/wgpu_snake (snake)
- https://github.com/lapce/lapce (Lightning-fast and Powerful Code Editor)
- https://github.com/cryscan/web-rwkv (An Implementation of the RWKV language model)
- https://github.com/johnright/nvright (low-latency Neovim GUI for Windows)

Commercial applications:
- https://www.rerun.io/ (Visualization infrastructure for computer vision and robotics)
- https://www.dims.co/
- ~~https://www.dungeonfog.com/~~
- https://cryptowat.ch/apps/desktop
- https://littledungeons.github.io/viro/ (VIRO, a 3D swarm game that runs in the browser on WebGPU, first city free)

Other interesting projects:
- https://www.mattkeeter.com/projects/rayray/ (ray-tracer with wgpu-native on Zig)
- http://perso.ens-lyon.fr/nicolas.levy/ensnano/2021/06/16/intro-to-ensnano.html