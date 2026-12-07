# Platform Layer
Responsible for:

* Windowing
* Input
* File system
* Timing
* Threading

Potential implementation:

* GLFW
* ShaderC
* Platform abstraction layer

# Resource Layer
Responsible for:

* Asset loading
* Asset management
* Resource lifetime
* Serialization

Examples:

* Meshes
* Textures
* Materials
* Shaders
* Audio

# Rendering Layer
Responsible for:

* Vulkan device management
* Command recording
* Swapchain management
* Render graph
* Material system

Future:

* Rasterisation
* Ray tracing
* Compute pipelines

# World Layer

Responsible for:

* Entities
* Components
* Queries
* Events

Example systems:

* TransformSystem
* HierarchySystem
* CameraSystem
