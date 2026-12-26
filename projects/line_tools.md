---
layout: post
title: 'Line Tools'
---

Line Tools is a WebGL library written in Rust, using the WebGL API exposed by `web-sys`. It provides primitives for handling and rendering 2D and 3D lines in the browser.

{% include image.html url="https://github.com/Wandalen/cgtools/tree/master/module/helper/line_tools" image="projects/line_tools/thumbnail.gif" %}

### Features

- **2D lines:** several types of caps and joins, with smooth UV transitions along the line for custom shaders
- **3D lines:** world-space and screen-space coordinates
- **Smooth edges:** alpha coverage for 3D lines
- **Dashed lines:** dash patterns for 3D lines that mimic CSS dashed lines

### Architecture

The library builds on `minwebgl`, which wraps browser functionality such as WebGL2 objects, canvas and DOM access, and resource loading through `web-sys`.

### Tech Stack(Rust crates)

- **Core:** Rust, WebGL2, `web-sys`, `minwebgl`
- **Math:** `ndarray_cg`
- **Utilities:** `serde`, `rustc-hash`, `mod_interface`
- **Testing:** `test_tools`

