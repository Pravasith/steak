#

# Topics checklist - Project Structure & CMake set up

## Intro - Hook

- Started working on engine 2 years ago, C++, Vulkan
- Making an engine is hard. Vulkan is hard. (not really)
- Started small with Triangle, then Cube, then something complex, anim system
- Deviating away from tutorials - fighting my own code
- When I made my decision to write an engine, i was eager to write everything
  slowed down progress.
- Researched about graphics apis, debated on OGL and Vulkan, chose Vulkan. (very
  happy about this decision)
- When it was cmake time, i was in a hurry and half assed the setup. I needed to
  spend time on GOOD PROJECT STRUCTURE and a GOOD BUILD SYSTEM design.
- I SHOULD'VE learned cmake properly. Takes a week. (1hr per day)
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

## Back to the topic -

- Project structure -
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
- Then fill in engine, then game. Then add CMLs
