+++
title = "Volumetric Player"
description = "3D video in the browser: a mesh that changes every frame with video as its texture, so you can look around it while it plays. Written in Rust, compiled to WebAssembly."
weight = 2

[extra]
image = "preview.jpg"
tags = ["Rust", "WebAssembly", "WebGPU", "WebCodecs", "glTF"]
repo = "https://github.com/padgeo/volumetric-player"
link = "https://padgeo.dev/volumetric-player/"
+++

A normal video is a stack of flat pictures. A volumetric video is a stack of 3D
shapes, each with its own picture wrapped around it, so you can look from any
side while it plays. I built a file format for these clips, the tools to make
them, and a player that runs in a web page with nothing to install.

<figure>
  <img src="showcase.jpg" alt="Three moments of the showcase clip: coloured drops of liquid that merge and split">
  <figcaption>The generated showcase clip. <a href="https://padgeo.dev/volumetric-player/">Try it in your browser</a> and drag to look around.</figcaption>
</figure>

## Why I made it

I spent five years at Volograms working on volumetric video, where the players
used their own file type. I wanted to see how far today's open building blocks
would get instead: glTF for the scene, Matroska, VP9 and Opus for the data, and
WebAssembly, WebCodecs and WebGPU to play it. The format builds on MPEG's
published timed-media extensions for glTF and adds the parts I found missing.
It's an experiment, and all of the code is new.

## What it does

- **Plays in the page,** with a camera you can move, lighting, sound and a timeline.
- **Starts before the download ends,** as soon as the measured speed says the
  rest will arrive in time, so a slow connection means one wait, not many.
- **Opens your own clips** from your computer, without uploading anything.
- **Converts animated models:** drop a GLB file on the page and it becomes a
  clip, with skeletons, morph targets and textures baked in.
- **Falls back** to an ordinary recording in browsers that can't run the player.

## How it works

- **Frame numbers keep shape and picture together.** The browser decodes video
  in its own time, so the player never asks "what time is it?" to pick a mesh. It
  looks at the picture it's about to show and draws the mesh with the same number.
- **Geometry is stored as differences.** While the triangles stay the same, each
  frame stores only how its points moved since the last full mesh. Positions are
  quantised to a fine grid and packed with
  [meshoptimizer](https://github.com/zeux/meshoptimizer), and every frame needs
  just one keyframe, so seeking stays cheap.
- **Sound leads.** People notice a gap in sound sooner than a missing picture, so
  with sound on, the picture follows the audio clock.
- **Files are not trusted.** Every count and size is checked before memory is
  allocated, and a bad file gets an explanation while the previous clip plays on.

## What I measured

| | Uncompressed | Compressed | Largest position error |
|---|---|---|---|
| Showcase, 8 s, up to 6,160 triangles | 28.0 MB | **8.9 MB** | 0.005% of the clip's size |
| A real capture, 7 s | 25.8 MB | **8.7 MB** | 0.005% of the clip's size |

Geometry alone shrinks about 4.7×; the video is unchanged.

- Mesh and picture matched on all 365 frames checked, in three browser setups.
- Playback starts after 0.3 s at 50 Mbit/s; the whole showcase takes 1.4 s to download.
- A jump on the timeline takes 11–13 ms on average; sound stays within 50 ms of the picture.
- The player is 2.3 MB, or 0.8 MB compressed.
- All 205 animated models I tried from [Kenney](https://kenney.nl) converted.

## How I know it works

"It looks right" isn't enough when an error lasts a thirtieth of a second. The
test clip shows its own frame number on every mesh and every picture. The test
suite plays it in real Chrome and Firefox, reads both numbers back from the
canvas pixels and compares them. A second clip is deliberately one frame off,
and the tests must catch every mismatch. Sound is tested the same way: each
frame has its own pitch, and the test listens for which frame it hears. Other
tests throttle, interrupt and drop the connection, jump to hundreds of random
frames, open damaged files, and take away WebCodecs, graphics or WebAssembly to
check the fallback.

## Stack

A Rust workspace of five crates: core geometry and compression, the glTF and
Matroska format, model baking (also compiled to a second WebAssembly module for
the page), the `volumetric` CLI, and the browser player using WebCodecs and
WebGPU or WebGL. It's been tested on Linux with Chrome and Firefox and by hand
on one Android phone; iPhones, Safari, Windows and macOS are untested so far.
