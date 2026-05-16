#

# CMake steps

## Cmake steps

- Make Engine/Games/Editor
- Components we're going to explore -
  1. Initialization phase -
     1. Create your singletons
     1. Import your models, parse it, make your scene, .. etc
     1. Make your Resources - Buffers and Images (static, dynamic - CPU visible,
        device local memory)
     1. Static - Objects that don't move at all, like environmental objects,
        terrain
     1. Dynamic - Objects that update every frame like game object information
        (transforms), lights information, camera information, transforms
     1. GPU memory - Staging buffers - host coherent and visible
     1. And similarly make Images too
     1. Then your render passes (or paint passes) - Attachments, Pipelines,
        Shaders and
     1. Then command buffers (not user exposed tho)
  1. Game loop phase -
  1. Cleanup phase -
