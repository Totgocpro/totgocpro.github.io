---
title: "Splatoon 3 reverse, How I played bad apple on splatoon 3 ink"
date: 2026-12-23
permalink: /blog/bad-apple-on-ink/
description: "A lot of time, passed to learn nvn functions, and make crazy software to debug and reverse them, summarized under 10 minutes"
tags: [reverse, Splatoon3, graphics]
---

Hi! In this blog post, I plan to showcase all the work I’ve done and the time I’ve invested recently, with the ultimate goal (though not the final objective) of getting "Bad Apple!!" to play on the ink in *Splatoon 3*.

Vocabulary used :

- Nvn : the graphics api for the nintendo switch (and Nvn2 is for the switch 2). Think of this as the Switch's Vulkan/OpenGL.
- Exlaunch : a framework by shadowninja108 (see Credits), that allow to implements hooks in switch programs (Think of this as the Switch's Frida loader)
- HyperEx : a private framework based on Exlaunch
- RenderDoc : a software used to debug and profile vulkan / opengl frame
- Fake heap : In Exlaunch (and HyperEx) the FakeHeap is an area in the .bss, used as a "heap" for C++ elements

# The starting point

This project originally started as a Splatoon 3 mod menu using ExLaunch. (That is never finished)
On this project I wanted to "Hide all the layout / UI2D layer" of the game. The easy way I think about it was to just hook nvn functions (that are really really easy to hook, from `nvnBootstrapLoader`).

The way that I figured how the hell I will do that was simple : Hook every drawing function and add debug log.

For example, it took me **one week** to end with this conclusion (that allowed me to hide the UI2D layer), (That was also because, back then, I was already struggling to understand how things worked in general.) :

Basically the game render UI2D textures using `nvnCommandBufferDrawElementsBaseVertex` (and only UI2D uses this function), for rendering text UI2D uses `nvnCommandBufferDrawElementsInstanced` with this exact "structure" :
```C++
    nvnCommandBufferDrawElementsInstanced(
        buffer,
        nvn::DrawPrimitive::TRIANGLES,    // Always TRIANGLES
        nvn::IndexType::UNSIGNED_SHORT,   // Always UNSIGNED_SHORT
        6,                                // Always 6
        buffaddr,                         // Always the same for all text
        0,                                // Always 0
        0,                                // Always 0
        instanceCount                     // Can change
    )
```
- `nvnCommandBufferDrawElementsInstanced` is always preceded with a `nvnCommandBufferBindVertexBuffer`, with a size=112 for text
- `nvnCommandBufferDrawElementsInstanced` is always preceded with a `nvnCommandBufferBindVertexStreamState`, with a stride=28 for text
(112 / 28 = 4 vertex, 1 quad per glyph I believe)

so one week to figure how to hide things is very long. Next, for finding a function (I called `RenderUI` in my notes), you basically need to trace the call tree upwards.

# NvnDoctor

So, at this point, if I have to spend another whole week on something as stupid as hiding text and the 2D UI via nvn, I don’t think I’ll be around to tell you about it.

So I developed a software (a exlaunch mod + a external software). This software is basically RenderDoc for Nvn, with some feature added.

![Nvn Doctor viewer](/images/NvnDoctorViewer.png)

This software was split in 2 parts :

## Viewer

The real tool behind that, shown in the screenshot :

- A frame replayer (based on some eden emulator code)
- A shader decompiler (also from eden)
- The "Magic graph", basically a graph of nvn call and their call stack, useful to reverse how splatoon render things, and wrapper (for example UI2D with my `RenderUI` thing). With a decompiler this tab is really powerful.
- The "Resource tab", the list of buffer, shaders, textures and stuff like that

## Injected payload

The injected payload (exlaunch) basically hook nvn functions, and record stuff that is useful to record, easy and quick, L-Stick and it generate a capture of the next frame on the sd card (the viewer can next open it), It record calls, and the call stack (for the magic / callstack graph), the payload also store basically everything useful to replay it after

With this software I am now able to debug any nvn frame, under a minute (all the UI2D stuff are now much easier to see)

# NvDEI (NvnDirectExecutableInjectable or NvnDirectExecutableInjector)

Now I am able to easily see how splatoon render things, my next wall is the fact that writing a lot of random `C++` nvn things is still very, very time consuming, and you can't forget any unloading thing, the ram space is limited, you need to think about "should I set this to the game's heap, or the fake heap" (because Nvn will not allow resource loading from the fake heap + the fake, and game heap is limited). NvDEI is written using my HyperEx framework (I will not do a paragraph about it, mainly because it has a rather specific philosophy, that I won't explain). It uses a ImGui backend (similar to the one [there](https://github.com/Totgocpro/ImGui-nvn), with some differences, like a dedicated command buffer for ImGui rendering).

NvDEI fixes this issue directly : Think of this as the "Iris shader" mod (minecraft), but for Nvn.
You write a *shader pack* easily in 6 or 7 yml files, add compiled shader (see credits or with [this tool](https://github.com/nvnprogram/uam-nvn)) in a folder, textures in a folder. NvDEI load them directly, manage multi-pack loading, and all of the crazy and complicated stuff at once. Just type your shit and let it run it, without any `C++` line.

At the current state, the majority of the toolbox and tool is made for Badapple, and Ink shader patching, but I will probably continue to add feature, for newer packs.

# Finally the Bad Apple !! Shader pack

Now I have all the pieces of the puzzle:

- A really all in one good tool to see how the game render things
- A Shader pack loader

The pack is straightforward, instead of patching all of the ink shader, I decided to use a "sentinel" color, injected directly in the ink shader. The sentinel is `[65024.0, 0.0, 64512.0, 1.0]`, it is a HDR invalid color : this is why, on the video the ink is bloomy and pink at the start, before the shader pass is enabled. Next a shader pass is injected directly (after the ink) with the `R11G11B10F` format (just because I wanted and it worked), it searches for this sentinel, and draw Bad Apple textures on top of it. For the projection, I captured the Camera Ubo directly, and used in the shader.

Note also that the resolution is kinda trash, mainly because I was limited with the ram.

At this point the ENTIRE bad apple shader pack cloc is really fun :

```shell
       7 text files.
       6 unique files.                              
       3 files ignored.

github.com/AlDanial/cloc v 2.10  T=0.01 s (568.5 files/s, 53439.1 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
YAML                             3              1              0            160
GLSL                             2             18              2            131
Python                           1             33            125             94
-------------------------------------------------------------------------------
SUM:                             6             52            127            385
------------------------------------------------------------------------------
```

Only some python code (used to generate textures). NvDEI manages all of the crazy logic.

NvDEI current cloc :
```shell
     118 text files.
     118 unique files.                                          
       0 files ignored.

github.com/AlDanial/cloc v 2.10  T=0.07 s (1655.1 files/s, 192007.6 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
C++                             67           1443             26           9476
C/C++ Header                    51            571             83           2090
-------------------------------------------------------------------------------
SUM:                           118           2014            109          11566
-------------------------------------------------------------------------------
```

Currently, in certain scenes (Alterna), the shader does not work. (maybe a different shader / addrs, I didn't took any capture in these scenes).

# New "shader packs" ?

Think of this project as a PoC for what I believe NvDEI is capable of; that is essentially the main takeaway I’d like people to have (not the "Bad Apple" part, I’ve already shown that it’s just ~385 lines total (160 of YAML)).

I don't intend to stop here; I plan to create other "packs" using NvDEI that will, to varying degrees, alter the style of Switch games.

# Open-source / Can I test ?

Nah, I do not wish to share NvDEI or my tools for the time being, and I likely never will. The reason is that I do not want to become the "technical support" for this project; furthermore, this type of software could be used for cheating (wallhacks, ESP) in a game that I enjoy.

> Only the binary please...

Even with only sharing the binary of my mod for the cheat reason, GPL licence of some libs, and also don't wanting to become a "technical support", I will not even share the binary. However, if you have the time, this doc is a good starting point to reproduce all that I made.

However, I recalled a mod called Flexlion, which was capable of replacing shaders (though it was more general-purpose than NvDEI, less direct when it came to direct shader modification, and replaced entire shaders rather than binary SASS patches). I will likely share stripped-down versions of what I did for NvDEI within this mod, which is already public.

# Credits ❤️

- [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere)
- [shadowninja108](https://github.com/shadowninja108) (Exlaunch, main framework, [this fork](https://github.com/dt-12345/exlaunch/tree/main))
- All of the peoples that contributed to [OpenEAD](https://github.com/open-ead)
- [Ocornut](https://github.com/ocornut/) (Dear ImGui)
- [MasaGratoR](https://github.com/masagrator) (the nvn-shader-compiler project)
- [Eden](https://git.eden-emu.dev/eden-emu/eden/)

> Small AI models were used occasionally for documentation and ~10% of boilerplate code; this post was written entirely by hand.
