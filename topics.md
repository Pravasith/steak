#

# Topics checklist - Project Structure & CMake set up

## Intro - Hook

- 40-50 seconds of me talking to the camera

- Hey guys, about 2 years ago I decided to write my own game engine using C++
  and Vulkan. At the time, I barely knew C++, so I started from the basics,
  books, tutorials. Once i felt confident in my C++ skills, i started learning
  vulkan, after struggling for a long time, i finally had my first triangle on
  screen, then i made this cube, (i had to study a little bit of linear algebra
  for that), then i started writing complex things like loading 3d models, and
  rendering the scene (show scene demo) with some lights, i started getting into
  the fun part of graphics programming! Then, as i started gaining more and more
  experience writing systems, i wrote a complex animation system and now i'm
  using my engine make a 3D sci-fi game! More on that later.

- But by this point i had re-written my engine twice, and now, i'm rewriting it
  for the 3rd time. Why am writing it all over again from scratch? You see, the
  first time, i was learning how to do things, and i just made things work, the
  2nd time, i rewrote pretty good systems, but i neglected CMake, the build
  system. CMake is not separate from your engine architecture, it's not a
  separate thing from your systems you write in your engine. It was bad project
  structure. I rushed my CMake setup, I didn’t think properly about how the
  engine should be split into systems, and eventually the codebase started
  fighting me.

- Hey guys, about 2 years ago i decided to write a custom game engine using C++
  and Vulkan, at the time i didn't know anything about C++, so i studied. I
  spent most of my free time just reading a C++ book (show bjarne's book cover
  on one side of the screen, next to my face) and watching tutorials (show C++
  youtube thumbnails) . Once i began to get the hang of it, i decided to start
  learning vulkan. so i followed through the tutorials, and after a few months
  of struggling to understand, i finally saw a triangle on screen! (show
  triangle on one side), then i made this cube! (show cube video) Have you
  noticed something? it rotates! to make it rotate, i had to go back to learn
  some math, specifically linear algebra! (show 3b1b playlist), then i started
  writing complex things like loading 3d models, and rendering the scene (show
  scene demo) with some lights, i started getting into the fun part of graphics
  programming! Then, as i started gaining more and more experience writing
  systems, i wrote a complex animation system and now i'm using my engine make a
  3D sci-fi game! More on that later, but in this whole journey, i had to
  re-write my engine 2 times. And now i am in the middle of my 3rd rewrite. The
  first time, i was just learning things, and i didn't care much about the
  architecture, but the 2nd time i designed a good architecture, i took some
  time to learn 'CMake' properly, the build system, as the engine grew in size
  (show engine folders), i have a much better understanding of graphics, vulkan,
  and the maths so i'm began re-writing it for the 3rd time. This time i took
  the time to learn CMake, and i realised that having a good, clean base project
  architecture in place let's you avoid lots of unnecessary wastage of time! So
  if you've decided to write a game engine, the way you set up your initial
  architecture matters a lot, and it's very heavily dependent on your cmake
  setup, in this video, we're gonna do exactly that. We're gonna first talk
  about the engine's lifecycle, what happens programatically when the engine
  first starts to the moment it closes, and then we'll talk about what the
  different types of programs are, and the crucial role cmake plays in the
  initial architecture, and then we're gonna start writing a simple game engine
  project, that you guys can use as a base to write your own custom engine!

-

- Started small with Triangle, then Cube, then something complex, anim system

- First i made it in blender, then animated it, exported via gltf, and then hand
  wrote an entire animation system myself, from this one chapter from this book!

- Deviating away from tutorials - fighting my own code

- But the biggest mistake I made wasn’t graphics programming. It was completely
  half-assing my project structure and build system.

- When it was cmake time, i was in a hurry and half assed the setup. I needed to
  spend time on GOOD PROJECT STRUCTURE and a GOOD BUILD SYSTEM design.

- I SHOULD'VE learned cmake properly. Takes a week. (1hr per day)

- To write a good engine, you should try to be a good systems designer. And your
  first task in your engine is a system design task. Design your architecture of
  the game, and going through the tutorials lets you understand gives you a very
  high skill in System design.

