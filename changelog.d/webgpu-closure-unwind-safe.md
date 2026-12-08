+++
category = "bug-fixes"
area = "webgpu"
+++

Fixed building the WebGPU backend for WebAssembly targets that unwind on panic, such as Emscripten, where `wasm-bindgen` requires its closures to be `UnwindSafe`.
