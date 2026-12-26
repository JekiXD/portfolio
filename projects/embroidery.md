---
layout: post
title: 'Embroidery'
---

Embroidery is a Rust application that converts raster images into embroidery representations. An image is vectorized into SVG, converted into its embroidery form and drawn with a custom `wgpu` renderer.

{% include image.html image="projects/embroidery/thumbnail.png" %}

### Features

- Raster-to-vector conversion with VTracer
- Support for different color spaces
- Vectorization that adapts to color similarity
- Conversion from SVG to an embroidery representation
- Custom `wgpu` rendering of the result
- Launching with Docker

### Architecture

The conversion happens in three stages: VTracer turns the raster image into SVG, the SVG is converted into its embroidery form, and the `wgpu` renderer draws it. A custom VTracer extension adds color space support and adjusts the algorithm's behavior based on color similarity.

### Tech Stack

- **Core:** Rust, `tokio`, Docker
- **Vectorization and imaging:** VTracer, `visioncortex`, `image`, `palette`
- **Embroidery and SVG:** `embroidery_tools`, `svg`, `quick-xml`, `xml-rs`
- **Rendering:** `wgpu`
- **CLI and logging:** `clap`, `tracing`
- **Open-source tools:** Inkscape, Ink/Stitch, PyEmbroidery

### Result examples

{% include image.html image="projects/embroidery/p1.png" %}
{% include image.html image="projects/embroidery/p2.png" %}
{% include image.html image="projects/embroidery/p3.png" %}

