---
layout: post
title: 'Water Simulation'
---

A real-time water simulation written in Rust, using Smoothed Particle Hydrodynamics (SPH) as its main solver. The water logic runs on the GPU in compute shaders written in WGSL, and the result is rendered with `wgpu`. A separate configuration menu, built with `egui`, lets you adjust the simulation settings.

{% include image.html url="https://github.com/JekiXD/water-simulation" image="projects/water_simulation/thumbnail.gif" %}

### Features

- SPH-based water simulation
- GPU computation through WGSL compute shaders
- Rendering with `wgpu`
- Configuration menu built with `egui`

### Architecture

The simulation and the configuration menu run as separate processes that communicate over file sockets. A `settings` crate holds the code shared between them.

### Tech Stack(Rust crates)

- **Graphics and compute:** `wgpu`, WGSL, `wgpu_sort`
- **Windowing and UI:** `winit`, `eframe` (`egui`)
- **Math and data:** `cgmath`, `bytemuck`
- **Serialization:** `serde`, `bincode`
- **Utilities:** `anyhow`, `pollster`, `once_cell`, `web-time`, `log`, `env_logger`
