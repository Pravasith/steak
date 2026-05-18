#

# CMake steps

## Cmake steps

- Make Engine/Games/Editor

- Components we're going to explore -

  1. Initialization phase -
     1. Create your singletons - like App, Time, Window, Input .. etc
     1. Import your models, parse it, make your scene, .. etc
     1. Make your animation tracks - from models/custom stuff
     1. Make your resources from the parsed scene - Buffers and Images (static,
        dynamic - CPU visible, device local memory)
        1. Static - Objects that don't move at all, like environmental objects,
           terrain
        1. Dynamic - Objects that update every frame like game object
           information (transforms), lights information, camera information,
           transforms
        1. GPU memory - Staging buffers - host coherent and visible
        1. And similarly make Images too
     1. paintPassLayers - Then define your render passes (or paint passes) -
        Attachments, Pipelines, Shaders config
     1. Then command buffers (not user exposed tho)
  1. Game loop phase - Graphics::PaintScene(scene, paintPassLayer)
     1. Perform all the OnUpdate() calls - Update scene data (like transforms,
        lights, animation properties basically), both for:
        1. User updated data (like scene updates), and
        1. for engine updated data (like copy dynamic buffers to accomodate the
           user updated scene data)
     1. Perform all the OnRender() calls - Paint frame with updated data
        according to the paint pass layer config
     1. Perform per frame attachment transitions, synchronization stuff
  1. Cleanup phase -
     1. Perform all the CleanUp() calls - both for:
        1. User created data, and
        1. Engine created data

- App, Time, Window, Events, Layers

- Game uses tracks mouse events and does layer stuff

-
