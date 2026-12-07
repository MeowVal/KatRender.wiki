Something like: 

Platform

↑

Resources

↑

World

↑

Gameplay

or

Renderer → ECS

ECS → Events

Events → nobody

# Frame Execution
Could be something like:

Begin Frame

    ↓

Process Platform Events

    ↓

Process Engine Events

    ↓

Update ECS Systems

    ↓

Build Render Commands

    ↓

Submit Vulkan Work

    ↓

Present