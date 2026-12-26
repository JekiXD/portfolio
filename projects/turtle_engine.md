---
layout: post
title: 'Turtle Engine'
---

Turtle Engine is a music visualizer that pairs a Python audio-processing pipeline with a Rust renderer. Audio is analyzed in multiple stages using CuPy and Taichi, and the resulting visuals are rendered with `wgpu`.

{% include image.html image="projects/turtle_engine/thumbnail.gif" %}

### Features

- Multi-stage audio processing
- GPU-accelerated computation with CuPy and Taichi
- Fast GPU-to-GPU data transfer through CUDA shared memory
- Visuals rendered in Rust with `wgpu`

### Architecture

The project has two main parts. The Python pipeline handles audio analysis and computation, while the Rust application handles rendering and windowing. Processed data is passed from Python to Rust through CUDA shared memory, using fast GPU-to-GPU copies. The Rust side includes CUDA, Direct3D 12 and Vulkan bindings for low-level GPU access.

### Tech Stack

- **Rendering:** Rust, `wgpu`, `wgpu-hal`, `winit`, `glam`
- **GPU computing:** CUDA, CuPy, Taichi, PyCUDA
- **Low-level graphics:** `cuda-driver-sys`
- **Audio:** `librosa`, PyAudio, `cpal`, `rodio`, `symphonia`
- **Scientific computing:** NumPy, SciPy, Matplotlib
- **Data and communication:** ZeroMQ (`pyzmq`), `serde`, `bincode`
- **Concurrency:** `tokio`, `crossbeam-channel`
- **CLI, configuration and logging:** `clap`, `inquire`, `config`, `tracing`

