---
layout: post
title: 'Jewel Viewer'
---

Jewel Viewer is a custom 3D renderer for realistic jewelry, written in Rust, compiled to WebAssembly and running on WebGL. Gemstones are rendered with ray tracing to capture the way light behaves inside them.

{% include image.html image="projects/jewel_viewer/thumbnail.gif" %}

### Features

- BRDF-based shading
- Image-based lighting (IBL)
- Ray-traced gemstones
- Order-independent transparency (OIT)
- Post-processing effects, including blur and tone mapping
- Multilingual landing page

### Architecture

The viewer is built on the `renderer` and `minwebgl` crates from `cgtools`, and uses `wasm-bindgen` and `web-sys` to communicate with the browser. It is accompanied by a landing page styled with Tailwind CSS, with build scripts for translations, sitemap generation, schema validation and image optimization.

### Tech Stack

- **Core:** Rust, WebAssembly, WebGL
- **Rendering:** `renderer`, `minwebgl`
- **Browser interop:** `wasm-bindgen`, `wasm-bindgen-futures`, `js-sys`, `web-sys`
- **Data and utilities:** `serde`, `serde-wasm-bindgen`, `uuid`, `rustc-hash`
- **Landing page:** Tailwind CSS, Node.js, `sharp`
- **Testing:** `wasm-bindgen-test`