- If you learn CMake correctly, you will learn a LOT about the practical C++
  ecosystem - Very useful early on - you should be able to add in any external
  thirdparty libraries or make your own little libraries or tools with ease.

- Now, through out this tutorial, I'll speed run through a sample C++
  project/cmake setup that's exactly the same what i did for my game engine.

- I'm also gonna do a basic system design that's very similar to my engine.

- We will build a full compile toolchain set up - including cross compiling to
  another platform while on another platform, for example in this video i'm
  gonna show you how to do it for windows if you're working from a linux machine
  and build third party libraries to your project.

- At the end if you follow along, you should be able to have a boilerplate code
  structure as a template to write your own game engine.

## Small intro - Game demo

- Before starting, i wanna show off my game.
- Concept stage, idea is to make a sci-fi game with lots of mech robots, in a
  90s anime aesthetics.

## CMake setup and Game engine project

- Project structure
- We're making a game engine, we're making a tool, not the game itself, so the
  build system configurations for the engine would be different from that of the
  actual game.
- Actually as I explain things, I'll start implementing so you guys can follow
  through and repeat the steps for your own engine.
- Note that the whole github repo is linked in the description, so if you ever
  need to look up things for reference, you can use it.
- Make a folder called Steak (that's the name of the project)
- Engine, Games, Editor - separate folders
- Make CML files for all first, just to have basic separation.
- Introduce translation unit, and the compilation pipeline.
- Then fill in Engine and Design your systems - segregregation of libraries -
  like Core, Graphics, etc
- Core, Graphics, Events, Animation, Renderer, ...
- Game folders - And CMLs
- Editor folders - And CMLs
- Before we jump in with writing CML, we need 3 things:
  1. What's CMake? CMake is a build system generator
     - CMake is a build system configurator/generator. It generates the platform
       specific build system, so you can focus on the real deal - your
       programming.
  1. Basics of CMake language, and how Translation units work, and compilation
  1. How it all ties everything together. - Configure/generate stage, build
     stage, install stage.
- How to use cmake from command line
- How to use CMake tutorials, their reference manuals while writing CMLs
- Okay now let's define our translation units. Write C++ files in all folders -
  Engine, Game templates, and Editor - write simple libraries, connect them.
- Show how to make executables with simple examples (from the project)
- Libraries, linking together libraries
- Connect them with translation units logic earlier, introduce public, private,
  interface logic, then subdirectories
- language fundamentals
  1. macros, functions, and lists
  1. conditionals and loops.
  1. Organizing with include
- How to make Config variables. Show enable debug mode, secret mode, build flags
  etc (how they help from inside code), and cache variables
- Then CMakePresets.json - move config to presets file.
- CMake Targets - what are they?
- Important target commands - target_sources(), target_link_libraries()
- Target compile definitions, features (but don't need it for me)
- Again, EMPHASISE on knowing translation units and compiler, linker, stages, to
  understand the nomenclature of CMake. You learn this once and you never
  forget, these things make things easier for you!
- Library concepts, Static & Shared libraries, an Interface library, and object
  libraries
- Then Testing - we're gonna read about it, but ignore it.
- Install - Most important part! How do we serve our application? Install
  settings for the project. Engine, Games and Editor
- Install Popcorn library, and other artifacts - dependencies like glfw & vulkan
  \- using find_dependencies and exporting targets and a version file.
- Write a test cpp app that uses Popcorn library, test all libraries

## Summary - big picture

- Before doing this, learn the basics of C++, Vulkan, Linear Algebra, and CMake
  from the tutorials, then use CMake tuts as reference, and follow this one for
  the bigger picture guidance.
- To summarize.
  1. CMake is a build system generator, generates build systems.
  1. 3 phases of a build system - config/generator, build, install
  1. Translation units, and how their roles in compilation stages
  1. Design your systems - segregregation of libraries - like Core, Graphics,
     etc
  1. CMake language rules - know how to use the language, the command line
     commands, and make the structure of a project, and CMake project
     configs/presets.
  1. CMake targets, plan your libraries.
  1. Types of Libraries, static, shared, object libraries etc
  1. Then installing libraries and using them in an app

## Future videos

- About Vulkan, but short Old-school tutorials like this
- Then video game devlogs, probably about modelling
